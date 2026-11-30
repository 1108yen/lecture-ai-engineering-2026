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

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：2026年12月上旬）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
