---
title: "Claude Code のフックをクラウドの全セッションに配る：テストが通っても SessionStart は構文エラーで止まっていた"
emoji: "🪝"
type: "tech"
topics: ["claudecode", "bash", "jq", "shellscript", "個人開発"]
published: false
---

## TL;DR

- リポの `.claude/settings.json` に書いたフックは、別のリポで始めたクラウドセッションでは動きませんでした。そこでクラウド環境のセットアップスクリプトから **`~/.claude/settings.json` に jq でマージ**して配りました
- docs に載せたスニペットをそのまま bats（bash 用のテストツール）で動かすテストを書き、33 件すべて通りました
- それでも、親セッションに子セッションを作らせて **1 ターン目で Stop させ、2 ターン目でログを見る**実機確認をしたところ、Stop は動いていた一方で、修正前の設定では **SessionStart は一度も動いていませんでした**
- 原因は `... 2>&1 &; else` の `&;` でした。シェルの構文エラーですが、フックのログには何も残らず、自分は気づいていませんでした。**子セッションが設定を読んで気づき**、`bash -n` で確かめました

<!-- S02, S07 -->

## はじめに

<!-- hearing:H2 -->
Claude Code のクラウドセッション（claude.ai から動かすセッション）で、Stop ごとに会話ログを S3 に上げるフックを使っています。

実機で確かめた理由は以下です。

- テストが全部通っていても、クラウドで本当に Stop が走るかは実機でしか分からない
- 会話ログを集める仕組みなので、上がっていないことに気づかないのが一番怖い
- その確認を、自分の手ではなく AI に任せたかった

この記事では、フックをクラウドの全セッションに配る方法と、配ったフックが本当に動くかを子セッションで確かめる方法を書きます。

この記事で分かること

- リポに置いたフックを、`~/.claude/settings.json` に jq でマージして、同じクラウド環境の全セッションに配れる（Step 0〜1）
- docs に載せたスニペットを、そのまま bats でテストできる（Step 2）
- 子セッションに 1 ターン終わらせて、Stop が動いたかと、SessionStart のコマンドに構文エラーが無いかを実機で確かめられる（Step 3）
- settings.json のフックを、まとめて `bash -n` で構文チェックできる（ハマりどころ）

## 全体像

環境は以下です。

- 実機確認: Claude Code のクラウドセッション（2026-11-05）
- テスト: CI の Ubuntu 22.04、bats 1.11.1 <!-- S09 -->

やったことは 2 段です。

1. フックをユーザー設定（`~/.claude/settings.json`）に配る
2. 配ったフックが動くかを、子セッションで実機確認する

実機確認の流れは以下です。

```mermaid
sequenceDiagram
  participant P as 親セッション
  participant C as 子セッション
  participant H as Stop / SessionStart フック
  P->>C: create_session（1 ターン目の指示）
  Note over C: settings.json と環境を報告して終わる
  C->>H: ターン終了で Stop フックが走る
  H-->>H: ログに 1 行書く
  P->>C: send_message（2 ターン目の指示）
  C->>C: ログを tail、bash -n で構文チェック
  C-->>P: send_message で結果を返す
```

Stop フックの結果は、そのターンが終わってからでないと見えません。なので確認は必ず 2 ターンに分けます。

## Step 0: リポに置いたフックが、他のリポで読まれない

<!-- hearing:H3 -->
フックはフック本体を置いたリポ（以下、hooks リポ）の `.claude/settings.json` に書いていました。hooks リポだけで始めたセッションでは動きます。ところが、別のリポで始めたセッションでは会話ログが上がっていませんでした。

そのセッションに hooks リポを追加しても、フックは動きません。[公式ドキュメント](https://code.claude.com/docs/en/settings#settings-in-cloud-sessions)によると、リポの `.claude/settings.json` のフックが読まれるのは、1 つのリポで始めて、後からリポを追加していないセッションだけです。複数のリポがあるセッションでは、どのリポのフックも読まれません（Anthropic がホストする環境の場合。2026-12-31 に確認）。

手元の PC の `~/.claude/settings.json` も、クラウドには渡りません。

そこで、クラウド環境の中にユーザー設定 `~/.claude/settings.json` を作り、**絶対パスで**フックを書くことにしました。こうすると、どのリポで始めたセッションでもフックが読まれます。

## Step 1: セットアップスクリプトから jq でマージする

クラウド環境のセットアップスクリプトに、以下を足しました。フックが入るのは、このスクリプトを設定した環境で始めたセッションだけです。jq も必要で、jq が無い環境では何も登録されません。

<!-- snippet:begin -->
```bash
if [ "${CLAUDE_CODE_REMOTE:-}" = "true" ] && command -v jq >/dev/null 2>&1; then
  f="$HOME/.claude/settings.json"; s=/home/user/hooks-repo/scripts/cloud-transcript-upload.sh
  mkdir -p "$HOME/.claude"; [ -s "$f" ] || echo '{}' > "$f"
  t=$(mktemp) && jq --arg s "$s" '
    def keep: map(select(([.hooks[]?.command] | any(contains($s))) | not));
    def run(a): "if [ -f " + $s + " ]; then " + a + "; else mkdir -p ~/.claude/logs; echo \"$(date -u +%FT%TZ) skip: hooks repo not attached\" >> ~/.claude/logs/cloud-transcript-upload.log; fi";
    .hooks.Stop = ((.hooks.Stop // []) | keep) + [{hooks: [{type: "command", command: run("bash " + $s), timeout: 120}]}]
    | .hooks.SessionStart = ((.hooks.SessionStart // []) | keep) + [{matcher: "startup|resume", hooks: [{type: "command", command: run("(nohup bash " + $s + " --ensure-aws </dev/null >/dev/null 2>&1 &)")}]}]
  ' "$f" > "$t" && [ -s "$t" ] && cp "$t" "$f"; rm -f "$t"
fi
```
<!-- snippet:end -->

`hooks-repo` と `cloud-transcript-upload.sh` は、自分のリポ名・スクリプト名に置き換えてください。`s` は引用符なしで代入し、そのままコマンドに埋め込んでいるので、パスに空白を含めないでください。自分の環境では、クラウドセッションに追加したリポは `/home/user/<リポ名>` に置かれていて、後で出てくる実機確認でもこのパスで Stop フックが動きました。

これは修正後の版です。ポイントは以下です。

- **クラウドだけで動く**: `CLAUDE_CODE_REMOTE` が `true` でなければ何もしません。手元の PC の設定は変わりません
- **何度走らせても同じ結果**: `keep` で自分のフック（パス `$s` を含むもの）を一度外してから足します。他のフックは残ります
- **壊れた JSON は上書きしない**: jq が失敗すると `$t` が空になり、`[ -s "$t" ]` で止まります
- **hooks リポが無いセッションでも落ちない**: 本体が無ければ、ログに `skip: hooks repo not attached` を 1 行書いて終わります
- SessionStart では `--ensure-aws` をバックグラウンドで実行し、aws CLI が無いときだけ入れます

## Step 2: docs のスニペットを、そのまま bats で動かす

docs に載せたスニペットと、テストが動かすスクリプトが別物になるのを避けたかったので、docs から囲みを切り出して実行するテストにしました。

docs 側では、スニペットを `<!-- user-hook-snippet:begin -->` と `<!-- user-hook-snippet:end -->` の HTML コメントで囲んでいます（Markdown では表示されません）。テストはその間だけを切り出して実行します。

```bash
sed -n '/user-hook-snippet:begin/,/user-hook-snippet:end/p' "$DOC" | sed '/^<!--/d; /^```/d' > "$SNIPPET"
```

一時ディレクトリを `HOME` にして、PC では何も書かないこと、既存の設定とマージされること、2 回走らせても同じになること、壊れた JSON を触らないこと、などを確かめます。2026-11-04 の時点で、スニペットのテスト 7 件とフック本体側のテスト 26 件を合わせて 33 件、全部通りました。

<!-- S01, S02 -->

ここまでで、正直「もう動く」と思っていました。

## Step 3: 親セッションに子セッションを作らせ、1 ターン目で Stop させる

実機確認は、親のセッションに子セッションを作らせて任せました。親セッションは `create_session` で子セッションを作り、2 ターン目の指示は `send_message` で送りました。どちらも、親セッションの Claude が呼んだツールの名前です。

これらのツールが無くても、自分で新しいクラウドセッションを開いて、同じ指示を 2 回に分けて送れば同じ確認ができます。

1 ターン目の指示はこうです（抜粋）。

```text
コードは変更しません。このターンでは次だけ行い、結果を簡潔に報告して終わってください
（このターンの終わりに Stop フックが走り、次のターンでログを見ます）。
1. cat ~/.claude/settings.json で hooks.Stop と hooks.SessionStart にエントリがあるか報告
2. フック本体のスクリプトの有無を報告。無ければ add_repo で hooks リポを足して clone する
3. CLAUDE_CODE_REMOTE などの環境変数を報告（バケット名・キーは出さない）
4. aws --version を報告
```

「何もしないで報告だけして終わる」のがコツです。子セッションは何もしなくても、ターンを終えるだけで Stop フックを確かめられます。

1 ターン目の報告で分かったのは以下です。

- セットアップスクリプトは効いていて、`~/.claude/settings.json` に Stop と SessionStart が入っていた
- 子セッションには hooks リポが無く、子セッションがその場で clone した
- 子セッションが「SessionStart の command に `&;` という書き方があり、構文エラーになる可能性がある」と書き添えていた

最後の指摘を受けて、親セッションは 2 ターン目の指示（`send_message`）に構文チェックを足しました。

```bash
tail -5 ~/.claude/logs/cloud-transcript-upload.log
ls ~/.claude/projects/
bash -n <(jq -r '.hooks.SessionStart[0].hooks[0].command' ~/.claude/settings.json) \
  && echo sessionstart_syntax_ok || echo sessionstart_syntax_error
```

SessionStart に他のフックもある環境では、`[0]` を `[-1]` にしてください。Step 1 のスニペットは、自分のフックを最後に足すからです。

2 ターン目の結果です。

```text
2026-11-05T14:35:13Z done: uploaded=1 failed=0 files=1
---
/dev/fd/63: line 1: syntax error near unexpected token `;'
sessionstart_syntax_error
```

Stop フックは 1 ターン目の終わりに動いて、S3 に 1 ファイル上げていました。SessionStart は構文エラーでした。

<!-- S07 -->

## ハマりどころ: テストは全部通っているのに、SessionStart は一度も動いていなかった

<!-- hearing:H3 -->
一番ショックだったのはここです。

### 症状

子セッションは開始時点で hooks リポが無かったので、SessionStart は `skip: hooks repo not attached` を 1 行書くはずでした。ところがログにあったのは Stop の 1 行だけで、skip の行がありません。セッションは普通に始まっていて、自分はエラーに気づいていませんでした。

[公式ドキュメント](https://code.claude.com/docs/en/hooks#exit-code-2-behavior-per-event)では、SessionStart フックがエラーで終わってもセッションは止まらず、エラーの内容はユーザーにだけ表示されます。Claude には渡らず、自分のフックのログにも残らないので、画面で見落とすと気づけません。

### 原因

修正前の jq はこう書いていました。

```text
run("nohup bash " + $s + " --ensure-aws </dev/null >/dev/null 2>&1 &")
```

`run(a)` は `"if [ -f ... ]; then " + a + "; else ..."` を組み立てるので、できあがるコマンドは以下になります。

```bash
if [ -f ... ]; then nohup bash ... --ensure-aws </dev/null >/dev/null 2>&1 &; else ...; fi
```

`&` はそれ自体がコマンドの区切りなので、直後に `;` は置けません。シェルは構文エラーを出して、if 文全体を実行しません。フックのコマンドは macOS / Linux では [`sh -c` で実行されます](https://code.claude.com/docs/en/hooks)が、`&;` は sh でも bash でも構文エラーです。Stop 側は末尾が `&` ではないので問題ありませんでした。

上のスニペットの `(nohup bash ... &)` を修正前の `nohup bash ... &` に戻して `snippet.sh` に保存し、`tmp=$(mktemp -d); HOME="$tmp" CLAUDE_CODE_REMOTE=true bash snippet.sh` のように一時ディレクトリで動かすと、今でも再現します。後述の構文チェックの `~/.claude/settings.json` を `"$tmp/.claude/settings.json"` に置き換えてかけると、SessionStart の行が NG になります。

<!-- S03 -->

### なぜテストで見つからなかったか

テストは SessionStart について「コマンド文字列にパスが含まれるか」と「件数が 1 件か」しか見ていませんでした。`bash -n` にも、実行にもかけていません。文字列としては期待どおりに組み立てられているので、テストは通ります。

<!-- S06 -->

### 対処

`nohup ... &` を `( )` で包んで、サブシェル（別プロセスのシェル）の中でバックグラウンド実行するようにしました。

```text
run("(nohup bash " + $s + " --ensure-aws </dev/null >/dev/null 2>&1 &)")
```

`(...)` の後ろなら `;` を置けます。あわせてテストを 2 件足しました。

- 生成された Stop / SessionStart のコマンドが `bash -n` を通る
- SessionStart のコマンドをダミーのスクリプトで実際に走らせ、exit 0 で `--ensure-aws` 付きで呼ばれる

修正は見つけた翌日の 2026-11-06 に main に入りました。修正版は 2 回走らせてもフックはそれぞれ 1 件のままで、両方 `bash -n` を通ります。

<!-- S04, S05 -->

### settings.json のフックをまとめて構文チェックする

自分の環境のフックも、以下で確かめられます。

```bash
jq -r '.hooks[][].hooks[].command' ~/.claude/settings.json | while IFS= read -r c; do
  bash -n <(printf '%s\n' "$c") && echo "ok: ${c:0:60}" || echo "NG: ${c:0:60}"
done
```

`jq -r` で 1 フック 1 行で取り出し、それぞれを `bash -n`（実行せず構文だけ確かめる）にかけます。

修正前のスニペットが書いた設定なら、SessionStart の行が NG になります。

<!-- S08 -->

## 振り返り: 次からは PR を出す前に実機確認する

<!-- hearing:H4 -->
構文エラーとは別に、進め方にも失敗がありました。実機確認を PR の後に回したことです。

Claude が出した最初の PR では、実機確認がユーザーの作業として書かれていました。自分もそのまま main に入れて、確かめたのは翌日の 2026-11-05 でした。

<!-- S01, S07 -->

実機確認は最初から受け入れ基準に入れて、PR を出す前にやるべきでした。

子セッションに任せるやり方なら、自分の手間はほとんど増えません。1 ターン目で設定を報告させて Stop を走らせ、2 ターン目でログと `bash -n` を見る。これを「テストが通った後、PR を出す前」に挟むことにします。

## まとめ

リポに置いたフックが、別のリポで始めたクラウドセッションで読まれないなら、セットアップスクリプトから `~/.claude/settings.json` に jq でマージして配れます。ただし、生成したコマンドは文字列を見るだけでは足りません。

**`bash -n` にかけること、そして子セッションに 1 ターン終わらせて実機のログを見ること。** この 2 つで、テストは全部通っているのに止まっていたフックを見つけられました。

## 参考リンク

- [Claude Code: Hooks reference](https://code.claude.com/docs/en/hooks)（Stop / SessionStart、`CLAUDE_CODE_REMOTE`）
- [Claude Code: Settings](https://code.claude.com/docs/en/settings)（`~/.claude/settings.json` とリポの `.claude/settings.json`、クラウドセッションで読まれる設定）
- [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web)（クラウドセッション）

<!-- 出典の再検証: bash scripts/verify-sources.sh claude-code-user-hook-live-check -->
