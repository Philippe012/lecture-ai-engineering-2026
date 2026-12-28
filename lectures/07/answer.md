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

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2G936BDYS6DNI`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/1.1 401 Unauthorized`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-28T13:57:36 Using model: us.amazon.nova-lite-v1:0
2026-12-28T13:57:37 Bedrock response: {... "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 262, "totalTokens": 267, ...}}
2026-12-28T13:57:37 REPORT RequestId: fa243b18-d6fd-4d37-80a7-8906e883b89b Duration: 1507.48 ms Billed Duration: 1508 ms Memory Size: 128 MB Max Memory Used: 91 MB
```

  This is the question sent through the web page after signing in, with the answer text shortened. It was sent after 発展2 part 2-1, when the live alias pointed to version 1 (the original app).

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 (Basic), 実装 (Implementation), 発展1 and 発展2 part 2-1 are done. 発展2 part 2-2 was started but not completed: it stopped at the first approval.
- やったこと：Deployed the app with Terraform, checked the public page, the 401 before login and the logs, then changed one line of the Lambda, compared the results and restored it. Next, switched the app to the Gemini API and back, and practised a canary release, switch and rollback with a Lambda alias. 発展2 part 2-1 was done before 発展1, because the Gemini key was not ready yet.
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - Operation: at 2026-12-28 13:42 UTC, `us.amazon.nova-lite-v1:0` answered "What is cloud computing?" three times in direct Lambda tests: 5 input tokens each, 261 / 213 / 223 output tokens, 4,141 ms (cold start) / 1,133 ms / 1,623 ms. At 13:57 UTC, I signed in to the web page and asked the same question: 5 input and 262 output tokens, 1,508 ms. My own account's Bedrock was used, not the shared role.
  - Access: anyone with the URL can load the page, but only the address in `allowed_emails` can sign in. Self sign-up is disabled (`AllowAdminCreateUserOnly` is `true`). Without a login token the chat API returns 401, and the Lambda is not called.
  - Structure: page delivery is `aws_cloudfront_distribution.website`, page files are `aws_s3_bucket.website`, login is `aws_cognito_user_pool.chatbot`, the API is `aws_api_gateway_rest_api.chatbot`, processing is `aws_lambda_function.chat`, logs are `aws_cloudwatch_log_group.chat_lambda`. Bedrock is called through the permission in `aws_iam_role_policy.chat_lambda_bedrock`.
  - Monthly estimate (inference only): 20,000 questions (100 users x 10 a day x 20 days), 5 input and 232 output tokens each. Nova Lite in us-east-1 costs $0.06 / $0.24 per 1M input / output tokens (AWS Pricing API, 2026-12-28). 20,000 x (5 x 0.06 + 232 x 0.24) / 1,000,000 = about $1.12 a month. Longer questions and conversation history would raise this. Lambda, API Gateway, CloudFront, S3 and logs are not included.
- AI ツールを使った箇所と、自分で確かめた範囲：An AI coding tool set up the tools, ran the Terraform and AWS commands, made the code changes, ran the tests, did 発展1, carried out 発展2 part 2-1 (setting the criteria, canary, switch and rollback) and drafted this file. The assignment asks students to do 2-1 themselves, but I asked the AI to do it. I logged in to AWS, approved the deployment, signed in to the app and tested it with a question, and saved the Gemini key in Secrets Manager.
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：Added one line to the request in `simplechat/lambda/index.py`: `"system": [{"text": "Answer in at most two short sentences."}]`. Output tokens cost four times as much as input tokens, so shorter answers should lower the cost and the waiting time.
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` Only `aws_lambda_function.chat` was updated in place (`source_code_hash`, and `last_modified` with it).
- 変更の前後の結果（同じ質問での違い）：asked "What is cloud computing?" three times each.

  | | Input tokens | Output tokens | Duration, cold start | Duration, 2nd / 3rd call |
  |---|---|---|---|---|
  | Before | 5 | 261 / 213 / 223 | 4,141 ms | 1,133 / 1,623 ms |
  | After | 13 | 13 / 16 / 16 | 2,542 ms | 457 / 717 ms |

  The answers became one sentence and lost detail, for example: "Cloud computing is the on-demand delivery of IT resources over the Internet." Three calls each is a small sample.
- 戻し方と、戻した結果：Reverted the commit with `git revert`, then ran plan (`Plan: 0 to add, 1 to change, 0 to destroy.`) and apply. `source_code_hash` returned to its original value, the long answers came back (162 / 263 / 368 output tokens), and a new `terraform plan` showed `No changes.`

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API, `gemini-3.5-flash-lite`
- API の仕様（認証・リクエストとレスポンスの形）：
  - Authentication: the `x-goog-api-key` header, instead of the Lambda's IAM role.
  - Request: `contents` with `parts`, and the role `model` instead of `assistant`. Settings go in `generationConfig` (`maxOutputTokens`, `temperature`, `topP`). The web page still uses `assistant`; the Lambda converts it only when calling Gemini.
  - Response: the answer is in `candidates[0].content.parts[].text`, the token counts in `usageMetadata`, and the reason for stopping in `finishReason`.
  - The call uses `urllib.request` from the standard library, so no extra package is uploaded.
- API キーの渡し方：Saved in Secrets Manager with the AWS CLI, so it is not in Git or the Terraform state. The Lambda receives only the secret's ARN, and its role was allowed `secretsmanager:GetSecretValue` on that one secret. The plan was `Plan: 1 to add, 1 to change, 0 to destroy.` The Lambda reads the key once and keeps it in memory.
- 観測した失敗と、その原因・修正の根拠：
  - HTTP 503 (`UNAVAILABLE`, "This model is currently experiencing high demand"): this happened on the first request from the Lambda, and the app returned 500. The cause was temporary load on Gemini, and the next request worked. I added one retry after 1 second, for 503 only, with a 12-second timeout per attempt, so that two attempts stay within API Gateway's 29-second limit. A local test with a fake server confirmed the retry. The later live calls had no 503, so the retry has not been seen working on AWS.
  - `finishReason: MAX_TOKENS`: all 5 answers to "What is cloud computing?" were cut off, because Gemini wrote longer answers than Nova Lite under the same limit of 512. This was not fixed. A higher limit or a request for shorter answers would be needed. Two of the five answers also reported more than 512 tokens (712 and 777), and I do not know why.
  - HTTP 400 (`API key not valid`): found by sending a wrong key on purpose. Gemini returns 400 for this, not 401 or 403.
  - `AccessDeniedException`: the Student role can create a secret but cannot read its value. The first real request was therefore sent from the Lambda, not with `curl`.
- 動作の結果（Lambda のログなど）：the same question worked in 3 direct tests and 2 calls through the live alias, taking 3.7 to 7.8 seconds. A follow-up question also worked: Gemini remembered the number 42 from the conversation history. These were Lambda calls, not tests through the web page.

  ```text
  2026-12-28T14:07:14 [4] Using model: gemini-3.5-flash-lite
  2026-12-28T14:07:20 [4] Gemini response: {... "finishReason": "MAX_TOKENS", "usageMetadata": {"promptTokenCount": 6, "candidatesTokenCount": 712, ...}}
  2026-12-28T14:07:20 [4] REPORT RequestId: b586390e-389c-49c8-adec-524e2a00637a Duration: 5595.41 ms
  ```
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`Plan: 0 to add, 2 to change, 1 to destroy.` The one deletion is the permission to read the Gemini key. The second change is the live alias going back to version 1, because the alias already existed. After the apply, the log showed `Using model: us.amazon.nova-lite-v1:0`, and `terraform plan` showed `No changes.`

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - Switch only if all are true: 0 errors on Green, Green's median duration (without cold starts) is at most 2 times Blue's, and every Green answer is a complete, relevant reply (`stopReason` is `end_turn`).
  - Roll back if any of them fails.
  - If Green has fewer than 3 calls without a cold start, call the alias 30 more times before deciding.
- 2-1 Green の変更：`model_id` from `us.amazon.nova-lite-v1:0` to `us.amazon.nova-micro-v1:0`, which costs less per token. Nothing else changes.
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - Alias setup: `Plan: 3 to add, 3 to change, 2 to destroy.`
  - Canary (10%): `Plan: 0 to add, 2 to change, 0 to destroy.`
  - Switch: `Plan: 0 to add, 1 to change, 0 to destroy.` (`function_version = "1" -> "2"`)
  - Rollback: `Plan: 0 to add, 1 to change, 0 to destroy.` (`function_version = "2" -> "1"`)
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：the alias was called with "Hello", 30 calls at a time. Durations are medians without cold starts.

  | Round | Version | Model | Calls | Cold starts | Errors | Median duration | Average output tokens |
  |---|---|---|---|---|---|---|---|
  | 1 | 1 (Blue) | nova-lite | 27 | 3 | 0 | 504 ms | 58.0 |
  | 1 | 2 (Green) | nova-micro | 3 | 1 | 0 | 345 ms | 46.7 |
  | 2 | 1 (Blue) | nova-lite | 26 | 0 | 0 | 563 ms | 80.7 |
  | 2 | 2 (Green) | nova-micro | 4 | 1 | 0 | 367 ms | 31.8 |

  After round 1, Green had only 2 calls without a cold start, below the minimum of 3, so round 2 was run. Every call ended with `stopReason: end_turn`.
- 2-1 切り替えたか、切り戻したか、その理由：Switched, because Green met all the criteria. After the switch, 10 of 10 calls ran on version 2. The rollback was then done as the exercise requires, not because of a fault: 10 of 10 calls ran on version 1 again. "Hello" is a very easy test, so it does not show whether nova-micro is good enough for hard questions.
- 2-1 切り戻しにかかった時間：42.6 seconds for plan and apply with Terraform. Changing the alias directly with the AWS CLI took 1.4 seconds.
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：After `aws lambda update-alias` set the alias to version 2, the plan showed `function_version = "2" -> "1"`. AWS was brought back in line with the code (version 1), because version 1 was the recorded decision and the CLI change was only a test. In a real emergency, the CLI change would be the intended state, so `stable_version` should be updated to match it. Otherwise the next apply would undo the emergency fix.
- 2-2 使った AI と、指示（貼り付け）：Claude Code. I did not paste the example instructions from the assignment. I asked it to do the homework at the advanced level, and it followed the approval points in `problem.md`.
- 2-2 ① デプロイの報告と、自分の判断：The AI proposed a Green with `maxTokens` cut from 512 to 48, to see whether the checks would catch cut-off answers. It reported the correct account, `Plan: 0 to add, 2 to change, 0 to destroy.` (the Lambda and the live alias), and no deletions or replacements. I did not approve it, so it was not applied and the change was removed.
- 2-2 ② カナリアの状況の報告と、自分の判断：Not done, because ① was not approved.
- 2-2 ③ 切り替えの報告と、自分の判断：Not done, because ① was not approved.
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：No comparison is possible, because the AI also ran 2-1. In 2-2, it stopped at the approval point and did not apply the plan.

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：after submitting this homework）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
