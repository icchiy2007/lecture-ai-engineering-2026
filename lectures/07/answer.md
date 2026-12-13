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
- STEP 4 の `cloudfront_distribution_id`：E8CBVSSSR7LPH
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T07:50:46.815000+00:00 2026/12/07/[$LATEST]f511e50428b542f2b2c514698e560f02 Using model: us.amazon.nova-lite-v1:0
2026-12-07T07:50:48.424000+00:00 2026/12/07/[$LATEST]f511e50428b542f2b2c514698e560f02 Bedrock response: {"output": {"message": {"content": [{"text": "兵庫県県の県庁所在地は、神戸市です。神戸市は兵庫県の南東部に位置し、瀬戸内海に面した港湾都市として知られています。兵庫県では最大の人口を抱え、県内最大の都市です。県庁所在地としての神戸市には、兵庫県庁をはじめとする多くの行政機関が置かれ、県政の中心地となっています。また、神戸市は歴史的にも重要な都市で、幕末の開港地の一つであり、近代以降は工業都市としても発展しました。また、食文化でも有名で、神戸牛やバターサンドなどの名物料理も多数存在しています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 158, "totalTokens": 169, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T07:50:48.435000+00:00 2026/12/07/[$LATEST]f511e50428b542f2b2c514698e560f02 REPORT RequestId: ac85f641-eb9e-410c-8e9c-7edc453d6896    Duration: 3391.38 ms    Billed Duration: 3735 ms   Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 343.26 ms
```

- 気づき・疑問：
  - 気づき
    - `aws configure sso` で、長期のアクセスキーを保存せずに、ログインのたびに一時的な認証情報で操作できた。Codespaces ではブラウザを開けないため、デバイスコード（ブラウザでコードを照合して許可する方式）でログインした
    - plan を `-out` でファイルに保存し、そのファイルを apply に渡すと、確認なしで「読んだ内容だけ」が適用される。plan を読むことが、適用前の最後の確認になっている
    - plan はすべて作成（36 to add）で、削除・置き換えがないことを確かめた。Lambda の権限は Bedrock の呼び出し 2 つと共有ロールの AssumeRole だけだったが、Bedrock の対象が `*` なので、使うモデルに絞れば権限をさらに小さくできる
    - ログインせずに API を呼ぶと 401 が返り、Lambda のログには出なかった。認証は API Gateway（Cognito のオーソライザー）の段階で止まっている
    - ログの usage は入力 11 トークン、出力 158 トークンで、出力のほうがずっと多かった。月額の試算では、出力の単価と回答の長さが効きそう
    - 最初の呼び出しには Init Duration（343 ms）があり、コールドスタートを確認できた。Billed Duration（3735 ms）は Duration と Init Duration の合計になっていた
    - 回答に「兵庫県県」の重複や、名物料理として怪しい記述（バターサンド）があった。軽いモデル（Nova Lite）では、回答の正確さに注意が必要
    - アカウント ID やメールアドレスは、plan の画面の表示や terraform output、スクリーンショットに出やすく、伏せる作業に思った以上に気を使った
  - 疑問
    - Bedrock の権限の対象を `*` から絞るとき、推論プロファイル（`us.` で始まるモデル ID）の場合は、どの ARN を書けばよいか
    - ログインで `Incorrect username or password.` が出たとき、登録されていないアドレスでも同じ表示になるため、原因の切り分けが難しい。運用ではどう調べるのがよいか



## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
  - Codespace を再開し、`aws sso login` でログインし直してから `terraform plan` を実行し、`No changes.`（コード・state・実物が一致）を確かめた
  - `terraform state list` で管理しているリソースの一覧を表示し、役割ごとに分けた（構成）
  - 公開範囲を確かめた：S3 のバケットへの直接アクセス（403）と CloudFront 経由（200）、API での直接のサインアップ（NotAuthorizedException で拒否）
  - 画面から同じ会話で 3 問質問し、Lambda のログで入力・出力のトークン数と実行時間を確かめた
  - Bedrock の料金ページで Nova Lite の単価を調べ、推論の月額を試算した　
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作（2026-12-07 16:50（日本時間）に、画面から「兵庫県の県庁所在地は？」と質問した。STEP 5 の Lambda のログで確認）
    - 使ったモデル：us.amazon.nova-lite-v1:0（ログの Using model: の行）
    - トークン数：入力 11、出力 158、合計 169（Bedrock response の usage）。stopReason は end_turn で、長さの上限で切れずに回答を終えた
    - 実行時間：Duration 3391 ms、Billed Duration 3735 ms、Init Duration 343 ms（関数の最初の呼び出しで、コールドスタートだった）。メモリは 128 MB 中 90 MB を使用
    - 回答：神戸市と答えたが、「兵庫県県」の重複や、名物の記述に不正確な点があった
    - 追加の計測（2026-12-13 14:48、同じ会話で 3 問）：1 問目は Init Duration 379 ms のコールドスタートで 3102 ms、2 問目は起動済みで 1018 ms、3 問目は回答が 326 トークンと長く 2855 ms。2 問目の「人口は全国第 5 位」は誤り（実際は第 7 位）   
  - 公開範囲
    - 画面の URL（CloudFront）：URL を知っていれば誰でも開けるが、見えるのはログイン画面まで。画面が読み込む config.js の API の URL と Cognito の ID も見えるが、ログインに必要な値で秘密ではない。S3 のバケットを直接開くと 403 で、CloudFront 経由（200）でしか読めない
    - API（POST /chat）：Cognito でログインした利用者の ID トークンが必要。ログインせずに呼ぶと API Gateway が 401 を返し、Lambda は呼ばれない（STEP 5 の curl とログで確認）
    - サインアップ：誰もできない。画面に Create Account のタブがなく、API で直接サインアップしても NotAuthorizedException で拒否された。ログインできるのは terraform.tfvars の allowed_emails に書いた自分のアドレスだけ
    - ログインしないとできないこと：質問を送って回答を受け取ること。Lambda と Bedrock は、API Gateway からの呼び出しと、AWS の権限を持つ自分（CLI）からしか使えない  
  - 構成（`terraform state list` で表示した 36 リソースを役割ごとに分けた。`data.` で始まる 8 件は読み取り用で、作ったものではない）
    - 画面の配信（CloudFront、2）：`aws_cloudfront_distribution.website`（公開 URL。HTTPS へのリダイレクト、キャッシュ、セキュリティヘッダー）、`aws_cloudfront_origin_access_control.website`（CloudFront から S3 へ署名付きで読みに行く設定）
    - 画面ファイルの保存（S3、8）：`aws_s3_bucket.website`、`aws_s3_bucket_public_access_block.website`（一般公開の禁止）、`aws_s3_bucket_policy.website`（この CloudFront からの読み取りだけを許可）、`aws_s3_bucket_cors_configuration.website`、画面ファイル 4 つ（`aws_s3_object.index_html`・`frontend` の css と js・`config_js`）。`config.js` は API の URL と Cognito の ID を画面に渡す
    - 利用者の認証（Cognito、3）：`aws_cognito_user_pool.chatbot`（サインアップ不可、パスワードのルール、招待メール）、`aws_cognito_user_pool_client.chatbot`（画面からログインするためのクライアント）、`aws_cognito_user.allowed[0]`（`allowed_emails` のユーザー）
    - API の入口（API Gateway、17）：`rest_api.chatbot`（本体）、`resource.chat`（/chat）、`method.chat_post` と `integration.chat_post`（POST /chat を Lambda に渡す）、`authorizer.cognito`（Cognito のトークンを確かめる）、`options` の 8 件（CORS のプリフライト）、`gateway_response.cors` の 2 件（エラーにも CORS ヘッダーを付ける）、`deployment.chatbot` と `stage.prod`（公開）
    - アプリの処理（Lambda、4）：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`（API Gateway から呼ぶ許可）、`aws_iam_role.chat_lambda`（実行ロール）、`aws_iam_role_policy_attachment.chat_lambda_basic`（ログを書く権限）
    - 回答の生成（Bedrock、1）：`aws_iam_role_policy.chat_lambda_bedrock`（呼び出す権限）。モデルは AWS が用意したものを使うので、リソースは作らず、Lambda の環境変数 `MODEL_ID` で指定する
    - ログ（CloudWatch Logs、1）：`aws_cloudwatch_log_group.chat_lambda`（保持期間 7 日）
    - 一覧にないもの：state 用の S3 バケットは、Terraform を動かす前にスクリプトで作るため、state には入っていない
  - 月額試算（推論＝Bedrock の分）
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 問/月。3 問続ける会話を想定し、1 問あたり入力 約 117・出力 178 トークン（2026-12-13 に同じ会話で 3 問質問したときのログの usage の平均。入力は 11 → 96 → 243、出力は 73 → 135 → 326）
    - 単価：us.amazon.nova-lite-v1:0 は、入力 0.06 ドル / 100 万トークン、出力 0.24 ドル / 100 万トークン（Amazon Bedrock の料金ページで確認、2026-12-13）
    - 計算：1 問あたり 117 × 0.06 / 1,000,000 + 178 × 0.24 / 1,000,000 = 約 0.0000497 ドル。20,000 問で約 0.99 ドル/月（1 問 1 答なら、12/7 のログの入力 11・出力 158 で約 0.77 ドル/月）
    - 気づいたこと：画面はそれまでの会話をすべて送るため、入力は「前の入力 + 前の回答 + 新しい質問」と増えていく。出力の単価は入力の 4 倍で、回答の長さの影響が大きい
    - 推論以外：Lambda・API Gateway・CloudFront・S3・CloudWatch Logs・Cognito にも、利用量に応じた料金がかかる（この試算には含めていない。無料利用枠の条件は別に確かめる）  
 
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツール（Claude）を使った箇所：手順とコマンドの意味の説明、構成の分け方の案、公開範囲を確かめるコマンド（curl のステータスコード、sign-up）の提案、トークン数の増え方の読み解き、月額の計算、answer.md の文案
  - 自分で確かめた範囲：すべてのコマンドを自分で実行し、結果を読んだ（plan の No changes、state list の 36 リソース、403 / 200、サインアップの拒否、3 問分のログ）。画面から質問して回答を確かめた。
  - AI の説明をそのまま使わず、自分の実行結果と照らし合わせた（例：入力トークンが「前の入力 + 前の回答 + 新しい質問」になっていることを、ログの数字で確かめた）
- 気づき・疑問：
  - 気づき
    - `terraform plan` は実物と比べるが、`terraform state list` は記録（state）を読むだけ。destroy で消えるのは state に載っているものだけで、state 用のバケット（と発展1 で CLI で作るシークレット）は別に消す必要がある
    - Bedrock には「作ったリソース」がなく、呼び出す権限と、環境変数のモデル ID だけで使っている
    - 画面の URL は誰でも開けるが、守りは API Gateway のトークン確認にある。config.js の API の URL や Cognito の ID は、見えても困らない値だった。サインアップは画面のボタンを隠しているだけでなく、Cognito 側で拒否されていた
    - 会話を続けると、それまでの会話がすべて入力に含まれ、入力トークンが 11 → 96 → 243 と増えた。長い会話ほど 1 問あたりの料金が上がる
    - 推論の月額は、20,000 問で約 1 ドルと小さかった。出力の単価が入力の 4 倍なので、回答の長さが効く
    - 実行時間は、コールドスタート（1 問目）と回答の長さ（3 問目）で大きく変わった
    - 回答に事実の誤り（兵庫県の人口の順位）があった。軽いモデルを使う場合は、回答の確認や、根拠となる資料を渡す仕組みが必要そう
  - 疑問
    - 会話が長くなったとき、送る履歴を直近の数回に絞ったり要約したりして料金を抑えるのは、実際のアプリではどう設計するのか
    - 推論以外（API Gateway・CloudFront・Cognito など）の料金は、同じ 20,000 問でどのくらいになり、無料利用枠でどこまで収まるのか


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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
