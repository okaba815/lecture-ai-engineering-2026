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
- STEP 4 の `cloudfront_distribution_id`：EGID0H2HEG472
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T13:04:26.846000+00:00 2026/12/04/[$LATEST]156793b6e508408882a6642d5193a376 Using model: us.amazon.nova-lite-v1:0
2026-12-04T13:04:27.615000+00:00 2026/12/04/[$LATEST]156793b6e508408882a6642d5193a376 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問があれば何でもどうぞ。元気に過ごしていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 29, "totalTokens": 31, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T13:04:27.627000+00:00 2026/12/04/[$LATEST]156793b6e508408882a6642d5193a376 REPORT RequestId: 6b666e5f-21a4-41f0-9bbe-0fc4a7d38db7    Duration: 2513.73 ms    Billed Duration: 2855 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 341.03 ms
2026-12-04T13:04:48.090000+00:00 2026/12/04/[$LATEST]156793b6e508408882a6642d5193a376 Using model: us.amazon.nova-lite-v1:0
2026-12-04T13:04:51.049000+00:00 2026/12/04/[$LATEST]156793b6e508408882a6642d5193a376 Bedrock response: {"output": {"message": {"content": [{"text": "Minecraft Bedrock Edition（以下、Bedrock）は、様々なプラットフォームでプレイできるバージョンで、以下のような特徴があります。\n\n### クロスプラットフォームプレイ\n- **マルチデバイスプレイ**: Bedrock EditionはWindows 10、Xbox One、PlayStation 4、Nintendo Switch、iOS、Androidなどの異なるプラットフォーム間でプレイすることができます。これにより、友人と簡単にゲームを共有できます。\n\n### 統合エディション\n- **統合コマンド**: コマンドブロックを必要とせずに、チャットやコマンドプロンプトで様々なコマンドを実行できます。これにより、ゲーム内の自動化やカスタマイズが容易になります。\n\n### アップデートとサポート\n- **定期的なアップデート**: Mojangは定期的にアップデートを提供し、新しいコンテンツ、修正、バグの修正を適用します。これにより、常に最新の体験が提供されます。\n- **コミュニティサポート**: 公式フォーラムやコミュニティサイトを通じて、プレイヤーがサポートを提供し、アドバイスや情報共有を行っています。\n\n### クロスプレイ\n- **クロスプレイのサポート**: 異なるプラットフォームのプレイヤーが一緒にプレイできる場合があります（具体的なプラットフォームと状況によって異なります）。\n\n### クラフトレシピとワールド\n- **クラフトレシピの違い**: Java Editionとは異なるクラフトレシピが一部存在し、例えば、エンチャントテーブルやバリヤーブロックの作り方が異なります。\n- **ワールドの互換性**: Bedrock Editionでは、ワールドをJava Editionと互換的にプレイすることができません（ただし、サードパーティのツールを使用することで、ある程度の互換性を持たせることは可能です）。\n\n### モバイル版とPC版の違い\n- **モバイル版**: タブレットやスマートフォンでプレイできるように最適化されています。UIが簡素化され、一部の機能が制限されています。\n- **PC版**: コントローラーやキーボードとマウスでのプレイに最適化されています。より多くの機能と設定オプションを提供しています。\n\n### アドオンとカスタムコンテンツ\n- **アドオンのサポート**: テクスチャパックやスキンのカスタマイズが可能で、コミュニティによって作成されたアドオンを利用できます。これにより、ゲーム内の視覚的要素やプレイスタイルをカスタマイズ"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 43, "outputTokens": 512, "totalTokens": 555, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T13:04:51.067000+00:00 2026/12/04/[$LATEST]156793b6e508408882a6642d5193a376 REPORT RequestId: e96b8d7e-d4fc-490d-ba37-0f166d2a117d    Duration: 2977.01 ms    Billed Duration: 2978 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```
- 気づき・疑問：入力欄の Enter 処理が日本語 IME の変換確定 Enter も送信として扱っていました。変換中（`isComposing`）と IME の keyCode 229 を送信対象から除外するよう修正しました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：AWS にログインし、plan を確認してアプリをデプロイしました。Cognito でログインして質問と回答を確認し、ログインなしの API 呼び出しが 401 になることと、CloudWatch Logs の記録を確認しました。IME 対応の画面修正もビルド・再デプロイしました。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-04 UTC、`us.amazon.nova-lite-v1:0` で回答を確認。記録された2回の使用量は、入力/出力がそれぞれ 2/29 tokens（実行時間 2513.73 ms）と 43/512 tokens（実行時間 2977.01 ms）でした。
  - 公開範囲：画面は CloudFront で配信されます。チャットの利用には Cognito のログインが必要で、ログインできるのは `allowed_emails` に登録された利用者だけです。サインアップは無効です。未認証の `POST /chat` は HTTP 401 になりました。画面の URL はここには記載しません。
  - 構成：CloudFront が非公開の S3 バケットから画面を配信します。Cognito User Pool/User Pool Client が認証し、API Gateway REST API の Cognito Authorizer が `POST /chat` を保護します。API Gateway から Python 3.14 の Lambda（`simplechat-chat`）を呼び出し、Amazon Bedrock の Nova Lite で回答を生成します。CloudWatch Logs に Lambda のログを保存します。Terraform state のリソース一覧でも各リソースを確認しました。
  - 月額試算（推論のみ）：100人 × 1日10回 × 20日 = 20,000回/月と仮定。長い方の実測値（入力43、出力512 tokens）を毎回使うと仮定し、Amazon Bedrock の us-east-1 オンデマンド単価（入力 $0.06/100万 tokens、出力 $0.24/100万 tokens）で計算しました。20,000 × (43 × $0.06/1,000,000 + 512 × $0.24/1,000,000) = 約 $2.51/月。無料利用枠の適用条件・残高はアカウントごとに異なるため未確認で、試算には反映していません。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs などの料金も含みません。単価は [Amazon Bedrock の料金ページ](https://aws.amazon.com/bedrock/pricing/) を参照。
- AI ツールを使った箇所と、自分で確かめた範囲：Copilot に IME の Enter 送信問題の調査・修正と plan の確認を依頼しました。自分で plan/apply の結果、Cognito ログイン後の応答、未認証 API の 401、CloudWatch Logs と Terraform state のリソース一覧を確認しました。
- 気づき・疑問：記録した回答は出力29 tokensと512 tokens（`stopReason` は `max_tokens`）で差がありました。質問や会話履歴、出力上限によってトークン数と推論費用が変わるため、月額試算は平均値ではなく長い方の実測値を使った一例です。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `maxTokens` を 512 から 128 に一時変更しました。生成の上限が応答に与える影響を確認するためです。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_function.chat` が in-place 更新（`source_code_hash` の変更）になり、他のリソースに差分がないことを確認しました。
- 変更の前後の結果（同じ質問での違い）：変更前は入力/出力 43/512 tokens、`stopReason: max_tokens`。変更後は 6/128 tokens、`stopReason: max_tokens` で、画面では気づきにくいものの回答が途中で終わっていました。入力 token 数は会話履歴でも変わります。
- 戻し方と、戻した結果：`maxTokens` を 512 に戻し、plan に差分が Lambda の in-place 更新だけであることを確認して再適用しました（`Plan: 0 to add, 1 to change, 0 to destroy.`、`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）。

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

- 片付けの状況：済（AWS リソース・state 用バケット）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
