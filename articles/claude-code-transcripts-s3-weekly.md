---
title: "Claude Code の会話記録を S3 に集め、AWS のキーを用途別に分けて読み取り専用の入口だけ許可した"
emoji: "🗝️"
type: "tech"
topics: ["claudecode", "aws", "s3", "iam", "個人開発"]
published: false
---

## TL;DR

- PC とクラウドの Claude Code の会話記録を個人の S3 に集め、週次の集計をクラウドの定期実行に移しました
- IAM のキーは **PC 用・クラウド用・週次用の 3 本**に分けました。クラウド用のキーは、書けるだけで読めません
- あとから、クラウドのセッションでも PC の記録を読めるように、読み取り専用の 4 本目を足しました。その分、普段のクラウド環境の制限は緩めています
- Claude Code からは **aws CLI を deny したまま、読み取り専用のスクリプト 1 本だけ**を許可しました
- 費用は月 約 0.2 ドルの**試算**です。請求の実績ではありません
- クラウドにしても速くはなりませんでした。PC との数字も合わないまま（1 回目の比較で 25.1% 差）、一本化しています

出典: 作業ログ（2026-11-01〜12-13）と IAM ポリシーの雛形 <!-- S04, S05, S12, S13, S14, S17, S18 -->

## はじめに

Claude Code の会話記録は、`~/.claude/projects` の下に jsonl で残ります。自分はこれを週に 1 回集計しています。

PC での集計には約 27 分かかり、メモリも多く使っていました。そこで集計をクラウドのセッションに移すと、今度は指標がすべて 0 になりました。クラウドのセッションには、そのセッション自身の記録 1 件しか無かったためです。

そこで、PC とクラウドの両方の記録を S3 に集めて、そこから読む形にしました。ただしこの構成では、AI エージェントが動く環境に AWS のキーを置くことになります。この記事では、そのキーをどう分けたかを中心にまとめます。

出典: 作業ログ（2026-11-01） <!-- S01 -->

この記事で分かること

- 用途ごとに IAM のキーを分け、読める範囲と書ける範囲を変えられる（Step 1）
- 許可していない操作が本当に拒否されるかを、キーごとに確かめられる（Step 2）
- aws CLI を deny したまま、読み取りだけを Claude Code に許可できる（Step 3）
- 会話記録を S3 に置くときの時間・容量・費用の目安をつかめる（時間・容量・費用）

## 全体像

```mermaid
flowchart LR
  subgraph pc[PC]
    P1[会話記録] --> P2[伏せ処理と検査]
  end
  subgraph cloud[クラウドの普段のセッション]
    C1[会話記録] --> C2[伏せ処理と検査]
  end
  subgraph s3[個人の S3 バケット]
    L["local/"]
    C["cloud/"]
    H["state/history.jsonl"]
  end
  subgraph weekly[週次専用のクラウド環境]
    W[取得して集計]
  end
  P2 -->|PC 用キー・毎日| L
  C2 -->|クラウド用キー・ターン終了ごと| C
  L -->|週次用キー| W
  C -->|週次用キー| W
  W <-->|週次用キー| H
  W --> S[Slack の自分宛て]
```

動かした環境は以下です。

| 場所 | 環境 |
|---|---|
| PC | Windows + Git Bash。タスクスケジューラで毎日 1 回アップロード |
| クラウド | Claude Code のクラウドセッション。事前の計測時は 4 vCPU / 16 GB RAM、aws-cli 2.39.3 |
| S3 | 東京リージョンのバケット 1 つ |

出典: クラウドでの計測ログ（2026-11-03） <!-- S10 -->

### 上げる前に伏せる段がある

会話記録には、トークンなどの秘密が混ざることがあります。そのため S3 に上げる前に伏せ処理を通し、さらに別の検査で伏せ漏れを探しています。検査に引っかかったファイルは上げません。

この記事では、伏せ処理の作りには踏み込みません。以降は「伏せた後のファイルを、どのキーでどこまで触れるか」の話です。

## Step 1: キーを用途別に 3 本に分ける

バケットの中を `local/`（PC の記録）と `cloud/`（クラウドの記録）に分け、キーも用途ごとに分けました。

| キー | 置き場所 | できること | できないこと |
|---|---|---|---|
| PC 用 | PC の aws プロファイル | `local/` の読み書きと一覧 | `cloud/` の読み書き、削除 |
| クラウド用 | 普段のクラウド環境 | `cloud/` への書き込みだけ | 読み取り、一覧、削除 |
| 週次用 | 週次専用のクラウド環境だけ | 全体の読み取りと一覧、`state/history.jsonl` への書き込み | 会話記録の書き換え、削除 |

分け方で決めたことは以下です。

- どのキーにも削除（`s3:DeleteObject`）を付けない
- 普段のクラウド環境に置くキーは、書き込みだけにする
- 全体を読めるキーは、週次の集計だけに使う専用の環境に置く

クラウド環境の環境変数は、その環境で動くコマンドから読めます。キーの値を隠しきれない前提で、そのキーでできることの方を絞っています。

出典: IAM ポリシーの雛形（2026-12-04 時点） <!-- S05 -->

### クラウド用: 書くだけ

バケット名 `example-transcripts` は架空のものです。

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

書き込みだけでも、同じ名前のファイルの上書きはできてしまいます。そこでバケットのバージョニングを有効にして、上書き前の版を 7 日間残しています。

### PC 用: 自分の置き場だけ読み書きする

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

PC 用に読み取りと一覧を付けたのは、差分だけを上げるためです。S3 から読むものは以下です。

- 一覧（`s3:ListBucket`）: どのファイルがもう S3 にあるか
- オブジェクトのメタデータ（`HeadObject`。必要な権限は `s3:GetObject`）: 上げたときに付けた、伏せる前の元ファイルのハッシュ

このハッシュを手元のファイルと比べて、違うものだけを送ります。S3 に置いた中身は伏せた後のものなので、中身どうしを比べても、元のファイルが変わったかは分からないためです。

出典: アップロードのスクリプト（2026-11-08 時点） <!-- S26 -->

`s3:ListBucket` はバケットに対する権限なので、`Resource` では `local/` に絞れません。`Condition` の `s3:prefix` で絞ります。

### 週次用: 全部読めるが、書けるのは 1 ファイル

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

3 本の中で、漏れたときに読まれる範囲が最も広いのはこのキーです。書けるのは、週次の結果をためる 1 ファイルだけにしています。

## Step 2: 拒否されることをキーごとに確かめる

ポリシーを書いただけでは、意図どおりに絞れたか分かりません。そこで、許可していない操作をキーごとに実行し、`AccessDenied` が返ることを確かめるスクリプトを用意しました。

以下は、クラウド用キーの分を記事用に短くしたものです。

```bash:check-cloud-key.sh
#!/usr/bin/env bash
# 使い方: BUCKET=example-transcripts AWS_PROFILE=<クラウド用> bash check-cloud-key.sh
set -uo pipefail

tmp=$(mktemp -d); trap 'rm -r "$tmp"' EXIT
echo probe > "$tmp/probe"
key="_probe/check-$$"
ng=0

denied() {
  local name="$1" op="$2" err; shift 2
  if err=$(aws s3api "$op" --bucket "$BUCKET" "$@" 2>&1 >/dev/null); then
    echo "FAIL  $name: 成功してしまった"; ng=1
  elif grep -q AccessDenied <<< "$err"; then
    echo "PASS  $name"
  else
    echo "FAIL  $name: AccessDenied 以外のエラー"; ng=1
  fi
}

# 読み取りと削除は、本当に存在するファイルで試す
if ! aws s3api put-object --bucket "$BUCKET" --key "cloud/$key" --body "$tmp/probe" >/dev/null; then
  echo "FAIL  cloud/ に書ける: 確認用のファイルを置けない"; exit 1
fi
echo "PASS  cloud/ に書ける（確認用: cloud/${key}）"

denied "local/ に書けない" put-object      --key "local/$key" --body "$tmp/probe"
denied "state/ に書けない" put-object      --key "state/$key" --body "$tmp/probe"
denied "cloud/ を読めない" get-object      --key "cloud/$key" "$tmp/out"
denied "cloud/ を消せない" delete-object   --key "cloud/$key"
denied "一覧を取れない"    list-objects-v2 --max-items 1
exit "$ng"
```

`AccessDenied` 以外のエラーは PASS にしません。キーの設定ミスやネットワークの不調でも操作は失敗するので、「失敗した」だけでは拒否された証拠にならないためです。

読み取りの確認は、存在するファイルで試します。存在しないファイルの取得は、`s3:ListBucket` が無いキーでは、`s3:GetObject` を許可していても 403（`AccessDenied`）になります。これでは、間違って読み取りを許可していても PASS が出ます。そこで先に `cloud/` に確認用のファイルを 1 つ置き、それを読めないことと消せないことを確かめます。

確認用のファイルはバケットに残ります。クラウド用キーでは消せないので、あとで管理用の権限で消します。バージョニングが有効なら、全部の版を消します。

実際のバケットでは、3 本とも FAIL 0 でした。

| 対象 | 結果 |
|---|---|
| バケットの設定（非公開・暗号化・TLS 強制・失効など） | 8 PASS / 0 FAIL |
| PC 用キー | 9 PASS / 0 FAIL |
| クラウド用キー | 5 PASS / 0 FAIL |
| 週次用キー | 5 PASS / 0 FAIL |

ただし、このとき使ったスクリプトには穴がありました。`cloud/` を読めないことを、存在しないファイルで試していたためです。クラウド用キーの 5 つの PASS のうちこの 1 つは、拒否された証拠になりません。PC 用キーで `cloud/` と `state/` を読めないことの確認も、存在しないファイルで試していたので、同じく言い切れません。どちらのポリシーにも、その場所の読み取りは書いていません。上に載せたスクリプトは、この穴を直した版です。

出典: 実機での検証ログ（2026-11-01）、[GetObject の API リファレンス](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html) <!-- S06, S23, S25 -->

### キーを取り違えたら、拒否されて止まった

翌日、クラウド環境に間違えて PC 用のキーを入れていました。`cloud/` へのアップロードは `AccessDenied` で止まり、クラウド用のキーに差し替えると通りました。

出典: 実機での検証ログ（2026-11-02） <!-- S20 -->

### 環境変数の名前も分ける

クラウド環境には、別の用途の `AWS_ACCESS_KEY_ID` と `AWS_SECRET_ACCESS_KEY` がすでに入っていました。そのまま aws CLI を呼ぶと、意図しないキーで動いてしまいます。

そこで専用の名前でキーを置き、aws を呼ぶときだけ差し替えています。専用のキーが片方でも欠けていたら、上げずに止まります。

出典: クラウド用アップロードの手順書（2026-12-07 時点） <!-- S24 -->

## Step 3: Claude Code には読み取り専用の入口だけを許す

ここまでで、記録は S3 にたまるようになりました。ただ、Claude Code では aws CLI を deny しているので、Claude からは読めません。

deny は外さずに、読み取りだけをするスクリプトを 1 本作り、それだけを許可しました。

```json:settings.json
{
  "permissions": {
    "allow": ["Bash(~/example-tools/s3-read.sh *)"],
    "deny": ["Bash(aws *)"]
  }
}
```

権限の説明は、2026-12-25 時点の公式ドキュメントによります。

Claude Code の権限は deny → ask → allow の順に見られます。`Bash(aws *)` を deny にしたまま `Bash(aws s3 ls *)` を allow に足しても、例外にはなりません。なので aws の一部を許すのではなく、別の名前の入口を用意します。

Bash のルールは、Claude が書いたコマンドの文字列と照合されます。`~/` で書いたルールが絶対パスでの呼び出しにも当たるかは確かめていないので、絶対パスでも呼ぶなら、そのルールも足します。

出典: [Claude Code の権限のドキュメント](https://code.claude.com/docs/en/permissions)、設定の変更履歴（2026-12-07） <!-- S17, S22 -->

### 入口のスクリプト

記事用に短くした版です。

```bash:s3-read.sh
#!/usr/bin/env bash
# 使い方: s3-read.sh ls [prefix] | s3-read.sh get <key> <保存先>
set -euo pipefail
umask 077

die() { echo "s3-read: $1" >&2; exit 2; }

# local/ 配下だけを許す
check_key() {
  case "$1" in local/*) ;; *) die "local/ 以外は読めません" ;; esac
  case "$1" in *..*|*'\'*) die "使えない文字を含むキーです" ;; esac
}

bucket=$(head -n 1 "$HOME/.config/example-tools/bucket")

# 外から渡されたキーや接続先を消して、使うプロファイルを固定する
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY \
  AWS_DEFAULT_PROFILE AWS_CONFIG_FILE AWS_SHARED_CREDENTIALS_FILE \
  AWS_ENDPOINT_URL AWS_ENDPOINT_URL_S3 AWS_CA_BUNDLE
export AWS_PROFILE=example-pc AWS_REGION=ap-northeast-1

case "${1:-}" in
  ls)
    prefix="${2:-local/}"
    check_key "$prefix"
    aws s3api list-objects-v2 --bucket "$bucket" --prefix "$prefix" \
      --query 'Contents[].[Key,Size,LastModified]' --output text
    ;;
  get)
    [ $# -eq 3 ] || die "get <key> <保存先>"
    check_key "$2"
    [ ! -e "$3" ] || die "保存先が既にあります"
    aws s3api get-object --bucket "$bucket" --key "$2" "$3" >/dev/null
    ;;
  *) die "使えるのは ls と get だけです" ;;
esac
```

### 最初の版から直した 2 か所

最初の版には穴が 2 つあり、マージする前に直しました。

| 穴 | 起きうること | 直し方 |
|---|---|---|
| 環境変数の `AWS_ACCESS_KEY_ID` や `AWS_ENDPOINT_URL` が残る | プロファイルより優先され、別のキーや別の接続先で動く | スクリプトの中で消してから、プロファイルを固定する |
| 相対パスでの実行も許可していた | どのリポジトリでも、同じ名前のファイルを置けば確認なしで実行される | 決まった場所のパスだけを許可する |

出典: スクリプトの変更履歴（2026-12-07） <!-- S17, S21 -->

### deny は境界ではない

deny は、Claude が普段書く形のコマンドを止めるものです。公式ドキュメントにも、プログラムを囲うセキュリティ境界ではないと書かれています。別の書き方で aws が呼ばれる可能性は残ります。

そのときに範囲を決めるのは、IAM の側です。PC 用キーで触れるのは `local/` だけです。ただし PC 用キーは `local/` への書き込みもできるので、PC での「読み取り専用」はスクリプトの側の制限です。同じ PC に管理用など強いキーを置いていれば、そのキーの範囲まで届きます。

出典: [Claude Code の権限のドキュメント](https://code.claude.com/docs/en/permissions) <!-- S22 -->

### クラウドからも読むために 4 本目を足した

クラウドのセッションからも `local/` を読めるように、あとから 4 本目のキーを足しました。PC 用から書き込みを外した、読み取りと一覧だけのキーです。こちらは IAM の側でも読み取り専用です。

検証では、読めるはずの 2 操作と拒否されるはずの 8 操作がすべて期待どおりでした（10 PASS / 0 FAIL）。ただし `cloud/` を読めないことの確認は、Step 2 と同じ理由で言い切れません。

引き換えに、普段のクラウド環境から `local/` が読めるようになりました。Step 1 で書き込みだけに絞った環境を、PC の記録については緩めたことになります。`cloud/` は、普段の環境のキーでは今も読めません。

出典: 実機での検証ログ（2026-12-13） <!-- S18, S25 -->

## 時間・容量・費用

### 容量と費用

PC の会話記録は、直近 7 日分で 174 ファイル・534 MB でした。これをもとにした月額の試算は以下です。

| 項目 | 見込み量 | 月額（試算） |
|---|---|---|
| 保管（S3 Standard） | 約 8 GB | 約 $0.20 |
| 書き込み（PUT） | 約 1,600 件 | 約 $0.01 |
| 読み取り（GET・HEAD） | 約 3,300 件 | 約 $0.001 |
| 合計 | | 約 $0.2（1 ドル 150 円で約 30 円） |

:::message
金額は 2026-11-01 に東京リージョンの単価で出した**試算だけ**です。実際の請求額は載せていません。保存期間 90 日が前提です。その後、保存期間の設定ファイルを 360 日に延ばしたので、適用すると保管量と費用はこの表より増えます。
:::

出典: 費用の試算（2026-11-01）、ライフサイクル設定の変更履歴（2026-12-04） <!-- S03, S04, S19 -->

### 時間: クラウドにしても速くはならなかった

クラウドで動かす前に、424 件・673 MB で時間とメモリを測りました。そのときの結果と、本番のスクリプトの結果は以下です。

| 処理 | 事前の計測 | 本番のスクリプト |
|---|---|---|
| S3 からの取得 | 23 秒（`aws s3 sync` でまとめて） | 1 件ずつ取得 |
| 元の更新時刻の復元 | 125 秒（16 並列） | 取得と同時に 1 件ずつ |
| 集計 | 最長 137 秒・最大メモリ 約 1.4 GB | 個別の記録なし |
| 全体 | 約 5 分 | 424 件で 1,079 秒（約 18 分） |

本番のスクリプトは 1 件ずつ取りに行くので、ここに時間がかかっています。初回の自動実行では、約 430 件で 1,805 秒（約 30 分）かかりました。PC での約 27 分と比べて、速くはなっていません。PC のスペックは記録していないので、時間の比較は目安です。

変わったのは、PC の電源に頼らなくなったことです。2026-11-08 の日曜は PC がスリープしていて、10:00 の予定だった PC の週次は 17:19 に走りました。クラウドの定期実行は 10:21 の予定で登録していて、そのとおりに動きました。

出典: クラウドでの計測ログ（2026-11-03）、週次の実行記録（2026-11-08） <!-- S01, S02, S10, S11, S12, S27 -->

## ハマりどころ

### 伏せ漏れの検査で 103 件が止まった

- 症状: 初回のアップロードで、525 件のうち 103 件が検査で止まりました。毎日の実行のたびに止まった分を処理し直すので、1 回に約 50 分かかりました
- 原因: 大半は、ファイルの ID や URL の一部を秘密と見間違えた誤検知でした
- 対処: 誤検知は検査の側を調整しました。その後は 532 件中 524 件が上がり、2 回目の実行は 2 分 23 秒で終わりました。残りの 8 件は上げずに止めました

出典: アップロードの実行ログ（2026-11-02〜11-03） <!-- S07, S08, S09 -->

### クラウドの記録が上がっていなかった

- 症状: 前日に動作を確認したのに、次の日のセッションの記録が S3 に 1 件もありませんでした
- 原因: 確認できていません。環境のセットアップ結果がキャッシュされ、aws CLI が入っていない環境で起動したと推測しましたが、再現できませんでした
- 対処: セッションの開始時に aws CLI を探し、無いときだけ入れるフックを足しました。その後のセッションでは、アップロードの成功をログで確認できました

出典: クラウド環境の調査ログ（2026-11-03） <!-- S15 -->

### フックの設定が bash の構文エラーになった

- 症状: 別のリポジトリのセッション用に配った設定で、セッション開始時のフックが動いていませんでした
- 原因: 設定を組み立てた結果が `... 2>&1 &; else ...` になっていました。bash では `&` の直後に `;` を置けません
- 対処: 裏で動かす部分を `( ... & )` と括弧で包みました。組み立てた後のコマンドを `bash -n` に通すと、実行せずに構文だけを確かめられます

出典: 設定スニペットの変更履歴（2026-11-06） <!-- S16 -->

## PC との数字が合わないまま一本化した

<!-- hearing:H4 -->
予定では、PC とクラウドの週次を 2 週並行で動かし、差が 1% 以内なら PC を止めるつもりでした。

1 回目の比較は、目標に届きませんでした。

| 指標 | PC | クラウド | 差 |
|---|---:|---:|---:|
| turns（やり取りの回数） | 6,863 | 5,140 | -25.1% |
| 出力トークン | 10,526,150 | 7,400,265 | -29.7% |

S3 に上がっていないファイルの分が足りない、という仮説はあります。ただ、確かめていません。集計した時刻も PC とクラウドで約 40 分ずれていました。

2 回目の比較はせず、2026-12-04 に PC と Mac の週次を止めてクラウドに一本化しました。PC と、同じ週次を動かしていたもう 1 台の Mac が、古いコードのまま結果を投稿し続けていたためです。差の原因は、未確認のままです。

次にやることは以下です。

- S3 からの取得を並列にして、時間を短くする
- PC とクラウドで数字が違った原因を調べる

出典: 1 回目の比較の記録（2026-11-08）、一本化の記録（2026-12-04） <!-- S13, S14 -->

## まとめ

**この構成で「どこまで触れるか」を決めているのは、Claude Code の deny ではなく IAM の側です**。用途ごとにキーを分け、拒否されることまで試しておくと、キーを取り違えてもそこで止まります。

一方で、集計の速さと数字の一致は、まだ片付いていません。次は、S3 からの取得の並列化と、数字の差の原因調べです。

## 参考リンク

- [Claude Code の権限の設定](https://code.claude.com/docs/en/permissions)
- [S3 のパブリックアクセスブロック](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [S3 のライフサイクル](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [S3 の料金](https://aws.amazon.com/s3/pricing/)
- [IAM のベストプラクティス](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

<!-- 出典の再検証: bash scripts/verify-sources.sh claude-code-transcripts-s3-weekly -->
