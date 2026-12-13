# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E3A5FV3BD1N1YX`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-13T18:53:42.009000+00:00 2026/12/13/[$LATEST]2f947be604a84b1fb799d396b76f3aa0 Using model: us.amazon.nova-lite-v1:0
2026-12-13T18:53:44.587000+00:00 2026/12/13/[$LATEST]2f947be604a84b1fb799d396b76f3aa0 Bedrock response: {"output": {"message": {"content": [{"text": "大阪には多くの観光名所がありますが、以下に3つの人気のある観光名所を紹介します。\n\n1.  **大阪城（おおさかじょう）**\n    大阪城は、徳川家康によって築かれた歴史的な城で、大阪のシンボル的存在です。大阪城公園は広大で、春には桜が咲き、秋には紅葉が楽しめます。また、天守閣からの眺望も素晴らしいです。\n2.  **道頓堀（どうとんぼり）**\n    道頓堀は、大阪の中心部にある水路に沿って広がる商業地域で、グリコ看板や大阪のネオンで有名です。夜には多くの飲食店が並び、大阪らしい雰囲気を味わえます。また、道頓堀川で遊覧船に乗ることもできます。\n3.  **通天閣（つうてんかく）**\n    通天閣は、大阪のシンボルの一つで、昭和初期に建てられた塔です。展望台から大阪の街並みを一望できます。通天閣の周辺には、様々な飲食店やショッピング施設があり、大阪らしい雰囲気を味わえます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 13, "outputTokens": 273, "totalTokens": 286, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T18:53:44.590000+00:00 2026/12/13/[$LATEST]2f947be604a84b1fb799d396b76f3aa0 REPORT RequestId: 15726adb-86d9-4d94-9883-3c5694dcb9b5	Duration: 4354.48 ms	Billed Duration: 4709 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 353.98 ms
```

- 気づき・疑問：
  - 気づき1：回答で大阪城を「徳川家康によって築かれた」としていた（実際は豊臣秀吉）。もっともらしい誤りが混ざるので、LLM の出力は人が確かめる必要がある。
  - 気づき2：1 回の質問で入力 13 トークン、出力 273 トークンだった。スライド p95 の単価（入力 0.06 USD・出力 0.24 USD／100 万トークン）で計算すると、出力の分が全体の約 99% を占める（273×0.24 ÷ (13×0.06 + 273×0.24) = 65.52 ÷ 66.30 ≈ 0.99）。
  
  - 疑問1：初回の実行時間は 4.35 秒で、そのうち起動（Init Duration）が 0.35 秒だった。2 回目以降はどのくらい速くなるのか。
  - 疑問2：ハルシネーションを減らすには、第 5 回の RAG のように根拠となる資料を渡せばよいのか。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜6（AWS へのログイン、state の保存先の作成、plan の確認、apply、公開 URL での動作確認、ログの確認）を行い、基礎の 4 項目を記録した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-13 18:53 UTC（日本時間 12/14 3:53）に「大阪の観光名所を3つ挙げてください。」を送り、`us.amazon.nova-lite-v1:0` が回答した（stopReason は end_turn）。トークン数は入力 13・出力 273（合計 286）。実行時間は Duration 4354.48 ms（Billed 4709 ms）で、初回のためコールドスタートの Init Duration 353.98 ms が付いた。メモリは 128 MB のうち 90 MB を使った。
  - 公開範囲：画面の URL は開けるが、表示されるのはログイン画面だけで、Create Account のタブはなく画面から登録できない。ログインできるのは `allowed_emails` に書いたアドレスだけ。ログインせずに API を呼ぶと API Gateway が 401 を返し、Lambda は呼ばれない（ログに記録なし）。ログインしないと、質問の送信と回答の取得ができない。
  - 構成（`terraform state list` で 36 件）：
    - 画面の配信（CloudFront）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存（S3）：`aws_s3_bucket.website` と、その policy・public_access_block・cors_configuration、`aws_s3_object`（index_html・config_js・frontend）
    - 利用者の認証（Cognito）：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口（API Gateway）：`aws_api_gateway_rest_api.chatbot`、`resource.chat`、`method.chat_post`、`integration.chat_post`、`authorizer.cognito`、`stage.prod`、`deployment.chatbot`、CORS 用の options・gateway_response
    - アプリの処理（Lambda）：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`
    - 回答の生成（Bedrock）：`aws_iam_role_policy.chat_lambda_bedrock`（Bedrock を呼ぶ権限のみ）
    - ログ（CloudWatch Logs）：`aws_cloudwatch_log_group.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`
  - 月額試算：前提は、質問数 20,000 回／月（100 人 × 1 日 10 回 × 20 日）、1 回あたり入力 13・出力 273 トークン（今回のログの値。会話を続けると履歴の分だけ入力が増える）、単価は Amazon Nova Lite の入力 0.06 USD・出力 0.24 USD／100 万トークン（Amazon Bedrock の料金ページ）。1 回あたり 13×0.06/10^6 + 273×0.24/10^6 = 6.63×10^-5 USD、月額は 20,000 × 6.63×10^-5 ≈ 1.33 USD（推論のみ。無料利用枠を引く前。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含まない）。
- AI ツールを使った箇所と、自分で確かめた範囲：Claude に、problem.md の手順の進め方、plan やログから必要な部分を取り出すコマンド、answer.md に書き込むスクリプト、気づきと基礎の記録の下書きを手伝ってもらった。コマンドは自分で実行し、plan の件数と権限、apply の結果、画面での回答、401 の応答、ログの内容、料金ページの単価は自分で確かめた。
- 気づき・疑問：
  - 気づき1：料金ページには「Amazon Nova Lite」と「Amazon Nova 2 Lite」が別のモデルとして載っていた。今回のモデル ID `us.amazon.nova-lite-v1:0` にあたるのは Nova Lite で、On Demand の単価は入力 0.06 USD・出力 0.24 USD（100 万トークンあたり）。Nova 2 Lite は、グローバルクロスリージョン推論の表で入力 0.30 USD・出力 2.50 USD だった。
  - 気づき2：月 20,000 回と仮定すると、推論の月額は約 1.33 USD になった。同じページの Batch の単価は、Nova Lite で入力 0.03 USD・出力 0.12 USD で、On Demand の半額だった。
  - 気づき3：`terraform state list` の 36 件の中に Bedrock のリソースはなかった。Bedrock に関わるのは IAM ポリシー（`aws_iam_role_policy.chat_lambda_bedrock`）だけで、Lambda に `bedrock:InvokeModel`・`bedrock:InvokeModelWithResponseStream`・`sts:AssumeRole` を許していた。
  - 疑問1：今回の試算は推論の料金だけで、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs は含めていない。これらを含めると月額はいくらになるか。
  - 疑問2：今回は 1 問だけで、入力は 13 トークンだった。会話を続けて履歴が入力に含まれると、入力トークンはどれだけ増えるか。
  - 疑問3：state に `aws_s3_bucket_public_access_block.website` があるが、S3 の画面ファイルに直接アクセスしたときの応答は確かめていない。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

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

- 片付けの状況：済（2026-12-14）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
