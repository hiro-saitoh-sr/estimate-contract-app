# estimate-contract-app プロジェクト

## 作業対象

- 正本は `public/index.html`（旧: リポジトリ直下の `index.html`。Firebase Hosting移行に伴い`public/`配下へ移動）。
- HTML/CSS/JavaScriptで構成された単体HTMLアプリ（中身は1ファイルのまま）。
- Firebase Hosting（既存プロジェクト`task-app-493716`に相乗り）＋ Firebase Authentication（Googleアカウント、ホワイトリスト方式）でログイン必須化済み。データ保存は行わない（PDF出力のみ）。
- 許可アカウントの追加・削除は `public/index.html` 内 `ALLOWED_EMAILS` 配列を編集する。
- OneDrive上のHTMLは利用用コピーであり、正本ではない。

## 作業ルール

- Claude CodeとCodexを対等な開発担当として使用する。
- 修正は正本の `public/index.html` に対して行う。
- 日付はすべて西暦で表記する。
- 個人名を使わず、「正社員さん」「パートさん」で統一する。
- 変更対象を確認し、対象ファイルだけを個別にステージしてコミット・pushする。
- コミットメッセージは日本語で、`feat: `、`fix: `、`docs: ` 等のプレフィックスを付ける。

## Git作業手順と競合停止

- 開始時に `PROJECT_STATUS.md`、`AGENTS.md`、`CLAUDE.md`、正本情報を確認する。
- `git status` で作業ツリーがクリーン、現在のブランチが `main` であることを確認してから `git pull --ff-only` を実行し、`main` と `origin/main` の同期を確認する。
- 未コミット変更、未取得変更、分岐、競合、他のAIまたは利用者による作業が疑われる場合は、変更を開始せず利用者へ報告する。
- 終了時は差分、テスト結果を確認し、`PROJECT_STATUS.md` を更新してから、対象ファイルだけを個別にステージする。
- 日本語プレフィックス付きでコミットし、push前に再度 `git pull --ff-only` を実行する。失敗、分岐、競合、push拒否があれば停止する。
- push後は `main` と `origin/main` の一致、および `git status` がクリーンであることを確認する。
- `force push`、無断マージ、既存変更の破棄・上書きを行わない。

## 利用者承認が必要な変更

- 仕様、料金、帳票項目、本番公開、デプロイ設定、既存データ、出力形式を変更する場合は、影響範囲と確認・復旧方法を提示し、利用者の明確な承認を得てから実施する。
- 依頼範囲を超える変更は行わず、判断が必要な場合は停止して確認する。

## Git管理対象

- `public/index.html`
- `firebase.json`
- `.firebaserc`
- `README.md`
- `.nojekyll`
- `AGENTS.md`
- `CLAUDE.md`
- `PROJECT_STATUS.md`
- `.gitignore`

## Git管理対象外

- Word契約書テンプレート
- 料金表・見積例Excel
- `outputs/` 以下
- 正本ではない旧版・作業用HTML
- 顧客情報を入力して生成したファイル

非公開資料は将来SharePointの非公開フォルダへ移動予定。現時点ではファイルを移動・削除・リネームしない。プロジェクトの引継ぎ状況と残課題は `PROJECT_STATUS.md` を参照する。

## 公開先

- 公開URL: https://saitoh-sr-estimate-contract.web.app（Firebase Hosting）
- リポジトリ: https://github.com/hiro-saitoh-sr/estimate-contract-app
- GitHub Pages（旧公開先 https://hiro-saitoh-sr.github.io/estimate-contract-app/ ）はFirebase Hosting移行に伴い無効化済み。

## Firebase設定

- プロジェクトID: `task-app-493716`（task-app・labor-notice-app・portalと共有）
- Hosting target: `estimateContract` → サイト `saitoh-sr-estimate-contract`（`.firebaserc`）
- `public/` フォルダのみをHosting公開対象とする（`*.docx`・料金表Excel・`outputs/`・`work/`等の非公開資料は`public/`外に置き、絶対に含めない）
- ログイン許可アカウント: `public/index.html` 内 `ALLOWED_EMAILS`
- OAuthクライアントID・Firebase設定値（apiKey等）はtask-app / labor-notice-app / portalと共用（値は公開情報のクライアント側キー）
- Firestore・Realtime Databaseは使用しない（認証のみ、データ保存なし）

## ホスティング

- 本番URL: https://saitoh-sr-estimate-contract.web.app
- ホスティング: Firebase Hosting（GitHub Pagesは旧環境）
- デプロイコマンド: `firebase deploy --only hosting:estimateContract --project task-app-493716`
- `--only hosting:estimateContract` と `--project task-app-493716` は必ず付ける。同じFirebaseプロジェクトをtask-app・labor-notice-app・portalと共有しているため、対象を指定しない `firebase deploy` は使わない（他アプリへ影響するおそれ）。
- git pushだけでは本番に反映されない。必ずデプロイまで実行すること
- デプロイ前にFirebase CLIのログインが必要。認証切れのときは `firebase login --reauth` を実行する（対話操作のためAIは実行できない。利用者が実行する）。

## ローカル作業場所

- 正本はGitHubリポジトリ（https://github.com/hiro-saitoh-sr/estimate-contract-app）の `main` ブランチ上の `public/index.html`。特定のPCのフォルダが正本なのではない。
- 作業はどのPCでも、そのPCのクローン上で行ってよい。複数のPC（ノートPC・デスクトップPC等）にクローンがあってよい。
  - 従来の作業フォルダ `C:\Users\hiro1\Documents\Codex\2026-06-28\excel-python-streamlit-pc-mvp` も、クローンの一つとして引き続き使える。
  - 新しいPCでは、リポジトリをクローンして作業する。クローンが見つからないときも、クローンし直してよい。
- クローン間で内容が食い違わないよう、作業開始時に `git status`（`main`・クリーン）を確認して `git pull --ff-only` を実行し、終了時に必ず `git push` する。未コミット・未pushの変更を、別のPCのクローンに残したままにしない。
- Git管理対象外の非公開資料（Word契約書テンプレート・料金表Excel等）は、クローンには含まれない。必要なPCには別途用意する（現時点では移動・削除・リネームしない）。
- Firebase CLIのログインと `firebase-tools` は、デプロイするPCごとに必要。
