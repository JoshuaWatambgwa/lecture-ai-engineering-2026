# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E3U8E7YY3PDMYH
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
content-type: application/json
content-length: 26
date: Mon, 14 Dec 2026 02:22:46 GMT
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-12-14T02:21:53.943000+00:00 2026/12/14/[$LATEST]4c87e1075dc040f0a248d9b03e0a6160 Using model: us.amazon.nova-lite-v1:0
2026-12-14T02:21:56.256000+00:00 2026/12/14/[$LATEST]4c87e1075dc040f0a248d9b03e0a6160 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need information on a particular topic, feel free to let me know. Whether it's about science, technology, history, or something else, I'm here to help."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 52, "totalTokens": 53, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T02:21:56.261000+00:00 2026/12/14/[$LATEST]4c87e1075dc040f0a248d9b03e0a6160 REPORT RequestId: b54a47c0-a353-4442-9506-b1012b864e98    Duration: 4060.30 ms     Billed Duration: 4343 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 282.20 ms

```

- 気づき・疑問：


1. Actions (log check)

Item	Result
Time	Using model at 2026-12-14T02:21:53.943 and Bedrock response at 02:21:56.256 (Coordinated Universal Time)
Model used	us.amazon.nova-lite-v1:0 (the same as model_id in the outputs of Terraform)
Number of tokens	input 1, output 52, total 53 (usage)
Execution time	duration 4060.30 milliseconds; billed duration 4343 milliseconds; initialization 282.20 milliseconds (cold start)
Memory	92 megabytes used of 128 megabytes
Reply	A greeting ("Hello! How can I assist you today? ..."); stop reason end_turn

2. Scope of Publication

Target	Who can use it	Evidence
Screen (address of the CloudFront distribution)	Anyone who knows the address, without logging in	Static files are served publicly through CloudFront with a redirect to secure hypertext transfer
Storage bucket of the screen files	Nobody directly; only CloudFront can read it	All four public access block settings are true; access is through the origin access control
Sign-up	Not open to visitors; only the user created by the administrator can log in	allow_admin_create_user_only = true; one user, aws_cognito_user.allowed[0]
Application programming interface	The address is reachable from the internet, but POST /chat needs a login token	curl without a token returned HTTP/2 401 with x-amzn-errortype: UnauthorizedException

What cannot be done without logging in: sending a question to the chat endpoint and receiving an answer from the model. Therefore an anonymous visitor cannot cause charges for Bedrock. Only the OPTIONS method (cross-origin resource sharing check) needs no authorization, and the allowed origin is *.

3. Structure

The roles of the application and the Terraform resources that correspond to them (taken from the plan; check the names against the output of terraform state list and the table in problem.md).

Role	Resource
Storage of the screen files	aws_s3_bucket.website, aws_s3_object.index_html, aws_s3_object.frontend[...], aws_s3_object.config_js, aws_s3_bucket_public_access_block.website, aws_s3_bucket_policy.website
Delivery of the screen to the public	aws_cloudfront_distribution.website, aws_cloudfront_origin_access_control.website
Login (authentication)	aws_cognito_user_pool.chatbot, aws_cognito_user_pool_client.chatbot, aws_cognito_user.allowed[0]
Entrance of the application programming interface	aws_api_gateway_rest_api.chatbot, aws_api_gateway_resource.chat, aws_api_gateway_method.chat_post, aws_api_gateway_integration.chat_post, aws_api_gateway_authorizer.cognito, aws_api_gateway_deployment.chatbot, aws_api_gateway_stage.prod, and the OPTIONS and gateway response resources for cross-origin resource sharing
Processing of a question	aws_lambda_function.chat, aws_lambda_permission.api_gateway
Permission of the function	aws_iam_role.chat_lambda, aws_iam_role_policy.chat_lambda_bedrock, aws_iam_role_policy_attachment.chat_lambda_basic
Record of the operation (log)	aws_cloudwatch_log_group.chat_lambda
Generation of the answer	Amazon Bedrock model us.amazon.nova-lite-v1:0, called from the Lambda function (not a Terraform resource)

4. Monthly Estimate (before subtracting the free usage limits)

Assumptions:

Usage: 100 users x 10 questions per day x 20 days = 20,000 questions per month.
Tokens per question: input 1 and output 52, taken from the log of Step 5 (a longer conversation would increase the input tokens).
Unit price of the model (on-demand): $0.06 per 1,000,000 input tokens and $0.24 per 1,000,000 output tokens, taken from a price list compiled by a third party (dated December 9, 2026); confirm it on the Amazon Bedrock pricing page.

Monthly inference: 20,000 x (1 x $0.06 / 1,000,000 + 52 x $0.24 / 1,000,000) = 20,000 x $0.00001254 = $0.2508.

Other services:

Service	Calculation	Amount
Lambda	4.343 seconds x 0.125 gigabytes = 0.542875 gigabyte-seconds per question; x 20,000 = 10,857.5 gigabyte-seconds x $0.0000166667 = $0.181; requests 20,000 x $0.20 / 1,000,000 = $0.004 (x86 assumed)	$0.185
API Gateway (REST)	20,000 calls x $3.50 / 1,000,000 (if the OPTIONS calls are also counted, this doubles)	$0.07
CloudFront	Assumed one visit per user per day (2,000 visits) x 4 files = 8,000 requests x $0.0100 / 10,000; data transfer not measured and not included	$0.008
S3	A few small files, and at most 8,000 read requests x $0.0004 / 1,000	less than $0.01
CloudWatch Logs	Assumed 1 kilobyte per question x 20,000 = about 0.02 gigabytes x $0.50 per gigabyte	$0.01

Total: about $0.53 per month ($0.25 for inference and about $0.28 for the other services). Amazon Cognito is not included because it is not in the list of this task.

Conditions of the free usage limits (checked separately and not subtracted above):

Lambda: 1,000,000 requests and 400,000 gigabyte-seconds per month, with no expiry.
API Gateway: 1,000,000 REST calls per month, for new customers for up to 12 months.
CloudFront: 1 terabyte of data transfer and 10,000,000 requests per month.
CloudWatch Logs: 5 gigabytes of ingestion per month.
Bedrock inference: no free usage limit was found.


Observations

Inference is the largest cost ($0.2508 of about $0.53). Lambda is second because each question takes about 4 seconds, and the function is billed while it waits for the model.
The free usage limits would cover most services at this volume, so the real bill would be mostly Bedrock inference.
The rejected request still carried access-control-allow-origin: *, so a browser can read the error.

Questions

How quickly do the input tokens and the cost grow as a conversation continues and earlier messages are sent again?
Should the allowed origin * be restricted to the address of the CloudFront distribution, and what would change in the Terraform configuration?