---
title: "危険コマンドを止める hook が長い入力で素通りしていた：pipefail と grep -q の組み合わせを直す"
emoji: "🚧"
type: "tech"
topics: ["bash", "shellscript", "claudecode", "grep", "テスト"]
published: false
---

## TL;DR

- Claude Code の危険コマンドを止める hook が、**長いコマンドを渡すと何も止めずに通していました**
- 原因は `set -o pipefail` と `printf ... | grep -q` の組み合わせです。`grep -q` は一致した時点で終わるので、書き込み中の `printf` が SIGPIPE で落ち、パイプ全体が「失敗」になります。hook はそれを「一致なし」と読んでいました
- 短い入力ではたまにしか起きず、約 200KB の入力では毎回起きました。最初は「たまに落ちるテスト」に見えていました
- ガードの hook は `grep` の出力を変数で受けて判定する形に、ほかのスクリプトは `grep -q パターン <<<"$変数"` に置き換えました。合わせて約 330 か所です
- 別の原因として、Debian 12 と Ubuntu 22.04 の mawk が正規表現の `{1,2}` を回数指定として扱わず、別の hook も素通りしていました

## はじめに

<!-- hearing:H2 -->
Claude Code の PreToolUse hook（ツールを実行する直前に走るスクリプト）で、`rm -rf` や他人のリポジトリへの直接 push を止めています。

この hook が本当に止めているかを、長い入力でも確かめて直すのが今回やりたかったことです。きっかけは、変更と関係のないテストがときどき落ちることでした。原因を追うと、テストだけでなく hook 本体にも同じ書き方がありました。

この記事で分かること

- `pipefail` と `grep -q` による素通りを、手元で毎回再現できる
- 同じ書き方をリポジトリから探して、置き換えられる
- 長い入力を使った再発検知テストを書ける
- `awk` の `{1,2}` が効かない環境を見分けて、書き換えられる

環境は macOS（標準の bash 3.2）、Ubuntu 22.04（bash 5.1.16）、Debian 12（bash 5.2.15）です。

## 全体像: 何が起きていたか

### 原因は「一致したか」と「パイプが成功したか」の混同

hook の判定部分を短くすると、次の形です。

```bash
set -uo pipefail

if printf '%s' "$COMMAND" | grep -qE 'rm\s+-rf\s'; then
  echo "BLOCKED" >&2
  exit 2
fi
exit 0
```

Claude Code の PreToolUse hook は、終了コード 2 でツールの実行を止めます。0 なら止めません。

`$COMMAND` が長く、危険な行が先頭のほうにあると、次の順で進みます。

```mermaid
sequenceDiagram
  participant P as printf
  participant G as grep -q
  participant H as hook の if 文
  P->>G: コマンドの先頭を書き込む
  G->>G: 危険な行に一致
  G-->>H: 終了コード 0 で先に終わる
  P-xG: 残りを書き込もうとして SIGPIPE
  P-->>H: 終了コード 141
  Note over H: pipefail なのでパイプ全体は 141<br>if は偽になり exit 0（止めない）
```

部品ごとに見ると、どれも仕様どおりの動きです。

- `grep -q` は、一致が 1 つ見つかるとすぐに終了コード 0 で終わる
- 読む側がいなくなったパイプに書き込むと、書いた側は SIGPIPE というシグナルで落ちる。終了コードは 128 + 13 で 141
- `pipefail` を付けると、パイプ全体の終了コードは「0 以外で終わった一番右のコマンド」の値になる

つまり、**危険なコマンドを見つけたのに、失敗扱いになっていました**。hook は終了コード 0 で終わるので、危険なコマンドが無かったときと区別がつきません。

### 影響した hook

約 200KB の heredoc を後ろに付けたコマンドを、修正前の hook に渡した結果です。macOS・Ubuntu 22.04・Debian 12 のどれでも同じでした。

| hook | 渡したコマンドの 1 行目 | 期待 | 実際 |
|---|---|---|---|
| `block-dangerous.sh` | `rm -rf /etc/foo` | 2（止める） | 0（素通り） |
| `block-dangerous.sh` | `echo ghp_dummy`（トークンの形の文字列） | 2（止める） | 0（素通り） |
| `block-dangerous.sh` | `printenv`（環境変数の一覧） | 2（止める） | 0（素通り） |
| `check-rm-aliased-target.sh` | ハードリンクがあるファイルの `rm` | 2（止める） | 0（素通り） |

他人のリポジトリの main への push を止める `check-direct-push-policy.sh` も、macOS で試すと同じように素通りしました。

逆向きの間違いもありました。「この見出しが無ければ止める」という検査では、見出しを見つけたのに「無い」と判定し、問題のない長い本文を止めていました。

## Step 1: 長い入力で再現する

この不具合は、`printf` と `grep` のどちらが先に終わるかで結果が変わります。短い入力で再現するには回数が要ります。7 行の文字列を 3,000 回ずつ渡したときは、`printf | grep -q` の失敗が 11 回、Step 3 で使うヒアストリングは 0 回でした。

入力を長くすると、回数に頼らず再現できます。

```bash
#!/usr/bin/env bash
set -o pipefail

PAD="$(awk 'BEGIN { for (i = 0; i < 4000; i++) print "padding padding padding padding padding padding" }')"
COMMAND="$(printf 'DANGER\n%s' "$PAD")"

printf '%s' "$COMMAND" | grep -q 'DANGER'
echo "PIPESTATUS: ${PIPESTATUS[*]}"
```

```text
PIPESTATUS: 141 0
```

`PIPESTATUS` は、パイプの中の各コマンドの終了コードが入る bash の配列です。右の `grep` は 0（一致した）、左の `printf` は 141 です。

長くすると毎回起きるのは、パイプに入る量に上限があるからです。Linux の既定は 65,536 バイトで、入りきらない分を書こうとした `printf` は、読まれるまで待たされます。その間に `grep` が終わると SIGPIPE になります。

:::message
この上限（約 64KB）は目安です。`grep` が終わる前に読み込んだ分だけ、毎回起きる長さは後ろにずれます。確かめるときは、余裕を持って 200KB ほど渡すのがおすすめです。

一致する行が入力の最後のほうにあると、`grep` は最後まで読むので再現しません。一致する行は**先頭**に置きます。
:::

## Step 2: 同じ書き方を探す

パイプの右側に `grep -q` がある行を、`*.sh` から一覧にします。`||` とコメント行は除きます。

```bash
FORM='(^|[^|])\|&?[[:space:]]*([A-Z_]+=[^[:space:]]*[[:space:]]+)*[ef]?grep([[:space:]]+-[A-Za-z-]+)*[[:space:]]+(-[A-Za-z]*q|--quiet|--silent)'

find . \( -name .git -o -name node_modules \) -prune -o -name '*.sh' -type f -print0 \
  | xargs -0 grep -HnE "$FORM" \
  | grep -vE '^[^:]+:[0-9]+:[[:space:]]*#'
```

この検索では、次の書き方は見つかりません。気になる場合は別に探します。

- `grep -E パターン -q` のように、`-q` がパターンの後ろにある
- 行末が `|` で、次の行に `grep -q` がある
- `| head -1` や `| grep -m1`。`grep -q` と同じく、途中で読むのをやめる

## Step 3: 書き方を置き換える

置き換え方は 2 つを使い分けました。

| 使う場所 | 書き方 | 選んだ理由 |
|---|---|---|
| 危険な操作を止める hook | `grep` の出力を変数で受け、空かどうかで判定 | 一時ファイルを使わない |
| それ以外のスクリプトとテスト | `grep -q パターン <<<"$変数"` | 書き換えが 1 行で済む |

### ガードの hook は出力を変数で受ける

```bash
# $1 が拡張正規表現 $2 に一致するか
text_matches() {
  local hit
  hit=$(printf '%s' "$1" | grep -aE -e "$2" || true)
  [ -n "$hit" ]
}

if text_matches "$COMMAND" 'rm\s+-rf\s'; then
  echo "BLOCKED" >&2
  exit 2
fi
```

`-q` を外したので、`grep` は最後まで読み、`printf` が途中で落ちることはありません。判定に使うのは終了コードではなく、一致した行があるかどうかです。

`-a` は、不正なバイトが混ざった入力でもテキストとして扱わせるためのオプションです。付けないと、`grep` がバイナリと判断して一致行を出さないことがあります。

:::message
`|| true` を付けているので、正規表現の書き間違いなど `grep` 自体のエラーも「一致なし」になります。パターンを足したら、止まることを確かめるテストも一緒に足してください。
:::

### ほかのスクリプトはヒアストリングにする

```bash
# 修正前
printf '%s' "$out" | grep -q 'usage'

# 修正後
grep -q 'usage' <<<"$out"

# コマンドの出力を調べるとき
grep -q 'usage' <<<"$(some_command --help)"
```

ヒアストリング（`<<<`）なら左側のコマンドが無いので、`pipefail` の影響を受けません。

ガードの hook で使わなかったのは、bash が一時ファイルを作ることがあるからです。bash 5.1 からは小さい入力ならパイプを使いますが、大きい入力では一時ファイルになります。ディスクがいっぱいで一時ファイルを作れないと、`grep` が動かず、検査が素通りするおそれがあります。

### hook は標準入力を最後まで読んでから終わる

hook 自身が「途中で読むのをやめる側」になることもあります。検査を飛ばす環境変数があるときに、標準入力を読まずに `exit 0` すると、hook に入力を渡している側が SIGPIPE で落ちます。

```bash
# 先に読み切ってから、抜けるかどうかを決める
INPUT=$(cat)

[ "${FORCE_RM:-0}" = "1" ] && exit 0
```

## Step 4: 再発検知テストを書く

テストは 2 種類です。長い入力で hook が止まることと、同じ書き方が残っていないことを見ます。次は、要点だけにしたものです。

```bash
#!/usr/bin/env bash
# tests/test_pipefail_early_close.sh
set -uo pipefail
cd "$(dirname "$0")/.." || exit 1

FAIL=0
TMP="$(mktemp -d)"
trap 'rm -r "$TMP"' EXIT
PAD="$(awk 'BEGIN { for (i = 0; i < 4000; i++) print "padding padding padding padding padding padding" }')"

assert() { # 名前 実際 期待
  if [ "$2" = "$3" ]; then echo "PASS: $1"
  else echo "FAIL: $1 (expected: $3, actual: $2)"; FAIL=1; fi
}

hook_rc() { # コマンドの 1 行目 → hook の終了コード
  printf '%s\ncat <<X >/dev/null\n%s\nX' "$1" "$PAD" \
    | jq -Rs '{tool_name: "Bash", tool_input: {command: .}}' > "$TMP/in.json"
  bash hooks/block-dangerous.sh < "$TMP/in.json" >/dev/null 2>&1
  echo $?
}

# 1. 長いコマンドの先頭にある危険な行を見逃さない
assert "危険なコマンド + 長い heredoc は止める" "$(hook_rc 'rm -rf /etc/foo')" 2
assert "安全なコマンド + 長い heredoc は通す" "$(hook_rc 'echo ok')" 0

# 2. 同じ書き方が *.sh に残っていない
FORM='(^|[^|])\|&?[[:space:]]*([A-Z_]+=[^[:space:]]*[[:space:]]+)*[ef]?grep([[:space:]]+-[A-Za-z-]+)*[[:space:]]+(-[A-Za-z]*q|--quiet|--silent)'
HITS="$(find . \( -name .git -o -name node_modules \) -prune -o -name '*.sh' -type f -print0 \
  | xargs -0 grep -HnE "$FORM" | grep -vE '^[^:]+:[0-9]+:[[:space:]]*#' || true)"
assert "パイプ + grep -q が残っていない" "$HITS" ""

exit "$FAIL"
```

書くときに気をつけた点は次の 3 つです。

- **長い入力は `jq` の標準入力から渡す**: `--arg` で渡すと、Linux の「引数 1 つあたり 128KB」の上限に当たります
- **「安全なコマンドは通す」も入れる**: 何でも止める hook になっていないかを見るためです
- **修正前の hook にも同じテストを流す**: 直す前に失敗しないテストでは、再発に気づけません。12 件の時点で流すと、修正前は 8 件が失敗し、修正後は 12 件とも成功しました。そのあと、Step 3 の「標準入力を最後まで読む」の確認を 2 件足して 14 件にしています

直した後は、Ubuntu 22.04・Debian 12・macOS の 3 つでテスト全体を同時に流しました。どれも成功 103 本、失敗 0 本、スキップ 3 本でした。

## Step 5: 古い mawk で効かない `{1,2}` を書き換える

Linux で必ず落ちるテストを調べると、`grep -q` とは別の原因の素通りが 1 つ見つかりました。バグ報告の「再現手順」の節に証拠があるかを確かめる hook です。

節の終わりは、次の見出し（`#` か `##`）で見分けていました。

```bash
# 修正前: 「再現手順」の節だけを取り出すつもり
awk '/^## 再現手順/{flag=1;next} /^#{1,2} /{flag=0} flag'

# 修正後
awk '/^## 再現手順/{flag=1;next} /^##? /{flag=0} flag'
```

Debian 12 と Ubuntu 22.04 の mawk は 1.3.4-20200120 です。mawk の変更履歴を見ると、`{1,2}` のような回数指定が既定で使えるようになったのは、それより後の 2020 年 7 月の版でした。

古い mawk では次の見出しに一致しないので、節が終わりません。後ろの節に書いた証拠まで「再現手順にある」と扱い、証拠の無いバグ報告を通していました。macOS の awk と gawk では正しく動くので、手元の Mac だけでは気づけません。

自分の環境で使えるかは、次の 1 行で分かります。

```bash
awk '/^#{1,2} /{f=1} END{print (f ? "使える" : "使えない")}' <<<'## x'
```

この hook では、どの awk でも同じ意味になる `##?` に書き換えました。

## ハマりどころと対処

<!-- hearing:H3 -->
一番困ったのは、落ちるテストが毎回違ったことです。1 本だけ流すと成功し、同時に流したときだけ、そのつど別のテストが落ちました。

| 症状 | 原因 | 対処 |
|---|---|---|
| 同時に流したときだけ、毎回違うテストが落ちる | テストの判定が `printf ... \| grep -q` だった。同じ形の処理を 8 並列で 20,000 回試すと 82 回失敗 | ヒアストリングに置き換える |
| 長いコマンドを hook が止めない | hook の判定も同じ書き方だった | `grep` の出力を変数で受けて判定する |
| 置き換えた後も、負荷をかけると 20 回中 5 回、141 で落ちる | hook が標準入力を読まずに終わっていた | 標準入力を最後まで読んでから終わる |
| Linux でだけ必ず落ちるテストがある | 古い mawk が `{1,2}` を回数指定として扱わない | `##?` に書き換える |

## 振り返り: 次は調べ始めから変えること

上の表は、その場の対処です。ここでは、次に似たことが起きたとき、調べ始めの段階で変えることを書きます。

<!-- hearing:H4 -->
1 つめは、同じ書き方を全体から探すことです。実は、同じ問題には以前に別のスクリプトで気づいて直していました。ただ、直したのはその 1 か所だけでした。次は、1 か所直したら同じ書き方を検索します。

2 つめは、たまに落ちるテストを「テストの問題」で終わらせないことです。同じ書き方が本体にもないかを先に見ます。

3 つめは、何千回も回す前に入力を大きくしてみることです。今回は、それだけで毎回再現するようになりました。

## まとめ

`pipefail` を付けたスクリプトで `... | grep -q` を条件に使うと、一致したのに「一致なし」になることがあります。危険な操作を止める hook では、それがそのまま素通りになります。

まず Step 2 の検索で同じ書き方がないかを見て、hook には 200KB ほどの入力を 1 回渡してみてください。短い入力のテストだけでは、この素通りにはなかなか気づけません。

## 参考リンク

- [Hooks reference | Claude Code Docs](https://code.claude.com/docs/en/hooks)
- [Pipelines | Bash Reference Manual](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html)
- [Bash の変更履歴（ヒアストリングと一時ファイル）](https://tiswww.case.edu/php/chet/bash/CHANGES)
- [GNU Grep Manual](https://www.gnu.org/software/grep/manual/grep.html)
- [pipe(7) | Linux manual page](https://man7.org/linux/man-pages/man7/pipe.7.html)
- [mawk の変更履歴](https://invisible-island.net/mawk/CHANGES)
- [Debian 12 の mawk パッケージ](https://packages.debian.org/bookworm/mawk)

<!-- 出典の再検証: bash scripts/verify-sources.sh pipefail-grep-q-hook-bypass -->
