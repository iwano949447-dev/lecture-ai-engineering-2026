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
- STEP 4 の `cloudfront_distribution_id`：E20RQKCXGC7PZ2
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: {"output": {"message": {"content": [{"text": "東京です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 14, "outputTokens": 5, "totalTokens": 19, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT RequestId: <省略>     Duration: 2553.86 ms    Billed Duration: 2909 ms        Memory Size: 128 MB     Max Memory Used: 90 MB   Init Duration: 354.86 ms
```

- 気づき・疑問：
  - plan が「作成のみ(36 add、0 change、0 destroy)」であることを確かめてから apply した。plan に書かれた内容だけが適用されるので、先に読んでおくと、想定外の削除や変更に気づける。
  - Lambda に許可した Bedrock の権限は `Resource = "*"` で、モデルを限定していない。使うモデルを `MODEL_ID` で決めているだけなので、指定外のモデルを使わないのは、運用で守る形になっている。
  - 回答は「東京です。」で、使われたモデルは Nova Lite だった。自分のアカウントの Bedrock を使い、共有の Bedrock への切り替えは起きなかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 を行い、初回デプロイ(36 個のリソース)と、動作・公開範囲・構成の確認、月額の試算をした。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：ログイン後に質問を送ると、回答「東京です。」が返った。Lambda のログで、モデルは `us.amazon.nova-lite-v1:0`、入力 14・出力 5 トークン(合計 19)、実行時間 2,553.86 ms(請求対象 2,909 ms、初期化 354.86 ms を含む)だった。続けて長めの回答になる質問(「AIエージェントについて教えて。」)を送ると、入力 31・出力 337 トークン、実行時間 4,196.84 ms(請求対象 4,493 ms)だった。回答が長いほど、実行時間も長くなった。
  - 公開範囲：
    - 画面(CloudFront の URL)は、だれでも開けるが、ログインしないと質問はできない。
    - API(`POST /chat`)は、Cognito の認証が必要。ログインせずに呼ぶと、`HTTP/2 401` が返った。CORS 用の `OPTIONS` だけが、認証なしで、許可は広く(`Access-Control-Allow-Origin: *`)なっている。
    - ログインできるのは、`allowed_emails` に書いたアドレスだけ。サインアップはできない設定(`allow_admin_create_user_only = true`)。
    - S3 は、一般公開をすべてブロックし、CloudFront からだけ読める(OAC)。
  - 構成(`terraform state list` から。「演習で作るアプリ」の表との対応)：

    | 役割 | Terraform のリソース |
    |---|---|
    | 画面の配信(CDN) | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`・`config_js`・`frontend[…]`(2 件) |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`…authorizer.cognito`、`…resource.chat`、`…method.chat_post`、`…integration.chat_post`、`…deployment.chatbot`、`…stage.prod`、CORS 用の `options` 系 |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` |
    | 回答の生成(Bedrock) | Terraform のリソースとしては作っていない。Lambda から呼ぶ権限が `aws_iam_role_policy.chat_lambda_bedrock`、モデル ID が Lambda の環境変数 `MODEL_ID` |
    | ログ | `aws_cloudwatch_log_group.chat_lambda` |

  - 月額試算：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月。
    - 単価：Amazon Nova Lite、米国東部(バージニア北部)、Standard Tier、「地理的クロスリージョン推論およびリージョン内」の表(`us.` で始まるモデル ID は、この設定)。入力 0.06 USD／100 万トークン、出力 0.24 USD／100 万トークン。出典：Amazon Bedrock の料金ページ(https://aws.amazon.com/jp/bedrock/pricing/)。2026/12/10 19:23 に PDF として保存した内容で確認した。
    - 推論の月額 = 20,000 回 ×(入力トークン数 × 入力単価 + 出力トークン数 × 出力単価)

      | 想定 | 1 回あたりの入力／出力トークン | 入力の分 | 出力の分 | 推論の月額 |
      |---|---|---|---|---|
      | A：ログの値(短い質問 1 回) | 14 ／ 5 | 0.28M × 0.06 = 0.0168 USD | 0.1M × 0.24 = 0.024 USD | 約 0.04 USD |
      | B：仮定(会話を続けた場合) | 500 ／ 300 | 10M × 0.06 = 0.60 USD | 6M × 0.24 = 1.44 USD | 約 2.04 USD |
      | C：実測(長めの回答になった質問 1 回) | 31 ／ 337 | 0.62M × 0.06 = 0.0372 USD | 6.74M × 0.24 = 1.6176 USD | 約 1.65 USD |

    - A は、1 回目の短い質問(「日本の首都はどこですか？」)のログ(入力 14、出力 5)をそのまま使った値で、実際の使い方より、かなり小さい。
    - C は、2 回目の質問(「AIエージェントについて教えて。」、長めの回答)のログ(入力 31、出力 337)を使った実測値。入力の 31 には、1 回目の質問と回答(14 + 5 = 19)も含まれていて、会話の履歴が入力に足されることが分かった。
    - B は、会話をさらに続けた場合の仮定で、ログから測った値ではない。
    - C では、出力の分(1.6176 USD)が、費用の大半を占める。出力の単価(0.24 USD)が、入力(0.06 USD)の 4 倍のため。
    - 推論の料金は、今回の想定(20,000 回/月)では、月に数 USD 以下だった。ただし、質問数に比例して増える。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金も、利用量に応じてかかる。ここには含めていない(無料利用枠を引く前の金額で計算し、条件は別に確かめる)。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - 自分で確かめた範囲：AWS へのログインと、アカウント・ロールの確認(`aws sts get-caller-identity`)、`terraform plan` の内容(36 個の作成のみ、削除なし)と `apply` の実行、ブラウザでのログインと質問の送信、ログイン前の API が 401 を返すこと、Lambda のログのトークン数と実行時間、Bedrock の料金ページでの単価の確認。
  - AI活用：Lambda・API Gateway・CloudFront・S3・CloudWatch LogsなどのAWS機能について理解が乏しかったこともあり、AIを活用しながら機能や仕組みを理解した。
- 気づき・疑問：
  - 月額の費用は、出力トークンの単価が入力の 4 倍なので、回答が長いほど高くなった。短い質問(14/5)では約 0.04 USD、長い回答(31/337)では約 1.65 USD(20,000 回/月)と、質問の内容で大きく変わる。
  - 2 回目の質問の入力トークン(31)には、1 回目の質問と回答の分も含まれていた。会話が長くなるほど、入力の費用も増えると考えられる。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：本日中）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
