---
title: "Claude Code の起動時コンテキスト約 10 万トークンを減らす：内訳の測り方と、効いた設定・効かなかった設定"
emoji: "📏"
type: "tech"
topics: ["claudecode", "claude", "ai", "mcp"]
published: false
---

## TL;DR

- Claude Code を起動して最初の応答が返った時点で、コンテキストが **102,886 トークン**埋まっていました。一番大きいのは rules（`.claude/rules/` の規約ファイル）で、約 3 割です
- skill やプラグインを無効にしても、skill 一覧はほとんど減りませんでした。効いたのは、一覧の上限を下げる `skillListingBudgetFraction` です
- 使わない組み込みツールは `permissions.deny` にツール名だけを書くと、定義ごと外れます。使わないコネクタは `deniedMcpServers` で外すと、案内文まで消えます
- 同じ条件（`claude -p`）で測ると、12 月 29 日の 1 日で **58,528 → 46,403 トークン**（約 21% 減）になりました
- 「合計を半分にする」という最初の目標は、自分で変えられない分が大きくて届きません。目標は、自分で変えられる項目の合計に引き直しました

## はじめに

<!-- hearing:H2 -->
Claude Code で 1 時間ほど作業すると、コンテキストの使用率が 60% 台後半まで進むようになりました。`/compact`（会話を要約して空きを作るコマンド）を打っても、274,673 トークンが 119,727 トークンまでしか下がりません。測ってみると、まだ何も頼んでいない起動直後で、すでに約 10 万トークンを使っていました。

そこで、起動時に何が読み込まれているのかを項目ごとに測り、減らせるものを減らすことにしました。

以前、[Lost in the Middle の記事](https://zenn.dev/user/articles/10ae7df63645aa)で、CLAUDE.md とリンク先の文書が増えすぎて指示が守られなくなった話を書きました。あのときは文書どうしの重複を調べました。この記事はその続きで、文書以外（skill・MCP・組み込みツール）も含めて、起動時に読み込まれる量をトークン数で測ります。

この記事で分かること

- 起動時のコンテキストを、1 コマンドで測れる
- 内訳を見て、自分で減らせる項目に目標を立てられる
- rules・skill 一覧・コネクタ・組み込みツールを、設定で減らせる
- 効果の小さい対策を避けられる

## Step 1: 起動時のトークン数と内訳を測る

### 合計は `claude -p` で測る

空のフォルダで短い依頼を 1 回だけ実行し、応答の `usage` を足します。`claude -p` は、対話画面を開かずに 1 回だけ実行するモードです。

```bash
cd "$(mktemp -d)"
claude -p "ok とだけ答えて" --output-format json \
  | jq '.usage | .input_tokens + .cache_creation_input_tokens + .cache_read_input_tokens'
```

`input_tokens` だけを見ると、数トークンにしかなりません。ほとんどがキャッシュ側に入るので、3 つを足します。

比較のために、自分の設定をできるだけ外した状態も測りました。

```bash
claude -p "ok とだけ答えて" --output-format json \
  --setting-sources "" --strict-mcp-config --disable-slash-commands \
  --settings '{"claudeMdExcludes":["**/.claude/rules/**","**/.claude/CLAUDE.md","**/memory/MEMORY.md"]}'
```

自分は rules の実体を別のフォルダに置いているので、`claudeMdExcludes` にはそのパスも足しました。

| 測った状態 | トークン |
|---|---|
| 設定を外した状態（空のフォルダ、`claude -p`） | 29,398 |
| 普段の設定（空のフォルダ、`claude -p`） | 85,660 |
| 普段の設定（作業リポジトリ、対話セッション） | 102,886 |

上の 2 行は 12 月 16 日に Windows の Claude Code 2.1.348 / claude-fable-5-2 で 1 回ずつ測った値です。3 行目は 12 月 15 日の対話セッションの値で、測り方が違います。差を取るなら、同じ条件の上の 2 行どうしです。自分の設定で増えていた分は、56,262 トークンです。

### 内訳は `/context` で見る

項目ごとの内訳は、対話セッションで `/context` を打つと表示されます。

自分は過去のセッションも比べたかったので、会話記録（`~/.claude/projects/` の jsonl）を読んで内訳を出すスクリプトを Claude に作ってもらいました。102,886 トークンのセッションの内訳は次のとおりです。

| 項目 | トークン（推定） | 割合 |
|---|---|---|
| rules（33 ファイル） | 33,600 | 31% |
| 組み込みツールの定義 | 19,400 | 18% |
| skill 一覧（189 件） | 13,200 | 12% |
| MCP ツールの定義 | 7,200 | 7% |
| システムプロンプト | 6,800 | 6% |
| CLAUDE.md（2 つ） | 6,800 | 6% |
| 必要になってから読み込むツールの名前一覧（310 件） | 6,700 | 6% |
| MCP サーバーの案内文（9 サーバー） | 4,700 | 4% |
| サブエージェントの一覧（34 件） | 3,400 | 3% |
| hook が差し込む文 | 1,500 | 1% |
| その他 | 3,600 | 3% |

:::message
この内訳は、会話記録の文字数に係数を掛けた推定です。会話記録には項目ごとのトークン数が残りません。推定の合計は、実測の 104% でした。
:::

## Step 2: 目標を「自分で変えられる分」に引き直す

<!-- hearing:H4 -->
最初の目標は「約 10 万トークンを半分以下にする」でした。内訳を測る前に決めた数字です。

内訳を見ると、この目標には無理がありました。組み込みツールの定義とシステムプロンプトで約 2.6 万トークンあり、ここは Claude Code 側が決めています。rules を全部外して `claude -p` で起動しても、52,738 トークンありました。一番大きい項目をゼロにしても、半分に届きません。

合計を目標にすると、Claude Code の更新やモデルの違いでも数字が動きます。自分の作業で減ったのか、更新で減ったのかが分かりません。

そこで、目標を次のように変えました。

| | 最初の目標 | 引き直した目標 |
|---|---|---|
| 対象 | 起動時の合計 | 自分で変えられる項目の合計（rules・CLAUDE.md・skill 一覧・MCP の 3 項目・サブエージェントの一覧） |
| 数値 | 約 10 万 → 半分以下 | 75,600 → 60,000 以下 |
| 合計の扱い | 合否の基準 | 参考として毎回並べて記録する |

引き直した目標も、最初は 50,000 以下にしていました。rules の多くを skill に移せる前提の数字でしたが、skill の本文が読まれるのは、自分で呼んだときか、Claude が必要と判断したときだけです。必ず守らせたい規約の移し先には向かないと分かり、60,000 以下に直しました。

なお、「変えられない」と分類した組み込みツールの定義も、後で調べると一部は外せました（Step 6）。分類は、調べた時点のものと考えておくのがよさそうです。

## Step 3: rules を必要なときだけ読み込む

一番大きい rules から手を付けました。`paths:` の無い rules は、毎回の起動時に全文が読み込まれます。`paths:` を書くと、一致するファイルを Claude が扱うときまで読み込まれません。

```markdown
---
paths:
  - "**/.github/**"
---

# Git の規約
```

開発や Git の規約に `paths:` を付け、起動時に読み込む rules を 82,829 バイトから 37,131 バイトに減らしました。

気をつけたいのは、`paths:` だけだと必要な場面で読まれないことがある点です。たとえばコミットメッセージの規約は、`.github/` のファイルを開かなくても必要です。以前同じことをしたときは、これが理由で 3 ファイルを元に戻しました。今回は、依頼文に「コミット」「PR」「実装」などの語があると、読むべき規約の一覧を hook で知らせるようにしました。

また、frontmatter に `globs:` や `alwaysApply: false` と書いた rules が 6 ファイルあり、条件付きのつもりが毎回読み込まれていました。Claude Code が rules の frontmatter で読むのは `paths` だけです。

## Step 4: skill 一覧は、上限を下げて減らす

ここからの数値は、12 月 29 日に Mac の Claude Code 2.1.358 / claude-opus-5-6 で、使い捨ての Git リポジトリから `claude -p` を実行して測ったものです。

<!-- hearing:H3 -->
skill 一覧は、使っていない skill やプラグインを無効にすれば減ると思っていました。試した結果がこの表です。

| 試したこと | 一覧（推定） | 起動時の合計（実測） |
|---|---|---|
| 何もしない | 12,104 | 50,159 |
| プラグインを 1 つ無効（skill 10 件） | 12,105 | 50,138 |
| プラグイン superpowers を無効（skill 15 件） | 12,239 | 49,018 |
| `~/.claude/skills` の skill 131 件を無効 | 11,916 | 49,574 |
| 上限を 0.006 にする | 7,055 | 45,700 |
| **上限を 0.006、説明を 1 件 300 字までにする** | **7,213** | **45,791** |

この表は、MCP の接続による揺れを除くため `--strict-mcp-config` を付けて測っています。

skill を 131 件無効にしても、一覧は 188 トークンしか減りません。一覧には「コンテキスト長の 1%」という既定の上限があり、あふれた分は、使用回数の少ない skill から説明が省かれます。自分の環境は常に上限に達していたので、skill を消しても、省かれていた別の skill の説明が戻ってくるだけだったようです。

そこで、上限そのものを下げました。

```json
{
  "skillListingBudgetFraction": 0.006,
  "skillListingMaxDescChars": 300
}
```

`skillListingMaxDescChars` は、skill 1 件あたりの説明の文字数の上限です（既定は 1,536 字）。長い説明を短く切ると、同じ枠により多くの skill の説明が残ります。

引き換えに、説明が省かれた skill は名前だけになり、Claude が自分から選びにくくなります。`/名前` で呼ぶ分には変わりません。

表の superpowers だけは、合計が 1,141 トークン減りました。ただし減ったのは一覧ではなく、このプラグインが起動時に差し込む文などです。約半年使っていなかったので、これも無効にしました。

表の値は、設定をそのセッションだけに渡して試したときのものです。2 つの設定と superpowers の無効化を実際に反映した後に測り直すと、一覧は **12,104 → 7,257 トークン**でした。表の 7,213 と少し違うのは、測った時点と条件が違うためです。

## Step 5: 使わないコネクタは `deniedMcpServers` で外す

claude.ai につないだコネクタ（Gmail や Notion など）は、Claude Code にも読み込まれます。直近 30 日の使用を会話記録で数え、ほとんど使っていない 4 つを外しました。

```json
{
  "deniedMcpServers": [
    { "serverName": "claude.ai Claude Docs" },
    { "serverName": "claude.ai Gmail" },
    { "serverName": "claude.ai Google Drive" },
    { "serverName": "claude.ai Google Calendar" }
  ]
}
```

起動時の合計は **58,528 → 54,919 トークン**になりました。

コネクタは `permissions.deny` でも止められますが、減り方が違います。Notion 1 つで比べた結果です。

| 方法 | 起動時の合計 | MCP サーバーの案内文（推定） |
|---|---|---|
| 何もしない | 58,528 | 2,978 |
| `permissions.deny` に `mcp__claude_ai_Notion` | 55,887 | 2,978（残る） |
| `deniedMcpServers` | 55,340 | 2,280（減る） |

`permissions.deny` ではツールが外れるだけで、サーバーの案内文は残りました。コネクタごと使わないなら `deniedMcpServers` の方が減ります。Notion は使っているので、測っただけで残しています。

## Step 6: 使わない組み込みツールは `permissions.deny` で外す

`permissions.deny` に `Bash(rm *)` のような条件付きの書き方をすると、ツールは残り、一致した実行だけが止まります。ツール名だけを書くと、ツールの定義がコンテキストから外れます。

4 つのツールを外すと、起動時の合計は **58,528 → 53,269 トークン**になりました。`/compact` の後も、減った分は戻りません。1 つずつの差は次のとおりです。

| ツール | 差 | 使えなくなるもの | 判断 |
|---|---|---|---|
| Workflow | −2,069 | 動的ワークフロー | 外す |
| ScheduleWakeup | −1,600 | 間隔を指定しない `/loop` | 残す |
| ReportFindings | −940 | レビュー指摘の専用表示 | 外す |
| ListAgents | −648 | ほかのセッションの一覧 | 残す |

実際に外したのは、ほとんど使っていない 2 つだけです。

```json
{
  "permissions": {
    "deny": ["Workflow", "ReportFindings"]
  }
}
```

この 2 つを反映した前後では、49,398 → 46,403 トークンでした。すでに `deny` がある場合は、配列に足してください。確かめるときは、新しいセッションを開いて測ります。

## 効果が小さかったこと・やらなかったこと

- **hook を減らす**: 同じ時期に hook を 38 本から 23 本に減らしました。30 日間動いていないものや、出力が Claude に届いていないものを消す整理です。hook が差し込む文は起動時の 1% ほどなので、トークンを減らす目的なら後回しで構いません。この整理だけの前後の差は測っていません
- **自作のサブエージェントを一覧から外す**: 21 種類を外しても 709 トークンしか減らず、ほかのサブエージェントからも呼べなくなります。残しました
- **サブエージェントの機能ごと外す**: 7,304 トークン減りますが、サブエージェントが全部使えなくなるので、やめました

## まとめ

12 月 29 日に入れた設定の前後を、同じ条件で並べます。

| 時点 | 起動時の合計（`claude -p`、実測） |
|---|---|
| 設定を変える前 | 58,528 |
| skill 一覧・コネクタ・組み込みツールの設定を反映した後 | 46,403 |

差の 12,125 トークンには、superpowers を無効にした分と、同じ日に入れたほかの小さな整理の分も含みます。対話セッションでの減り方と、Step 2 の目標 60,000 に届いたかは、まだ同じ条件で測り直していません。

自分の環境では、使っていないものを片っ端から消すより、先に内訳を測る方が近道でした。skill を 131 件無効にするより、上限の設定を 1 行変える方が効きます。まず `/context` で一番大きい項目を見つけて、そこから減らすのがおすすめです。

## 参考リンク

- [ClaudeCodeで思った通りの動きをしない問題（Lost-in-the-Middle問題）](https://zenn.dev/user/articles/10ae7df63645aa)
- [Explore the context window | Claude Code Docs](https://code.claude.com/docs/en/context-window)
- [How Claude remembers your project（rules と `paths`） | Claude Code Docs](https://code.claude.com/docs/en/memory)
- [Skill descriptions are cut short | Claude Code Docs](https://code.claude.com/docs/en/skills#skill-descriptions-are-cut-short)
- [All settings | Claude Code Docs](https://code.claude.com/docs/en/settings-reference)
- [Control MCP server access for your organization（`deniedMcpServers`） | Claude Code Docs](https://code.claude.com/docs/en/managed-mcp)
- [Configure permissions | Claude Code Docs](https://code.claude.com/docs/en/permissions)

<!-- 出典の再検証: bash scripts/verify-sources.sh claude-code-startup-context-breakdown -->
