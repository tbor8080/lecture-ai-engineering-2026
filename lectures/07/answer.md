# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： Plan: 36 to add, 0 to change, 0 to destroy.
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
- STEP 4 の `cloudfront_distribution_id`：E2W4EVYXWTNDXU
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-11-30T11:47:07.234000+00:00 2026/11/30/[$LATEST]44a92b282f874538afb8b28cfcc8166f Using model: us.amazon.nova-lite-v1:0
2026-11-30T11:47:07.997000+00:00 2026/11/30/[$LATEST]44a92b282f874538afb8b28cfcc8166f Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問があれば遠慮なく聞いてくださいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 26, "totalTokens": 28, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T11:47:08.014000+00:00 2026/11/30/[$LATEST]44a92b282f874538afb8b28cfcc8166f REPORT RequestId: 1f199053-ae51-41d3-9f39-e161f41c7246    Duration: 2680.71 ms    Billed Duration: 3037 ms        Memory Size: 128 MB     Max Memory Used: 90 MB     Init Duration: 356.00 ms
2026-11-30T11:47:13.087000+00:00 2026/11/30/[$LATEST]44a92b282f874538afb8b28cfcc8166f Using model: us.amazon.nova-lite-v1:0
2026-11-30T11:47:13.651000+00:00 2026/11/30/[$LATEST]44a92b282f874538afb8b28cfcc8166f Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今、何をして過ごしていますか？趣味や興味があることなど、ぜひ教えてください。また、何か特定の情報や質問があれば、お手伝いしますよ。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 36, "outputTokens": 47, "totalTokens": 83, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T11:47:13.653000+00:00 2026/11/30/[$LATEST]44a92b282f874538afb8b28cfcc8166f REPORT RequestId: 9df619d9-34c6-43c0-bce8-27ab09afac52    Duration: 566.75 ms     Billed Duration: 567 ms Memory Size: 128 MB     Max Memory Used: 90 MB
2026-11-30T11:47:21.619000+00:00 2026/11/30/[$LATEST]44a92b282f874538afb8b28cfcc8166f Using model: us.amazon.nova-lite-v1:0
2026-11-30T11:47:22.348000+00:00 2026/11/30/[$LATEST]44a92b282f874538afb8b28cfcc8166f Bedrock response: {"output": {"message": {"content": [{"text": "講義の演習中なんですね！頑張っています。演習で特に難しいところはありますか？それとも、特定のトピックについて質問があるでしょうか？お手伝いできることがあれば、遠慮なく聞いてくださいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 96, "outputTokens": 56, "totalTokens": 152, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T11:47:22.350000+00:00 2026/11/30/[$LATEST]44a92b282f874538afb8b28cfcc8166f REPORT RequestId: 9580b5bc-b1eb-42fe-bbe9-bd35af22275e    Duration: 731.89 ms     Billed Duration: 732 ms Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：
  1. 選択するモデルによって、Chatの処理スピードは変わると思いますが、触っていて質問に対してスムーズな返信が実現しており、体感スピードの重要性に気づきました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1
- やったこと：
  - Terraform を使って AWS 上に認証機能付き AI チャットボットの環境を構築し、ログイン後のチャット利用や未認証アクセス時の拒否（HTTP 401）を確認した。
  - `terraform state list` や CloudWatch Logs を使って構成リソースと動作ログ（トークン数・実行時間）を確認し、Bedrock の月額試算を行った。
  - `model_id` を `us.amazon.nova-micro-v1:0` に変更してモデル切り替えの差分・応答・トークン数を比較した後、`us.amazon.nova-lite-v1:0` に戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算）：
  - 動作：Simple Chat のデプロイ
  - 公開範囲：`allowed_emails` のユーザのみ
  - 構成：
    - フロントエンド／配信：`aws_s3_bucket.website`、`aws_cloudfront_distribution.website` など
    - 認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API エンドポイント：`aws_api_gateway_*`（chatbot REST API、`/chat` リソース、cognito オーソライザ、`prod` ステージ）
    - チャット処理（バックエンド）：`aws_lambda_function.chat`、`aws_iam_role.chat_lambda`（Bedrock 権限・基本実行権限）
    - ログ：`aws_cloudwatch_log_group.chat_lambda`
    - 月額試算：
      - `nova-lite` 単価：input $\frac{\$0.06}{10^6\text{ tokens}}$ / output $\frac{\$0.24}{10^6\text{ tokens}}$
      - 1回あたりのトークン数：入力 96 tokens / 出力 56 tokens
      - 1回あたりの計算：$\frac{96}{10^6} \times 0.06 + \frac{56}{10^6} \times 0.24 = 0.0000192\text{ USD/回}$
      - 月額概算（20,000回利用時）：$20,000 \times 0.0000192 = \mathbf{0.384\text{ USD/月}}$
- AI ツールを使った箇所と、自分で確かめた範囲：
  - 月額試算を Amazon の [Amazon Bedrock の料金](https://aws.amazon.com/jp/bedrock/pricing/) などを参考にし、生成 AI に計算方法を聞きながら、最終的な Bedrock の計算にたどり着いた。
  - 構成については、`terraform state list`を実行し、生成 AIに聞きながらそれぞれの構成について学んだ。
- 気づき・疑問：
  - 月額試算で、そのほかの Lambda なども同様に計算すればよいことが分かった。
  - 一つのサービスの立ち上げにさまざまなサービスが絡み合っていることが分かった。
  - Bedrockのモデル変更では、速度の差はログを確認しても差を感じないが、回答内容ではモデルサイズによって、揺らぎの大きさの違いが見て取れた。

--- 
(実装・発展1・発展2 は下の欄に書きます)
### 実装 の記録

- 演習は `us.amazon.nova-lite-v1:0` で行い、実装のためにdeploy前に `model_id`を`us.amazon.nova-micro-v1:0`へ変更してdeployし、その後、`us.amazon.nova-lite-v1:0`へ戻した。
- 変更したところと理由：
  - 変更したところ：`terraform.tfvars`の`model_id`を`us.amazon.nova-lite-v1:0` $\rightarrow$ `us.amazon.nova-micro-v1:0`に変更してdeploy
  - 理由：
    1. `aws_lambda_function.chat` のモデル変更が容易であるかを確かめたかったため。
    2. モデルの変更によって、Chat にどのような変化があるのか（主に返答の内容や速度）、それともないのかを確認したかったため。
- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 変わるリソース：
    - `aws_lambda_function.chat`（環境変数 `MODEL_ID` の変更）
    - `Changes to Outputs`:`model_id`の値変更
- 変更の前後の結果（同じ質問での違い）：
  - 「100字以内で説明してください」と制約をつけた場合、両モデルとも出力が途中で切れにくくなった一方で、Nova Micro は同じ質問に対する回答の揺れが大きい傾向が見られた。
  - 実際、ログの `outputTokens` を比較すると、Nova Lite は **165〜171トークン** とほぼ一定で安定していたのに対し、Nova Micro は **135〜325トークン** とバラつきが大きかった。
- 戻し方と、戻した結果：
  - 戻し方：`terraform.tfvars`の`model_id`を元の `us.amazon.nova-lite-v1:0` に戻し、`terraform plan` / `terraform apply` を実行した。
  - 戻した結果：`nova-lite` に戻した状態で Chat を行ったところ、体感上の待機時間の変化はなく、ログを確認してもメモリサイズ（128 MB）や`Init Duration`（約350〜370ms前後）などの基盤側の数値に大きな変化は見られなかった。
---  
### 発展1 の記録

- 接続先と、使ったモデル：接続先: `Gemini API` / モデル: `gemini-3.5-flash-lite`
- API の仕様（認証・リクエストとレスポンスの形）：
  - 方法: `curl`
  #### Request Header
  - `x-goog-api-key: <GEMINI_API_KEY>`
  - `Content-Type: application/json`
  #### Request Data
  - `{"contents":[{"role":"user","parts":[{"text":"桃太郎の話を3行で教えて"}]}]}`
  #### Response
  - 形式: `application/json`
  - `candidates[0].content.parts[0].text`: 桃から生まれた桃太郎が、犬・猿・キジを仲間にして鬼ヶ島へ行き、見事に鬼を退治して宝物を持って村へ帰りました。

- API キーの渡し方：
> AWS Secrets Manager に Gemini API キーを保存し、`lambda.tf` の `data "aws_secretsmanager_secret" "app_api_key"` で既存シークレット（`simplechat/gemini-api-key`）の ARN を参照する。
> 受け渡し方法：シークレットの ARN を Lambda の環境設定や IAM ポリシー（`secretsmanager:GetSecretValue` 等の参照権限）に紐づけ、Lambda 実行時に Secrets Manager から値を取得する。
> 理由：API キーの値を Terraform やファイルに露出させないため。また、更新時のシークレット管理で対応しやすくするため。

- 観測した失敗と、その原因・修正の根拠：主に Import Error とリクエスト／レスポンスデータの違い
  - 事象:
    1. CloudFront 経由のリクエストで `502` が発生し、Lambda ログに `Status: error`、`Error Type: Runtime.ImportModuleError` が記録され、モジュール読み込み失敗で実行が停止していた。
    2. モジュール導入・再デプロイ後も、リクエスト／レスポンスの入出力形式の違いに起因するエラーが発生した（`500` Internal Server Error の発生）。
  - 仮説/検証
    1. モジュール不足の仮説と対応: パッケージ追加と `terraform apply` による再デプロイを実施。
    2. Bedrock と Gemini の入出力・応答形式の違いへの対応: Gemini 対応向けに切り替えた処理・関数呼び出しの不整合を修正。
    3. リクエスト／レスポンス `body` の取得方法の修正: `response['body']` が文字列等の場合に `.read()` 呼び出しで失敗したため、型に応じた取得・JSON パースへ変更して正常取得を確認。

- 動作の結果（Lambda のログなど）：Lambda > Test より
```json
{
  "statusCode": 200,
  ...
}
```
- 反省点: 発展項目1では中身をGeminiへ変更したが、ログの表示文言を変更し忘れたため、ログ上はBedrock（`us.amazon.nova-lite-v1:0`）のように表示される状態になってしまった。`terraform.tfvars`の`model_id`を別方法で渡していた点も含め、実態と表示・設定管理が一致していないと確認時の誤認や手戻りの原因になることを学んだ。今後は変更に伴う表示文言や設定の更新漏れを防ぎ、実態とログが一致しているかまで確実に確認できるようにしたい。
```text
START RequestId: [RequestId] Version: $LATEST
Processing message: こんにちはTEST
Using model: `us.amazon.nova-lite-v1:0`
Calling Bedrock invoke_model API with payload: {"messages": [{"role": "user", "content": [{"text": "こんにちはTEST"}]}], "inferenceConfig": {"maxTokens": 512, "stopSequences": [], "temperature": 0.7, "topP": 0.9}}
Bedrock response: {"output": {"message": {"role": "assistant", "content": [{"text": "こんにちは！テストですね。どのようなご用件でしょうか？お手伝いできることがあれば教えてください！"}]}}}
END RequestId: [RequestId]
REPORT RequestId: [RequestId]	Duration: 886.32 ms	Billed Duration: 887 ms	Memory Size: 128 MB	Max Memory Used: 116 MB
```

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

- 片付けの状況：済 / ~~後で行う（予定の時期：　　）~~
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-`<ACCOUNT_ID>`-us-east-1 を削除しました。

