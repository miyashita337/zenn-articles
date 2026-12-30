---
title: "macOS 標準の bash 3.2 でも動くスクリプトを書く：コマンド置換の中の case・ヒアドキュメントと bats の日本語テスト名"
emoji: "🐚"
type: "tech"
topics: ["bash", "shellscript", "macos", "bats", "テスト"]
published: false
---

## TL;DR

- macOS 標準の bash 3.2 は、`$( )` の中にある対になっていない `)` を、`$( )` の終わりと読み違えます。`case` の `パターン)` や、ヒアドキュメントの中の `)` で壊れます
- `"$( )"` のように全体を二重引用符で囲んでいると、**`bash -n`（構文チェック）は通り、実行したときに壊れます**
- 対処はどちらも同じで、**中身を関数に出し、`$( )` からは関数を呼ぶだけ**にします
- macOS の bats 1.13.0 では、日本語のテスト名が実行されないことがあります。16 件中 5 件が実行されず、それでも `not ok` は 0 件でした。テスト名は英数字にして、件数は `1..N` の行と比べます

## はじめに

<!-- hearing:H2 -->
自分用のシェルスクリプトを、Mac と Linux の両方で動かしています。Linux の bash 5 では問題なく動くのに、Mac で動かすと落ちるスクリプトがいくつかありました。

Mac で起動していたのは、macOS 標準の bash 3.2 です。自分のスクリプトは 3.2 でも動くように書く決まりにしているので、新しい bash を入れるのではなく、スクリプトのほうを直しました。

この記事で分かること

- コマンド置換 `$( )` の中の `case` を、bash 3.2 でも動く形に直せる
- コマンド置換の中のヒアドキュメントが壊れているかを確かめて、直せる
- 同じ書き方が残っていないかを探せる
- bats の日本語テスト名が実行されていないことに気づき、直せる

## 環境

| 項目 | バージョン |
|---|---|
| macOS 標準の bash（`/bin/bash`） | 3.2.57(1)-release (arm64-apple-darwin26) |
| bats（Bash 用のテストツール） | 1.13.0 |
| perl | 5.34.1 |
| 比較に使った Linux の bash | 5.1 |

:::message
この記事のスクリプト名とテストファイル名は、説明用の名前に置き換えています。コードも、壊れる部分だけを残して短くしています。
:::

## コマンド置換の中の case は構文エラーになる

`git status --porcelain` の結果を 1 行ずつ振り分ける、次のようなスクリプトです。

```bash
filtered=$(printf '%s\n' "$changes" | while IFS= read -r line; do
  case "${line:0:2}" in
    R?)
      echo "rename: $line"
      ;;
    *)
      echo "$line"
      ;;
  esac
done)
```

元のスクリプトを bash 3.2 で構文チェックすると、エラーになりました（行番号は短くする前のものです）。

```text
$ /bin/bash -n hook.sh
hook.sh: line 43: syntax error near unexpected token `;;'
hook.sh: line 43: `      ;;'
```

bash 3.2 は `R?)` の `)` を `$(` の終わりだと読みます。そこでコマンド置換が終わったことになり、残った `;;` が余計な記号として扱われます。

bash の変更履歴には、4.0-alpha の項目に次の記述があります。

> Bash now parses command substitutions according to Posix rules: parsing the command contained in $() to find the closing delimiter.

`$( )` の中身をコマンドとして解析し、終わりの `)` を探すようになったのは 4.0 からです。3.2 はその前のバージョンです。

### 直し方: 関数に出す

`case` を関数に出し、`$( )` の中では関数を呼ぶだけにします。

```bash
filter_changes() {
  while IFS= read -r line; do
    case "${line:0:2}" in
      R?)
        echo "rename: $line"
        ;;
      *)
        echo "$line"
        ;;
    esac
  done
}

filtered=$(printf '%s\n' "$changes" | filter_changes)
```

すぐに関数へ出せないときは、パターンを `(R?)`、`(*)` のように左括弧付きで書いても動きます。bash の `case` は、パターンの前の `(` を省略できる文法です。省略せずに書けば括弧の対がそろうので、3.2 も読み違えません。

## コマンド置換の中のヒアドキュメントは、構文チェックを通っても壊れる

もう 1 つは、perl のコードをヒアドキュメントで渡していたスクリプトです。

```bash
set -u
kinds="$(perl - "$file" <<'PERL'
my $file = shift;
open(my $fh, '<', $file) or die "open: $!";
my $bullet = qr/^\s*(?:[-*+•]|\d+[.)])\s/;
while (my $line = <$fh>) {
  if ($line =~ $bullet) { print "bullet: $line"; }
}
PERL
)"
```

`<<'PERL'` と引用符を付けているので、中の `$line` は展開されないはずです。`/bin/bash -n` も通ります。ところが、bash 3.2 で実行すると次のエラーで落ちました。

```text
Search pattern not terminated at - line 5.
verify.sh: line 101: line: unbound variable
```

1 行目は perl、2 行目は bash のエラーです。

### bash が perl に渡した中身を確かめる

原因を調べるときは、`perl` を `cat` に置き換えて、ヒアドキュメントの中身をそのまま出力させました。その結果を元のコードと `diff` で比べます。

```diff
-my $bullet = qr/^\s*(?:[-*+•]|\d+[.)])\s/;
-while (my $line = <$fh>) {
+my $bullet = qr/^\s*(?:[-*+•]|\d+[.)]\s/;
+while (my  = <>) {
```

違いは 2 つあります。

- 正規表現の `[.)]` の後ろの `)` が 1 つ消えている
- それより後ろの `$line` や `$fh` が、bash の変数として展開されて空になっている

bash 3.2 は `[.)]` の `)` を `$(` の終わりと読みました。それより後ろは二重引用符の中のただの文字列として扱われ、`$line` が展開されます。`set -u` を付けていたので `unbound variable` で止まりましたが、付けていなければ bash のエラーは出ず、壊れた文字列のまま先へ進みます。

### 直し方: 関数に出す

対処は `case` と同じです。ヒアドキュメントを関数に出し、`$( )` の外に置きます。

```bash
classify() {
  perl - "$1" <<'PERL'
my $file = shift;
open(my $fh, '<', $file) or die "open: $!";
my $bullet = qr/^\s*(?:[-*+•]|\d+[.)])\s/;
while (my $line = <$fh>) {
  if ($line =~ $bullet) { print "bullet: $line"; }
}
PERL
}

kinds="$(classify "$file")"
```

perl のコードは変えていません。この修正で、bash 3.2 で実行できたテスト 11 件は、失敗 10 件から 0 件になりました。見本の入力 6 本に対する出力も、bash 3.2 と 5.1 で一致しました。

## 同じ書き方が残っていないかを探す

二重引用符で囲んでいるかどうかで、`bash -n` で見つかるかが変わります。最小の例を bash 3.2.57 で動かすと、次のようになりました。

| 書き方 | `/bin/bash -n` | 実行したとき |
|---|---|---|
| `x=$( … )` の中に対になっていない `)` | 構文エラーで見つかる | 構文エラー |
| `x="$( … )"` の中に対になっていない `)` | **通ってしまう** | 中身が途中で切れ、残りは文字列として展開される |

そのため、2 つの方法を組み合わせます。

まず、macOS で全部の `.sh` に `/bin/bash -n` をかけます。Linux の bash 5 ではエラーにならないので、Linux の CI だけでは見つかりません。

次に、`$( )` の中のヒアドキュメントを `grep` で探します。

```bash
grep -rnE '\$\([^)]*<<-?[^<]' --include='*.sh' scripts hooks | grep -v '<<<'
```

これで見つかるのは、`$(` と `<<` が同じ行にあるものだけです。二重引用符で囲んだ `case` も、この 2 つの方法では見つかりません。最後は、macOS の `/bin/bash` でテストを実行して確かめます。

## bats の日本語テスト名が実行されない

修正を確かめるために、bats の失敗の件数を数えました。

```bash
bats tests/verify.bats > result.log 2>/dev/null
echo "not_ok=$(grep -c '^not ok' result.log) ok=$(grep -c '^ok' result.log)"
```

```text
not_ok=0 ok=11
```

失敗は 0 件に見えます。しかし、標準エラー出力も含めて数え直すと、全件合格ではありませんでした。

```bash
out=$(bats tests/verify.bats 2>&1); echo "exit=$?"
printf '%s\n' "$out" | grep -a -E '^1\.\.|Executed'
echo "ok=$(printf '%s\n' "$out" | grep -a -c '^ok ')"
echo "not_ok=$(printf '%s\n' "$out" | grep -a -c '^not ok')"
echo "unknown=$(printf '%s\n' "$out" | grep -a -c 'unknown test name')"
```

```text
exit=1
1..16
# bats warning: Executed 11 instead of expected 16 tests
ok=11
not_ok=0
unknown=5
```

16 件のうち 5 件は実行されていません。5 件とも、`(形式のみ)` や `検索語` のような日本語がテスト名に入っていました。実行されなかったテストには `ok` も `not ok` も出ず、代わりに標準エラー出力へ `bats: unknown test name` と出ます。

### 原因はロケールによる文字の判定

bats-core に[同じ症状の Issue](https://github.com/bats-core/bats-core/issues/1233) がありました。bats はテスト名をシェルの関数名に変換します。その判定に使っている `[[:alnum:]]`（英数字を表す文字クラス）の範囲が、ロケール（言語や文字コードの設定）によって変わります。UTF-8 のロケールでは日本語の文字も含まれ、日本語がそのまま関数名に入ります。

その関数の一部が、実行するときに見つかりません。どの文字だと見つからないのかは、Issue でも特定されていません。日本語のテスト名が 1 つ動いたとしても、ほかの日本語のテスト名も動くとは限りません。

[修正](https://github.com/bats-core/bats-core/pull/1236)は 2026 年 9 月に取り込まれています。ただし 2026 年 12 月 31 日の時点では、変更履歴の Unreleased（未リリース）の欄にあり、最新版の 1.14.0 には入っていません。

### 直し方: テスト名を英数字にする

| 対処 | 良い点 | 注意点 |
|---|---|---|
| **テスト名を英数字にする（おすすめ）** | bats のバージョンやロケールに左右されない | 日本語の説明はコメントに移す |
| `LC_ALL=C bats tests/` で実行する | テストを書き換えなくてよい | UTF-8 を前提にしたテストの結果が変わることがある |

テスト名だけを英数字にした一時コピーで試すと、16 件すべてが実行され、全件通りました。

同じ一時コピーを修正前のスクリプトで動かすと、失敗は 15 件でした。元のテスト名のままで見えていた失敗は 10 件です。**実行されていなかった 5 件も、本当は失敗していた**ことになります。

## 気づくのが遅れた理由

<!-- hearing:H3 -->
一番困ったのは、どちらの問題も「失敗」として目に入らなかったことです。

`case` で壊れていたのは、AI コーディングツールの作業終了時に、コミットしていない変更が残っていないかを調べるスクリプトでした。これを `2>/dev/null || true` を付けて呼んでいたので、構文エラーの表示も終了コードも消えていました。Mac では一度も検査できていなかったのに、エラーは出ていませんでした。

bats のほうも、`not ok` の件数だけを見れば 0 件です。リポジトリ全体では、日本語のテスト名のために実行されていないテストが 96 件ありました。

## 振り返り: 次から変えること

<!-- hearing:H4 -->
`case` とヒアドキュメントのスクリプトは直しましたが、日本語のテスト名の書き換えはまだ残っています。次からは、確認のしかたを 2 つ変えます。

1 つめは、テストの合格を `not ok` が 0 件かどうかで判断しないことです。bats の終了コードが 0 で、`ok` の件数が `1..N` の N と同じときだけ、合格とします。

2 つめは、`2>/dev/null || true` を付けて呼ぶスクリプトを、必ず macOS の `/bin/bash` で直接動かしてみることです。エラーを捨てる呼び方をするなら、その前にエラーが出ないことを確かめておきます。

## まとめ

macOS 標準の bash 3.2 でも動かしたいスクリプトでは、`$( )` の中に `case` やヒアドキュメントを直接書かず、関数に出します。`"$( )"` と囲んだものは `bash -n` では見つからないので、macOS で実際に動かして確かめます。

bats のテスト名は英数字にして、`ok` の件数が `1..N` と合っているかも見ます。`not ok` が 0 件でも、全部のテストが実行されたとは限りません。

## 参考リンク

- [Bash の変更履歴（CHANGES）](https://tiswww.case.edu/php/chet/bash/CHANGES)
- [Conditional Constructs | Bash Reference Manual](https://www.gnu.org/software/bash/manual/html_node/Conditional-Constructs.html)
- [Tests with non-ASCII names are silently never executed under a UTF-8 locale | bats-core #1233](https://github.com/bats-core/bats-core/issues/1233)
- [bats-core の変更履歴（CHANGELOG）](https://github.com/bats-core/bats-core/blob/master/docs/CHANGELOG.md)

<!-- 出典の再検証: bash scripts/verify-sources.sh macos-bash32-command-substitution-bats -->
