---
title: "Claude Code を cron / launchd で無人実行する：PATH・費用の上限・権限の落とし穴と対処"
emoji: "⏰"
type: "tech"
topics: ["claudecode", "launchd", "cron", "ai", "自動化"]
published: false
---

## TL;DR

- launchd と cron は、ターミナルで使っている PATH を引き継ぎません。自分の点検ジョブは `claude` が見つからず、**動かないままスキップを続けていました**
- PATH は**登録するときに書き込み**、同じ PATH で `claude --version` が通らなければ登録しないようにしました
- 1 回の実行ごとに `--max-turns` と `--max-budget-usd` を付けます。どちらも既定では上限がありません
- 権限は `--permission-mode dontAsk` と許可リストに絞ります。ただし、普段の設定ファイルで許可した操作もそのまま通ります
- バックグラウンドの処理は、終わる前に打ち切られることがあります。終了コード 0 だけで成功と判断しません

## はじめに

<!-- hearing:H2 -->
Claude Code は `claude -p "指示"` と書くと、対話画面を開かずに 1 回だけ動きます。自分はこれを Mac の launchd と Linux の cron に登録して、アカウントの点検や Pull Request の修正を定期的に任せています。

人が見ていない時間に動くので、止まっていても、費用を使いすぎていても、すぐには気づけません。そこで、登録の方法と `claude -p` に付けるオプションを見直しました。

この記事で分かること

- launchd / cron から `claude` を確実に起動できる（Step 1）
- 1 回の実行ごとに、ターン数と費用の上限を付けられる（Step 2）
- 無人実行の Claude Code に許す操作を絞れる（Step 3）
- バックグラウンドの処理が途中で終わったことに気づける（Step 4）

:::message
この記事の動作結果は、Claude Code 2.1.358（Mac）で確かめたものです。それ以外のバージョンで見た結果には、その場でバージョンを書きます。仕様の説明は、2026 年 12 月 31 日時点の公式ドキュメントに沿っています。スクリプトは、実際に使っているものを短くした例です。パスやジョブ名は置き換えています。
:::

## 全体像

```mermaid
flowchart LR
  A["登録スクリプト<br>PATH を書き込む"] --> B["launchd / cron"]
  B --> C["ジョブのスクリプト"]
  C --> D["claude -p<br>上限と権限を指定"]
  D --> E["結果をファイルに記録"]
  E --> F["失敗したら通知"]
```

設定する場所は 2 つです。PATH は登録スクリプトで、上限と権限はジョブのスクリプトで指定します。

## Step 1: PATH を登録するときに書き込む

### launchd / cron から見える PATH を確かめる

launchd に登録したジョブの PATH は、`launchctl print` で見られます。

```bash
launchctl print gui/$(id -u)/com.example.claude-check
```

PATH を指定していないジョブでは、次のように出ました。

```text
default environment = {
	PATH => /usr/bin:/bin:/usr/sbin:/sbin
}
```

一方、`claude` の場所はインストール方法で変わります。自分の環境では次の 2 か所でした。

| マシン | `claude` の場所 | 定期実行の PATH に入っていたか |
|---|---|---|
| Mac（launchd） | `~/.local/bin/claude` | 入っていない |
| Linux（cron） | `~/.npm-global/bin/claude`（npm のグローバルの導入先を変えている） | 入っていない |

ターミナルで `claude` が動くことは、定期実行でも動くことの確認にはなりません。

### 登録スクリプトで PATH を決めて、起動を確かめる

PATH を手で書くと、マシンごとに直す必要があります。そこで、登録スクリプトが `claude` の場所を調べて書き込むようにしました。ジョブの中で使う `jq` も一緒に調べます。

```bash
for c in claude jq; do
  command -v "$c" >/dev/null || { echo "ERROR: $c が PATH にありません" >&2; exit 1; }
done

RUN_PATH="$(for c in claude jq; do dirname "$(command -v "$c")"; done \
  | awk '!seen[$0]++' | paste -sd: -):/usr/bin:/bin:/usr/sbin:/sbin"

# 定期実行と同じ PATH で 1 回起動してみる
if ! env -i HOME="$HOME" PATH="$RUN_PATH" claude --version >/dev/null; then
  echo "ERROR: 定期実行の PATH では claude が起動しません (PATH=${RUN_PATH})" >&2
  exit 1
fi
```

`env -i` は、今の環境変数を引き継がずにコマンドを実行します。ここで失敗したら、登録せずに終わります。

launchd では、決めた PATH を plist の `EnvironmentVariables` に書きます。

```xml
<key>EnvironmentVariables</key>
<dict><key>PATH</key><string>${RUN_PATH}</string></dict>
```

cron では、登録する行の先頭に書きます。

```bash
LINE="0 */4 * * * PATH='${RUN_PATH}' bash /path/to/claude-check.sh >> /tmp/claude-check.log 2>&1"
```

登録したら、次の時刻を待たずに 1 回動かして、結果のファイルが更新されたかを見ます。launchd なら次の 2 行です。

```bash
launchctl load ~/Library/LaunchAgents/com.example.claude-check.plist
launchctl kickstart gui/$(id -u)/com.example.claude-check
```

### crontab が空でも登録できるようにする

crontab に行を足すときは、同じジョブの古い行を `grep -v` で除いてから、新しい行を足します。

```bash
set -euo pipefail

# crontab が無い場合を除き、読めなかったら上書きせずに止める
if ! ERR="$(crontab -l 2>&1 >/dev/null)"; then
  grep -q 'no crontab' <<<"$ERR" || { echo "ERROR: $ERR" >&2; exit 1; }
fi

( crontab -l 2>/dev/null | grep -v claude-check.sh || true; echo "$LINE" ) | crontab -
```

大事なのは `|| true` です。`grep -v` は、残る行が 1 つも無いと終了コード 1 を返します。`set -euo pipefail` を付けたスクリプトで `|| true` が無いと、そこで処理が終わり、`echo "$LINE"` まで進みません。

前半の `if` は、権限エラーなどで `crontab -l` が失敗したときに、今あるジョブを消してしまわないための確認です。

## Step 2: 1 回ごとにターン数と費用の上限を付ける

`--max-turns` は Claude が動くターン数の上限、`--max-budget-usd` は推定費用の上限です。どちらも `claude -p` 専用で、指定しなければ上限はありません。

```bash
RC=0
RAW=$(claude --print --max-turns 40 --max-budget-usd 3 \
  --permission-mode dontAsk \
  --allowedTools "$ALLOWED_TOOLS" --disallowedTools "$DENIED_TOOLS" \
  2>>/tmp/claude-check.err <<<"$PROMPT") || RC=$?

if [ "$RC" -ne 0 ]; then
  if LIMIT=$(grep -oE '^Error: (Reached max turns|Exceeded USD budget) \([0-9.]+\)' <<<"$RAW"); then
    REASON="上限に達して停止: $LIMIT"
  else
    REASON="claude の実行に失敗"
  fi
  jq -n --arg r "$REASON" '{state:"error", reason:$r}' > /path/to/last-run.json
fi
```

`PROMPT` は Claude への指示文、`ALLOWED_TOOLS` と `DENIED_TOOLS` は Step 3 で決めるリストです。

上限に達すると、標準出力に次のどちらかが出て、終了コード 1 で終わりました。

```text
Error: Reached max turns (1)
Error: Exceeded USD budget (0.01)
```

この文を拾って記録と通知に入れておくと、上限で止まったのか、別の理由で失敗したのかを区別できます。

### 上限の決め方

先に普段の 1 回を測り、それより大きい値にしました。点検ジョブは、測った回では 15 ターン・推定 0.63 ドルでした。これは `--output-format json` の `num_turns` と `total_cost_usd` で分かります。

| ジョブ | ターン数 | 費用 |
|---|---|---|
| アカウントの点検 | 40 | 3 ドル |
| Pull Request のレビュー | 60 | 5 ドル |
| Pull Request の修正 | 150 | 20 ドル |

費用の上限は、ぴったりその額で止まるものではありません。Claude Code は応答を受け取ったあとに費用を計算するため、上限を超えた応答の分までは費用がかかります。上限を 0.01 ドルにして試したときも、推定で少なくとも約 0.5 ドルかかりました。金額はどれも推定で、実際の請求額とは違うことがあります。

## Step 3: 権限を dontAsk と許可リストに絞る

`--permission-mode dontAsk` を付けると、本来なら確認画面が出る操作は、すべて自動で拒否されます。通したい操作だけを `--allowedTools` に書きます。

```bash
ALLOWED_TOOLS="Bash(bash /path/to/status.sh get:*)"
DENIED_TOOLS="Edit,Write,NotebookEdit,WebFetch,WebSearch,Bash(curl:*),Bash(gh:*),Bash(git:*)"
```

気をつけることは 3 つあります。

- 普段の設定ファイルの許可も有効です。`~/.claude/settings.json` の `permissions.allow` で許可した操作は、`dontAsk` でも通ります。無人実行で使わせたくないものは `--disallowedTools` で拒否します。拒否は許可より優先されます
- 許可リストに無くても動く操作があります。作業ディレクトリのファイルを読む操作や、読み取り専用のコマンドは、許可しなくても動きます
- 指示文は標準入力で渡します。`--allowedTools` は値をいくつでも受け取るオプションなので、後ろに指示文を書くと、許可リストの続きとして読まれてしまいます

`--disallowedTools` の `Bash(curl:*)` は、コマンドの書き方で判定します。`sh -c` の中に書くなど、別の書き方までは防げないので、許可リストを短くするほうを優先し、拒否リストは補助として使います。

## Step 4: バックグラウンドの処理が終わったかを確かめる

Claude は、時間のかかるコマンドやサブエージェントをバックグラウンドで動かすことがあります。`ScheduleWakeup` というツールで、あとで続きをやるための予約を入れることもあります。

今の `claude -p` は、こうした処理が残っていれば終わるまで待ちます。ただし、待つ時間には上限があります。

| 残っている処理 | `claude -p` の待ち方 |
|---|---|
| バックグラウンドのコマンド | 終わるか、制限時間（指示文を普通のテキストで渡すときの既定は 10 分）になるまで待つ |
| サブエージェント | 終わるまで待つ。最後のターンから 10 分たつと打ち切る |
| `/loop` の次の回の予約（`ScheduleWakeup`） | 予約が続く間は待つ（指示文を普通のテキストで渡すとき） |
| `--max-budget-usd` の上限に達したとき | 待たずに止める |

サブエージェントが打ち切られても、終了コードは 0 になることがあります。そのため、次のことをしておきます。

- 指示文に「時間のかかる処理は、終わるまで待ってから終了する」と書く
- 終了コードだけで成功と判断せず、Pull Request や出力ファイルができたかを確かめる
- 標準エラー出力をファイルに残す。打ち切られたときは `Background tasks still running` で始まる行が出る
- 10 分より長く待たせたいときは、環境変数 `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` にミリ秒で指定する

さらに、Claude が終わろうとしたときに動く Stop hook で、残っている処理を調べています。残っていれば `{"decision": "block", "reason": "..."}` を返して、続きをやらせます。`reason` には次のような文を入れています（抜粋）。

```text
検出された未完了: 未完了の背景タスク 1 件 / 未発火の ScheduleWakeup 予約

対応してから終了してください
```

手元の記録では、2026 年 12 月 4 日から 13 日までの 10 回の実行で、この hook が合わせて 13 回働いていました（2.1.336〜2.1.346）。Stop hook の入力には `background_tasks` と `session_crons` があり、残っている処理と予約はここから分かります。なお、Stop hook が 8 回続けて止めると、Claude Code は次の block を無視して終了します（途中で Claude がツールを使うと、回数は数え直しになります）。

## ハマりどころと対処

<!-- hearing:H3 -->
ここまでの設定を入れる前に起きたことと、その対処です。

| 症状 | 原因 | 対処 |
|---|---|---|
| Mac の点検ジョブが、毎回スキップとして記録されていた | launchd の PATH に `claude` の場所が無かった | 登録するときに PATH を書き込み、同じ PATH で `claude --version` が通らなければ登録しない |
| Linux の 15 分ごとのジョブが、`claude` を見つけられず毎回失敗した | crontab の PATH に npm の導入先が無かった。PATH を補う処理が、このジョブのスクリプトにだけ無かった | `claude` を探す処理を 1 か所にまとめ、どのジョブも同じ処理を使う |
| crontab が空だと、登録スクリプトを実行しても行が増えない（登録スクリプトのテストで見つけた） | `grep -v` が終了コード 1 を返し、行を足す前にスクリプトが終わった | `grep -v` の後ろに `\|\| true` を付ける |
| 指示が Claude に届かない | 指示文が `--allowedTools` の値として読まれた | 指示文は標準入力で渡す |
| 正常に終わったのに、点検がエラーになった | Claude が JSON の前に説明文を付けた | 出力から `{` で始まる最後の行を取り出して使う |
| 終了コードは 0 なのに、Pull Request ができていなかった | バックグラウンドの処理と予約を残したまま終了した | Pull Request や出力ファイルができたかを確かめる。Stop hook で残っている処理を調べる |

:::details 点検ジョブがスキップを続けていた経緯
点検ジョブは、`claude` が見つからないと次の結果を書いて、終了コード 0 で終わる作りでした。

```json
{"state":"skipped","reason":"claude binary not found"}
```

通知は「ずれを見つけたとき」と「エラーのとき」だけで、スキップは通知していませんでした。そのため、ジョブ自体は起動しているのに、点検が進んでいないことに気づけませんでした。12 月 20 日と 29 日の記録は、どちらも上の内容でした。

気づいたのは、このジョブに費用の上限を付ける作業をしていたときです。PATH を書き込んで登録し直すと、スキップではなく点検の結果が残るようになりました。
:::

最後の行の「Pull Request ができていなかった」は、2026 年 7 月に起きたことです。そのときのバージョンは記録に残っていません。今のドキュメントでは Step 4 の表のとおり待つ仕様になっていますが、打ち切られる条件は残っているので、確認は続けています。

## 振り返り: 次に定期実行を作るときに最初に決めること

上の表は、起きたことへの対処です。ここでは、次に新しいジョブを作るとき、最初に決めることを書きます。

<!-- hearing:H4 -->
1 つめは、「動かなかった」も通知することです。スキップを正常な結果と同じ扱いにしたのが、気づくのが遅れた原因でした。

2 つめは、上限と権限を最初から付けることです。点検ジョブは `--dangerously-skip-permissions` を付けて、上限なしで登録していました。`claude` が見つからず動いていませんでしたが、PATH だけを直していたら、その設定のまま動き始めるところでした。

3 つめは、その処理に Claude の判断が必要かを考えることです。点検ジョブは、動くようになると 1 回あたり推定 1.1〜1.4 ドルかかり、4 時間ごとなら 1 日 6 回です。中身は決まった値を見比べるだけだったので、そのあとモデルを呼ばない作りに変え、回数も 1 日 1 回にしました。

## まとめ

`claude -p` の無人実行では、起動できること、止まる条件があること、できる操作が決まっていることを、登録する前に確かめます。PATH は登録するときに書き込んで試し、ターン数と費用の上限を付け、権限は `dontAsk` と許可リストに絞ります。

そのうえで、終了コードだけでなく、結果のファイルや Pull Request ができたかまで見ておくと、ジョブが動いていないことに早く気づけます。

## 参考リンク

- [Run Claude Code programmatically | Claude Code Docs](https://code.claude.com/docs/en/headless)
- [CLI reference | Claude Code Docs](https://code.claude.com/docs/en/cli-reference)
- [Choose a permission mode | Claude Code Docs](https://code.claude.com/docs/en/permission-modes)
- [Configure permissions | Claude Code Docs](https://code.claude.com/docs/en/permissions)
- [Tools reference（Time limit for background commands） | Claude Code Docs](https://code.claude.com/docs/en/tools-reference#time-limit-for-background-commands)
- [Hooks reference（Stop） | Claude Code Docs](https://code.claude.com/docs/en/hooks#stop)
- [How the agent loop works（Budget headroom） | Claude Code Docs](https://code.claude.com/docs/en/agent-sdk/agent-loop#budget-headroom)

<!-- 出典の再検証: bash scripts/verify-sources.sh claude-code-unattended-cron-launchd -->
