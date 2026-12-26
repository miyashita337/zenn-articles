---
title: "Claude Code の会話記録を S3 に集めて、AWS のキーを用途別に 4 本に分けた"
emoji: "🗝️"
type: "tech"
topics: ["claudecode", "aws", "s3", "iam", "個人開発"]
published: false
---

## TL;DR

- PC とクラウドの Claude Code の会話記録を個人の S3 に集めて、週 1 回の集計をクラウドの定期実行に移しました
- IAM のキーは **PC 用・クラウド用・週次集計用の 3 本**に分け、あとから**読み取り専用の 1 本**を足しました。どのキーでも削除はできません
- Claude Code には `aws` コマンドを禁止したまま、読み取り用のスクリプト 1 本だけを許可しています
- 費用は月 約 0.2 ドルの**試算**です。実際の請求額ではありません
- クラウドに移しても速くはなりませんでした

## はじめに

Claude Code の会話記録は、`~/.claude/projects` の下に jsonl で残ります。自分はこれを週に 1 回集計しています。

PC とクラウドの両方の記録を残しておけるように、S3 に集めて、集計もそこから読むようにしました。ただ、AI エージェントが動く環境に AWS のキーを置くことになるので、キーごとにできることを絞りました。

この記事で分かること

- 会話記録を S3 に集めるとき、IAM のキーをどう分けるか決められる（全体像）
- `aws` コマンドを禁止したまま、Claude Code に S3 の記録を読ませられる（全体像）
- S3 に置いたときの時間・容量・費用の目安が分かる（時間・容量・費用）

## 全体像

```mermaid
flowchart LR
  subgraph pc[PC]
    P1[会話記録] --> P2[機密情報を消して検査]
  end
  subgraph cloud[普段のクラウド環境]
    C1[会話記録] --> C2[機密情報を消して検査]
  end
  subgraph s3[個人の S3 バケット]
    L["local/"]
    C["cloud/"]
    H["state/history.jsonl"]
  end
  subgraph weekly[週次集計専用のクラウド環境]
    W[取得して集計]
  end
  P2 -->|PC 用キー・毎日| L
  C2 -->|クラウド用キー・ターン終了ごと| C
  L -->|週次集計用キー| W
  C -->|週次集計用キー| W
  W <-->|週次集計用キー| H
  W --> S[Slack の自分宛て]
```

PC は Windows + Git Bash で、タスクスケジューラから毎日 1 回アップロードします。クラウドは Claude Code のクラウドセッション、S3 は東京リージョンのバケット 1 つです。

### アップロード前に機密情報を消す

会話記録には、トークンなどの機密情報が混ざることがあります。S3 に上げる前にスクリプトで消し、消し忘れが無いかを別のスクリプトで検査しています。検査に引っかかったファイルは上げません。

### IAM のキーを 4 本に分ける

バケットの中を `local/`（PC の記録）と `cloud/`（クラウドの記録）に分けて、キーごとに触れる場所を変えました。

| キー | 使う場所 | 読める | 書ける |
|---|---|---|---|
| PC 用 | PC | `local/` | `local/` |
| クラウド用 | 普段のクラウド環境 | なし | `cloud/` |
| 週次集計用 | 週次集計専用のクラウド環境 | 全部 | `state/history.jsonl` だけ |
| 読み取り専用（あとから追加） | 普段のクラウド環境 | `local/` | なし |

クラウド環境の環境変数は、そこで動くコマンドから読めます。キーの値は隠しきれないと考えて、漏れても困る範囲が小さくなるように権限を絞りました。全部読めるキーは、週次集計専用の環境にだけ置いています。

4 本目は、クラウドのセッションからも PC の記録を読めるように足しました。その分、普段のクラウド環境から読める範囲は広がっています。

:::details IAM ポリシーの JSON
バケット名 `example-transcripts` は架空のものです。

PC 用です。読み取りと一覧は、S3 にあるファイルと比べて、変わったものだけを上げるために付けています。`s3:ListBucket` はバケットに対する権限なので、`Resource` ではなく `Condition` で `local/` に絞ります。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PutGetLocalOnly",
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject"],
      "Resource": "arn:aws:s3:::example-transcripts/local/*"
    },
    {
      "Sid": "ListLocalOnly",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::example-transcripts",
      "Condition": { "StringLike": { "s3:prefix": "local/*" } }
    }
  ]
}
```

読み取り専用は、PC 用の `Action` から `s3:PutObject` を外したものです。

クラウド用です。書き込みだけでも同じ名前のファイルは上書きできてしまうので、バケットのバージョニングを有効にして、上書き前の版を 7 日間残しています。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PutCloudOnly",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::example-transcripts/cloud/*"
    }
  ]
}
```

週次集計用です。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::example-transcripts"
    },
    {
      "Sid": "GetAllObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-transcripts/*"
    },
    {
      "Sid": "PutHistoryOnly",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::example-transcripts/state/history.jsonl"
    }
  ]
}
```
:::

:::details 許可していない操作が拒否されるか試した結果
キーごとに許可していない操作を実行して、`AccessDenied` が返るかを確かめました。

| 対象 | 結果 |
|---|---|
| PC 用 | 9 PASS / 0 FAIL |
| クラウド用 | 5 PASS / 0 FAIL |
| 週次集計用 | 5 PASS / 0 FAIL |
| 読み取り専用 | 10 PASS / 0 FAIL |

ただし、`cloud/` を読めないことと、PC 用で `state/` を読めないことは、存在しないファイルで試していました。`s3:ListBucket` の権限が無いと、存在しないファイルの取得は、読み取りを許可していても 403 になります（[GetObject の API リファレンス](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html)）。これでは拒否された証拠になりません。

読み取り専用のキーは、あとから `cloud/` に実在するファイルで試し直し、403 で拒否されることを確かめました。PC 用とクラウド用は試し直していません。試すときは、実在するファイルを使ってください。
:::

### Claude Code には読み取り用のスクリプトだけを許可する

Claude Code では `aws` コマンドを禁止しています。S3 の記録を読ませたいときも禁止は外さず、`local/` の一覧と取得しかできないスクリプトを作って、それだけを許可しました。

ただ、この設定だけで S3 を守れるわけではありません。公式ドキュメントにも、deny は[セキュリティ境界ではない](https://code.claude.com/docs/en/permissions)と書かれています。別の書き方で `aws` が呼ばれても困らないように、IAM の権限も絞っておきます。

:::details settings.json の書き方
```json:settings.json
{
  "permissions": {
    "allow": ["Bash(~/example-tools/s3-read.sh *)"],
    "deny": ["Bash(aws *)"]
  }
}
```

権限は deny → ask → allow の順に見られます（2026-12-25 時点）。`Bash(aws *)` を deny にしたまま `Bash(aws s3 ls *)` を allow に足しても、許可されません。そのため、別の名前のスクリプトを用意しています。

スクリプトを作るときは、次の 2 つに気をつけてください。自分の最初の版は両方ともできていなかったので、使い始める前に直しました。

- 環境変数の `AWS_ACCESS_KEY_ID` や `AWS_ENDPOINT_URL` は、プロファイルより優先されます。スクリプトの中で消してから、使うプロファイルを指定します
- 相対パスでの実行は許可しません。別のリポジトリに同じ名前のファイルがあると、確認なしで実行されてしまいます
:::

## 時間・容量・費用

| 項目 | 結果 |
|---|---|
| 集計にかかる時間 | PC は約 27 分、クラウドの初回は約 30 分（約 430 件） |
| 容量 | PC の直近 7 日分で 174 ファイル・534 MB |
| 費用 | 月 約 0.2 ドル（約 30 円）の試算 |

クラウドに移しても速くはなりませんでした。S3 から 1 件ずつ取得しているところに時間がかかっています。PC のスペックは記録していないので、時間の比較は目安です。

変わったのは、PC の電源に左右されなくなったことです。ある日曜は PC がスリープしていて、10:00 に予定していた PC の集計が 17:19 まで遅れました。クラウドの集計は、予定どおり 10:21 に動いていました。

:::details 処理ごとの時間
本番の前に、424 件・673 MB で測った結果と並べています。計測したクラウド環境は 4 vCPU / 16 GB RAM です。

| 処理 | 事前の計測 | 本番のスクリプト |
|---|---|---|
| S3 からの取得 | 23 秒（`aws s3 sync` でまとめて） | 1 件ずつ取得 |
| 元の更新時刻の復元 | 125 秒（16 並列） | 取得と同時に 1 件ずつ |
| 集計 | 最長 137 秒・最大メモリ 約 1.4 GB | 個別の記録なし |
| 全体 | 約 5 分 | 424 件で 1,079 秒（約 18 分） |

定期実行の初回は、約 430 件で 1,805 秒（約 30 分）でした。
:::

:::details 費用の試算の内訳
2026-11-01 に、東京リージョンの単価と保存期間 90 日で計算しました。1 ドル 150 円で換算しています。

| 項目 | 見込み量 | 月額（試算） |
|---|---|---|
| 保管（S3 Standard） | 約 8 GB | 約 $0.20 |
| 書き込み（PUT） | 約 1,600 件 | 約 $0.01 |
| 読み取り（GET・HEAD） | 約 3,300 件 | 約 $0.001 |
| 合計 | | 約 $0.2 |

その後、保存期間の設定ファイルを 360 日に延ばしました。適用すると、保管量と費用はこの表より増えます。
:::

:::details 運用中に起きたこと
- 初回のアップロードで、525 件のうち 103 件が機密情報の検査で止まりました。大半は、ファイルの ID や URL の一部を機密情報と間違えた誤検知です。検査を直したら、532 件中 524 件が上がりました。残りの 8 件は上げていません
- クラウド環境に、間違えて PC 用のキーを入れたことがありました。`cloud/` への書き込みが `AccessDenied` で止まり、クラウド用のキーに替えると通りました
- クラウド環境には、別の用途の `AWS_ACCESS_KEY_ID` がすでに入っていました。会話記録用のキーは別の名前の環境変数に入れています
- クラウドの記録が S3 に上がっていない日がありました。原因は分かっていません。セッションの開始時に aws CLI が無ければ入れるようにして、その後のセッションではアップロードの成功を確認しました
:::

## まとめ

**AI エージェントに AWS のキーを渡すなら、`aws` コマンドを禁止するだけでなく、IAM の権限も用途ごとに絞っておくと安心です**。自分がキーを入れ間違えたときも、IAM の権限で止まりました。

次は、S3 からの取得を並列にして、時間を短くします。

## 参考リンク

- [Claude Code の権限の設定](https://code.claude.com/docs/en/permissions)
- [S3 のライフサイクル](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [S3 の料金](https://aws.amazon.com/s3/pricing/)
- [IAM のベストプラクティス](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

<!-- 出典の再検証: bash scripts/verify-sources.sh claude-code-transcripts-s3-weekly -->
