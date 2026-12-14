# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：STEP 1 は合格、STEP 2 は不合格（出典と根拠の回のルール）、STEP 3 は合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：MLflow で 2 つの run を比較したところ、モデルや検索データなどの条件は同じで、変わったのは `instructions_sha`（`b922c00126d0` → `864c23e405bc`）だけだった。また、トレースで `search_materials` の出力を確認したところ、講義回（`lecture`）やページ番号（`page`）は正常に返っていたため、原因は検索ではなく出典の指示を消したことにあると分かった。
- 気づき・疑問：ダミーモデルを使う通常の自動テスト（`pytest`）はすべて通過してしまうため、プロンプト（指示文）の変更による出力品質の低下は、実際の LLM を使った品質ゲートとルール判定がないと防げないことが分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎・実装・発展
- やったこと：
  1. **基礎**：環境変数 `AIE_MODEL=gemini-3.1-flash-lite` を指定して `--repeat 3` で品質ゲートを3回実行し、ベースライン（`gemini-3.5-flash-lite`）と品質・応答時間・モデル応答回数を比較した。
  2. **実装**：`app/gate.py` の `CHECK_NAMES` に `"citation_page": "出典のページ"` を追加し、`check_answer` 関数内に正規表現で回答の出典から `(講義回, ページ番号)` を抽出して集合 `cited_pages` を作り、検索結果 `retrieved` の部分集合になっているか（`bool(cited_pages) and (cited_pages <= retrieved)`）を検証するルールを追加した。
  3. **発展**：`.github/workflows/gate.yml` を作成し、Actions の Secret に `GEMINI_API_KEY` を登録した上で、出典の指示を削除したテストブランチ（`lec08-gate-test`）から `lec08` への PR（#9）を作成して品質ゲートが自動で失敗（×）になること、および `git revert` 後に合格（✓）に戻ることを検証した。
- 結果：
  - 発展（GitHub Actions）：出典の指示を削除した PR では、段階 0（pytest：`28 passed`）は通過したものの、段階 1（退行ケース 3 件）で「出典 ✗」「根拠の回 ✗」「出典のページ ✗」となり不合格（exit code 1）で自動停止した。変更を `git revert` してプッシュすると、再実行で全項目が合格（✓）に変わった。
- 気づき・疑問：
  - GitHub Actions でゲートが失敗（×）になっても、リポジトリのブランチ保護（Branch protection rules）で必須チェック（Require status checks to pass）を有効化しておかないと、UI 上から強制的にマージできてしまう。また、変更する側が `.github/workflows/gate.yml` や `app/gate.py` を書き換えてゲートを骨抜きにするのを防ぐには、`CODEOWNERS` でゲート関連ファイルの変更にレビュアー承認を必須にする仕組みが必要だと分かった。
  