# Lecture 07 answers

## Exercise

<!-- Leave unfinished steps blank. Omit account IDs, emails, tokens, passwords and public app URLs. The STS ARN includes your email. Copy plan excerpts using the redacted command from STEP 3 item 5. -->

Paste the filtered plan from STEP 3 item 5.

- STEP 3 final plan line: `Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 block from `# aws_lambda_function.chat will be created` through the closing brace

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
      + source_code_hash               = "yr8KS91rKOG5qhpSU52R/WVXcLel5qjRTdAml51NOro="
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

- STEP 4 final apply line: `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 `cloudfront_distribution_id`: `E2WAFKKPTI3KY0`
- STEP 5 unauthenticated API result (first curl line): `HTTP/2 401`
- STEP 5 Lambda logs (filtered using the command in the exercise)

```text
2026-12-21T00:53:17.320000+00:00 2026/12/21/[$LATEST]06f607077e37435498ea54ff50419149 Using model: us.amazon.nova-lite-v1:0
2026-12-21T00:53:18.170000+00:00 2026/12/21/[$LATEST]06f607077e37435498ea54ff50419149 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need information on a particular topic, feel free to ask. Whether it's about science, technology, history, or something else, I'm here to help. If you're looking for advice or have a specific problem to solve, I can offer guidance based on the information you provide. Let's get started!"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 82, "totalTokens": 83, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-21T00:53:18.181000+00:00 2026/12/21/[$LATEST]06f607077e37435498ea54ff50419149 REPORT RequestId: 29b3cf59-d105-48bc-99e7-cc33c485de2c      Duration: 2747.11 ms    Billed Duration: 3115 ms        Memory Size: 128 MB  Max Memory Used: 91 MB  Init Duration: 367.36 ms
2026-12-21T00:53:54.420000+00:00 2026/12/21/[$LATEST]06f607077e37435498ea54ff50419149 Using model: us.amazon.nova-lite-v1:0
2026-12-21T00:53:55.396000+00:00 2026/12/21/[$LATEST]06f607077e37435498ea54ff50419149 Bedrock response: {"output": {"message": {"content": [{"text": "Infrastructure as Code (IaC) is the practice of managing and provisioning computing infrastructure through machine-readable scripts or definition files rather than through physical hardware configuration or interactive configuration tools. IaC enables versioning, automation, and consistency in deploying and managing IT environments, facilitating rapid scaling and easier recovery from failures."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 95, "outputTokens": 64, "totalTokens": 159, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-21T00:53:55.400000+00:00 2026/12/21/[$LATEST]06f607077e37435498ea54ff50419149 REPORT RequestId: dbf0ef99-9672-4805-b522-7fd41ed7c897      Duration: 980.19 ms     Billed Duration: 981 ms Memory Size: 128 MB  Max Memory Used: 91 MB
```

- Observations and questions:
  - **Stopping mistakes before creating AWS resources:** On my first try with `terraform plan`, I forgot to change the `example.com` email in `terraform.tfvars`. Terraform showed 35 resources and stopped with an error before saving a plan, so nothing was created on AWS. That was really helpful for a beginner like me. Also, saving the plan to `day7.tfplan` made me feel safer because STEP 4 only created the 36 resources I checked.
  - **My AWS login expired:** When I opened a new terminal, I got a `StatusCode: 400` error because my AWS SSO login expired. I ran `aws sso login` again and it worked. Now I understand why temporary logins are safer than keeping a permanent password or key on my computer.
  - **Blocking people who are not logged in:** When I ran `curl` without logging in, API Gateway returned `HTTP/2 401`. Later, I checked the CloudWatch Logs and `"hello"` was not there at all. That means Lambda never ran and I did not pay anything for that test.
  - **First message vs. second message:** My first message (`"Hi"`) took `2747.11 ms` (plus `367.36 ms` to start up). My second message (36 seconds later) took only `980.19 ms`, which is almost 3 times faster because Lambda was already awake. I also noticed `inputTokens` jumped from `1` to `95` because the app sends the old message and answer again in `conversationHistory`.
  - **Questions:**
    1. Why did my first `"Hi"` message count as only `1` input token in `usage`, even though `index.py` sends a bigger JSON object with words like `"role": "user"`? Does the AI model ignore the JSON format when it counts tokens?
    2. How many minutes does Lambda stay "warm" when nobody sends a message, before it turns off and has to do the slower `Init Duration` startup again?

## Homework

<!-- Proceed in order and submit what you complete. -->

- Progress (Basic / Implementation / Advanced 1 / Advanced 2): `Basic`
- Work performed:
  - I logged in to my AWS account with `aws configure sso --use-device-code` (using the `lecture-practical-ai-engineering` profile) and tested that `us.amazon.nova-lite-v1:0` works on Bedrock in `us-east-1`.
  - I ran `simplechat/scripts/setup-state-bucket.sh` to make a private S3 bucket for Terraform state, and I built the React frontend with `npm ci && npm run build`.
  - I copied `terraform.tfvars.example` to `terraform.tfvars` (ignored by Git), put in my AWS account ID and my email, checked the redacted `day7.tfplan` (`36 to add, 0 to change, 0 to destroy`), and deployed everything with `terraform apply day7.tfplan`.
  - I tested calling the API without login (`HTTP/2 401`), opened the CloudFront URL in my browser, changed my temporary password, sent two short chat messages, read the CloudWatch Logs, ran `terraform state list`, and tried to estimate the monthly cost.
- Basic results (operation, access, architecture and monthly estimate):
  - **1. Operation (from STEP 5 logs and `terraform output model_id`):**
    - Model used: `us.amazon.nova-lite-v1:0`. It ran on my own AWS account (I did not see any `Switching to the shared Bedrock role` message in the logs).
    - **1st message (`2026-12-21` at `00:53:17.320 UTC`, RequestId `29b3cf59-d105-48bc-99e7-cc33c485de2c`, first cold start):** `1` input token, `82` output tokens (`83` total), `stopReason: "end_turn"`. Run time: `2747.11 ms`, startup (`Init Duration`): `367.36 ms`, billed time: `3115 ms`. Memory used: `91 MB` out of `128 MB`.
    - **2nd message (`2026-12-21` at `00:53:54.420 UTC`, RequestId `dbf0ef99-9672-4805-b522-7fd41ed7c897`, warm run):** `95` input tokens, `64` output tokens (`159` total), `stopReason: "end_turn"`. Run time: `980.19 ms`, billed time: `981 ms`. Memory used: `91 MB` out of `128 MB`.
    - When I called `POST /chat` with `curl` and no login, API Gateway returned `HTTP/2 401` and Lambda did not run.
  - **2. Access:**
    - **Who can see the page:** Anyone who has the HTTPS CloudFront link can open the login screen and download the frontend files (`index.html`, JS, CSS, and `config.js`, which only has public IDs and no passwords or API keys). Nobody can open the S3 bucket directly because public access is blocked, and only CloudFront is allowed to read it.
    - **Who can sign up:** Nobody. There is no sign-up button because `allow_admin_create_user_only = true` in `cognito.tf`. Only emails in `allowed_emails` are created by Terraform and receive a temporary password (valid for 7 days). Also, `prevent_user_existence_errors = "ENABLED"` stops someone from checking which emails have an account.
    - **Who can call the API and what needs login:** `OPTIONS /` and `OPTIONS /chat` do not need login (`authorization = "NONE"`), because browsers send those automatically for CORS checks. `POST /chat` needs a Cognito login token in the `Authorization` header. API Gateway checks that token before calling Lambda.
  - **3. Architecture (`terraform state list`: `36` managed resources + `8` `data.*` items + `1` separate S3 state bucket):**

| Role | Service | Managed Resources (`36`) | Data Sources (`8`) / Separate Bucket |
|---|---|---:|---|
| **CDN (webpage delivery)** | CloudFront (`frontend_hosting.tf`) | `2` (`aws_cloudfront_distribution.website`, `aws_cloudfront_origin_access_control.website`) | `2` (`aws_cloudfront_cache_policy.caching_optimized`, `aws_cloudfront_response_headers_policy.security_headers`) |
| **Static hosting & security** | S3 (`frontend_hosting.tf`) | `4` (`aws_s3_bucket.website`, `aws_s3_bucket_cors_configuration.website`, `aws_s3_bucket_policy.website`, `aws_s3_bucket_public_access_block.website`) | `1` (`aws_iam_policy_document.website_bucket`) |
| **Frontend files** | S3 objects (`frontend_upload.tf`) | `4` (`aws_s3_object.index_html`, `config_js`, `frontend["assets/index-CcxwEGk7.css"]`, `frontend["assets/index-DXK_Cz3P.js"]`) | — |
| **Login** | Cognito (`cognito.tf`) | `3` (`aws_cognito_user_pool.chatbot`, `aws_cognito_user_pool_client.chatbot`, `aws_cognito_user.allowed[0]`) | — |
| **API entry & CORS** | API Gateway (`api_gateway.tf`) | `18` (`rest_api`, `resource.chat`, `authorizer.cognito`, `deployment`, `stage.prod`, `gateway_response.cors` ×2, `method.chat_post`, `integration.chat_post`, `method.options` ×2, `integration.options` ×2, `method_response.options` ×2, `integration_response.options` ×2, `aws_lambda_permission.api_gateway`) | — |
| **Backend & AI model** | Lambda + IAM (`lambda.tf`) + Bedrock | `4` (`aws_lambda_function.chat`, `aws_iam_role.chat_lambda`, `aws_iam_role_policy.chat_lambda_bedrock`, `aws_iam_role_policy_attachment.chat_lambda_basic`) | `3` (`archive_file.chat_lambda`, `aws_iam_policy_document.lambda_assume_role`, `aws_iam_policy_document.chat_lambda_bedrock`) |
| **Logs** | CloudWatch Logs (`lambda.tf`) | `1` (`aws_cloudwatch_log_group.chat_lambda`, kept for 7 days) | — |
| **Account info & Terraform state** | STS/Region (`providers.tf`) + S3 backend | `0` (made by the script before Terraform) | `2` (`aws_caller_identity.current`, `aws_region.current`) + `1` separate S3 state bucket (versioned, encrypted, HTTPS only, `use_lockfile = true`) |

  - **4. Monthly cost estimate (`100 users × 10 questions/day × 20 days = 20,000 calls/month`, `us-east-1` prices before Free Tier):**
    - **Bedrock (`us.amazon.nova-lite-v1:0`: `$0.06` per 1M input tokens, `$0.24` per 1M output tokens):**

| Case | Input Tokens / Call | Output Tokens / Call | Input Cost / Month | Output Cost / Month | Bedrock Total |
|---|---:|---:|---:|---:|---:|
| **Case A: Like my 2nd message (short, single question)** | `95` | `64` | `1.9M × $0.06 = $0.114` | `1.28M × $0.24 = $0.307` | **`$0.42`** |
| **Case B: 10-question chat (old messages are sent again)** | `~400` avg | `73` avg | `~8.0M × $0.06 = $0.48` | `1.46M × $0.24 = $0.35` | **`$0.83`** |

    - *Why Case B is higher:* Each time a user asks a new question in the same chat, `index.py` sends the old messages too (up to `MAX_HISTORY_MESSAGES = 20`). In my two messages, the outputs were `82` and `64` tokens (average `73`), so in a 10-question chat the input grows every turn and averages around `400` input tokens per call.
    - **Other AWS services (before Free Tier, for 20,000 calls/month):**
      - API Gateway REST: `20,000 × $3.50 / 1M` = **`$0.07`** (maybe up to `$0.14` with `OPTIONS` checks)
      - Lambda (`128 MB`): about **`$0.05`** (`$0.004` for 20,000 calls + about `$0.05` for running time)
      - CloudFront: about **`$0.05`** (for about `2,000` page loads of `251 kB`, around `0.5 GB` total + HTTPS requests)
      - CloudWatch Logs (7 days): about **`$0.02`** (for about `40 MB` of logs)
      - S3 (website + state bucket): **`< $0.01`**
      - Cognito (`100` users): **`$0.00`** (under the 10,000 free monthly users)
      - **Other AWS services subtotal:** about `$0.20–$0.27 / month`
      - **Total before Free Tier:** about **`$0.62 to $1.10 / month`** (for Case A to Case B)
- Where you used AI and what you verified yourself:
  - **Where I used AI:** I used ChatGPT like a teacher to explain Lecture 7 terms that were new to me, help me understand how to count the `terraform state list` resources and estimate the monthly cost, and help me make my English clearer in `lectures/07/answer.md`.
  - **What I checked myself:** I did the AWS SSO login myself, edited `terraform.tfvars`, saw and fixed the `example.com` error, checked `day7.tfplan` before applying, ran `terraform apply day7.tfplan`, tested `curl` without login (`HTTP/2 401`), logged in through the CloudFront link and chatted with the app, checked the CloudWatch Logs, and ran `terraform state list` and `terraform output model_id`.
- Observations and questions:
  - **What surprised me:** I was surprised that this whole app costs only around `$1/month` for 20,000 short questions (and almost `$0` when nobody uses it). Before this lecture, I thought putting an AI app on AWS would always be expensive. At the same time, Lecture 7 showed that picking a big model (like Claude Opus instead of Nova Lite) or forgetting login could make the bill much bigger—almost 100 times more!
  - **Questions:**
    1. In the lecture, I learned that AWS budget alerts only send an email later and do not stop the app automatically. As a student, is there a simple setting in AWS to automatically stop Lambda or Bedrock if my bill reaches `$5`, so I cannot get a huge bill by mistake?
    2. Because `index.py` sends old messages (`conversationHistory`) back to the model every time, long chats use more and more input tokens. How do popular chat apps remember a long conversation without sending every old word again on every new message?

### Implementation

- Change and reason
- Plan differences (final line and changed resources)
- Before/after results for the same question
- Rollback procedure and result

### Advanced 1

- Provider and model
- API details (authentication and request/response format)
- How the API key was provided (omit the key)
- Observed failure and evidence for its cause and fix
- Results (for example Lambda logs)
- Restoration before Advanced 2 (final plan line and `Using model:`)

### Advanced 2

<!-- Redact IDs and emails. Use the redacted STEP 3 command for plan excerpts. -->

- 2-1 criteria set before Green
- 2-1 Green change
- 2-1 final plan lines for alias, canary, switch and rollback
- 2-1 canary counts by version and observed differences
- 2-1 switch or rollback decision and reason
- 2-1 rollback time
- 2-1 drift after changing the alias outside Terraform and how you reconciled it
- 2-2 AI used and prompt
- 2-2 deployment report and decision
- 2-2 canary report and decision
- 2-2 switch report and decision
- 2-2 AI mistakes or rule violations and differences from 2-1

## Cleanup

<!-- Complete and push when done with AWS. If continuing beyond the deadline, record the planned cleanup date and update this section afterward. -->

- Cleanup status (done / scheduled, with date): `scheduled (2026-12-23)`, I am keeping the AWS app running for now so I can try the Implementation and Advanced homework next. I will clean up and update this section after I finish.
- Final `terraform destroy` line
- Final state bucket deletion line (redact the account ID)
