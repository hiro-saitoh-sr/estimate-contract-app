# PROJECT_STATUS

## 現在の状態

- 正本は `public/index.html`（2026-08-06、Firebase Hosting移行に伴いリポジトリ直下の `index.html` から`git mv`で移動）。
- `main` ブランチから Firebase Hosting（`task-app-493716`プロジェクトのサイト`saitoh-sr-estimate-contract`、公開URL https://saitoh-sr-estimate-contract.web.app ）へデプロイ済み（2026-08-06）。GitHub Pagesの無効化はまだ（NEXT_ACTION参照）。
- Google Cloud Console / Firebase Console側のOAuth設定が未実施のため、現時点では公開URLでのGoogleログインは失敗する見込み（NEXT_ACTION参照）。
- HTML/CSS/JavaScriptのみで動作するアプリ（中身は1ファイルのまま）。Firebase Authentication（Googleアカウント、`ALLOWED_EMAILS`ホワイトリスト方式）でログイン必須化。データ保存は行わない（PDF出力のみ、現状維持）。
- 既存の料金計算・PDF出力ロジック・帳票内容は変更していない（認証機能の追加のみ）。
- `printFeeTable()`（月次報酬一覧・手続き料金表の印刷/PDF出力）に印刷専用スタイル（`feeTableStyle`）を追加し、2ページ以内に収まるよう調整（2026-08-14）。金額・帳票項目・計算ロジックの変更はなし。
- 業務委託契約書テンプレート（`getContract1`〜`5`）を改訂（2026-08-14）。条番号の重複・抜けを整理し「報酬の改定」条を新設、【労務サポート契約の確認事項】【処遇改善加算サポート契約の確認事項】に文言を追記。料金計算ロジックは変更なし。
- 業務委託契約書テンプレート（`getContract1`〜`5`）の署名欄・改ページを修正（2026-08-14）。甲側の署名欄は「代表者」ラベル＋空白の署名スペースがある元の形式に戻し（乙側「代表者　齊藤 広幸」は維持）、各条タイトルが前ページに取り残されないよう`.section`に`break-after: avoid`を追加、「報酬額」条の直前・署名欄の直前に必ず改ページを挿入。料金計算ロジックは変更なし。
- 料金計算明細（`printDetail()`）の顧問先名表示を「顧問先名：株式会社〇〇」から「株式会社〇〇 御中」に変更（2026-08-21）。ラベルを削除し社名の後に「 御中」を付与。金額・計算ロジックの変更はなし。
- 月次報酬一覧（`monthlyFeeTableHtml()`）の「月次オプション」h2直前に`<div class="page-break"></div>`を追加（2026-08-28）。改ページ位置の修正のみで、金額・項目・計算ロジックの変更はなし。Firebase Hostingへデプロイ済み（2026-08-28）。
- 料金計算明細（`detailBreakdownHtml()`）の「月次オプション」テーブル直前にも`<div class="page-break"></div>`を追加（2026-08-28）。既存の`.page-break`クラスを利用。改ページ位置の修正のみで、金額・項目・計算ロジックの変更はなし。Firebase Hostingへデプロイ済み（2026-08-28）。
- PDF出力ボタンを個別出力（見積書・契約書・料金計算明細・手続き料金表）から3ボタンに再編（2026-08-29）。①「📋 確認用セット出力」＝見積書→料金明細→契約書→料金表の順に1ウィンドウへ連結して出力、②「✍️ 締結用セット出力」＝契約書→料金明細→料金表の順に連結して出力、③「💰 料金表を出力」＝手続き料金表単独出力（`printFeeTable()`、内容・スタイルとも現状維持）。各帳票のHTML生成部を`estimateContentHtml()`／`detailContentHtml()`／`contractContentHtml()`／`feeTableBodyHtml()`として関数分離し、セット出力側で`<div class="page-break">`を挟んで連結する実装。スポット手続き（見積書・請求書・領収書）のボタン・ロジックは変更なし。料金計算ロジックは変更なし。
- 契約開始日の入力を`input type="text"`から`input type="date"`（カレンダー選択）に変更（2026-08-29）。契約開始日を選択すると`onContractStartChange()`が契約終了日に「翌年7月31日」（開始日の年+1年の7/31）を自動入力する。契約終了日は引き続き`type="text"`のまま手動編集可能（自動入力後に上書き可）。既存の日付表示ロジック（`contractDateFormatter()`、旧`toW`）はスラッシュ・ハイフン両区切りに対応済みのため変更なし。
- セット出力・料金表単体出力のファイル名（印刷ウィンドウの`<title>`）を変更（2026-08-29）。確認用セット＝`社会保険労務士齊藤事務所_お見積書一式_{顧問先名}様_{日付}`、締結用セット＝`社会保険労務士齊藤事務所_業務委託契約書_{顧問先名}様_{日付}`。料金表単体（`printFeeTable()`）は`社会保険労務士齊藤事務所_手続き料金表_{日付}`のまま現状維持。
- 確認用セット出力のみ、契約書タイトルを「業 務 委 託 契 約 書」→「業 務 委 託 契 約 書（案）」に変更（2026-08-29）。`printConfirmationSet()`内で契約書HTMLの当該文字列を置換する実装（`getContract1`〜`5`本体・締結用セット・単体の`printContract()`は無変更）。
- 業務委託契約書テンプレート`getContract5`（労務＋給与計算＋処遇改善加算サポート、A+B+Cパターン）の「3．処遇改善加算サポート契約」タイトル直前に`<div class="page-break"></div>`を追加（2026-08-29）。この見出し文字列は5パターン中`getContract5`にのみ存在するため他パターンへの変更はなし。5パターン全ての動作確認済み。
- 料金表（月次報酬一覧＋手続き料金表）の印刷専用スタイルを`.fee-table-section`クラスにスコープする形に変更し、単体出力・セット出力（確認用・締結用）の料金表部分で同一のフォントサイズ・行間・表の余白スタイルを適用するよう統一（2026-08-29）。単体出力（`printFeeTable()`）は従来どおり`@page`余白12mmも適用（現状維持）。セット出力側はページ内の他帳票（見積書・料金明細・契約書）の余白に影響しないよう、`@page`（ページ余白）の変更は含めていない。
- 手続き料金表の注釈末尾に「※一覧にない手続きについても対応できる場合がございます。お気軽にご相談ください。」「※料金は案件の難易度・複雑さにより別途お見積りとなる場合があります。」の2行を追加（2026-08-29）。金額・項目・計算ロジックの変更はなし。
- 業務委託契約書テンプレート（`getContract1`〜`5`）の【給与計算サポート契約の確認事項】を修正（2026-08-30）。「勤怠システムを使用されない場合は乙の指定するExcelに甲にてご入力いただきます」「甲は給与計算に必要な情報を給与支給日の12日前までに乙へ提供します」の2行を削除し、「勤怠の集計はお客様にて行っていただきます。給与計算に必要な勤怠情報・賃金変動データ等は、乙の指定するExcelにご入力のうえ、支給日の12日前までにご提供ください。」の1行に統合。給与計算サポート契約（B）を含むパターンのみ該当（共通関数`payrollClauseHtml()`＝`getContract2`、`getContract5`内の同文言）。B契約を含まない`getContract1`・`3`・`4`にはこの文言自体が存在しないため変更なし。他の条項・料金計算ロジックは変更なし。
- CodexとClaude Codeは対等な開発担当であり、共通Git手順と競合停止ルールを適用する。
- 労務サポート契約（A）の基本料を固定15,000円から可変入力に変更（2026-09-01）。チェックボックスラベルを「労務サポート契約（基本料＋従業員数単価）」に変更し、チェック時のみ表示される「労務サポート基本料（税抜）」入力欄（`serviceABaseAmount`、デフォルト15,000円・`min=0`・`step=1000`）を追加。`calc()`が`getServiceABase()`で入力値を読み取り`calcResult.aBase`に格納、料金計算結果・見積書（`estimateContentHtml()`）・料金計算明細（`detailBreakdownHtml()`）・業務委託契約書5パターン（`getContract1`・`2`・`4`・`5`、Aを含まない`getContract3`は対象外）の基本料表示に反映。月次報酬一覧（`monthlyFeeTableHtml()`）は固定15,000円のまま変更なし。処遇改善加算サポート（C）の基本料（Aあり5,000円／Aなし15,000円）は独立した固定値のため計算ロジック変更なし。デフォルト値15,000円のため既存動作は変わらない。Node（vm）でDOMをスタブした単体テストにより、デフォルト値での既存動作再現・カスタム値の計算反映・C基本料の非干渉を確認済み（ブラウザでのログイン後の実機確認は未実施）。Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ済み（2026-09-01、`firebase deploy --only hosting:estimateContract --project task-app-493716`、「found 1 files in public」でindex.html以外は含まれないことを確認）。
- 料金表出力の労務サポート基本料表記を用途別に分離（2026-09-01）。`monthlyFeeTableHtml()`・`feeTableBodyHtml()`・`feeTableSectionHtml()`に`aBaseLabel`引数を追加し、呼び出し元で表示文言を指定する方式に変更。単体の「料金表を出力」ボタン（`printFeeTable()`）は固定表記「15,000円〜」を渡すのみで入力値とは連動しない。確認用セット（`printConfirmationSet()`）・締結用セット（`printSigningSet()`）は`(r.hasA ? r.aBase : 15000).toLocaleString() + '円'`で、労務サポート契約（A）にチェックがあれば入力値、チェックがなければデフォルト値「15,000円」を表示する。B（給与計算）・C（処遇改善加算）の料金表部分・既存の料金計算ロジックは変更なし。Node（vm）でDOMをスタブした単体テストにより、単体出力が常に「15,000円〜」・セット出力がA未チェック時「15,000円」／チェック時は入力値（例：22,000円）になること、B・C部分が変化しないことを確認済み（ブラウザでのログイン後の実機確認は未実施）。Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ済み（2026-09-01、`firebase deploy --only hosting:estimateContract --project task-app-493716`、「found 1 files in public」でindex.html以外は含まれないことを確認）。
- 月次報酬一覧（単体の「料金表を出力」ボタンのみ）に労務サポート基本料に関する注釈を追加（2026-09-01）。`monthlyFeeTableHtml()`・`feeTableBodyHtml()`・`feeTableSectionHtml()`に`includeABaseNote`引数を追加し、`true`が渡されたときのみ既存の注釈末尾（「源泉所得税は報酬額（税抜）を基準に計算します。」の後）に「※労務サポート基本料は業務内容・契約内容により異なります。詳細はお見積書をご確認ください。」を追加する方式に変更。`printFeeTable()`のみ`feeTableSectionHtml('15,000円〜', true)`で`true`を渡し、確認用セット（`printConfirmationSet()`）・締結用セット（`printSigningSet()`）は第2引数を渡さない（`undefined`のため注釈は表示されない）。月次報酬一覧はコード上3つの出力（単体・確認用セット・締結用セット）で共通の関数を使うため、表示範囲について利用者に確認したところ「単体出力のみ」との回答を得て実装。B（給与計算）・C（処遇改善加算）の料金表部分・既存の料金計算ロジックは変更なし。Node（vm）による単体テストで、単体出力（`includeABaseNote=true`）にのみ注釈が末尾に追加され、セット出力相当（引数省略・`false`明示の両方）では追加されないことを確認済み（ブラウザでのログイン後の実機確認は未実施）。Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ済み（2026-09-01、`firebase deploy --only hosting:estimateContract --project task-app-493716`、「found 1 files in public」でindex.html以外は含まれないことを確認）。
- 確認用セット（`printConfirmationSet()`）・締結用セット（`printSigningSet()`）の料金表で、労務サポート契約（A）未チェック時の基本料表記を「15,000円」から「15,000円〜」に変更（2026-09-02）。`setABaseLabel`の算出を`(r.hasA ? r.aBase : 15000).toLocaleString() + '円'`から`r.hasA ? (r.aBase.toLocaleString() + '円') : '15,000円〜'`に変更。チェックあり時（入力値表示）の挙動は変更なし。単体の「料金表を出力」ボタン（`printFeeTable()`、固定表記「15,000円〜」＋注釈）・B（給与計算）／C（処遇改善加算）の料金表部分・既存の料金計算ロジックは変更なし。Node上での埋め込みスクリプト構文チェック済み（ブラウザでのログイン後の実機確認は未実施）。Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ済み（2026-09-02、`firebase deploy --only hosting:estimateContract`、「found 1 files in public」でindex.html以外は含まれないことを確認）。
- 月次オプションに「オフィスST 給与（B契約あり）」100円/名を追加、月次報酬一覧の注釈に給与計算ソフトに関する1行を追加（2026-09-07）。①`ostItems`配列（`calc()`内）・チェックボックスHTML・`monthlyFeeTableHtml()`内`officeRows`配列の3箇所に、既存の「オフィスST 給与（A契約あり）200円/名」の直前へ`id: 'ostKyuyoB'`のエントリを追加（`unit: 'payroll'`のため既存の共有入力欄`payrollCount`をそのまま使用、人数入力欄は新設していない）。見積書（`estimateContentHtml()`）・料金計算明細（`detailBreakdownHtml()`）は`calcResult.items`を汎用的に走査する既存実装のため、コード変更なしでチェック時に自動反映される。②`monthlyFeeTableHtml()`内の注釈末尾（`includeABaseNote`条件分岐の後）に「※給与計算ソフトについてはご希望に応じてご相談ください。」を無条件で追加し、`feeTableSectionHtml()`を共有する単体出力（`printFeeTable()`）・確認用セット（`printConfirmationSet()`）・締結用セット（`printSigningSet()`）の3出力すべてに反映されるようにした。業務委託契約書テンプレート（`getContract1`〜`5`）は既存の月次オプション項目と同様に元々OST項目を参照していないため変更なし。既存の料金計算ロジック・他の項目・A/B/C契約の計算は変更なし。検証: (1) `new Function()`による埋め込みスクリプト2ブロックの構文チェック、(2) Node.js＋jsdom（労働条件通知書アプリ側にインストール済みのものを一時的に借用、確認後は同アプリ側のファイルを削除しリポジトリには含めていない）で`public/index.html`を実際に読み込み・実行し、新項目単体でのチェック時の金額（3名×100円＝300円）、既存の「A契約あり」項目と併用時の相互非干渉（B=300円・A=600円）、見積書・料金計算明細への自動反映、単体・一式セット両方の月次報酬一覧への新項目行・新注釈の反映、新項目のチェック解除後に他項目が影響を受けないことを確認済み（ブラウザでのログイン後の実機確認は未実施）。
- 月次報酬一覧の注釈追加・スポット手続き名の直接編集（2026-09-27）。①`monthlyFeeTableHtml()`の注釈末尾（「※給与計算ソフトについて…」の後）に「※オフィスSTへの直接問い合わせは無料です。弊所経由でのサポートは5,000円/社となります。」を無条件で追加し、単体出力（`printFeeTable()`）・確認用セット・締結用セットの3出力すべてに反映。②スポット手続きの明細（`renderSpotItems()`）の手続き名をクリックすると入力欄に切り替わり直接編集できるようにした（`startSpotItemNameEdit()`、Enter・フォーカス外しで確定、Escで取消、空欄または料金表と同じ名前にすると料金表の名前に戻る）。編集名は明細項目の`customName`に保持し、表示名は`spotItemName()`（`customName`優先、無ければ`procedure.name`）で取得。チェック・件数・対象区分の変更で明細が作り直されても（`syncSpotItemsFromChecklist()`）編集名を引き継ぐ（チェックを外す・明細クリアで元に戻る）。スポット見積書・請求書・領収書（`spotDocumentHtml()`）の明細名も`spotItemName()`に変更。編集名・明細名はHTMLエスケープして出力。数量・単価・金額・料金計算ロジックは変更なし。検証：Node.js＋jsdom（labor-notice-app側にインストール済みのものをパス指定で参照、リポジトリには何も追加していない）で`public/index.html`を読み込み・実行し、単体・セット両方の月次報酬一覧に新注釈が出ること、手続き選択後に名前をクリック→編集→Enterで表示が変わり金額が変化しないこと、Escで取消されること、件数変更・他手続き追加・対象区分変更後も編集名が保持されること、見積書・請求書・領収書の3帳票に編集名が反映され合計額が一致すること、空欄確定で元の名前に戻ることを確認（ブラウザでのログイン後の実機確認は未実施）。
- スポット手続き選択一覧への金額表示・スポット帳票の出力前確認ダイアログ廃止（2026-09-28）。①手続き選択のチェックボックス一覧（`renderSpotProcedureChecklist()`）の各行を「手続き名（継続: ○○円／スポット: ○○円）」形式に変更（`spotPriceLabel()`を新設、従来の2行目「単価：○○円」〈選択中の対象区分の単価のみ〉は削除）。料金設定が無い区分（`customer:null`の規則改訂2項目）は「設定なし」と表示。チェックボックスの有効／無効判定・検索・数量入力・金額計算は変更なし。②スポット見積書・請求書・領収書の出力ボタン（`printSpotEstimate()`／`printSpotInvoice()`／`printSpotReceipt()`）から、顧問先名・対象年月・手続きの未入力時に「出力前に確認してください」を表示していた`validateSpotOutput()`の呼び出しを削除し、関数自体も削除（他に呼び出し元なし）。ボタン押下で直接印刷/PDF出力される。明細が1件も無い場合は従来どおり`spotDocumentHtml()`内の「スポット手続きの明細を追加してください」で出力しない。月次側の出力（見積書・契約書・セット出力）の`validateOutput()`／`alertMissing()`は変更なし。検証：Node.js＋jsdom（labor-notice-app側のものをパス参照）で、一覧の表示（例：雇用保険被保険者資格取得届（継続: 2,500円／スポット: 8,000円）、継続0円・設定なしの表示）、無効化・検索の動作が従来どおりであること、顧問先名・対象年月が未入力でも3帳票が確認ダイアログ無しで出力されること、明細0件時は出力されないこと、月次側の確認ダイアログは残っていることを確認（ブラウザでのログイン後の実機確認は未実施）。
- 確認用・締結用セット出力の確認ダイアログ廃止（2026-09-28）。`printConfirmationSet()`・`printSigningSet()`冒頭の`validateMonthlyOutput('contract')`（顧問先名・契約サービス・従業員数・契約開始日／終了日・郵便番号・所在地等の未入力時に「出力前に確認してください」を表示して中止）の呼び出しを削除し、同関数が内部で行っていた`calc()`のみ残した（出力内容は従来と同一）。ボタン押下で未入力項目があっても直接印刷/PDF出力される。契約サービスが1つも選択されていない場合の既存ガード（「サービスを選択してください」「契約書を生成できる契約内容を選択してください」、出力する帳票が作れないため）は変更なし。`validateMonthlyOutput()`・`alertMissing()`は個別出力関数（`printEstimate()`等、現在ボタンなし）が引き続き使用するため残した。出力ロジック・料金計算は変更なし。検証：Node.js＋jsdom（labor-notice-app側のものをパス参照）で、労務サポートのみ選択・顧問先名等未入力の状態で両セットが確認ダイアログ無しで出力されること、確認用セットのみ契約書タイトルに（案）が付くこと（従来どおり）を確認（ブラウザでのログイン後の実機確認は未実施）。
- 月次オプションから「オフィスST 給与（B契約あり）」100円/名を削除（2026-09-28）。2026-09-07に追加した3箇所（チェックボックスHTML、`calc()`内`ostItems`配列の`id: 'ostKyuyoB'`、`monthlyFeeTableHtml()`内`officeRows`配列）を削除。見積書・料金計算明細は`calcResult.items`を走査する実装のため自動的に表示されなくなり、料金表（単体・確認用セット・締結用セット）からも行が消える。業務委託契約書テンプレートは元々OST項目を参照していないため変更なし。同時に追加した注釈「※給与計算ソフトについてはご希望に応じてご相談ください。」および他のOST項目・料金計算ロジックは変更なし。検証：`ostKyuyoB`・「給与（B契約あり）」の残存が無いことをgrepで確認、埋め込みスクリプト2ブロックの構文チェック済み（ブラウザでのログイン後の実機確認は未実施）。
- 見積書（顧問契約）に割引入力欄と見積書備考欄を追加（2026-10-14）。顧客情報カードの契約書補足の下に「割引名（見積書のみ）」`estimateDiscountLabel`・「割引額（税抜・見積書のみ）」`estimateDiscountAmount`・「見積書備考」`estimateNote`を追加し、`calcResult`に格納。`estimateContentHtml()`のみで使用し、割引額>0のとき「小計（割引前・税抜）」「割引名 △割引額」行を表示して割引後小計から消費税・源泉所得税・合計を算出（割引額は小計を上限、割引名未入力時は「割引」）。備考は入力時のみ見積書末尾に「［備考］」として表示（HTMLエスケープ・改行反映）。`calc()`の料金計算・画面の料金計算結果・料金計算明細・契約書・契約書補足は無変更。検証：埋め込みスクリプト構文チェック、Nodeで`estimateContentHtml()`を実行し未入力時は従来と同一出力、割引5,000円（小計30,000円）で小計25,000円・消費税2,500円・源泉2,552円・合計24,948円、備考の改行・エスケープを確認（ブラウザでのログイン後の実機確認は未実施）。
- 割引を料金明細・契約書（全5パターン）にも反映（2026-10-14）。割引計算を共通関数`discountedTotals()`・`discountRowsHtml()`に切り出し、見積書（`estimateContentHtml()`）と料金明細の合計欄（`detailTotalHtml()`）で使用。料金明細は割引額>0のとき「小計（割引前・税抜）」「割引名 △割引額」行を表示し、割引後小計から消費税・源泉所得税・お振替月額を算出。契約書は契約ごとの合計表のみで全体合計欄が無いため、`contractDiscountHtml(r, 契約合計)`を新設し`getContract1`〜`5`の報酬額の表の後（契約書補足の前）に【割引】表（報酬額合計（割引前）／割引名 △割引額／報酬額合計（割引後）、税抜・月額）を追加（割引額は契約合計を上限）。割引入力が無い場合はいずれも従来どおり表示しない。入力欄ラベルから「（見積書のみ）」を削除。見積書備考は見積書のみ（現状維持）。`calc()`の料金計算・画面の料金計算結果は無変更。検証：埋め込みスクリプト構文チェック、Node.js＋jsdom（labor-notice-app側のものをパス参照）で5パターンそれぞれ割引0円／5,000円の料金明細・契約書を生成し、割引なしは従来表示、割引ありは割引行と割引後金額（例：パターン5 小計47,500円→42,500円、お振替月額42,411円）が表示されること、見積書備考が料金明細・契約書に出ないことを確認（ブラウザでのログイン後の実機確認は未実施）。
- 料金表（月次報酬一覧・手続き料金表）に出力日を自動表示（2026-11-04）。各ページ右上の事務所名の下に「YYYY年M月D日現在」を表示（`feeTableAsOfDateText()`）。単体・確認用セット・締結用セットの料金表すべてに反映。金額・計算ロジック・他書類は無変更。
- 確認用セットの書類選択・「月次オプション」→「システム利用サービス」名称変更・システム利用サービスのみの見積出力に対応（2026-11-04）。詳細は「最終更新」参照。
- 確認用セット出力の表記を「確認用出力」に変更（2026-11-04）。表記のみで出力内容・ファイル名は無変更。
- スポット見積書の備考欄・スポット明細の単価手修正に対応（2026-11-13）。詳細は「最終更新」参照。
- 労務サポート基本料の標準表記を15,000円→20,000円に変更（2026-12-10）。詳細は「最終更新」参照。
- システム利用サービスの説明文削除・オフィスST 勤怠を1パターン（300円/名）に統一・オフィスST 給与（A契約あり）を300円→200円/名に変更（2026-12-10）。詳細は「最終更新」参照。
- システム利用サービスに「オフィスST タレントマネジメント」500円/名・「オフィスST ストレスチェック（年額）」400円/名を追加（2026-12-10）。詳細は「最終更新」参照。
- システム利用サービスから「Kitera使用料」5,000円/社を削除・税抜表記を追加（2026-12-10）。詳細は「最終更新」参照。
- 「年末調整 従業員専用ダイヤル（年額）」を「オフィスST 年末調整 従業員専用ダイヤル（年額）」に名称変更（2026-12-10）。詳細は「最終更新」参照。
- 「オフィスST 操作問い合わせ」5,000円/社をシステム利用サービスの最後に移動（2026-12-10）。詳細は「最終更新」参照。

## Git状態

- 対象ブランチ: `main`
- 直近コミット: `8463432`（月次オプションにオフィスST給与（B契約あり）を追加・料金表に給与ソフト注釈を追加）
- 2026-09-07確認時点で `origin/main` と同期済み（ahead 0 / behind 0）、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了

## Git管理方針

正式なGit管理対象は次のファイルとする。

- `public/index.html`
- `firebase.json`
- `.firebaserc`
- `README.md`
- `.nojekyll`
- `AGENTS.md`
- `CLAUDE.md`
- `PROJECT_STATUS.md`
- `.gitignore`

次の資料・生成物は非公開とし、Git管理対象外とする。

- Word契約書テンプレート
- 料金表・見積例Excel
- `outputs/` 以下
- 正本ではない旧版・作業用HTML
- 顧客情報を入力して生成したファイル

非公開資料は将来SharePointの非公開フォルダへ移動する予定。現時点では移動・削除・リネームを行わず、ローカルの現在位置で維持する。

## セキュリティ・運用上の留意事項

- 事務所の振込先情報が公開ソース内に含まれている。Firebase Hosting移行後もログイン必須のため露出範囲は限定的だが、将来必要性を再検討する。
- 非公開資料や顧客情報を含む生成物をコミットしない。`public/`フォルダにはHosting公開対象（`index.html`のみ）以外を絶対に置かない。
- Firebase Hosting + Google認証（ホワイトリスト方式）を導入済み（2026-08-06）。Firestore/Realtime Databaseは使用せずデータ保存なし。

## 残っている判断事項

- 非公開資料をSharePointへ移動する時期と移動先フォルダ構成。
- 公開ソース内の事務所振込先情報を将来も維持するか。

## Firebase Hosting + Google認証移行（2026-08-06）

- 背景: 社員も利用する予定になったため、GitHub Pagesでの認証なし公開からFirebase Hosting + Google認証（ホワイトリスト方式）へ移行。
- 正本を `index.html` → `public/index.html` へ`git mv`で移動（Firebase Hostingの`public`ディレクトリを非公開資料（`*.docx`・料金表Excel・`outputs/`・`work/`）から明確に分離するため）。
- `public/index.html` に追加した内容:
  - Firebase Auth（compat SDK）+ Google Identity Services（GSI）によるログイン画面（`#loginScreen`）
  - ログイン済みのみ表示する`#appShell`（既存の`.header`・`.container`をそのまま内包、認証バー＋ログアウトボタンを追加）
  - `ALLOWED_EMAILS = ["hiro@saitoh-sr.com", "kawahara@saitoh-sr.com"]` によるホワイトリストチェック（許可外アカウントは自動サインアウト）
  - task-app / labor-notice-app / portalと同じ共有Firebaseプロジェクト（`task-app-493716`）・共有OAuthクライアントIDを再利用
  - 既存の料金計算・PDF出力ロジック（`calc()`等）・見た目は無変更
- 新規ファイル: `firebase.json`（`public: "public"`、Hosting target `estimateContract`）、`.firebaserc`（サイト`saitoh-sr-estimate-contract`にマッピング）
- Firebase Hostingサイト`saitoh-sr-estimate-contract`を作成し、デプロイ完了（2026-08-06、`firebase deploy --only hosting:estimateContract --project task-app-493716`。「found 1 files in public」でindex.html以外は含まれないことを確認）。
- デプロイ後の確認（2026-08-06実施）: 公開URL直下は200、`outputs/`・`PROJECT_STATUS.md`・`見積契約書作成.html`・`firebase.json`はいずれも404で参照不可。COOPヘッダー（`same-origin-allow-popups`）付与も確認。ページHTML内に`#loginScreen`・`#appShell`・`ALLOWED_EMAILS`の記述があることも確認。
- GitHub Pages（`hiro-saitoh-sr.github.io/estimate-contract-app`）の無効化はまだ実施していない（`gh` CLI未導入のため、利用者がGitHub Web UIで実施する必要がある）。

## NEXT_ACTION

- 利用者にGoogle Cloud Console / Firebase Console側の設定（portal導入時と同じ3点）を依頼する:
  1. OAuthクライアント（`714632380111-...`、共用）の「承認済みのJavaScript生成元」に `https://saitoh-sr-estimate-contract.web.app` を追加
  2. 共有APIキーのHTTPリファラー許可リストに `https://saitoh-sr-estimate-contract.web.app/*` を追加
  3. Firebase Authenticationの「承認済みドメイン」に `saitoh-sr-estimate-contract.web.app` を追加
- 上記未設定の場合、ログイン時に`auth/requests-from-referer-...-are-blocked`等のエラーになる可能性が高い（portalと同じ既知の課題）。上記設定後に実ブラウザでログインを確認する。
- GitHub Pages（リポジトリ Settings → Pages → Source）を「None」に変更する。
- 実ブラウザで `hiro@saitoh-sr.com` / `kawahara@saitoh-sr.com` によるログイン、既存の全機能（見積書・契約書5パターン・料金計算明細・手続き料金表・スポット見積書/請求書/領収書のPDF出力）が移行前と同じ挙動であることを確認する。
- ホワイトリスト外アカウントでのログインが拒否されることを確認する。

## 最終更新

- 最終更新AI: Claude Code
- 最終更新日時: 2026-12-13（日本時間）
- 変更内容: 月次報酬一覧（`monthlyFeeTableHtml()`、単体・確認用・締結用共通）の注釈「※オフィスSTへの直接問い合わせは無料です。弊所経由でのサポートは5,000円/社となります。」を、同じ位置のまま「※オフィスステーションの操作に関するお問い合わせは、コールセンターをご利用ください（当事務所経由でご契約の場合は無料）。当事務所でのお問い合わせ対応をご希望の場合は、別途月額5,000円/社となります。」に差し替え（利用者指示）。「オフィスST 操作問い合わせ 5,000円/社」の表の行・他の注釈・料金計算ロジックは無変更。nodeハーネスで単体出力・セット出力相当をEdge headlessでPDF化し、変更前後とも全4ページ、月次報酬一覧のみでも2ページ（注釈は2行に折り返し、2ページ目の内容高さ約774px）を確認したため、予備の短い文は不使用。埋め込みスクリプトの構文チェック済み。コミット`ab00acf`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`firebase deploy --only hosting:estimateContract --project task-app-493716`、公開ページに新しい注釈があり旧注釈が残っていないこと、表の行が無変更であることを確認）。ログイン後の実機確認は未実施。

### 過去の更新

- 2026-12-13（Claude Code）: ①「システム利用サービス」を「システム関連料金」に名称変更（入力画面の見出しとHTMLコメント、料金明細〈`detailBreakdownHtml()`〉の表見出し・小計、月次報酬一覧〈`monthlyFeeTableHtml()`、単体・確認用・締結用共通〉の見出し）。見積書には該当見出しなし。コード内に「システム利用サービス」「月次オプション」の表記は残っていない（「A オプション表示切替」等はサービスA/Cの表示切替のコメントで別物のため据え置き）。項目名・単価・計算ロジックは無変更。②導入サポートを手続き料金表から月次報酬一覧へ税抜表示で移動。手続き料金表（`feeTableBodyHtml()`）から導入サポート3行・導入サポートの注釈2行・「ただし、…税込表示です。」を削除し、注釈先頭を「※表示額は税抜きです。消費税が別途かかります。」に戻した。月次報酬一覧から「※…導入サポートの料金は、手続き料金表をご覧ください。」を削除し、既存注釈の後ろに独立ブロック（見出し「導入サポート」、「金額はすべて税抜です」、表〈サービス／労務サポート契約あり／労務サポート契約なし〉に労務50,000／100,000円・勤怠300,000／600,000円・給与400,000／800,000円、表の下に伴走・50人以下の注釈と勤怠の変形労働時間制の注釈）を追加。③スポット手続きの選択一覧（`PROCEDURE_FEES`）の導入サポート3項目は名称・税抜値とも現状のまま残し、スポットの計算ロジックは無変更（手続き料金表は独自の行配列のため、表示から外すのは行削除のみ）。nodeハーネスで単体出力（@page 12mm）とセット出力相当（@page 18mm 14mm）の料金表をEdge headlessでPDF化し、変更前後とも全4ページ、月次報酬一覧のみでも2ページ（よって手続き料金表も2ページ）を確認。印刷メディアでの計測では月次報酬一覧2ページ目の内容高さ約757px（A4本文高さ 単体約1032px／セット約986px）で余裕あり。埋め込みスクリプトの構文チェック済み。コミット`bcb9e86`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`firebase deploy --only hosting:estimateContract --project task-app-493716`、公開ページで「システム関連料金」5箇所・旧名称0件、月次報酬一覧の導入サポート表あり、手続き料金表の導入サポート行・税込の但し書き・案内文なし、`PROCEDURE_FEES`に導入サポート3項目ありを確認）。ログイン後の実機確認は未実施。
- 2026-12-13（Claude Code）: オフィスステーション導入サポートを整理（利用者指示）。①手続き料金表（`feeTableBodyHtml()`、単体・確認用・締結用共通）に「オフィスステーション労務導入サポート」（継続契約あり55,000円（税込）／スポット110,000円（税込））を勤怠の前に追加し、「勤怠初期設定サポート」→「勤怠導入サポート」330,000円（税込）／660,000円（税込）、「給与初期設定サポート」→「給与導入サポート」440,000円（税込）／880,000円（税込）に変更（並びは労務→勤怠→給与、項目名に括弧書きなし）。②手続き料金表の注釈：先頭を「※表示額は税抜きです。消費税が別途かかります。ただし、オフィスステーション労務・給与・勤怠導入サポートは税込表示です。」に変更し、末尾（事務所名の前）に「※オフィスステーション導入サポートは、導入後3か月間、担当者が伴走いたします。…個別にご案内します。」「※勤怠導入サポートは、変形労働時間制の場合は別途お見積りとなります。」をこの順で追加。③スポット手続きの選択一覧（`PROCEDURE_FEES`）を新名称にし労務導入サポートを追加。金額は計算用の税抜値（労務50,000／100,000円、勤怠300,000／600,000円、給与400,000／800,000円）のまま（税込値にすると見積書・請求書で消費税が二重になるため）。スポット見積書・請求書・領収書の計算ロジックは無変更。④月次報酬一覧（`monthlyFeeTableHtml()`）の注釈末尾に「※オフィスステーション労務・給与・勤怠の導入サポートの料金は、手続き料金表をご覧ください。」を追加（既存注釈の順は無変更）。nodeハーネスで単体出力とセット出力相当の料金表をEdge headlessでPDF化し、変更前後とも4ページ（月次報酬一覧2・手続き料金表2）、印刷メディアのA4本文幅で表・注釈のはみ出しがないことを確認。埋め込みスクリプトの構文チェック済み。コミット`b3b71b5`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`firebase deploy --only hosting:estimateContract --project task-app-493716`、公開ページに新名称3件・労務の計算用税抜値・注釈2行・税込の但し書き・月次報酬一覧の案内文があり、「初期設定サポート」が残っていないことを確認）。ログイン後の実機確認は未実施。
- 2026-12-10（Claude Code）: 「オフィスST 操作問い合わせ」5,000円/社（`ostSupport`）をシステム利用サービスの最後（「オフィスST ストレスチェック（年額）」の後）に移動。入力画面のチェックボックス・`calc()`内`ostItems`・`monthlyFeeTableHtml()`内`officeRows`の3箇所で行を移動。見積書・料金明細は`ostItems`の順に`calcResult.items`へ追加され並べ替えはないため、選択時は操作問い合わせが最後に出る。月次報酬一覧（単体・確認用・締結用）は表の最終行となり、注釈は従来どおり表の後ろ。項目名・単価・料金計算ロジック・他項目の順・注釈は無変更。nodeハーネスで単体の料金表を出力しEdge headlessでPDF化、4ページ（月次報酬一覧2・手続き料金表2）のままを確認。埋め込みスクリプトの構文チェック済み。コミット`3fd86a7`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`firebase deploy --only hosting:estimateContract --project task-app-493716`、公開ページの3箇所すべてで操作問い合わせがストレスチェックの直後＝最後にあることを確認）。ログイン後の実機確認は未実施。
- 2026-12-10（Claude Code）: システム利用サービスの「年末調整 従業員専用ダイヤル（年額）」（`yearEndDial`）の名称を「オフィスST 年末調整 従業員専用ダイヤル（年額）」に変更し、他項目と表記をそろえた（入力画面のチェックボックス・`calc()`内`ostItems`・`monthlyFeeTableHtml()`内`officeRows`の3箇所。コード内に同名表記は他になし）。見積書・料金明細は`calcResult.items`経由、月次報酬一覧（単体・確認用・締結用）は`monthlyFeeTableHtml()`経由で反映。単価（100円/名）・料金計算ロジック・他の項目名は無変更。nodeハーネスで単体の料金表を出力しEdge headlessでPDF化、4ページ（月次報酬一覧2・手続き料金表2）のままで、A4本文幅のスクリーンショットで項目名が1行に収まり折り返し・はみ出しがないことを確認。埋め込みスクリプトの構文チェック済み。コミット`44231cc`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`firebase deploy --only hosting:estimateContract --project task-app-493716`、公開ページで新名称が3箇所にあり旧名称が残っていないことを確認）。ログイン後の実機確認は未実施。
- 2026-12-10（Claude Code）: ①システム利用サービスから「Kitera使用料」5,000円/社（`kitera`）を削除（入力画面のチェックボックス・`calc()`内`ostItems`・`monthlyFeeTableHtml()`内`officeRows`の3箇所。コード内にKitera表記は他になし）。②税抜表記を追加：入力画面のシステム利用サービス見出し直下に「金額はすべて税抜です」（`notice`）を表示、料金明細（`detailBreakdownHtml()`）のシステム利用サービス表の見出しを「金額」→「金額（税抜）」に変更。見積書は既存の「月額（税抜）」見出し、月次報酬一覧は既存の「月額・年額報酬（税抜）」見出しと注釈で足りるため無変更。既存の単価・料金計算ロジック・他の注釈は無変更。nodeハーネスで単体の料金表を出力しEdge headlessでPDF化、4ページ（月次報酬一覧2・手続き料金表2）のままでKitera行がないことを確認。埋め込みスクリプトの構文チェック済み。コミット`870e1d0`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`firebase deploy --only hosting:estimateContract --project task-app-493716`、公開ページにKitera表記がなく、「金額はすべて税抜です」・「金額（税抜）」が含まれることを確認）。ログイン後の実機確認は未実施。
- 2026-12-10（Claude Code）: システム利用サービスに2項目を追加。①「オフィスST タレントマネジメント」500円/名（`ostTalent`、従業員数×単価、「オフィスST 勤怠」の直後）、②「オフィスST ストレスチェック（年額）」400円/名（`ostStressCheck`、従業員数×単価、「年末調整 従業員専用ダイヤル（年額）」の直後。年額の扱いは「オフィスST 年末調整（年額）」と同じく名称に（年額）を付けるのみ）。入力画面のチェックボックス・`calc()`内`ostItems`・`monthlyFeeTableHtml()`内`officeRows`の3箇所に追加し、見積書・料金明細は`calcResult.items`経由、月次報酬一覧（単体・確認用・締結用）は`monthlyFeeTableHtml()`経由で反映。既存項目・単価・料金計算ロジック・月次報酬一覧の注釈は無変更。nodeハーネスで単体の料金表を出力しEdge headlessでPDF化、変更前後とも4ページ（月次報酬一覧2・手続き料金表2）でページ数増加なしを確認。埋め込みスクリプトの構文チェック済み。コミット`bc9d912`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`firebase deploy --only hosting:estimateContract --project task-app-493716`、公開ページに2項目のチェックボックス・計算定義・料金表行が含まれることを確認）。ログイン後の実機確認は未実施。
- 2026-12-10（Claude Code）: システム利用サービスを修正。①入力画面の説明文「元Excelの月次サービス一覧にある任意項目です。…（複数選択可）。」を削除。②「オフィスST 勤怠（B契約あり）250円/名」（`ostWebKintaiSet`）を入力画面・`calc()`内`ostItems`・`monthlyFeeTableHtml()`内`officeRows`から削除し、「オフィスST 勤怠（B契約なし）300円/名」（`ostKintai`）の名称を「オフィスST 勤怠」に変更。③「オフィスST 給与（A契約あり）」（`ostKyuyo`）を300円/名→200円/名に変更（入力画面・`ostItems`・`officeRows`）。見積書・料金明細は`calcResult.items`経由、月次報酬一覧（単体・確認用・締結用）は`monthlyFeeTableHtml()`経由で反映。「オフィスST 給与（A契約なし）」400円/名・「オフィスST 労務（A契約あり）」300円/名・料金計算ロジックは無変更。料金表は1行減るのみでページ数増加なし。埋め込みスクリプトの構文チェック済み。コミット`027efe6`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`firebase deploy --only hosting:estimateContract --project task-app-493716`、公開ページで説明文・勤怠（B契約あり）・旧表記が消え、給与（A契約あり）200円/名・「オフィスST 勤怠」300円/名になっていることを確認）。ログイン後の実機確認は未実施。
- 2026-12-10（Claude Code）: 労務サポート基本料の標準を15,000円→20,000円に変更。①単体の料金表（`printFeeTable()`）の固定表記「15,000円〜」→「20,000円〜」、②確認用出力（`printConfirmationSet()`）・締結用セット（`printSigningSet()`）の料金表でA未選択時の表記「15,000円〜」→「20,000円〜」（A選択時は従来どおり入力値を表示）、③労務サポート基本料入力欄（`serviceABaseAmount`）の初期値15000→20000（手入力での変更は従来どおり可能）。「A. 労務サポート契約」見出しのタグは「基本料＋従業員数単価」で金額表記がないため変更なし。処遇改善加算サポート基本料（A契約なし15,000円／A契約あり5,000円）・給与計算・従業員数単価・システム利用サービス・料金計算ロジック（`getServiceABase()`で入力値を取得）は無変更。置換前後で文字数が同じため料金表のレイアウト（2ページ）への影響なし。埋め込みスクリプトの構文チェック済み。コミット`f053c10`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`firebase deploy --only hosting:estimateContract --project task-app-493716`、公開ページで「20,000円〜」・初期値20000になり「15,000円〜」が残っていないことを確認）。ログイン後の実機確認は未実施。
- 2026-11-13（Claude Code）: スポット手続きに①「見積書備考」入力欄（複数行、`spotEstimateNote`）を追加し、スポット見積書の末尾に［備考］として表示（未入力時は非表示、請求書・領収書には出さない。顧問契約の見積書備考`estimateNote`とは別欄）。②スポット明細の単価を入力欄化（`updateSpotItemUnit()`）。初期値は対象区分に応じた標準単価、書き換えると金額・小計・消費税・源泉所得税・合計を再計算し、見積書・請求書・領収書に反映。手修正した単価は件数・対象区分の変更でも引き継ぎ（`customUnit`）、チェックを外す・「明細クリア」・標準単価と同額への修正で標準単価に戻る。修正済み行は黄色表示と標準単価を併記。手入力明細も同じ欄で単価修正可。顧問契約側の計算・手続き名編集・割引機能は無変更。nodeハーネスで再計算・引継ぎ・リセット・帳票反映・備考の見積書限定表示を確認。コミット`188dbdb`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`firebase deploy --only hosting:estimateContract --project task-app-493716`、公開ページに`updateSpotItemUnit`・`spotEstimateNote`が含まれることを確認）。ログイン後の実機確認は未実施。
- 2026-11-04（Claude Code）: `firebase.json` の全パス（`**`）に `Cache-Control: no-cache` ヘッダーを追加（利用者承認済み）。従来は `max-age=3600` でブラウザに最大1時間キャッシュされ、2026-11-04 のアカウント追加時にパートさんがログインできない事象の原因になった可能性があったため。ポータルと同じ `**/*.@(js|css|html)` 指定ではルートURL（`/`）に効かないことを確認したので `**` に追加した。`firebase deploy --only hosting:estimateContract --project task-app-493716` でデプロイし、`/`・`/index.html`・`/icons/favicon.svg` が `no-cache` になり、COOP ヘッダーとページ本体は従来どおりであることを確認。
- 2026-11-04（Claude Code）: ログイン許可アカウント（`public/index.html` の `ALLOWED_EMAILS`）にパートさん `soeda@saitoh-sr.com` を追加（利用者承認済み）。`firebase deploy --only hosting:estimateContract --project task-app-493716` でデプロイし、公開ページの `ALLOWED_EMAILS` に反映されていることを確認。利用者がポータル管理設定で権限をオンにし、全アプリへのログインを確認して作業完了（2026-11-04）。
- 2026-11-04（Claude Code）: 確認用セット出力の画面表記を「セット」なしに変更（ボタン「確認用セット出力」→「確認用出力」、見出し「確認用セットに含める書類」→「確認用に含める書類」、説明文「確認用セット出力：」→「確認用出力：」、関連コードコメントも統一）。「締結用セット出力」・出力内容・ファイル名（`お見積書一式`等）・計算ロジックは無変更。nodeハーネスで出力内容・ファイル名が変更前と同じことを確認。コミット`fa7ad83`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（公開ページに「確認用セット」の表記が残っていないことを確認）。
- 2026-11-04（Claude Code）: ①「月次オプション」を「システム利用サービス」に名称変更（入力画面の見出し〈旧「オフィスステーション・その他月次利用料」〉、料金計算明細の表見出し・小計、月次報酬一覧の見出し。見積書には該当見出しなし）。②確認用セット出力に書類選択チェック欄（お見積書／料金計算明細／業務委託契約書（案）／料金表、初期値は全チェック）を追加し、チェックした書類のみを従来順で1つにまとめて出力。0件時は通知のみ。ファイル名は4つ全部＝`お見積書一式`、一部＝選択書類名を「・」で連結（`printConfirmationSet()`）。③A・B・C未選択でもシステム利用サービスのみで確認用セット（見積書・料金明細・料金表）を出力可能に。A・B・C未選択時は「業務委託契約書（案）」チェックを自動で外して選択不可（`updateConfirmContractCheckbox()`、A・B・C再選択時は自動で外した場合のみチェックを戻す）。料金明細はA・B・C未選択時にシステム利用サービス前の改ページを省略。B単独選択時は従来どおり契約書を生成できない旨を通知。締結用セット・料金表単体ボタン・料金計算ロジックは無変更。nodeハーネスで各ケース（オプションのみ／一部選択／0件／全選択）を確認、Edge headlessでPDF化し全選択時のページ数が変更前と同じ12ページ、料金表は4ページのままであることを確認。コミット`526ffd7`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`firebase deploy --only hosting:estimateContract --project task-app-493716`、公開ページに新コードが含まれることを確認）。ログイン後の実機確認は未実施。
- 2026-11-04（Claude Code）: 月次報酬一覧・手続き料金表の右上「社会保険労務士齊藤事務所」の下に出力日（例：2026年11月4日現在）を自動表示。`feeTableAsOfDateText()`を追加し、`monthlyFeeTableHtml()`・`feeTableBodyHtml()`の事務所名表示に連結（単体の料金表・確認用セット・締結用セットの料金表すべてに反映）。料金計算ロジック・見積書・料金明細・契約書は無変更。Edge headlessでPDF化し、変更前後とも料金表は4ページ（月次報酬一覧2ページ・手続き料金表2ページ）でページ数の増加・はみ出しがないことを確認。コミット`b4f02f1`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`firebase deploy --only hosting:estimateContract --project task-app-493716`、公開ページに`feeTableAsOfDateText()`が含まれることを確認）。ログイン後の実機出力確認は未実施。
- 2026-11-04（Claude Code）: 月次オプション「オフィスST 労務（A契約あり）」「オフィスST 給与（A契約あり）」の単価を200円/名→300円/名に改定（チェックボックス表示・`calc()`内オプション配列の`price`・`monthlyFeeTableHtml()`内`officeRows`の3箇所×2項目）。見積書・料金明細・契約書は`calcResult`経由、月次報酬一覧（単体・確認用セット・締結用セット）は`monthlyFeeTableHtml()`経由で反映。「A契約なし」（400円/名）・料金計算ロジックは無変更。JS構文チェックのみ実施（ログイン後の実機確認は未実施）。コミット`7e15e9b`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`firebase deploy --only hosting:estimateContract --project task-app-493716`、公開ページで両項目が300円/名になっていることを確認）。
- 2026-10-14（Claude Code）: 見積書の割引（割引名・割引額）を料金明細の合計欄と契約書全5パターンの報酬額（【割引】表）にも反映。割引入力が無い場合は従来どおり。見積書備考・料金計算ロジックは無変更。コミット`78b417c`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`firebase deploy --only hosting:estimateContract --project task-app-493716`、公開ページに`contractDiscountHtml`が含まれることを確認）。
- 2026-10-14（Claude Code）: 見積書（顧問契約）に割引入力欄（割引名・割引額、見積書のみ反映）と見積書備考欄を追加。料金計算ロジック・料金明細・契約書・契約書補足は無変更。コミット`85b9eac`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`firebase deploy --only hosting:estimateContract --project task-app-493716`、公開ページに新入力欄が含まれることを確認）。
- 2026-09-07（Claude Code）: 月次オプションに「オフィスST 給与（B契約あり）」100円/名を、既存の「オフィスST 給与（A契約あり）200円/名」の直前に追加（チェックボックス・`calc()`内`ostItems`配列・`monthlyFeeTableHtml()`内`officeRows`配列の3箇所）。人数入力は既存の共有`payrollCount`欄をそのまま使用し、見積書・料金計算明細への反映は既存実装（`calcResult.items`の汎用走査）により自動対応。月次報酬一覧（単体・一式セット両方）の注釈末尾に「※給与計算ソフトについてはご希望に応じてご相談ください。」を追加。既存の料金計算ロジック・他の月次オプション項目・契約書テンプレートは無変更。Node.js＋jsdom（労働条件通知書アプリ側のものを一時的に借用、検証後は削除・リポジトリに含めず）で新項目単体の金額計算、既存項目との併用、見積書・料金明細・単体/一式セット両方の月次報酬一覧への反映を確認済み（ブラウザでのログイン後の実機確認は未実施）。コミット`8463432`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了。
- 2026-08-29（Claude Code）: ①セット出力・料金表単体出力のファイル名を変更（確認用セット＝`お見積書一式`、締結用セット＝`業務委託契約書`、料金表単体は現状維持）。②確認用セットのみ契約書タイトルを「業 務 委 託 契 約 書（案）」に変更（締結用セット・単体`printContract()`は無変更）。③`getContract5`（A+B+Cパターン）の「3．処遇改善加算サポート契約」タイトル直前に改ページを追加（この見出しは`getContract5`にのみ存在するため他4パターンはコード変更なし、5パターン全て動作確認済み）。④料金表の印刷スタイルを`.fee-table-section`クラスにスコープし、単体出力・セット出力の料金表部分で同一スタイル（フォントサイズ・行間・表の余白）に統一（`@page`余白は単体出力のみ12mm、セット出力の他帳票には影響させない設計）。⑤手続き料金表の注釈末尾に2行追加（対応可否・追加見積りの案内）。既存の料金計算ロジック・スポット手続き出力（見積書/請求書/領収書）は変更なし。コミット`22c2fa9`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了。

- 2026-08-29（Claude Code）: PDF出力ボタンを「①📋確認用セット出力（見積書→料金明細→契約書→料金表）」「②✍️締結用セット出力（契約書→料金明細→料金表）」「③💰料金表を出力（現状維持）」の3ボタンに再編。契約開始日を`type="date"`に変更し、選択時に契約終了日へ翌年7月31日を自動入力（手動修正は可能）。既存の料金計算ロジック・帳票内容・スポット手続き出力は変更なし。コミット`9618e19`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了。

- 2026-08-28（Claude Code）: 料金計算明細（`detailBreakdownHtml()`）の「月次オプション」テーブル直前に`<div class="page-break"></div>`を追加。既存の`.page-break`クラス（`break-before: page`）を利用した改ページ位置の修正のみで、金額・項目・計算ロジックの変更はなし。コミット`7b10782`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了。

- 2026-08-28（Claude Code）: 月次報酬一覧（`monthlyFeeTableHtml()`）の「月次オプション」h2直前に`<div class="page-break"></div>`を追加。改ページ位置の修正のみで、金額・項目・計算ロジックの変更はなし。コミット`d805188`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了。

- 2026-08-21（Claude Code）: 料金計算明細（`printDetail()`）の顧問先名表示を「顧問先名：株式会社〇〇」から「株式会社〇〇 御中」に変更。ラベル「顧問先名：」を削除し、社名の後に「 御中」を付与。金額・計算ロジック・他の帳票は変更なし。コミット`7cd9aaa`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了。

- 2026-08-14（Claude Code）: 業務委託契約書テンプレート（`getContract1`〜`5`）の署名欄・改ページを修正。①甲側の署名欄を「代表者」ラベル＋空白の署名スペースがある元の形式に戻した（前回改訂で削除していたもの。乙側「代表者　齊藤 広幸」は維持）、②`.section`（各条タイトル）に`break-after: avoid`を追加し、タイトルのみ前ページに残らないようにした、③全5パターンの「報酬額」条の直前に`<div class="page-break">`を挿入、④全5パターンの署名欄（`signatureBlock`）の直前に`<div class="page-break">`を挿入。5パターン全てに適用。料金計算・PDF出力ロジックは変更なし。ブラウザでの目視確認後、コミット`f070a2e`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`found 1 files in public`でindex.html以外は含まれないことを確認）。

- 2026-08-14（Claude Code）: 業務委託契約書テンプレート（`getContract1`〜`5`）を改訂。①条番号を1から連番で整理（新設の「報酬の改定」条を含め、重複・抜けを解消）、②「補足」を条番号なし・背景色なしの`.section-note`表記（［補足］）に変更、③【労務サポート契約の確認事項】に台帳登録変更時の文言を追記、④【処遇改善加算サポート契約の確認事項】に健康保険料・介護保険料合算表示時の取り扱いを追記、⑤共通確認事項の後・契約期間の前に「報酬の改定」条（改定日の２ヶ月前までに書面又は電磁的方法により通知）を新設、⑥署名欄の甲側「代表者」空白行（押印欄）を削除し電子署名のみの形式に統一（乙側の「代表者　齊藤 広幸」は維持）。5パターン全てに適用。料金計算・PDF出力ロジックは変更なし。ブラウザでの目視確認後、コミット`cf439c3`をpush、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`found 1 files in public`でindex.html以外は含まれないことを確認）。

- 2026-08-14（Claude Code）: `printFeeTable()`に印刷専用スタイル（`feeTableStyle`）を追加し、月次報酬一覧・手続き料金表の印刷/PDF出力が2ページ以内に収まるよう調整。金額・帳票項目・計算ロジックの変更はなし。コミット`d6bf14a`をpush後、Firebase Hosting（`saitoh-sr-estimate-contract`）へデプロイ完了（`found 1 files in public`でindex.html以外は含まれないことを確認）。
- 2026-08-06（Claude Code）: Firebase Hosting + Google認証（ホワイトリスト方式）を追加し、Firebase Hostingサイト`saitoh-sr-estimate-contract`を作成・デプロイ完了。正本を`public/index.html`へ移動。`firebase.json`/`.firebaserc`を新規作成。既存の料金計算・PDF出力ロジックは無変更。OAuth設定・GitHub Pages無効化・実ブラウザでのログイン確認は未実施（NEXT_ACTION参照）。
