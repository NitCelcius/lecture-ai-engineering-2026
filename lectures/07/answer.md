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
    + source_code_hash               = "i2+E1BjWjPbR/epVBL9zyipYNUwFNI/aiULW4oGIrTw="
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E2HCPBF6H1UUV
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T01:50:27.788000+00:00 2026/12/07/[$LATEST]fd15659140e148fe81c4168e43d6f27c Using model: us.amazon.nova-lite-v1:0
2026-12-07T01:50:30.817000+00:00 2026/12/07/[$LATEST]fd15659140e148fe81c4168e43d6f27c Bedrock response: {"output": {"message": {"content": [{"text": "Amazon Bedrock is a fully managed service by Amazon Web Services (AWS) designed to help developers build, share, and scale generative AI applications. Here are some key features and components of Amazon Bedrock:\n\n### Key Features:\n1. **Foundation Models**:\n   - Amazon Bedrock provides access to a variety of high-quality, pre-trained foundation models from AWS and third-party model providers. These models can be fine-tuned for specific use cases.\n\n2. **Model Customization**:\n   - Developers can customize foundation models to better suit their specific needs. This includes fine-tuning the models with their own datasets.\n\n3. **Model Hosting and Deployment**:\n   - The service offers a streamlined way to deploy, monitor, and manage models in production environments. It integrates with other AWS services for scalability and reliability.\n\n4. **Security and Compliance**:\n   - Amazon Bedrock includes robust security and compliance features to help organizations meet their regulatory requirements. This includes data encryption, access controls, and audit trails.\n\n5. **Integration with AWS Ecosystem**:\n   - It integrates seamlessly with other AWS services such as Amazon SageMaker, Amazon S3, AWS Lambda, and more, providing a comprehensive environment for developing AI/ML applications.\n\n6. **Cost Management**:\n   - Offers tools and features to help manage and optimize costs associated with using generative AI models.\n\n### Use Cases:\n- **Content Generation**: Automatically generating text, images, or other media.\n- **Natural Language Processing**: Tasks such as translation, summarization, sentiment analysis, and more.\n- **Recommendation Systems**: Personalized recommendations for products, content, etc.\n- **Chatbots and Virtual Assistants**: Enhancing the capabilities of conversational AI.\n\n### Who Can Benefit:\n- **Data Scientists and ML Engineers**: To build and deploy advanced AI models.\n- **Developers**: To integrate generative AI features into applications.\n- **Businesses**: To leverage AI for various applications like marketing, customer service, and product development.\n\nAmazon Bedrock aims to lower the barriers to entry for developing and deploying generative AI, allowing organizations to innovate more rapidly and effectively."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 430, "totalTokens": 437, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T01:50:30.829000+00:00 2026/12/07/[$LATEST]fd15659140e148fe81c4168e43d6f27c REPORT RequestId: 8c910f0f-a287-44c4-8cb9-c04e7f0f891a	Duration: 4845.86 ms	Billed Duration: 5230 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 383.60 ms
```

- 気づき・疑問：
  - Terraform により必要なリソースが全て用意されて大変利便性が高い

## 宿題

- どこまで進んだか: 発展1
- やったこと：
  - AWS Secret manager で GEMINI_API_KEY を管理
  - Gemini API にリクエストを送信するように変更
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作
    - 2026/12/07 10:50 に実行した
    - 使ったモデルは `us.amazon.nova-lite-v1:0`
    - トークン数は入力 7、出力 430
    - Lambda の実行時間は 4845.86 ms。このほかに、起動の時間 (`Init Duration`) が 383.60 ms かかった
    - `stopReason` は `end_turn` で、回答は途中で切れていない
  - 公開範囲:
    - 画面の URL: URL を知っていれば誰でも開ける。画面のファイルを置いた S3 バケットは直接公開されず、CloudFront からだけ読める
    - API: Cognito にログインした利用者だけが使える。ログインせずに `POST /chat` を呼ぶと 401 が返り、Lambda は実行されない
    - サインアップ: 利用者自身ではできない。ユーザーは `allowed_emails` に書いたアドレスの分だけ Terraform が作る
    - ログインしない場合は、ログイン画面を開くことはできるが、質問の送信はできない
  - 構成:
    - 画面の配信: `aws_cloudfront_distribution.website`
    - 画面ファイルの保存: `aws_s3_bucket.website` と、その中の `aws_s3_object.*`
    - 利用者の認証: `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`。API 側では `aws_api_gateway_authorizer.cognito` がトークンを確かめる
    - API の入口: `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_stage.prod`
    - アプリの処理: `aws_lambda_function.chat`
    - 回答の生成: Bedrock のモデルは AWS が提供するため、リソースとしては作られない。Lambda から呼び出す権限が `aws_iam_role_policy.chat_lambda_bedrock` にあたる
    - ログ: `aws_cloudwatch_log_group.chat_lambda`
  - 月額試算: 推論だけで約 2.07 ドル
    - 質問数の仮定: 利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回
    - 1 回あたりのトークン数: 入力 7、出力 430 (STEP 5 のログの値)
    - 単価 (Nova Lite、us-east-1): 100 万トークンあたり入力 0.06 ドル、出力 0.24 ドル
    - 20,000 × (7 × 0.06 + 430 × 0.24) ÷ 1,000,000 ≒ 2.07 ドル
    - 会話を続けると、それまでの会話も入力に含まれる。10 回の質問を 1 つの会話で続けると、入力は平均で約 1,974 トークンになり、月額は約 4.43 ドルになる
    - Lambda や API Gateway などの料金は含まない
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

### 実装 の記録

- 変更したところと理由：
  - model名を変更
    - 軽量モデルでの費用の変化を観察したい
- plan の差分（最後の行と、変わるリソース）：
```
$ terraform plan -out=day7.tfplan

... 一部略 ...

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  ~ update in-place

Terraform will perform the following actions:

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.

Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
```

- 変更の前後の結果（同じ質問での違い）：
  - 「What is Amazon Bedrock?」を新しい会話で 1 回ずつ質問した。どちらもコールドスタートでの結果

    | 項目 | Nova Lite | Nova Micro |
    |---|---|---|
    | 入力トークン数 | 6 | 6 |
    | 出力トークン数 | 334 | 249 |
    | 実行時間 (ms) | 4332.27 | 3270.01 |
    | 2 万回あたりの推論費 (ドル) | 1.61 | 0.70 |

  - 推論費は約 56% 減った。トークンの単価が約 42% 安いことに加えて、出力が短くなったため
  - 回答はどちらも途中で切れなかった (`stopReason` は `end_turn`)。特徴として挙げた項目は、Nova Lite が 7 個、Nova Micro が 5 個だった
  - 1 回ずつの結果なので、出力の長さと実行時間の差がモデルの違いによるものかは判断できない

```
Using model: us.amazon.nova-micro-v1:0
2026-12-07T02:19:49.597000+00:00 2026/12/07/[$LATEST]e86119d30c254b7f8823c27e95ede5f3 Bedrock response: {"output": {"message": {"content": [{"text": "Amazon Bedrock is a service provided by Amazon Web Services (AWS) that offers a foundation for building, deploying, and scaling generative AI applications. It provides a set of managed services and tools designed to simplify the development of AI models and applications, particularly in the context of large language models (LLMs) and other machine learning workloads.\n\nKey features of Amazon Bedrock include:\n\n1. **Foundation Models**: Access to a variety of pre-trained models that can be customized and fine-tuned for specific use cases.\n\n2. **Custom Model Development**: Tools and services for creating and training custom machine learning models tailored to specific business needs.\n\n3. **Infrastructure Management**: Managed infrastructure that handles the complexities of deploying, scaling, and managing AI models, allowing developers to focus on model development rather than infrastructure management.\n\n4. **Integration with AWS Services**: Seamless integration with other AWS services, such as Amazon SageMaker for model training and deployment, Amazon S3 for data storage, and Amazon Q for search and retrieval.\n\n5. **Security and Compliance**: Built-in security features and compliance with various regulatory standards to ensure data privacy and protection.\n\nAmazon Bedrock aims to provide a robust and flexible platform for developing and deploying generative AI solutions at scale."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 249, "totalTokens": 255, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T02:19:49.607000+00:00 2026/12/07/[$LATEST]e86119d30c254b7f8823c27e95ede5f3 REPORT RequestId: a0fc38f2-c721-4703-a387-8acdee1fe936	Duration: 3270.01 ms	Billed Duration: 3602 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 331.09 ms
```

- 戻し方と、戻した結果：
  - 戻し方: `terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に変更し、plan で差分を確認後 apply した
  - 戻した結果: 11:30 に同じ質問を 2 回送り、どちらもログの `Using model:` が `us.amazon.nova-lite-v1:0` になった。その後の `terraform plan` は `No changes.` だった

```
$ terraform plan -out=day7.tfplan
Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  ~ update in-place

Terraform will perform the following actions:

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.

Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"
```

### 発展1 の記録

- 接続先と、使ったモデル：
  - Gemini API の model `gemini-3.5-flash-lite` を利用した
- API の仕様（認証・リクエストとレスポンスの形）：
  - 呼び出し: `POST https://generativelanguage.googleapis.com/v1beta/models/<モデル>:generateContent`
  - 認証: API キーを `x-goog-api-key` ヘッダーで渡す。Bedrock では Lambda の実行ロールで認証するので、キーは必要なかった
  - リクエスト: 会話を `contents`、生成の設定を `generationConfig` に入れる。モデルの発言の役割は `model` なので、画面から届く `assistant` を、送るときだけ `model` に変えた
  - レスポンス: 回答は `candidates[0].content.parts[].text`、トークン数は `usageMetadata`、終わった理由は `candidates[0].finishReason` に入る
- API キーの渡し方：
  - AWS CLI で Secrets Manager に `simplechat/gemini-api-key` として保存した。Terraform を通すと、キーが state に平文で残るため
  - Terraform はシークレットの ARN だけを読み、Lambda の環境変数 `GEMINI_SECRET_ARN` に渡す。実行ロールには、このシークレットだけを読む `secretsmanager:GetSecretValue` の権限を付けた
  - Lambda は最初の呼び出しでキーを読み出し、グローバル変数に入れて使い回す
- 観測した失敗と、その原因・修正の根拠：
  - 回答が途中で切れた
    - 観測: HTTP の応答は成功したが、ログの `finishReason` が `MAX_TOKENS` だった。出力は 508 トークンだった
    - 原因: `maxOutputTokens` を、Bedrock のときの `maxTokens` と同じ 512 にしていた。Nova Lite に戻したあとも、同じ質問で出力が 512 トークンに達し、`stopReason` が `max_tokens` になることがあった。Gemini だけの問題ではなく、上限の値が原因と考えられる
    - 修正案 (未実施): `maxOutputTokens` を増やす。今のコードは本文があれば成功として扱うので、`finishReason` が `STOP` 以外のときは、途中で切れたことを画面に伝える
  - 無効な API キーで 400 が返った (AI ツールが `index.py` を手元で実行し、わざと起こした)
    - 観測: 401 や 403 ではなく、400 `INVALID_ARGUMENT` が返った。画面には 500 として返る
    - 原因: 応答の本文にある `reason` が `API_KEY_INVALID` だった。ステータスコードだけでは入力の誤りと区別できないので、エラーの本文もログに書くようにした
- 動作の結果（Lambda のログなど）：
  - 2026/12/07 10:58 に「What is Amazon Bedrock?」と質問し、回答が返った。入力は 7 トークン、Lambda の実行時間は 4516.20 ms

  ```plaintext
  $ aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \
    --filter-pattern '?"Using model" ?"Gemini response" ?REPORT ?Error'
  2026-12-07T01:58:37.798000+00:00 2026/12/07/[$LATEST]2206656d235b45788b213e6327e33cca Using model: gemini-3.5-flash-lite
  2026-12-07T01:58:42.298000+00:00 2026/12/07/[$LATEST]2206656d235b45788b213e6327e33cca Gemini response: {"candidates": [{"content": {"parts": [{"text": "**Amazon Bedrock** is a fully managed service from Amazon Web Services (AWS) that makes foundation models (FMs) from leading AI companies accessible via an API. \n\nInstead of managing your own infrastructure, dealing with complex server setups, or hosting massive AI models yourself, Bedrock allows developers to easily build and scale generative AI applications using pre-trained models from top AI creators.\n\nHere is a breakdown of the key aspects of Amazon Bedrock:\n\n### 1. Choice of Leading Foundation Models\nBedrock gives you access to a diverse range of high-performing models through a single API. Depending on your needs, you can choose models from:\n*   **Anthropic:** (Claude 3 family) Known for advanced reasoning, coding, and long-context processing.\n*   **AI21 Labs:** (Jurassic-2) Strong in text generation and multilingual capabilities.\n*   **Cohere:** (Command and Embed) Great for text generation, summarization, and search.\n*   **Meta:** (Llama 2 and 3) Popular open-weights models for various NLP tasks.\n*   **Mistral AI:** Known for high efficiency and strong performance across tasks.\n*   **Stability AI:** (Stable Diffusion) Used for generating images, art, and graphics.\n*   **Amazon:** (Amazon Titan family) AWS’s own models built specifically for text, embeddings, and multimodal tasks.\n\n### 2. Key Features and Capabilities\n*   **Serverless Experience:** You don't need to provision or manage servers. You simply call the API to start using the models.\n*   **Easy Customization (Fine-Tuning):** You can privately customize foundation models using your own company data. Bedrock securely takes your data (e.g., from an Amazon S3 bucket) and fine-tunes the model for your specific brand voice or use case without sharing your data with the model creators.\n*   **Retrieval-Augmented Generation (RAG):** Bedrock allows you to connect foundation models to your company's internal data sources and knowledge bases, allowing the AI to give accurate, context-aware answers based on your proprietary information.\n*   **Agents for Amazon Bedrock:** You can build \"agents\" that can autonomously execute multi-step tasks. For example, an agent could take a customer request, look up their order in a database, process a refund, and send a confirmation email.", "thoughtSignature": "EqQBCqEBAVjVB3syIrDah0qAWg6+J+4FZbG5DeKKN1LAv0CIieffnDF8AtkjYJM1RBl7IeP5wQhmPVKATkAriq/gMuW5eWFuiC3fMugJ5zWBak29Ih3DnZaoRsJim1w+OmSU1J7SJaFYqluT6SWrvHLEzvktt5y36DJL7nm/jtqSD4oII5FVRNxWhGUjZF723EQMFZsIzgqpAHiK/B3JvC5hJ15o9sQ="}], "role": "model"}, "finishReason": "MAX_TOKENS", "index": 0}], "usageMetadata": {"promptTokenCount": 7, "candidatesTokenCount": 508, "totalTokenCount": 515, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 7}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "0BIWa7atF7K1xdIP5_a9qQM"}
  2026-12-07T01:58:42.314000+00:00 2026/12/07/[$LATEST]2206656d235b45788b213e6327e33cca REPORT RequestId: c276c238-94e8-4a99-b820-0fd5f8d6a981Duration: 4516.20 ms	Billed Duration: 4868 ms	Memory Size: 128 MB	Max Memory Used: 91 MB	Init Duration: 351.30 ms
  ```

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - 発展1 に先に取り組んだため Gemini のリソースの更新と `lambda/index.py` の revert を行った
  - plan の最後の行: `Plan: 0 to add, 1 to change, 1 to destroy.`
  - ログ: `2026-12-07T02:11:25 Using model: us.amazon.nova-lite-v1:0`

  ```plaintext
  # aws_iam_role_policy.chat_lambda_gemini will be destroyed
    # (because aws_iam_role_policy.chat_lambda_gemini is not in configuration)
    - resource "aws_iam_role_policy" "chat_lambda_gemini" {
        - id          = "simplechat-chat-lambda-role:gemini-api-key-read" -> null
        - name        = "gemini-api-key-read" -> null
        - policy      = jsonencode(
              {
                - Statement = [
                    - {
                        - Action   = "secretsmanager:GetSecretValue"
                        - Effect   = "Allow"
                        - Resource = "arn:aws:secretsmanager:us-east-1:<ACCOUNT_ID>:secret:simplechat/gemini-api-key-CkGYyl"
                      },
                  ]
                - Version   = "2012-10-17"
              }
          ) -> null
        - role        = "simplechat-chat-lambda-role" -> null
          # (1 unchanged attribute hidden)
      }

    # aws_lambda_function.chat will be updated in-place
    ~ resource "aws_lambda_function" "chat" {
          id                             = "simplechat-chat"
        ~ last_modified                  = "2026-12-07T01:57:24.000+0000" -> (known after apply)
        ~ source_code_hash               = "7JRzlkEMb25BDob0I/8qe3pzZzVDxB/n6plATDvYsjo=" -> "i2+E1BjWjPbR/epVBL9zyipYNUwFNI/aiULW4oGIrTw="
          tags                           = {}
          # (30 unchanged attributes hidden)

        ~ environment {
            ~ variables = {
                - "GEMINI_SECRET_ARN"       = "arn:aws:secretsmanager:us-east-1:<ACCOUNT_ID>:secret:simplechat/gemini-api-key-CkGYyl" -> null
                ~ "MODEL_ID"                = "gemini-3.5-flash-lite" -> "us.amazon.nova-lite-v1:0"
                  # (1 unchanged element hidden)
              }
          }

          # (3 unchanged blocks hidden)
      }
  ```
```plaintext
$ terraform apply day7.tfplan
aws_lambda_function.chat: Modifying... [id=simplechat-chat]
aws_lambda_function.chat: Modifications complete after 7s [id=simplechat-chat]
Releasing state lock. This may take a few moments...

Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

... 後略 ...
```

  - 発展2は後日行う

## 片付け

- 片付けの状況：後で行う（予定の時期：　12/11　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
