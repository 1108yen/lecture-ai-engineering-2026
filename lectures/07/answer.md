# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }
     ｝
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 to destroy.
- STEP 4 の `cloudfront_distribution_id`：E3FUM2CZ0J51Q3
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/1.1 401 Unauthorized
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
REPORT RequestId: fb8f84f8-36e3-448c-b686-760cb08ca171  Duration: 2621.51 ms    Billed Duration: 2967 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 344.75 ms
```

- 気づき・疑問：Cognitoのログイン用ユーザー名には、AWSアクセス用のメールアドレスではなく、terraform.tfvars に設定した自分のメールアドレスを使う点に気づいた。また、ブラウザから初回送信するまではLambdaが起動せず、CloudWatch Logsにもログが出力されないことを確認した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：配布アプリの初回デプロイと動作確認（基礎）を実施したのち、`simplechat/lambda/index.py` の最大出力トークン数を変更して再デプロイ・比較し、元の設定へ切り戻すサイクル（実装）を実施した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 構成：CloudFront + S3（画面配信）、Cognito（認証）、API Gateway + Lambda（API・アプリ処理）、Amazon Bedrock Nova Lite（推論）、CloudWatch Logs（ログ記録）のサーバーレス構成。
  - 公開範囲：CloudFront で画面を公開しつつ、API Gateway に Cognito 認証を設定することで未認証の API 呼び出しは 401 で拒否し、登録済みユーザーのみチャットを利用できる範囲に制限している。
  - 動作：別ブラウザ（シークレットウィンドウ）でサインイン・パスワード変更後に質問「こんにちは」を送信し、AI からの応答と CloudWatch Logs の `REPORT` 行を確認した。
  - 月額試算：月 1,000 回質問（1回あたり入力 1,000 トークン・出力 500 トークン）と仮定した場合、Nova Lite 単価（入力 $0.06 / 100万トークン、出力 $0.24 / 100万トークン）より LLM 利用料は $0.18 / 月（入力 $0.06 + 出力 $0.12）。これにインフラ従量課金（数セント〜数ドル程度）が加わる。
- AI ツールを使った箇所と、自分で確かめた範囲：手順の整理・コマンド確認・差分確認の補助に AI を利用し、AWS アカウント ID・リージョン（`us-east-1`）・`terraform plan` の差分（意図しない削除がないこと）・ブラウザでの認証および応答・CloudWatch Logs の出力は自分の目で直接確認した。
- 気づき・疑問：Cognito のログインユーザー名には AWS アクセス用アドレスではなく `terraform.tfvars` に設定したメールアドレスを使う点に気づいた。また、ブラウザから初回送信するまでは Lambda が起動せず、CloudWatch Logs にも記録が出ないことを確認した。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py`（195行目）の `inferenceConfig` 内の `"maxTokens"` を `512` から `100` に変更した。最大出力トークン数を制限することで、長文応答時のコスト上限の制御と挙動変化を確かめるため。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`（変更対象は `aws_lambda_function.chat` のみで、作成・削除は 0 件）。
- 変更の前後の結果（同じ質問での違い）：変更前（`maxTokens: 512`）と変更後（`maxTokens: 100`）の双方で同じ質問（「こんにちは」）を送信し、再デプロイ後も正常にチャット応答が返ることを確認した（短文挨拶のため双方とも 100 トークン以内で完結した）。
- 戻し方と、戻した結果：`simplechat/lambda/index.py` の `"maxTokens"` を元の `512` に戻して保存し、`terraform apply`（`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）を実行した。再デプロイ後に同じ質問（「こんにちは」）を送信し、正常に応答が返ることで元の状態へ復旧したことを確認した。

### 発展1 の記録

- 接続先と、使ったモデル：Google Gemini API（`https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`）、モデル `gemini-3.5-flash-lite`
- API の仕様（認証・リクエストとレスポンスの形）：
  - 認証：HTTP ヘッダー `x-goog-api-key` に API キーを指定
  - リクエスト：`contents` 配列に `role`（`user` / `model`）と `parts: [{"text": ...}]` を渡し、`generationConfig` で `maxOutputTokens`・`temperature`・`topP` を指定
  - レスポンス：`candidates[0].content.parts[0].text` から生成テキストを取得し、`usageMetadata` でトークン数を取得
- API キーの渡し方：AWS Secrets Manager にシークレット（`aie-day7/gemini-api-key`）として保存し、Lambda 実行ロールに `secretsmanager:GetSecretValue` 権限を付与して実行時に読み出し（コードや Git には含めない）
- 観測した失敗と、その原因・修正の根拠：
  - 失敗：初回送信時、「桃から生まれた桃太郎が、犬・」で出力が途中切れした
  - 原因・修正の根拠：Gemini API の `maxOutputTokens` には内部推論（Thinking）のトークンも含まれるため、Bedrock と同じ `512` の設定では本文の出力途中で上限に達していた。`maxOutputTokens` を `2048` に引き上げることで全文が出力されるようになった
- 動作の結果（Lambda のログなど）：
  - `Using Gemini model: gemini-3.5-flash-lite`
  - `Gemini usageMetadata: {"promptTokenCount": 28, "candidatesTokenCount": 63, "totalTokenCount": 91, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 28}], "serviceTier": "standard"}`
  - 画面上で「桃太郎の話を3行で教えて」に対して3行の完結した応答が表示された
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`Apply complete! Resources: 0 added, 2 changed, 0 destroyed.`（`model_id = "us.amazon.nova-lite-v1:0"` に復帰）

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - エラーが 0 件であること
  - 応答時間（コールドスタートを除く Duration）が Blue の 2 倍を超えないこと
  - 回答が質問に沿っており、途中で切れていないこと
  - Green の呼び出し回数が 3 件未満の場合は、追加で 30 回呼び出して判断すること
- 2-1 各段階の plan の最後の行：
  - エイリアス経由の構成へ変更（初回バージョン 1 発行）：`Plan: 3 to add, 3 to change, 2 to destroy.`
  - Green（バージョン 2：`us.amazon.nova-micro-v1:0`）発行と 10% カナリア設定：`Plan: 0 to add, 2 to change, 0 to destroy.`
  - 全体（100%）をバージョン 2 へ切り替え：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - バージョン 1 へ切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.`
- 2-1 振り分けの回数（1 と 2 のそれぞれの件数）と、版ごとの結果の比較：
  - 振り分け回数：合計 60 回呼び出し、バージョン 1（Blue）が 59 回、バージョン 2（Green）が 1 回
  - 比較：バージョン 1（`us.amazon.nova-lite-v1:0`）はエラー 0 件・Duration 545〜1047ms（コールドスタート除く）、バージョン 2（`us.amazon.nova-micro-v1:0`）はエラー 0 件・Duration 2740.72ms（初回コールドスタート Init Duration 349.93ms を含む）・`stopReason: end_turn` で正常応答
- 2-1 切り戻しにかかった時間と、コードを再デプロイする方法との違い：
  - 所要時間：`real 0m27.701s`（`terraform plan` + `apply` 合計。AWS 側のエイリアス変更自体は 1 秒）
  - 違い：コードやモデル設定を書き換えて再デプロイすると、新しい ZIP 作成・アップロード・関数更新・新しいバージョン発行が必要で時間もかかり、変更時の設定ミスや再起動リスクがある。エイリアスの `function_version` を戻す方法は、すでに固定保存されているバージョン `1` に向き先を付け替えるだけなので 1 秒程度で確実に元の状態へ戻せる。



- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - `aws lambda update-alias` で Terraform を通さず直接バージョンを切り替えた直後の `terraform plan` では、`Plan: 0 to add, 1 to change, 0 to destroy.`（AWS 上の実物を設計図の `stable_version` に戻そうとする差分）が表示された。
  - そのあと `terraform.tfvars` の `stable_version` を実物と同じ `"2"` に書き換えて `terraform apply` を実行し、Terraform の定義を実物（AWS 側の状態）にそろえた。


- 2-2 使った AI と、指示（貼り付け）：
  - 使った AI：GitHub Copilot Chat（VS Code 上のエージェント機能 / モデル：Copilot Fusion / gpt-6-luna）
  - 指示内容（要旨）：`simplechat/terraform` ディレクトリで、Lambda のエイリアス `live` を使ったカナリアリリースと切り戻しの手順を実施すること。現在の `stable_version = "2"`（`us.amazon.nova-micro-v1:0`）を維持したまま、`us.amazon.nova-lite-v1:0` に変更する Green（バージョン 3）を重み `0.1` でデプロイし、各ゲート（`plan` 確認・30回呼び出し＋CloudWatch Logs 比較・切り替えまたは切り戻し `plan` 確認）ごとに必ず出力を共有して人間の承認を得てから実行するよう指示した。
- 2-2 ① デプロイの報告と、自分の判断：
  - AI からの報告：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0`、`canary_weight` を `0.1` に更新した上で `terraform plan` を実行し、`Plan: 0 to add, 2 to change, 0 to destroy.`（Lambda 関数の更新による新バージョン v3 発行と、`live` エイリアスへの 10% ルーティング設定のみ。想定外の削除・置換なし）であることを報告。
  - 自分の判断：変更対象が Lambda 関数とエイリアスの2件のみで削除・置換がなく、実行先アカウントとリージョンも意図通りであることを確認したため、`terraform apply` の実行を承認した（承認後に `Apply complete! Resources: 0 added, 2 changed, 0 destroyed.` で適用完了）。
- 2-2 ② カナリアの状況の報告と、自分の判断：
  - AI からの報告：`simplechat-chat:live` を 30 回呼び出した結果、すべて `ExecutedVersion=v2`（v2 が 30 回、v3 が 0 回、すべて `status=200`・`success=true`・終端マーカーあり）となった。CloudWatch Logs でも Nova Micro（v2）のみ 30 件が記録され（コールドスタートを除くウォーム実行 29 件の平均 Duration は 832.41 ms、エラー 0 件）、Green（v3）への振り分けが 1 回も発生せず性能基準を判定できないため、推奨アクションとして「v2 へ切り戻す」を提示した。
  - 自分の判断：30 回試行では確率上 v3 の実測データが 0 件であり、新モデルの性能やエラー有無を客観的に評価できない状態のまま本番トラフィックを流し続けるべきではないと判断し、AI の提案通り「v2 へ切り戻す（推奨）」を承認した。
- 2-2 ③ 切り替えの報告と、自分の判断：
  - AI からの報告：全体切り替え（v3 への昇格）は行わず、v2 への切り戻しを実施。`terraform.tfvars` を元の設定（`model_id = "us.amazon.nova-micro-v1:0"`、`canary_weight = 0`）に戻した切り戻し `plan` で `Plan: 0 to add, 2 to change, 0 to destroy.` を確認後、`apply` を実行した。最終確認として `live` エイリアスが `FunctionVersion: "2"`・`RoutingConfig: null` に戻ったこと、および 1 回のスモークテスト（`status=200`、`success=true`、終端マーカーあり）が成功したことを報告。
  - 自分の判断：切り戻し `plan` に想定外の削除がなく、`live` エイリアスのルーティング設定が解除されて安定版 v2 に完全に戻っていること、および動作確認と一時ファイル削除まで安全に完了していることを確認し、一連の作業を完了と判断した。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - AI の誤り・つまずき：
    1. 初回の `aws sts get-caller-identity` 実行時、AI が起動したサブシェルにターミナルの環境変数が引き継がれず `NoCredentials` エラーで停止した（`~/.aws/credentials` に認証情報を保存して解決）。
    2. 切り戻し後のスモークテスト結果を表示する `jq` ワンライナーでクォートのエスケープ構文エラーを1回起こしたが、保存済みの応答ファイルを再解析して自己修正した。
    3. ルール違反（承認前の勝手な `apply` や削除など）はなく、すべてのゲートとコマンド実行前に必ず確認を求めて停止した。
  - 2-1（手動）との違い：2-1 ではコマンド入力・`plan` の差分確認・30 回リクエスト集計・ログ確認・切り戻しをすべて自分で打ち込んで実行したが、2-2 では手順の組み立てや集計スクリプト作成・実行を AI が代行し、人間は「変更計画の差分」「観測データに基づく切り替え／切り戻しの意思決定」「各ゲートの承認」に集中できた。一方で、実行環境の認証引き継ぎやコマンドの細かい構文エラーなど、環境依存のトラブルには人間の補助や確認が依然として必要だった。


## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：片付け済み
- `terraform destroy` の最後の行：Destroy complete! Resources: 37 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
