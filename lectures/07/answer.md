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
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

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
