# 自動試験の保証点検　対象と評価

基準は `main` の `0fcbda7d9fa482248a3704fdbbd7e65654206333`。2026年11月19日に計画・差分レビュー担当が点検した。判断と優先順位は[結果](自動試験の保証点検_0fcbda7_結果.md)にまとめた。以下の行番号はすべて基準版のもの。

## 対象をどのように確定したか

| 入口 | 選択・合否が意味すること | 今回の照合 |
|---|---|---|
| `test-game.ps1 -Area all`、ゲーム内部動作のBAT、`npm run test:blackbox` | 発見したNode全件を最大6ファイル並行で処理し、PowerShellの6領域と人物補助を通す。親は両方の終了と報告を確認する | NodeとPowerShellを個別に全件観測。標準親の受渡し・不正報告・pipe未終了は隔離した全件ランナー自身の回帰試験で確認した |
| `npm test`、`test:full`、`test:serial` | Node既定探索。ファイル並列2／2／1。ファイル名で `scripts/test-impact-map.js` も読み込み対象になり得る。このモジュールに登録試験はない | 113本を明示する標準全領域の名簿と照合。既定探索の総件数には基準版での実測値を置かない |
| `test:fast`、`test:slow` | `test/` 以下を再帰探索。低速は `project-validation`、`project-validation-runtime`、`source-contracts`、`source-contracts-mutations`、各 `.test.js`。残る109本がfast | 合計113本、重複なし。fastも機能名による軽量保証・実行時間の上限を約束する入口ではない |
| `test:affected` | Git差分または予定パスからNode、設定検査、到達すべき最後のPS領域、人物補助と構文検査を選ぶ。未知パス等で全領域に戻る | 基準treeの追跡1,268パスを現行91規則で再分類。未知0、無視33、明示の全件フォールバック114。提案パスや未知パスの振舞い自体も選択器の試験対象 |
| `test-game.ps1 -Area <領域>` | source-contracts、scene-images、configuration-assets、chat-memories、saves、grok-networkの順に指定領域までを累積実行。領域3に人物補助8グループが付く | 最終領域まで `-SkipNodeUnitTests` で実行。人物補助を含め成功。開発用の省略スイッチには領域による組合せ制約がある |
| `node test-support/run-character-powershell-acceptance.js` | 共通全領域の成功と清掃を確認後、合成人物1／2／3／5人をそれぞれ渡し、人数・領域・停止と清掃の出力を確認する。個別子はNode本体と共通の人物補助を省略 | 別入口。実装と `character-powershell-acceptance.test.js` の正常・準備失敗・子失敗・回収不能の判定を照合した。今回、5段階を実際の人数別プロセスで再演する通し試験は省いた。共通制御の模擬結果と区別する |
| `validate-project.ps1`、設定・素材のBAT | 支援を事前検査し、設定・文書・素材・人物パッケージ・孤立参照等の異常と警告を集約する。Nodeの構文／人物契約／画像保管庫の検査も利用する | 9本のvalidation内訳と呼出元を照合。正常・欠落・壊れた設定・複合入力は隔離したproject-validation系列で検査。現用のセーブ／画像を使った独立実行は対象外 |
| デモ／Grok起動基盤検査のBAT、`bootstrap:demo` | PowerShellラッパーまたはNodeのbootstrap-onlyで起動設定を通す | 入口と試験用複製での挙動を確認。保存済み実キーや実サービスの疎通は対象外 |
| `typecheck` | あらすじのサーバー・画面JS、型宣言と正常・不正な型ケースをコンパイル。実行コードを出力しない | 既存の `typecheck.test.js:9` が実コンパイラーの終了値と読込一覧を照合する。製品JSはあらすじ2本とimportされたvalidationの計3本 |
| `tools/check-review-candidate.ps1` と専用試験 | ステージと記録の一致、保護パス、BOM・改行、調整文書の閉鎖と承認済みtreeを検査 | 標準ゲーム試験とは別に `tools/tests/check-review-candidate.tests.ps1` を実行。専用一時Gitで24件合格 |

[npmの入口](../../ゲーム本体/node-server/package.json)・[探索と分割](../../ゲーム本体/node-server/scripts/run-fast-tests.js)・[影響規則](../../ゲーム本体/node-server/scripts/test-impact-map.js)・[実行アクションの構築](../../ゲーム本体/node-server/scripts/run-affected-tests.js)・[全領域の親](../../ゲーム本体/test-game.ps1)・[設定検査の親](../../ゲーム本体/validate-project.ps1)・[型検査設定](../../ゲーム本体/node-server/tsconfig.typecheck.json)

Nodeの現行試験ディレクトリを逆にたどると113本すべてが全件入口で見つかる。43本のPowerShellには製品側8本（人物管理・登録解除・ガード・取引、キー管理2本、起動2本）も含まれる。PowerShell表では製品ガード、独立入口、親の判定、支援への委譲を区別した。8グループは登録パッケージ・巻戻し・セーブ参照・立ち絵一括、ガード操作、解除時の衝突・待受・巻戻し。実行順／責務別の分割スクリプトを独立試験として水増ししない。[人物グループ入口](../../ゲーム本体/tests/areas/character-lifecycle/run-group.ps1)

[前回の台帳](自動試験点検_台帳.md)の基準 `669de55` と比べ、Nodeファイル数とPSファイル数は同じ。登録・展開位置は1,659から1,673、実行ケースは2,053から2,072、スイートはともに2。直接assertの構文抽出は当時15,653、今回15,858。集計単位はファイル本文の呼出式で、文字列として埋め込んだ子のプログラム、実行回数、保証件数とは異なる。以前の評価をそのまま転用せず、8本の変更試験と関連するfixture・選択器・全件ランナー・背景取引を含め、現行ソースから全表を取り直した。

## ケースの読み方

- Node表の左端は「何が崩れると困るか」を表す試験名、または生成式と登録位置。次に操作、分岐、観測値、期待を置いた。直接比較の行を併記し、下位ケースや共通関数へ判定を委ねる場合はその根拠を示す。「接点」は本体・解決できた補助の呼出先で、条件付きの準備や差し替え可能なfetchも含む。HTTPだけでは実サービスへの送信を意味しない。ファイル全体のimportやVM使用が各ケースに一律に当てはまるわけではない。
- 2,074件の実行イベントを1,653の実登録行に照合した。別の20行は `scenario` の入力定義で、2本のファイルの展開先と試験名の指紋を照合した。登録名が固定のケースは名前と合否、生成名にはファイル内で一意だった名称指紋（UTF-8の試験名のSHA-256先頭12桁）を付した。入力は登録行・外側の反復・列挙元からたどれる。イベントと定義の未対応はいずれも0。
- 表は現行ソースの構文と実行イベントを機械照合し、機能上の意義は次の逆引き・結果文書で比較した。判定式の抜粋では長い式・本文・画像・正規表現を省略し、全条件は判定行に残した。行番号が同じ複数のassertは同じ行に集約した。フック、fixture内の事前検査、子に文字列で渡すコードは個別登録の数に入らない。各分岐の実行頻度や製品の行カバレッジを測ったものではない。
- PowerShellは構文木を照合し、`Assert-*`、`Add-ValidationError/Warning`、`Add-CheckFailure`、対象コレクションへの追加、例外・終了、検査関数の呼出し等の計1,338箇所を参照化した。領域入口の失敗、警告のみ、子の終了判定は効き方が異なる。表外の条件式・戻り値・ネイティブの終了値は親の使用箇所・関数定義と一緒に読む。領域全体の実行では各負例の分岐通過までは個別記録していない。

## 重要動作からの逆引き

| 破損したときに利用者へ及ぶこと | 正式な操作・確定境界 | 正常と異常を識別する観測 | 評価 |
|---|---|---|---|
| セーブ上書き・削除で主と予備を同時に失う、別世代を消す | `src/storage/save-repository.js:143,166,243,395` の読取り・書込み・削除 | 複数世代の保存後、故障位置を切替え、残ったバイト、再読込、読取り失敗時にrenameが始まらないこと、古い世代への409を判定。`persistence-integration:3710,4218,4342,4416,4518,4565` | 直接。HTTPのステータスだけに弱めるとファイル保持の観測を失う |
| ロードを中止した後、古い非同期処理が別のスロット・画面を上書き | ロード準備→確定→描画、復元失敗時の操作停止 | `browser-save-load:3144,3163,3186,3198,3227,3254` は確定前失敗・後続操作の有無・確定後のclose失敗で、どの状態が残るべきかを対照。終了場面3方式は `persistence-integration:2418` の実HTTP保存・再読込へつながる | 状態と永続化を直接判定。物理端末の描画位置と復帰時の見え方は実機 |
| 会話の表示だけ失敗したのに同じ要求を再送する、記憶や確定分が二重反映される | ブラウザのターン確定、サーバーの要求再生 | `browser-chat-flow:1995,2457,2493` が確定済みターン、POST回数、再送本文を観測。`gameplay-api-integration:4066,4494,4526` は表示名・設定変更・型不正の前後で再利用と再試行を検査 | 状態・要求・モック到達回数を別々に検出。実モデルが自然な返答をするかは範囲外 |
| 画像の保存失敗後にもう一度外部生成し、余分な送信が発生 | `src/services/scene-image-generator.js:116,145,290,346` の送信済み記録と保留結果 | `api-scene-images:995–1005` は外部生成1回、保存試行2回、同じID、異本文の409を照合。`scene-image-api-integration:1329` はローカル外部HTTPからの障害で保存と二度目の生成が起きないことを照合 | 通常の再送は直接。送信済み記録が満杯になる独立した境界は結果文書の候補3 |
| 画像削除が成功を返しても元画像や縮小版が残る、外の実体を消す | 保管庫の削除・再開・サムネイル生成 | `scene-image-deletion:36,66,87,145,174` が実体の消失、再試行、サムネイルとの直列化、リンク先の生存を検査。`scene-image-api-integration:2477` は応答喪失と再起動を通す | 直接。アルバムの表示だけでは回収できない誤り |
| 人物一括更新の確認で利用者に示す枠が減る、確定時に他の画像が変わる | `character-manager.ps1:1490` が枠を列挙し `character-management/app.js:1228` が表示 | `character-management-batch:859` は3人分の正本・配信両方を実バイト比較。個別確認は925–927で64枠を検証。一括の確認応答は908–913でID・操作・保護状態を検証 | 正式配置は直接。一括確認の全枠一致には候補1。目視の見やすさは実機 |
| 背景更新中の競合・中断で別ルートを巻き込み、再起動後に半端な素材を採用 | `src/background-management/session.js:197,239` と `transaction.js:275,350,419` | `background-management-transaction:29,90,147,216,246,278` は同長改変、失敗／復旧失敗、退避内容、別プロセスと別ルート、段階別中断、リンク拒否を区別。`browser-background-management:358` は画面から実HTTPで取消と確定を通す | 直接。キャッシュや画面の通知だけで終わらずファイルと次回操作まで観測する |
| 古い確認ダイアログを承認すると、既に切り替えた人物・設定を変更する | 編集対象の再照合と確定直前の所有者検査 | `browser-settings-confirmations:180,258,368,380` が対象差替え、二重クリック、呼出直前の再確認と要求数を判定。`browser-story-encounter:639,723,819` は遅い画像準備と後続状態を対照 | 模擬イベントから実状態への接続を直接観測。端末のタッチ、フォーカス移動、音は別境界 |
| ゲーム決済・背景・画像に不整合が生じる | 対局のルールと画面側決済、確定時の背景・外見採取 | `roulette:12,26,39,47` が配当、ゼロ、二重決済、偽結果、型不正。`browser-roulette-flow` は模擬タイマー・盤面と決済。`gameplay-api-integration:3853` は固定した外見・背景の要求をローカルGrok境界で検査 | 純粋計算、画面からの呼出しとリクエストの各境界を維持 |
| エラー時の診断に応答内容を残す、診断失敗が本来のエラーを隠す | ブラウザ報告→検証→診断書込み、HTTPエラー応答 | `diagnostics:25` と `gameplay-api-integration:4117,4174,4224` は合成目印の不在、許可された項目、診断失敗後にも元の失敗が返ることを判定 | 直接。未知のすべての文字列・将来追加されるログ出力先の完全性までは未確認 |
| 設定・配線・型の欠落に気付かず配布する | 設定検査の事前読込、配信物、コンパイラー | `source-contracts-mutations:166` は接続の取り外しで対応する動作試験が落ちることを確認。等価な局所書換えを許す対照もある。`project-validation(-runtime)` が複製入力の欠落・BOM・複合不正を検査。`typecheck:9` がコンパイルの対象も照合 | 静的な配置・語彙に固有の保証がある。業務動作、レイアウト、画面読み上げは別に評価する |
| 試験子が中断したのに親が合格、または停止前に清掃 | `run-full-node-tests.js:178` と `tests/node-suite-support.ps1:54–86` が子・報告を審査 | `full-node-suite:45,69,582,652,758,808,898,981` が負例、pipe、保持と清掃を確認。`character-powershell-fixture-cleanup:298` は実子の停止前後と清掃失敗を注入。`shutdown:28,456,643` が取得済みのリスナーやガードの寿命を検査 | 失敗伝播・所有権は直接。件数の足し合わせだけ壊れた場合の回帰に候補2 |

上表の短縮名は下記の同名 `.test.js`、`src/` は `ゲーム本体/node-server/src/` を指す。ケースの一般化には限界がある。例えばルーレットの全賭け種別を判定しても音の聞き分けは確認できず、HTTPが200でも利用者が管理画面で全変更を確認できるとは限らない。保証境界の実機側は[実機確認チェックリスト](../実機確認チェックリスト.md)を参照。

## 単独登録を持たない支援と検査CLI

支援ファイルは入力の組立、HTTPやプロセスの所有、合否の集約等を複数の試験へ提供する。下表は実装名を指定する基準版の呼出元を示す。動的な関数注入はケース内の準備・比較を参照。

| 支援／CLI | 主な参照元（行はファイルごとの最初の参照） |
|---|---|
| [affected-result-reporter.js](../../ゲーム本体/node-server/test-support/affected-result-reporter.js) | `run-affected-tests.js@168` |
| [app-dialog-fixture.js](../../ゲーム本体/node-server/test-support/app-dialog-fixture.js) | `browser-adventure-settings.test.js@10`、`browser-app-dialogs.test.js@6`、`browser-asset-restrictions.test.js@5`、`browser-audio.test.js@6`、`browser-background-management.test.js@8`、`browser-character-profiles.test.js@5`、`browser-chat-customization-settings.test.js@5` ほか18ファイル |
| [background-audio-baseline.json](../../ゲーム本体/node-server/test-support/background-audio-baseline.json) | `character-runtime-fixture.js@17`、`api-gameplay.test.js@21`、`bootstrap.test.js@98`、`gameplay-api-integration.test.js@17`、`persistence-integration.test.js@23` |
| [background-management-fixture.js](../../ゲーム本体/node-server/test-support/background-management-fixture.js) | `background-management-transaction.test.js@8`、`background-management.test.js@9`、`browser-background-management.test.js@9`、`full-node-suite.test.js@396` |
| [browser-situation-fixture.js](../../ゲーム本体/node-server/test-support/browser-situation-fixture.js) | `browser-situation-mode.test.js@16`、`character-optional-expressions-runtime.test.js@17`、`chat-situation.test.js@35`、`gameplay-api-integration.test.js@26` |
| [character-manager-test-worker.js](../../ゲーム本体/node-server/test-support/character-manager-test-worker.js) | `character-optional-expressions-runtime.test.js@14`、`character-optional-expressions.test.js@11` |
| [character-manager-test-worker.ps1](../../ゲーム本体/node-server/test-support/character-manager-test-worker.ps1) | `character-manager-test-worker.js@9` |
| [character-optional-expressions-fixture.js](../../ゲーム本体/node-server/test-support/character-optional-expressions-fixture.js) | `character-management-batch.test.js@17`、`character-management.test.js@12`、`character-optional-expressions-runtime.test.js@25`、`character-optional-expressions.test.js@13` |
| [character-powershell-fixture.js](../../ゲーム本体/node-server/test-support/character-powershell-fixture.js) | `character-manager-test-worker.js@6`、`character-optional-expressions-fixture.js@4`、`run-character-lifecycle.js@7`、`run-character-powershell-acceptance.js@8`、`bootstrap.test.js@23`、`character-lifecycle.test.js@11`、`character-management-batch.test.js@26` ほか7ファイル |
| [character-runtime-fixture.js](../../ゲーム本体/node-server/test-support/character-runtime-fixture.js) | `background-management-fixture.js@10`、`browser-situation-fixture.js@12`、`character-powershell-fixture.js@5`、`project-validation-fixture.js@6`、`adventure-settings.test.js@19`、`api-chat.test.js@15`、`api-gameplay.test.js@22` ほか23ファイル |
| [isolated-resources.js](../../ゲーム本体/node-server/test-support/isolated-resources.js) | `browser-situation-fixture.js@13`、`run-character-powershell-acceptance.js@7`、`adventure-settings.test.js@18`、`api-chat.test.js@16`、`background-management.test.js@14`、`bootstrap.test.js@20`、`browser-adventure-settings.test.js@11` ほか30ファイル |
| [local-http.js](../../ゲーム本体/node-server/test-support/local-http.js) | `browser-situation-fixture.js@14`、`character-optional-expressions-fixture.js@6`、`adventure-settings.test.js@20`、`api-chat.test.js@17`、`browser-adventure-settings.test.js@13`、`browser-chat-flow.test.js@17`、`character-definition.test.js@28` ほか22ファイル |
| [project-validation-fixture.js](../../ゲーム本体/node-server/test-support/project-validation-fixture.js) | `background-management-fixture.js@11`、`bootstrap.test.js@24`、`project-validation-runtime.test.js@6`、`project-validation.test.js@15` |
| [prompt-budget-fixture.js](../../ゲーム本体/node-server/test-support/prompt-budget-fixture.js) | `chat-prompt.test.js@21` |
| [run-character-lifecycle.js](../../ゲーム本体/node-server/test-support/run-character-lifecycle.js) | `project-validation-fixture.js@207`、`character-lifecycle.test.js@14`、`character-powershell-fixture-cleanup.test.js@171`、`source-contracts.test.js@1367`、`test-support.ps1@874`、`files-and-documents.ps1@103` |
| [run-character-powershell-acceptance.js](../../ゲーム本体/node-server/test-support/run-character-powershell-acceptance.js) | `character-manager-test-worker.js@7`、`character-optional-expressions-fixture.js@5`、`project-validation-fixture.js@7`、`run-character-lifecycle.js@8`、`character-definition.test.js@30`、`character-lifecycle.test.js@13`、`character-optional-expressions-runtime.test.js@13` ほか4ファイル |
| [scenario-concurrency.js](../../ゲーム本体/node-server/test-support/scenario-concurrency.js) | `character-optional-expressions-runtime.test.js@10`、`character-optional-expressions.test.js@7`、`full-node-suite.test.js@9` |
| [script-function-source.js](../../ゲーム本体/node-server/test-support/script-function-source.js) | `browser-situation-fixture.js@15`、`browser-adventure-configuration.test.js@1`、`browser-adventure-settings.test.js@1`、`browser-asset-restrictions.test.js@6`、`browser-blackjack-flow.test.js@6`、`browser-character-profiles.test.js@6`、`browser-chat-customization-settings.test.js@6` ほか22ファイル |
| [source-contracts-fixture.js](../../ゲーム本体/node-server/test-support/source-contracts-fixture.js) | `affected-tests.test.js@734`、`source-contracts-mutations.test.js@9`、`source-contracts.test.js@8` |
| [stage-one-adventure-fixture.js](../../ゲーム本体/node-server/test-support/stage-one-adventure-fixture.js) | `adventure-settings.test.js@25`、`browser-story-choices.test.js@14`、`persistence-integration.test.js@35` |
| [story-ui-fixture.js](../../ゲーム本体/node-server/test-support/story-ui-fixture.js) | `browser-story-choices.test.js@8`、`browser-summary-disclosure.test.js@6` |
| [check-js-syntax.js](../../ゲーム本体/node-server/scripts/check-js-syntax.js) | `test-impact-map.js@238`、`affected-tests.test.js@986`、`check-js-syntax.test.js@17`、`project-validation-runtime.test.js@141`、`runtime.ps1@136` |
| [create-placeholder-portraits.js](../../ゲーム本体/node-server/scripts/create-placeholder-portraits.js) | `test-impact-map.js@179`、`affected-tests.test.js@863`、`placeholder-portraits.test.js@9`、`project-validation-runtime.test.js@195`、`character-tools.ps1@10` |
| [inspect-character-settings-impact.js](../../ゲーム本体/node-server/scripts/inspect-character-settings-impact.js) | `test-impact-map.js@215`、`character-management-batch.test.js@25`、`files-and-documents.ps1@28` |
| [inspect-scene-image-storage.js](../../ゲーム本体/node-server/scripts/inspect-scene-image-storage.js) | `test-impact-map.js@260`、`scene-image-api-integration.test.js@33`、`scene-image-deletion.test.js@10`、`scene-image-storage-inspector.test.js@7`、`validate-project.ps1@45` |
| [run-affected-tests.js](../../ゲーム本体/node-server/scripts/run-affected-tests.js) | `package.json@13`、`test-impact-map.js@240`、`affected-tests.test.js@22`、`test-suite-selection.test.js@76` |
| [run-fast-tests.js](../../ゲーム本体/node-server/scripts/run-fast-tests.js) | `package.json@12`、`run-affected-tests.js@7`、`run-full-node-tests.js@5`、`test-impact-map.js@234`、`affected-tests.test.js@23`、`test-suite-selection.test.js@14` |
| [run-full-node-tests.js](../../ゲーム本体/node-server/scripts/run-full-node-tests.js) | `test-impact-map.js@235`、`affected-tests.test.js@1002`、`full-node-suite.test.js@8`、`source-contracts.test.js@1349`、`node-suite-support.ps1@30`、`files-and-documents.ps1@102` |
| [test-impact-map.js](../../ゲーム本体/node-server/scripts/test-impact-map.js) | `run-affected-tests.js@6`、`affected-tests.test.js@8` |
| [validate-character-contract.js](../../ゲーム本体/node-server/scripts/validate-character-contract.js) | `test-impact-map.js@261`、`project-validation-fixture.js@151`、`affected-tests.test.js@650`、`character-definition.test.js@81`、`character-optional-expressions.test.js@207`、`03-configuration-assets.ps1@190`、`common.ps1@133` ほか2ファイル |
| [validate-character-id.js](../../ゲーム本体/node-server/scripts/validate-character-id.js) | `test-impact-map.js@262`、`affected-tests.test.js@489`、`character-definition.test.js@215`、`project-validation-runtime.test.js@173`、`common.ps1@521`、`guard-unregister.ps1@605`、`files-and-documents.ps1@159` |
| [validate-character-save-compatibility.js](../../ゲーム本体/node-server/scripts/validate-character-save-compatibility.js) | `test-impact-map.js@1169`、`affected-tests.test.js@485`、`character-save-compatibility.test.js@283`、`common.ps1@134`、`guard-unregister.ps1@163` |

## Nodeのケース別評価

### 保存・復元とデータ保護

保存世代・参照の比較、再読込と操作所有者。HTTP／ファイル間の受渡しは実I/Oケース、表示と取消は画面側のケースにまたがる。 登録・展開元 243 箇所、実行イベント 354 件。

#### browser-checkpoint-restore.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-checkpoint-restore.test.js)。直接import `../test-support/app-dialog-fixture.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `character-sessions.js`、`checkpoint-restore.js`、`medium-memory-state.js`、`medium-memory-summary-flow.js`、`memory-scopes.js`、`save-flow.js`、`story-flow.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `105:3` next loop real checkpoint restore [failure] releases busy and permits retry | `fixture.prepareNextStoryBlock@110`、`fixture.getRequests@116`、`fixture.prepareNextStoryBlock@117` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・ファイルI/O・模擬ダイアログ環境 外側反復 104 条件・反復 107,113 | `110 rejects(fixture.prepareNextStoryBlock())`、`120 equal(fixture.state.story.phase, choosing)` ／ 110–112,114,116,118–120 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 3 合格 b30f9e666b87, 6119dc1672a4, e530ac22d823 |
| `125:3` next loop background [String(result)] preserves summary and permits retry | `fixture.prepareNextStoryBlock@127`、`fixture.setBackgroundResult@129`、`fixture.prepareNextStoryBlock@130` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・ファイルI/O・模擬ダイアログ環境 外側反復 124 | `127 rejects(fixture.prepareNextStoryBlock(), SyntaxError)`、`136 equal(fixture.state.busy, false)` ／ 127,130–132,135–136 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 2 合格 be992fe0c2d1, 083a192022ad |
| `140:1` delayed checkpoint restore cannot release a replacement operation's busy | `fixture.prepareNextStoryBlock@143`、`setImmediate@144`、`fixture.setBusy@146` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・ファイルI/O・模擬ダイアログ環境 | `149 rejects(pending)`、`152 equal(fixture.setBusy(false,replacementOwner), true)` ／ 149–152 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `506:1` redo checkpoint preparation follows current mode and participants without changing its source | `loadRestoreController@514` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・ファイルI/O・模擬ダイアログ環境 | `516 equal(prepared.mode, conversation)`、`527 equal(controller.prepareRedoCheckpoint(fixture.checkpoint), null)` ／ 516–519,521,525,527 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `530:1` app assembles the real checkpoint controller for redo and state restoration | `vm.runInNewContext@535`、`fs.readFileSync@535`、`fs.readFileSync@536` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・ファイルI/O・模擬ダイアログ環境 | `539 ok(start>=0&&end>start)`、`556 deepEqual(plain(fixture.state.secretProfile), makeSecretProfile(文字列))` ／ 539,550,552–556 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `559:1` checkpoint restore preserves situation instead of collapsing it to chat | `loadRestoreController@570` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・ファイルI/O・模擬ダイアログ環境 | `572 equal(fixture.state.playStyle, situation)`、`576 throws(関数, 正規表現)`、`578 deepEqual(plain(fixture.state), before)` ／ 572–574,576,578 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `581:1` synchronous checkpoint restoration applies all saved fields without mutating input | `fixture.functions.restoreLatestTurnCheckpointState@590`、`fixture.getSessions@608`、`fixture.calls.includes@621` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `589 deepEqual(plain(fixture.state.secretProfile), makeSecretProfile(文字列))`、`629 deepEqual(plain(checkpoint), beforeCheckpoint)` ／ 589,592–594,598–599,605–608,610–623,629 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `632:1` synchronous checkpoint restoration replaces a previous secret with an empty array | `fixture.functions.restoreLatestTurnCheckpointState@636` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `635 deepEqual(plain(fixture.state.secretProfile), makeSecretProfile(文字列))`、`638 deepEqual(checkpoint.secretProfile, [])` ／ 635,637–638 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `641:1` real checkpoint restoration keeps the app summary outcome for the same source | `vm.runInNewContext@644`、`fs.readFileSync@644`、`memoryState.createEmptyState@661` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・ファイルI/O・模擬ダイアログ環境 条件・反復 643 | `669 ok(start>=0&&end>start)`、`698 equal(JSON.stringify(checkpoint).includes(文字列), false)` ／ 669,691–692,694,696–698 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `701:1` checkpoint restoration keeps all character parameter phases as one cloned story value | `fixture.functions.restoreLatestTurnCheckpointState@718` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `720 equal(fixture.state.story.normalized, true)`、`727 deepEqual(plain(checkpoint), before)` ／ 720–722,724,727 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `730:1` two-person restoration waits for both visuals then finalizes dirty state | `fixture.restore@732`、`fixture.calls.indexOf@763`、`fixture.calls.indexOf@764` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `734 deepEqual(fixture.state.character, fixture.characters.customizedPrimary)`、`772 equal(fixture.state.latestTurnMarker, 文字列)` ／ 734–741,763,765,767,769–772 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `775:1` non-scene restoration hides the secondary and restores dirty false | `fixture.restore@782` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `784 equal(fixture.state.mode, 文字列)`、`788 equal(fixture.state.dirty, false)` ／ 784–788 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `791:1` primary visual false restores the rollback checkpoint but does not finalize | `fixture.restore@795`、`fixture.calls.includes@807`、`fixture.calls.includes@808` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `796 deepEqual(plain(fixture.state.itemRegistrations), makeItems(文字列))`、`798 rejects(restoring, 正規表現)`、`809 equal(fixture.calls.some(関数), false)` ／ 796–798,800–809 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `812:1` primary visual false without rollback leaves the requested state and throws | `fixture.restore@818`、`fixture.calls.includes@821`、`fixture.calls.includes@822` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `818 rejects(fixture.restore(), 正規表現)`、`823 equal(fixture.calls.some(関数), false)` ／ 818,820–823 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `826:1` secondary visual false removes only the secondary and succeeds | `fixture.restore@828`、`fixture.calls.includes@832`、`fixture.calls.includes@833` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `830 equal(fixture.state.secondaryCharacterId, null)`、`834 ok(fixture.calls.indexOf(文字列)<fixture.calls.indexOf(文字列))` ／ 830–834 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `838:1` primary visual exceptions restore the rollback checkpoint and secondary exceptions propagate | `primaryFixture.restore@844`、`primaryFixture.calls.includes@853`、`primaryFixture.calls.includes@854` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `845 deepEqual(plain(primaryFixture.state.secretProfile), makeSecretProfile(文字列))`、`846 rejects(restoring, 正規表現)`、`862 equal(secondaryFixture.calls.some(関数), false)` ／ 845–855,860–862 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `865:1` deferred visuals gate later image work and dirty finalization | `fixture.restore@871`、`fixture.calls.includes@874`、`fixture.calls.includes@875` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `874 ok(fixture.calls.includes(文字列))`、`885 ok(fixture.calls.includes(文字列))` ／ 874–876,880–881,885 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `888:1` real setMode and character-session controller preserve checkpoint connections | `loadCharacterSessionModules@890`、`modules.characterSessions.createController@941`、`connected.restoreAfterPrimaryLoadFailure@1085` 補助 `loadCharacterSessionModules@155` 接点 VM・ファイルI/O | `1049 equal(state.character.name, 文字列)`、`1093 equal(connected.getRememberedSecondary(), 文字列)` ／ 1049–1057,1061,1065,1069,1071–1075,1087–1093 | 1 合格 |
| `1096:1` load primary failure uses the real synchronous checkpoint restoration | `fs.readFileSync@1098`、`functions.restoreAfterPrimaryLoadFailure@1136`、`fixture.state.secretProfile.?.knownCharacterIds.push@1142` 補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1135 deepEqual(plain(fixture.state.secretProfile), makeSecretProfile(文字列))`、`1146 equal(fixture.state.latestTurnMarker, 文字列)` ／ 1135,1138–1140,1143–1146 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `1149:1` advanceStoryBlock confirms the result before any next-block restoration work |  補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1215 equal(fixture.state.story.dayIndex, 2)`、`1233 equal(flow.includes(文字列), false)` ／ 1215–1222,1226–1233 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `1236:1` story encounter failure executes real restoration |  補助 `loadRestoreController@205`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1293 rejects(beginFunctions.beginStorySceneFromAction(文字列,文字列), 正規表現)`、`1304 equal(encounterCalls.includes(文字列), false)` ／ 1293,1297–1300,1302,1304 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |
| `1389:1` secondary encounter image failure preserves the applied background and commits the scene | `createEncounterImageRestoreHarness@1390`、`fixture.calls.includes@1394`、`fixture.calls.includes@1395` 補助 `createEncounterImageRestoreHarness@1309`、`loadRestoreController@205` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1394 equal(fixture.calls.includes(文字列), true)`、`1399 equal(fixture.state.busy, false)` ／ 1394–1399 ／ 委譲 test/browser-checkpoint-restore.test.js:391,400,428 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `normalizeState@390` | `391 equal(config, state.config)` | 391 |
| `normalizeState@399` | `400 deepEqual(rules, {maximum})` | 400 |
| `normalize@427` | `428 equal(config, state.config)` | 428 |

#### browser-save-data.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-save-data.test.js)。直接import `../test-support/app-dialog-fixture.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `api-client.js`、`character-visuals.js`、`dialog-focus.js`、`save-data.js`、`save-thumbnail.js`、`state-lifecycle.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `216:3` save POST preserves builder, thumbnail and revision source: [name] | `fixture.open()@218`、`fixture.open@218`、`saveToken@221` 補助 `saveToken@20`、`assertConfirmed@182` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 211 | `219 deepEqual(fixture.requests[1], {url,init})`、`224 equal(fixture.calls.includes(文字列), false)` ／ 219,224 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,183–186,188–192 | 3 合格 ee8b94bbc84c, bf268adc870e, f498ea75fd2d |
| `229:1` save POST preserves all parameterized story phases as opaque save data | `fixture.open()@245`、`fixture.open@245` 補助 `saveToken@20`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `248 deepEqual(saved, body)` ／ 248 ／ 委譲 test/browser-save-data.test.js:142–143,146,163 | 1 合格 |
| `261:3` POST [name] needs one valid readback before confirmation | `fixture.open()@263`、`fixture.open@263`、`assertConfirmed@264` 補助 `assertConfirmed@182`、`saveToken@20` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 260 | `265 deepEqual(fixture.requests[2], {url,init})`、`266 match(fixture.elements.status.textContent, 正規表現)` ／ 265–266 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,183–186,188–192 | 7 合格 5375e5cef62a, 1f240db5fb71, 42700d0eb708, df99c1095810, 7d3627e60ec3, d4619f3988db, a8d521845a75 |
| `273:3` readback [name] keeps unconfirmed state and blocks retry | `fixture.open@275`、`invoke@276`、`assertUnconfirmed@277` 補助 `assertUnconfirmed@195`、`saveToken@20` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 269 | `278 equal(fixture.errors.length, name===文字列?分岐)` ／ 278 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,196–201,206–208 | 9 合格 cd8a33d2e5f8, 97a11ede5d17, d86eb75a8523, ec8f464e4714, a53e08f0a324, ee499db78b91, 70ae7e056af3, 14352b373242, 177ec1753191 |
| `283:3` numeric strings remain valid after Number conversion: readback=[readback] | `fixture.open()@286`、`fixture.open@286`、`assertConfirmed@287` 補助 `assertConfirmed@182`、`saveToken@20` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 282 | `142 ok(button, 文字列)`、`163 equal(typeofconfirm, function)` ／ 委譲 test/browser-save-data.test.js:142–143,146,163,183–186,188–192 | 2 合格 99bb3983763d, d9ab830e55ac |
| `291:1` safe integer boundary rejects the exact next but unsafe revision | `fixture.open@295`、`invoke@296`、`assertUnconfirmed@297` 補助 `assertUnconfirmed@195`、`saveToken@20` 接点 模擬ダイアログ環境・VM・ファイルI/O | `142 ok(button, 文字列)`、`163 equal(typeofconfirm, function)` ／ 委譲 test/browser-save-data.test.js:142–143,146,163,196–201,206–208 | 1 合格 |
| `301:3` confirmed save survives list failure: [listinstanceofError?分岐] | `fixture.open@303`、`invoke@304`、`saveToken@305` 補助 `saveToken@20`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 300 | `305 deepEqual(fixture.state.currentSave, {slotId,revision,saveToken})`、`312 equal(fixture.requests.length, count)` ／ 305–309,312 ／ 委譲 test/browser-save-data.test.js:142–143,146,163 | 2 合格 e9bd3b68498d, 30c362c77e7e |
| `317:3` save conflict clears reference and refreshes list: failure=[refreshFails] | `fixture.open()@321`、`fixture.open@321`、`fixture.calls.filter@325` 補助 `saveToken@20`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 316 | `322 deepEqual(fixture.state.currentSave, {slotId,revision})`、`327 equal(fixture.errors.length, refreshFails?分岐)` ／ 322–327 ／ 委譲 test/browser-save-data.test.js:142–143,146,163 | 2 合格 5baa054ccf83, 8900444f5699 |
| `332:3` [stage] exception leaves reference and does not read back | `fixture.open()@334`、`fixture.open@334`、`fixture.calls.includes@338` 補助 `saveToken@20`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 331 | `335 deepEqual(fixture.state.currentSave, fixture.initialReference)`、`342 equal(fixture.errors.length, 1)` ／ 335–342 ／ 委譲 test/browser-save-data.test.js:142–143,146,163 | 2 合格 c071404db97e, 615aa3e3210a |
| `345:1` ordinary HTTP failure does not read back or clear reference | `fixture.open()@347`、`fixture.open@347` 補助 `saveToken@20`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `348 deepEqual(fixture.state.currentSave, fixture.initialReference)`、`352 match(fixture.elements.status.textContent, 正規表現)` ／ 348–352 ／ 委譲 test/browser-save-data.test.js:142–143,146,163 | 1 合格 |
| `355:1` an unavailable slot exposes no actions and a stale overwrite refusal preserves unsaved progress | `initial.controller.open@361`、`initial.elements.list.querySelectorAll@362`、`initial.elements.list.querySelectorAll@363` 補助 `saveToken@20`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `362 deepEqual(….list.querySelectorAll(文字列).map(関数), [文字列])`、`377 equal(fixture.calls.includes(文字列), false)` ／ 362–363,371–374,376–377 ／ 委譲 test/browser-save-data.test.js:142–143,146,163 | 1 合格 |
| `408:3` registered save handler obeys independent [guard] guard |  補助 `saveToken@20`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 407 | `391 equal(lists, 1)`、`163 equal(typeofconfirm, function)` ／ 委譲 test/browser-save-data.test.js:142–143,146,163,391,400–405 | 4 合格 1c1194bbd5a1, 58e99f494ad3, a0c71c4bdf53, 0a13b161a202 |
| `424:1` reverse save-list completion cannot overwrite the current view generation | `fixture.controller.open@435`、`fixture.calls.includes@436`、`fixture.controller.open@437` 補助 `saveToken@20`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `442 deepEqual(….list.querySelectorAll(文字列).map(関数), [文字列])`、`454 equal(fixture.state.busy, false)` ／ 442,450,454 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,421 | 1 合格 |
| `488:3` save waits for [stage] completion | `waitScenario@489`、`assertConfirmed@490` 補助 `waitScenario@457`、`assertConfirmed@182` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 487 | `470 equal(fixture.state.busy, true)`、`163 equal(typeofconfirm, function)` ／ 委譲 test/browser-save-data.test.js:142–143,146,163,183–186,188–192,421,470,472–474,476–477 | 4 合格 11e6f10490fd, 70182b56c9dd, 6f1a20f858c9, 32732c39ecb9 |
| `508:1` equivalent save locals and variable-based await preserve behavior | `changeSave@509`、`rewrite@513`、`rewrite@515` 補助 `changeSave@505`、`rewrite@494` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 517 | `497 ok(start>=0&&end>start)`、`163 equal(typeofconfirm, function)` ／ 委譲 test/browser-save-data.test.js:142–143,146,163,183–186,188–192,497,500 | 1 合格 |
| `529:3` confirmation behavior detects broken [name] | `createSource@530`、`fixture.open()@532`、`fixture.open@532` 補助 `assertConfirmed@182`、`saveToken@20` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 524 | `533 throws(関数, {name,message})` ／ 533 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,183–186,188–192 | 3 合格 ecf0331b3f50, b8c0d6dba4ce, 88726cac31ad |
| `536:1` pending readback detects removed await | `changeSave@537`、`waitScenario@538` 補助 `changeSave@505`、`waitScenario@457` 接点 模擬ダイアログ環境・VM・ファイルI/O | `538 rejects(waitScenario(文字列,source), {name,message})` ／ 538 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,421,470,472–474,476–477,497,500 | 1 合格 |
| `540:1` valid readback payload still requires HTTP success and detects removed HTTP guard | `saveToken@542`、`rewrite@544`、`fixture.open@551` 補助 `saveToken@20`、`rewrite@494` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 548,553 | `542 deepEqual(readback.payload, {save})`、`558 rejects(assertUnconfirmed(fixture,invoke), {name,message})` ／ 542–543,555,557–558 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,196–201,206–208,497,500 | 1 合格 |
| `563:1` pending list detects removed await | `changeSave@564`、`waitScenario@565` 補助 `changeSave@505`、`waitScenario@457` 接点 模擬ダイアログ環境・VM・ファイルI/O | `565 rejects(waitScenario(文字列,source), {name,message})` ／ 565 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,421,470,472–474,476–477,497,500 | 1 合格 |
| `567:1` unconfirmed behavior detects premature dirty clearing | `changeSave@568`、`fixture.open@570`、`invoke@571` 補助 `changeSave@505`、`assertUnconfirmed@195` 接点 模擬ダイアログ環境・VM・ファイルI/O | `572 rejects(assertUnconfirmed(fixture,invoke), {name,message})` ／ 572 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,196–201,206–208,497,500 | 1 合格 |
| `574:1` list failure detects discarded confirmed reference | `rewrite@575`、`fixture.open()@579`、`fixture.open@579` 補助 `rewrite@494`、`saveToken@20` 接点 模擬ダイアログ環境・VM・ファイルI/O | `580 throws(関数, {name,message})`、`580 deepEqual(fixture.state.currentSave, {slotId,revision})` ／ 580 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,497,500 | 1 合格 |
| `597:1` overwrite click shows the target and replacement scope before any save work | `prepareOverwrite@599`、`fixture.calls.includes@609`、`fixture.calls.includes@610` 補助 `prepareOverwrite@589`、`saveToken@20` 接点 模擬ダイアログ環境・VM・ファイルI/O | `600 equal(fixture.elements.list.hidden, false)`、`614 equal(typeofconfirm, function)` ／ 600–604,606–614 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,593 | 1 合格 |
| `617:1` overwrite cancel returns to the same list with no thumbnail or POST | `prepareOverwrite@619`、`fixture.elements.list.querySelectorAll@620`、`….elements.cancelConfirmation.listeners.get(文字列)@622` 補助 `prepareOverwrite@589`、`saveToken@20` 接点 模擬ダイアログ環境・VM・ファイルI/O | `626 equal(fixture.elements.confirmation.hidden, true)`、`635 equal(fixture.state.dirty, true)` ／ 626–635 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,593 | 1 合格 |
| `639:3` closing overwrite confirmation with [closeBy] prevents save work | `prepareOverwrite@641`、`….elements.close.listeners.get(文字列)@643`、`fixture.dialogs.elements.close.listeners.get@643` 補助 `prepareOverwrite@589`、`saveToken@20` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 638 条件・反復 642,644 | `650 equal(fixture.elements.dialog.open, true)`、`656 equal(fixture.state.dirty, true)` ／ 650–656 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,593 | 3 合格 2d30b8205fe2, 08d50a58c45b, c9ed21c6bf0d |
| `660:1` stale overwrite confirmation cannot create a thumbnail or POST | `prepareOverwrite@662`、`confirm@664`、`fixture.calls.includes@665` 補助 `prepareOverwrite@589`、`saveToken@20` 接点 模擬ダイアログ環境・VM・ファイルI/O | `665 equal(fixture.calls.includes(文字列), false)`、`669 equal(fixture.state.dirty, true)` ／ 665–669 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,593 | 1 合格 |
| `672:1` reopen or another operation invalidates a pending overwrite | `prepareOverwrite@674`、`reopened.controller.open@675`、`reopenedConfirm@676` 補助 `prepareOverwrite@589`、`saveToken@20` 接点 模擬ダイアログ環境・VM・ファイルI/O | `677 equal(reopened.calls.includes(文字列), false)`、`691 equal(busy.state.dirty, true)` ／ 677–679,686–691 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,593 | 1 合格 |
| `694:1` repeated overwrite confirmation cannot start a second POST | `prepareOverwrite@697`、`confirm@698`、`fixture.calls.includes@699` 補助 `prepareOverwrite@589`、`saveToken@20` 接点 模擬ダイアログ環境・VM・ファイルI/O | `701 equal(fixture.calls.filter(関数).length, 1)`、`706 equal(fixture.calls.filter(関数).length, 1)` ／ 701–702,706 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,421,593 | 1 合格 |
| `737:3` delete event completes [name] | `deleteHarness@738`、`prepareDelete(fixture)@739`、`prepareDelete@739` 補助 `deleteHarness@585`、`prepareDelete@173` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 732 | `178 equal(typeofhandler, function)`、`163 equal(typeofconfirm, function)` ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178,711,713,716,724,726–730 | 3 合格 49a3aa21322a, 674a5c0e8787, 98f36d3b1e86 |
| `751:1` the real API client connects an unreadable save response to a single matching readback | `saveToken@753`、`saveToken@759`、`saveToken@763` 補助 `saveToken@20`、`completeSave@167` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 752,755–756,768 | `761 equal(url, 文字列)`、`772 doesNotMatch(fixture.elements.status.textContent, 正規表現)` ／ 761,766–767,770–772 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,183–186,188–192 | 1 合格 |
| `781:3` delete [name] failure preserves state | `deleteHarness@782`、`prepareDelete(fixture)@783`、`prepareDelete@783` 補助 `deleteHarness@585`、`prepareDelete@173` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 777 | `785 match(fixture.elements.status.textContent, new RegExp)`、`787 equal(fixture.errors.length, 1)` ／ 785,787 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178,744–749 | 2 合格 03be8215d47a, fb0cc2674610 |
| `790:1` delete conflict refreshes the list and clears the affected reference | `deleteHarness@791`、`prepareDelete(fixture)@792`、`prepareDelete@792` 補助 `deleteHarness@585`、`prepareDelete@173` 接点 模擬ダイアログ環境・VM・ファイルI/O | `793 deepEqual(fixture.state.currentSave, {slotId,revision})`、`797 match(fixture.elements.status.textContent, 正規表現)` ／ 793–797 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178 | 1 合格 |
| `806:5` deleted slot survives [name] list failure: current=[current] | `deleteHarness@807`、`prepareDelete@809`、`invoke@810` 補助 `deleteHarness@585`、`prepareDelete@173` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 804–805 | `812 match(fixture.elements.status.textContent, 正規表現)`、`818 ok(….list.querySelectorAll(文字列).every(関数))` ／ 812–814,817–818 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178,711,713 | 6 合格 60ab0e6e1bb0, d46010ec5fb7, 4bf3f10cd6c9, 1356a3410ba7, ff003586d61c, 2e9e9dd43982 |
| `822:1` delete click opens an in-game confirmation without native confirm or DELETE | `deleteHarness@823`、`prepareDelete@824`、`fixture.calls.includes@830` 補助 `deleteHarness@585`、`prepareDelete@173` 接点 模擬ダイアログ環境・VM・ファイルI/O | `825 equal(fixture.elements.list.hidden, false)`、`835 equal(typeofconfirm, function)` ／ 825–835 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178 | 1 合格 |
| `838:1` cancel returns to the same list and restores focus without DELETE | `deleteHarness@839`、`fixture.open@840`、`fixture.elements.list.querySelectorAll@841` 補助 `deleteHarness@585`、`saveToken@20` 接点 模擬ダイアログ環境・VM・ファイルI/O | `845 equal(typeofcancel, function)`、`853 equal(fixture.state.dirty, false)` ／ 845,847–853 ／ 委譲 test/browser-save-data.test.js:142–143,146,163 | 1 合格 |
| `857:3` closing the delete confirmation with [closeBy] never sends DELETE | `deleteHarness@858`、`prepareDelete@859`、`….elements.close.listeners.get(文字列)@862` 補助 `deleteHarness@585`、`prepareDelete@173` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 856 条件・反復 861,863 | `871 equal(prevented, closeBy===文字列)`、`877 equal(fixture.state.dirty, false)` ／ 871–877 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178 | 3 合格 5ac84bad3a39, 8e32cddda3a8, ceaea173d6a5 |
| `881:1` reopen invalidates an old delete confirmation handler | `deleteHarness@882`、`prepareDelete@883`、`fixture.controller.open@884` 補助 `deleteHarness@585`、`prepareDelete@173` 接点 模擬ダイアログ環境・VM・ファイルI/O | `886 equal(fixture.calls.includes(文字列), false)`、`890 equal(fixture.state.dirty, false)` ／ 886–890 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178 | 1 合格 |
| `893:1` another operation invalidates an unconfirmed delete | `deleteHarness@894`、`prepareDelete@895`、`fixture.controller.refreshControls@897` 補助 `deleteHarness@585`、`prepareDelete@173` 接点 模擬ダイアログ環境・VM・ファイルI/O | `899 equal(fixture.calls.includes(文字列), false)`、`903 equal(fixture.state.dirty, false)` ／ 899–903 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178 | 1 合格 |
| `906:1` stale slot snapshot cannot be confirmed | `deleteHarness@907`、`prepareDelete@908`、`confirm@910` 補助 `deleteHarness@585`、`prepareDelete@173` 接点 模擬ダイアログ環境・VM・ファイルI/O | `911 equal(fixture.calls.includes(文字列), false)`、`913 equal(fixture.state.dirty, false)` ／ 911–913 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178 | 1 合格 |
| `951:41` delete waits for [stage] | `deleteWait@951` 補助 `deleteWait@915`、`deleteHarness@585` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 951 | `925 equal(fixture.calls.filter(関数).length, 1)`、`163 equal(typeofconfirm, function)` ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178,421,711,713,716,724,726–730,925,929–931,934–935,937–939 | 2 合格 8a31eb9f1e46, 5b1e3cf15f8f |
| `953:3` warning deletion waits for [stage] and blocks competing work | `deleteWait@954`、`fixture.elements.status.classList.contains@956` 補助 `deleteWait@915`、`deleteHarness@585` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 952 | `955 equal(fixture.elements.status.textContent, cleanupMessage)`、`956 equal(….elements.status.classList.contains(文字列), true)` ／ 955–956 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178,421,711,713,716,724,726–730,925,929–931,934–935,937–939 | 2 合格 6fe47b195dde, 3eac7efd03e0 |
| `960:1` equivalent delete and list rewrites preserve completed behavior | `changeDelete@961`、`rewrite@965`、`deleteHarness@968` 補助 `changeDelete@709`、`rewrite@494` 接点 模擬ダイアログ環境・VM・ファイルI/O | `497 ok(start>=0&&end>start)`、`163 equal(typeofconfirm, function)` ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178,421,497,500,711,713,716,724,726–730,925,929–931,934–935,937–939 | 1 合格 |
| `977:3` delete request detects incorrect [name] | `deleteHarness@978`、`changeDelete@978`、`prepareDelete(fixture)@979` 補助 `deleteHarness@585`、`changeDelete@709` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 973 | `980 throws(関数, {name,message})` ／ 980 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178,497,500,716 | 2 合格 95b4eb0235d6, ae228a71a3e5 |
| `984:1` delete detects clearing another slot reference | `changeDelete@985`、`deleteHarness@986`、`prepareDelete(fixture)@987` 補助 `changeDelete@709`、`deleteHarness@585` 接点 模擬ダイアログ環境・VM・ファイルI/O | `988 throws(関数, {name,message})` ／ 988 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178,497,500,711,713 | 1 合格 |
| `990:1` delete detects success processing after HTTP failure | `deleteHarness@991`、`changeDelete@991`、`prepareDelete(fixture)@993` 補助 `deleteHarness@585`、`changeDelete@709` 接点 模擬ダイアログ環境・VM・ファイルI/O | `994 throws(関数, {name,message})` ／ 994 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178,497,500,744–749 | 1 合格 |
| `996:1` delete detects omitted list wait | `changeDelete@997`、`deleteWait@998` 補助 `changeDelete@709`、`deleteWait@915` 接点 模擬ダイアログ環境・VM・ファイルI/O | `998 rejects(deleteWait(文字列,source), {name,message})` ／ 998 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178,421,497,500,711,713,716,724,726–730,925,929–931,934–935,937–939 | 1 合格 |
| `1000:1` delete detects restoring the old reference after list failure | `changeDelete@1001`、`deleteHarness@1006`、`prepareDelete(fixture)@1007` 補助 `changeDelete@709`、`deleteHarness@585` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1008 throws(関数, {name,message})` ／ 1008 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178,497,500,711,713 | 1 合格 |
| `1025:3` delete response classification: [name] | `deleteHarness@1026`、`prepareDelete(fixture)@1027`、`prepareDelete@1027` 補助 `deleteHarness@585`、`prepareDelete@173` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 1013 | `1029 equal(fixture.elements.status.textContent, message)`、`1031 equal(fixture.calls.filter(関数).length, 1)` ／ 1029–1031 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178,711,713,716,724,726–730 | 14 合格 d1f083d20a70, e2ab0abcfd42, 290b69c2ef46, 92c06b376006, 7eec4f87228d, 96c5bac3a809, 09674fddaee8, 2f81333035bd, efcd51847e71, 819ee07a7423, 071a63279e06, da8eea7f9606, e1175e00f4aa, 9c779ab97374 |
| `1036:5` cleanup warning survives [name] list: current=[current] | `deleteHarness@1037`、`prepareDelete(fixture)@1039`、`prepareDelete@1039` 補助 `deleteHarness@585`、`prepareDelete@173` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 1034–1035 条件・反復 1045 | `1041 ok(….elements.status.textContent.startsWith(cleanupMessage))`、`1048 ok(….list.querySelectorAll(文字列).every(関数))` ／ 1041–1044,1047–1048 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178,711,713,716,724,726–730 | 8 合格 6f1fb3bdd759, 9179ae26ef85, 060a354d63a0, 1531aa942bbc, 67986d8bc962, bf1095a34785, 099ace223e83, 0bcabef04d1b |
| `1053:1` unreadable deletion information survives list failure | `deleteHarness@1054`、`prepareDelete(fixture)@1055`、`prepareDelete@1055` 補助 `deleteHarness@585`、`prepareDelete@173` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1057 ok(….elements.status.textContent.startsWith(unreadableMessage))`、`1060 equal(fixture.calls.filter(関数).length, 1)` ／ 1057–1060 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178,711,713 | 1 合格 |
| `1062:1` corrupted slot deletion can carry a cleanup warning | `deleteHarness@1063`、`prepareDelete(fixture)@1064`、`prepareDelete@1064` 補助 `deleteHarness@585`、`prepareDelete@173` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1066 equal(fixture.elements.status.textContent, cleanupMessage)`、`1067 equal(….elements.status.classList.contains(文字列), true)` ／ 1066–1067 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178,711,713,716,724,726–730 | 1 合格 |
| `1070:3` closing while warning deletion awaits [stage] suppresses the old view | `deleteHarness@1072`、`prepareDelete@1073`、`invoke@1074` 補助 `deleteHarness@585`、`prepareDelete@173` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 1069 | `1077 equal(fixture.calls.filter(関数).length, 1)`、`1098 equal(fixture.calls.filter(関数).length, 1)` ／ 1077,1081,1085,1090–1093,1095–1096,1098 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178,421,711,713 | 2 合格 c93abb79a186, 1358a03592de |
| `1103:1` different generation readback never confirms a malformed POST response | `fixture.open@1106`、`invoke@1107`、`assertUnconfirmed@1108` 補助 `assertUnconfirmed@195`、`saveToken@20` 接点 模擬ダイアログ環境・VM・ファイルI/O | `142 ok(button, 文字列)`、`163 equal(typeofconfirm, function)` ／ 委譲 test/browser-save-data.test.js:142–143,146,163,196–201,206–208 | 1 合格 |
| `1111:1` different loaded and confirmed generations reject overwrite before POST | `fixture.open()@1114`、`fixture.open@1114`、`fixture.calls.includes@1115` 補助 `saveToken@20`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1115 equal(fixture.calls.includes(文字列), false)`、`1119 match(fixture.elements.status.textContent, 正規表現)` ／ 1115–1119 ／ 委譲 test/browser-save-data.test.js:142–143,146,163 | 1 合格 |
| `1122:1` delete conflict with failed refresh prevents reuse of stale list | `deleteHarness@1123`、`prepareDelete@1125`、`invoke@1126` 補助 `deleteHarness@585`、`prepareDelete@173` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1127 equal(fixture.state.dirty, true)`、`1132 ok(….list.querySelectorAll(文字列).every(関数))` ／ 1127–1128,1131–1132 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,178 | 1 合格 |
| `1136:1` unidentified POST result cannot be adopted through readback | `saveToken@1140`、`fixture.open@1143`、`invoke@1144` 補助 `saveToken@20`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1137 | `1145 equal(fixture.state.dirty, true)`、`1148 match(fixture.elements.status.textContent, 正規表現)` ／ 1145–1148 ／ 委譲 test/browser-save-data.test.js:142–143,146,163 | 1 合格 |
| `1204:1` real thumbnail callback saves background-only and post-load portrait values | `realThumbnailFixture@1207`、`t.fixture.open@1208`、`invoke@1208` 補助 `realThumbnailFixture@1152`、`assertConfirmed@182` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 1205–1206,1213,1224 | `1210 deepEqual(t.calls.filter(関数), choosing?分岐)`、`1233 equal(t.warnings.length, 0)` ／ 1210,1215,1223–1224,1226–1228,1232–1233 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,183–186,188–192,421,1186,1189 | 1 合格 |
| `1238:1` real thumbnail errors warn and save the body without a thumbnail | `realThumbnailFixture@1240`、`t.fixture.open@1241`、`invoke@1241` 補助 `realThumbnailFixture@1152`、`assertConfirmed@182` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 1239 | `1244 equal(t.warnings.length, 1)`、`1248 deepEqual(body.save, t.fixture.body)` ／ 1244–1246,1248 ／ 委譲 test/browser-save-data.test.js:142–143,146,163,183–186,188–192,421,1186,1189 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `open@138` | `142 ok(button, 文字列)`、`146 equal(typeofhandler, 文字列)` | 142–143,146 |
| `confirmIfShown@160` | `163 equal(typeofconfirm, 文字列)` | 163 |
| `prepareDelete@173` | `178 equal(typeofhandler, 文字列)` | 178 |
| `assertConfirmed@182` | `183 deepEqual(fixture.state.currentSave, {slotId,revision,saveToken})`、`192 equal(fixture.errors.length, 0)` | 183–186,188–192 |
| `assertUnconfirmed@195` | `196 deepEqual(fixture.state.currentSave, fixture.initialReference)`、`208 ok(….list.querySelectorAll(文字列).every(関数))` | 196–201,206–208 |
| `guardScenario@380` | `391 equal(lists, 1)`、`405 equal(fixture.state.dirty, true)` | 391,400–405 |
| `until@416` | `421 fail(文字列)` | 421 |
| `waitScenario@457` | `470 equal(fixture.state.busy, true)`、`477 equal(fixture.state.dirty, false)` | 470,472–474,476–477 |
| `rewrite@494` | `497 ok(start>=0&&end>start)`、`500 notEqual(changed, segment)` | 497,500 |
| `prepareOverwrite@589` | `593 equal(typeofconfirm, 文字列)` | 593 |
| `assertDeleteState@710` | `711 deepEqual(fixture.state.currentSave, current?分岐)`、`713 equal(fixture.state.dirty, current)` | 711,713 |
| `assertDeleteRequest@715` | `716 deepEqual(fixture.requests[1], {url,init})` | 716 |
| `assertDeleteSuccess@721` | `724 deepEqual(fixture.calls.filter(関数), [文字列,文字列,文字列])`、`730 equal(fixture.errors.length, 0)` | 724,726–730 |
| `assertDeleteFailed@743` | `744 deepEqual(fixture.state.currentSave, fixture.initialReference)`、`749 doesNotMatch(fixture.elements.status.textContent, 正規表現)` | 744–749 |
| `deleteWait@915` | `925 equal(fixture.calls.filter(関数).length, 1)`、`939 equal(fixture.calls.includes(文字列), false)` | 925,929–931,934–935,937–939 |
| `getContext@1186` | `1186 equal(type, 文字列)` | 1186 |
| `createElement@1189` | `1189 equal(tag, 文字列)` | 1189 |

#### browser-save-load.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-save-load.test.js)。直接import `../test-support/app-dialog-fixture.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `asset-restrictions.js`、`character-profiles.js`、`chat-customization-draft.js`、`chat-request.js`、`chat-start-flow.js`、`dialog-focus.js`、`item-registrations.js`、`medium-memory-state.js`、`medium-memory-summary-flow.js`、`participant-change-flow.js`、`save-data.js`、`save-flow.js`、`state-lifecycle.js`、`synopsis.js`、`worldline-reset-flow.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `999:1` real app load restores medium state while retaining its summary outcome | `vm.runInNewContext@1002`、`fs.readFileSync@1002`、`memoryState.createEmptyState@1019` 補助 `makeSave@157`、`loadSaveDataFactory@701` 接点 VM・ファイルI/O・模擬ダイアログ環境 条件・反復 1001 | `1027 ok(start>=0&&end>start)`、`1055 equal(JSON.stringify(save).includes(文字列), false)` ／ 1027,1049,1051,1053–1055 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987 | 1 合格 |
| `1307:1` actual app coordinator and save-data assembly share secondary selection ownership | `createDeferred@1308`、`makeRealAppSelectionSaveConnection@1309`、`fixture.controller.open@1310` 補助 `createDeferred@553`、`makeRealAppSelectionSaveConnection@1118` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1312 ok(loadButton)`、`1333 equal(fixture.app.state.location, 文字列)` ／ 1312,1318–1319,1324,1327,1330,1332–1333 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987,1064,1071,1133–1134 | 1 合格 |
| `1336:1` real app wiring check detects a detached save-data operation coordinator | `fs.readFileSync@1337`、`createDeferred@1342`、`makeRealAppSelectionSaveConnection@1343` 補助 `createDeferred@553`、`makeRealAppSelectionSaveConnection@1118` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1339 match(source, binding)`、`1352 equal(fixture.requests.length, before+1)` ／ 1339,1352 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987,1064,1071,1133–1134 | 1 合格 |
| `1359:3` home load [failedAsset] failure restores settings before a new chat | `makeHomeLoadState@1360`、`createDeferred@1361`、`makeSave@1362` 補助 `makeHomeLoadState@202`、`createDeferred@553` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 1358 | `1386 equal(fixture.findLoadButton().disabled, false)`、`1433 equal(fixture.findLoadButton().disabled, false)` ／ 1386,1389–1397,1401,1404–1410,1417,1421–1424,1433 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,573,899,963,967,987,1133–1134,1258–1260,1268,1282,1290–1292,1294–1296 | 2 合格 33ee6aff7f52, 4ce58bb2308c |
| `1438:3` real app secondary selection excludes save load during delayed [outcome] | `createDeferred@1439`、`fixture.open@1443`、`fixture.app.elements.secondaryCharacterImage.getAttribute@1446` 補助 `createDeferred@553`、`loadSaveDataFactory@701` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 1437 条件・反復 1458,1486,1494 | `1444 ok(loadButton)`、`1515 equal(fixture.app.state.dirty, false)` ／ 1444,1473–1477,1482–1485,1488–1492,1495–1499,1504,1509,1512–1515 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987,1064,1071 | 5 合格 0dcf72b0259e, 9f2dcf797ddb, 5bcb56bc7be8, 3126f4f3c5c1, a504326d1f69 |
| `1519:1` real app secondary selection does not start while a save load owns the operation | `createDeferred@1520`、`makeSave@1521`、`fixture.open@1525` 補助 `createDeferred@553`、`makeSave@157` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 1527 | `1530 equal(fixture.requests.filter(関数).length, 1)`、`1545 equal(fixture.requests.filter(関数).length, 1)` ／ 1530,1537–1538,1543–1545 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987,1064,1071 | 1 合格 |
| `1548:1` load applies every saved area and finalizes only after both visuals | `makeSave@1549`、`fixture.apply@1553`、`fixture.sessions.get@1576` 補助 `makeSave@157`、`compileLoadFunctions@56` 接点 ファイルI/O | `1552 deepEqual(plain(fixture.state.secretProfile), makeSecretProfile(文字列))`、`1641 deepEqual(plain(save.secretProfile), originalSecretProfile)` ／ 1552,1555–1561,1565–1575,1579,1583,1588–1590,1612,1614,1616,1626,1630,1641 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514 | 1 合格 |
| `1644:1` actual save flow loads situation identity and turn kind without creating a greeting | `makeSave@1645`、`fixture.apply@1658`、`fixture.calls.some@1665` 補助 `makeSave@157`、`compileLoadFunctions@56` 接点 ファイルI/O | `1659 equal(fixture.state.playStyle, situation)`、`1665 equal(fixture.calls.some(関数), false)` ／ 1659–1662,1664–1665 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514 | 1 合格 |
| `1668:1` load replaces a previous secret with an empty saved array | `makeSave@1669`、`fixture.apply@1672` 補助 `makeSave@157`、`compileLoadFunctions@56` 接点 ファイルI/O | `1671 deepEqual(plain(fixture.state.secretProfile), makeSecretProfile(文字列))`、`1674 deepEqual(save.secretProfile, [])` ／ 1671,1673–1674 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514 | 1 合格 |
| `1677:1` one-person story load invalidates an old secondary before visual work | `makeSave@1678`、`fixture.apply@1692`、`fixture.calls.indexOf@1705` 補助 `makeSave@157`、`compileLoadFunctions@56` 接点 ファイルI/O | `1694 equal(fixture.state.playStyle, story)`、`1705 ok(fixture.calls.indexOf(文字列)<fixture.calls.indexOf(文字列))` ／ 1694–1699,1704–1705 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514 | 1 合格 |
| `1709:50` parameterized [phase] load preserves aggregates without reapplying results | `makeSave@1733`、`fixture.apply@1736`、`fixture.state.story.loopBlockResults.?.backgroundIds.push@1752` 補助 `makeSave@157`、`compileLoadFunctions@56` 接点 ファイルI/O 外側反復 1709 条件・反復 1751 | `1738 deepEqual(fixture.state.story.characterParameterValues, {primary,secondary})`、`1757 deepEqual(plain(save), before)` ／ 1738,1741,1744,1747,1751,1753,1757 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514 | 2 合格 922da368c8c2, 81499d4df04b |
| `1760:1` two-person parameter scene load builds the next real chat request from fixed block starts | `makeSave@1785`、`fixture.apply@1788`、`Function(文字列,fs.readFileSync(chatRequestPath,文字列))@1793` 補助 `makeSave@157`、`compileLoadFunctions@56` 接点 ファイルI/O | `1789 deepEqual(fixture.state.story.characterParameterValues, starts)`、`1845 deepEqual(plain(save), original)` ／ 1789–1791,1825–1827,1835,1841,1845 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514 | 1 合格 |
| `1848:1` missing primary stops before state application and visual invalidation | `makeSave@1850`、`fixture.apply@1853` 補助 `makeSave@157`、`compileLoadFunctions@56` 接点 ファイルI/O | `1852 rejects(fixture.apply(), 正規表現)`、`1857 deepEqual(fixture.state.currentSave, {slotId,revision,saveToken})` ／ 1852,1856–1857 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514 | 1 合格 |
| `1860:1` primary visual false restores the existing play state and never finalizes | `fixture.apply@1863`、`fixture.calls.filter@1879`、`fixture.calls.includes@1882` 補助 `compileLoadFunctions@56` 接点 ファイルI/O | `1862 rejects(fixture.apply(), 正規表現)`、`1886 equal(fixture.calls.includes(文字列), false)` ／ 1862,1867–1868,1878,1882–1886 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514 | 1 合格 |
| `1889:1` blackjack result changes only at successful load commit | `makeSave@1892`、`failed.apply@1894`、`makeSave@1896` 補助 `makeSave@157`、`compileLoadFunctions@56` 接点 ファイルI/O | `1894 rejects(failed.apply(), 正規表現)`、`1903 equal(absent.state.blackjackResult, null)` ／ 1894–1895,1899,1903 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514 | 1 合格 |
| `1906:1` roulette result changes only at successful load commit | `makeSave@1909`、`failed.apply@1911`、`makeSave@1913` 補助 `makeSave@157`、`compileLoadFunctions@56` 接点 ファイルI/O | `1911 rejects(failed.apply(), 正規表現)`、`1920 equal(absent.state.rouletteResult, null)` ／ 1911–1912,1916,1920 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514 | 1 合格 |
| `1923:1` primary visual false from home preserves its location and visible background | `makeHomeLoadState@1927`、`fixture.apply@1930`、`fixture.calls.includes@1940` 補助 `makeHomeLoadState@202`、`compileLoadFunctions@56` 接点 ファイルI/O | `1930 rejects(fixture.apply(), 正規表現)`、`1941 equal(fixture.calls.includes(文字列), false)` ／ 1930,1932–1941 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514 | 1 合格 |
| `1944:1` home load success commits saved settings and images after the primary visual | `makeHomeLoadState@1946`、`fixture.apply@1947`、`fixture.calls.filter@1957` 補助 `makeHomeLoadState@202`、`compileLoadFunctions@56` 接点 ファイルI/O | `1948 deepEqual(plain(fixture.state.itemRegistrations), makeItems(文字列))`、`1959 equal(fixture.calls.includes(文字列), false)` ／ 1948–1959 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514 | 1 合格 |
| `1963:3` old home load [superseded?分岐] | `createDeferred@1964`、`makeSave@1965`、`makeHomeLoadState@1967` 補助 `createDeferred@553`、`makeSave@157` 接点 ファイルI/O 外側反復 1962 条件・反復 1979 | `1976 deepEqual(plain(fixture.state.itemRegistrations), makeItems(文字列))`、`1996 equal(fixture.calls.includes(文字列), false)` ／ 1976–1977,1985–1987,1989,1991–1993,1995–1996 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,573 | 2 合格 e49c811c1c8e, 56d0f15de949 |
| `2000:1` secondary visual false removes only the secondary and completes the load | `fixture.apply@2002`、`fixture.calls.includes@2006`、`fixture.calls.indexOf@2007` 補助 `compileLoadFunctions@56` 接点 ファイルI/O | `2004 equal(fixture.state.secondaryCharacterId, null)`、`2009 equal(fixture.state.dirty, false)` ／ 2004–2007,2009 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514 | 1 合格 |
| `2012:1` a thrown visual error restores the previous worldline and save reference | `primaryFixture.apply@2015`、`primaryFixture.calls.some@2016`、`primaryFixture.calls.includes@2020` 補助 `compileLoadFunctions@56` 接点 ファイルI/O | `2015 rejects(primaryFixture.apply(), 正規表現)`、`2026 equal(secondaryFixture.calls.includes(文字列), false)` ／ 2015–2016,2018–2020,2024–2026 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514 | 1 合格 |
| `2029:1` primary visual completion gates secondary work and success finalization | `fixture.apply@2033`、`fixture.calls.includes@2037`、`fixture.calls.includes@2038` 補助 `compileLoadFunctions@56` 接点 ファイルI/O | `2037 ok(fixture.calls.includes(文字列))`、`2046 ok(fixture.calls.indexOf(文字列)<fixture.calls.indexOf(文字列))` ／ 2037–2039,2044,2046 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514 | 1 合格 |
| `2050:1` real save-data load waits for both app visuals before finalizing and closing | `createDeferred@2051`、`createDeferred@2052`、`fixture.startLoad@2056` 補助 `createDeferred@553`、`waitForCall@568` 接点 ファイルI/O・模擬ダイアログ環境・VM | `2059 deepEqual(plain(fixture.requests.slice(0,2)), [{uri,options},{uri,options}])`、`2109 equal(fixture.errors.length, 0)` ／ 2059,2063–2067,2071–2074,2079–2082,2086,2090,2095,2097,2099,2101,2103–2109 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,573,899,963,967,987 | 1 合格 |
| `2112:1` real app dirty-load confirmation describes data loss and cancel preserves state | `makeRealAppSelectionSaveConnection@2113`、`fixture.controller.open@2125`、`fixture.findLoadButton@2126` 補助 `makeRealAppSelectionSaveConnection@1118`、`loadSaveDataFactory@701` 接点 ファイルI/O・模擬ダイアログ環境・VM | `2127 ok(loadButton)`、`2154 equal(fixture.calls.some(関数), false)` ／ 2127,2130–2133,2135–2138,2141–2143,2153–2154 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987,1133–1134 | 1 合格 |
| `2157:1` real app dirty-load confirmation starts exactly one existing load after accept | `makeRealAppSelectionSaveConnection@2158`、`fixture.controller.open@2160`、`fixture.findLoadButton@2161` 補助 `makeRealAppSelectionSaveConnection@1118`、`loadSaveDataFactory@701` 接点 ファイルI/O・模擬ダイアログ環境・VM | `2163 equal(fixture.requests.some(関数), false)`、`2174 equal(fixture.elements.dialog.open, false)` ／ 2163–2165,2168–2174 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987,1133–1134 | 1 合格 |
| `2177:1` real app clean load bypasses confirmation and loads directly | `makeRealAppSelectionSaveConnection@2178`、`fixture.controller.open@2180`、`fixture.findLoadButton@2181` 補助 `makeRealAppSelectionSaveConnection@1118`、`loadSaveDataFactory@701` 接点 ファイルI/O・模擬ダイアログ環境・VM | `2183 equal(fixture.elements.confirmation.hidden, true)`、`2189 equal(fixture.getReferenceReason(), unverified_restore)` ／ 2183–2189 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987,1133–1134 | 1 合格 |
| `2193:1` real app backup recovery notifies after successful load and returns focus to [returnScreen] | `makeRealAppSelectionSaveConnection@2194`、`fixture.controller.open@2196`、`.dispatch@2197` 補助 `makeRealAppSelectionSaveConnection@1118`、`waitForCall@568` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 2192 条件・反復 2207 | `2200 equal(fixture.dialogs.elements.dialog.open, true)`、`2211 equal(fixture.dialogs.document.activeElement, fixture.returnFocus[returnScreen===文字列?分岐])` ／ 2200–2206,2209–2211 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,573,899,963,967,987,1133–1134 | 2 合格 c3098509fae1, 74acc157a00a |
| `2217:3` real app backup recovery keeps committed load after notification [noticeEnd] | `makeRealAppSelectionSaveConnection@2218`、`fixture.controller.open@2220`、`.dispatch@2222` 補助 `makeRealAppSelectionSaveConnection@1118`、`waitForCall@568` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 2216 条件・反復 2221,2225 | `2231 equal(fixture.dialogs.elements.dialog.open, false)`、`2238 equal(fixture.calls.includes(文字列), false)` ／ 2231–2238 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,573,899,963,967,987,1133–1134 | 2 合格 910caa48a5ec, bd8290b3a1a0 |
| `2243:3` real app dirty-load confirmation with [closeBy] sends no GET or state apply | `makeRealAppSelectionSaveConnection@2244`、`fixture.controller.open@2246`、`fixture.findLoadButton@2247` 補助 `makeRealAppSelectionSaveConnection@1118`、`loadSaveDataFactory@701` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 2242 条件・反復 2251,2253 | `2259 equal(fixture.elements.dialog.open, true)`、`2265 equal(fixture.calls.some(関数), false)` ／ 2259–2265 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987,1133–1134 | 3 合格 a35c9e4dcc8c, 11a07be0395f, 1ff0e3b5f5eb |
| `2270:3` real app dirty-load confirmation expires on [invalidation] | `makeRealAppSelectionSaveConnection@2271`、`fixture.controller.open@2273`、`.dispatch@2274` 補助 `makeRealAppSelectionSaveConnection@1118`、`loadSaveDataFactory@701` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 2269 条件・反復 2279,2290 | `2276 equal(fixture.elements.confirmation.hidden, false)`、`2291 equal(fixture.setCoordinatedBusy(false,owner), true)` ／ 2276,2283,2286–2289,2291 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987,1133–1134 | 2 合格 4dca461189b4, d6a3b8d6c8b3 |
| `2297:3` real app busy refresh restores save dialog controls after [action] | `createDeferred@2298`、`fixture.open@2306`、`fixture.elements.list.querySelectorAll@2307` 補助 `createDeferred@553`、`waitForCall@568` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 2296 条件・反復 2314,2320,2333 | `2310 ok(button)`、`2334 equal(Chain, false)` ／ 2310–2311,2323–2325,2331–2332,2334 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,573,899,963,967,987 | 2 合格 fcab8aa2ca8c, 4936a8bf1742 |
| `2388:1` real save-data load explicitly supersedes a pending worldline reset | `createDeferred@2389`、`fixture.open@2394`、`createDeferred@2395` 補助 `createDeferred@553`、`startRealWorldlineReset@2339` 接点 ファイルI/O・模擬ダイアログ環境・VM | `2398 equal(fixture.busy, true)`、`2425 equal(fixture.errors.length, 0)` ／ 2398–2399,2404,2409–2416,2422–2425 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,573,899,963,967,987 | 1 合格 |
| `2429:3` current save and clean game survive rejected load with [failure], then allow reselection | `makeSave@2430`、`loadWorldSnapshot@2438`、`fixture.startLoad@2439` 補助 `makeSave@157`、`loadWorldSnapshot@3053` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 2428 条件・反復 2432 | `2440 deepEqual(loadWorldSnapshot(fixture), before)`、`2453 equal(fixture.app.state.dirty, false)` ／ 2440–2444,2446–2447,2450–2453 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987 | 2 合格 3aa0e067d961, b0847b4e413c |
| `2457:1` superseded load ignores a late conflicting save response | `createDeferred@2458`、`fixture.startLoad@2460`、`fixture.requests.some@2461` 補助 `createDeferred@553`、`makeSave@157` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 2461 | `2464 equal(fixture.requests.filter(関数).length, 1)`、`2472 equal(fixture.requests.filter(関数).length, 1)` ／ 2464,2470–2472 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987 | 1 合格 |
| `2475:1` cancelled save-data load drops a late visual completion | `createDeferred@2476`、`fixture.startLoad@2481`、`waitForCall@2482` 補助 `createDeferred@553`、`waitForCall@568` 接点 ファイルI/O・模擬ダイアログ環境・VM | `2489 equal(fixture.calls.includes(文字列), false)`、`2494 equal(fixture.app.state.character.id, before)` ／ 2489–2494 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,573,899,963,967,987 | 1 合格 |
| `2497:1` cancelled load restores images and temporary secondary memory | `createDeferred@2498`、`makeSave@2499`、`stateLifecycle.createOperationController@2504` 補助 `createDeferred@553`、`makeSave@157` 接点 ファイルI/O | `2514 equal(controller.cancel(operation), true)`、`2532 equal(fixture.calls.includes(文字列), false)` ／ 2514–2519,2523,2527,2531–2532 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,573 | 1 合格 |
| `2535:1` cancelled load does not restore over a newer operation | `createDeferred@2536`、`makeSave@2537`、`stateLifecycle.createOperationController@2542` 補助 `createDeferred@553`、`makeSave@157` 接点 ファイルI/O | `2551 equal(controller.cancel(operation), true)`、`2566 equal(fixture.calls.includes(文字列), false)` ／ 2551,2553,2560–2566 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,573 | 1 合格 |
| `2569:1` save screen controls and confirmation block unavailable load events | `empty.open@2580`、`empty.requests.map@2581`、`busy.open@2585` 補助 `loadSaveDataFactory@701`、`compileLoadFunctions@56` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 2606 | `2580 equal(empty.open(), null)`、`2623 equal(stale.calls.includes(文字列), false)` ／ 2580–2582,2585–2587,2592–2593,2596–2600,2616,2619,2621–2623 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987 | 1 合格 |
| `2677:3` real load event reaches and obeys the [guard] internal guard | `exerciseLoadGuard@2678`、`fixture.requests.some@2681`、`fixture.calls.includes@2685` 補助 `exerciseLoadGuard@2626`、`createDeferred@553` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 2676 | `2680 equal(fixture.requests.some(関数), false)`、`2687 equal(fixture.calls.includes(文字列), false)` ／ 2680,2685–2687 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987,2647,2656,2659 | 3 合格 865960de5d15, 2aec910c18ca, 89ec47aaa609 |
| `2710:3` load rejection contract detects removal of the [guardCase.guard] guard | `fs.readFileSync@2711`、`transformSaveDataLoad@2717`、`transformSaveDataActionGuard@2718` 補助 `transformSaveDataLoad@590`、`transformSaveDataActionGuard@604` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 2709 条件・反復 2721 | `2722 equal(….dialogs.requests.filter(関数).length, 1)`、`2729 throws(関数, {name,message})`、`2730 equal(fixture.requests.some(関数), false)` ／ 2722,2729–2730 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,594,600,608,611,899,963,967,987,2647,2656,2659 | 3 合格 3a155e3084ae, 4e3046d6263e, 3420cdaa65fa |
| `2770:3` real save-data load reports [failureCase.name] without success finalization | `fixture.startLoad@2782`、`fixture.calls.includes@2785`、`fixture.calls.includes@2786` 補助 `loadSaveDataFactory@701`、`compileLoadFunctions@56` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 2743 条件・反復 2773,2775 | `2784 equal(fixture.busy, false)`、`2789 match(fixture.elements.status.textContent, failureCase.message)` ／ 2784–2789 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987 | 5 合格 32a44ff91854, 870596657ea8, 388c60ad0815, 839cbb71b269, 612828187c48 |
| `2793:1` real load connection tolerates equivalent awaited local variables | `createDeferred@2794`、`createDeferred@2795`、`transformAppLoad@2796` 補助 `createDeferred@553`、`transformAppLoad@580` 接点 ファイルI/O・模擬ダイアログ環境・VM | `2823 match(transformed, 正規表現)`、`2862 equal(fixture.errors.length, 0)` ／ 2823–2824,2845–2847,2850,2852,2857–2858,2860,2862 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,573,583,586,594,600,617,621,899,963,967,987 | 1 合格 |
| `2910:3` load ordering contract rejects [wiringCase.name] | `createDeferred@2911`、`transformAppLoad@2915`、`fs.readFileSync@2915` 補助 `createDeferred@553`、`transformAppLoad@580` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 2909 | `2927 throws(関数, {name,message})`、`2928 equal(wiringCase.name===文字列?分岐, false)` ／ 2927–2928 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,573,583,586,594,600,899,963,967,987 | 4 合格 c3a8cbc2188c, c2cba3f03fef, e319db41068f, 8e0bbc9d1b5c |
| `2942:1` load request contract rejects a fixed slot path | `transformSaveDataLoad@2943`、`fs.readFileSync@2944`、`fixture.startLoad@2951` 補助 `transformSaveDataLoad@590`、`loadSaveDataFactory@701` 接点 ファイルI/O・模擬ダイアログ環境・VM | `2953 throws(関数, {name,message})`、`2954 equal(fixture.requests[1].uri, 書式(fixture.slot.slotId))` ／ 2953–2954 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,594,600,899,963,967,987 | 1 合格 |
| `3068:3` real load owners restore the entire old worldline after [failure] failure and save it to the old slot | `realLoadFixture@3069`、`loadWorldSnapshot@3072`、`f.startLoad@3074` 補助 `realLoadFixture@3061`、`loadWorldSnapshot@3053` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 3067 | `3075 deepEqual(loadWorldSnapshot(f), before)`、`3092 equal(body.save.characterProfiles.primary.description, 文字列)` ／ 3075–3080,3086,3088–3092 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987 | 3 合格 1c2ded56eb18, de6018ea733b, 56e57c3bc031 |
| `3097:3` load [failure] restoration failure halts the real operation owner and prevents later save/load | `realLoadFixture@3098`、`f.startLoad@3099`、`f.controller.open@3105` 補助 `realLoadFixture@3061`、`configureLoadOwners@2967` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 3096 条件・反復 3108 | `3100 match(f.operationCoordinator.getHalt().reason, 正規表現)`、`3109 equal(f.requests.length, requests)` ／ 3100–3103,3107,3109 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987 | 2 合格 bd58e61cc77d, ea83c2323869 |
| `3113:1` post-commit display failure retains the new worldline, image IDs and save reference while halting | `realLoadFixture@3114`、`f.startLoad@3115` 補助 `realLoadFixture@3061`、`configureLoadOwners@2967` 接点 ファイルI/O・模擬ダイアログ環境・VM | `3116 equal(….app.state.characterProfiles.primary.description, 文字列)`、`3122 match(f.elements.status.textContent, 正規表現)` ／ 3116–3122 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987 | 1 合格 |
| `3125:1` optional audio failure preserves a committed load and its next real save projection | `realLoadFixture@3126`、`f.startLoad@3127`、`f.app.functions.buildCurrentSaveState@3132` 補助 `realLoadFixture@3061`、`configureLoadOwners@2967` 接点 ファイルI/O・模擬ダイアログ環境・VM | `3128 equal(f.operationCoordinator.getHalt(), null)`、`3141 deepEqual(JSON.parse(….options.body).save.sceneImageIds, [newImageId])` ／ 3128–3131,3133–3134,3139–3141 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987 | 1 合格 |
| `3144:1` preflight rejection and a failure just before commit preserve all real old owners | `fs.readFileSync@3146`、`realLoadFixture@3148`、`makeSave@3149` 補助 `realLoadFixture@3061`、`makeSave@157` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 3145,3157 | `3154 deepEqual(loadWorldSnapshot(f), before)`、`3158 ok(f.calls.includes(文字列))` ／ 3154–3158 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987 | 1 合格 |
| `3163:3` cancelled real load [successor?分岐] | `createDeferred@3164`、`realLoadFixture@3165`、`loadWorldSnapshot@3166` 補助 `createDeferred@553`、`realLoadFixture@3061` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 3162 条件・反復 3171 | `3173 ok(next)`、`3182 equal(f.busy, successor)` ／ 3173,3180–3182 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,573,899,963,967,987 | 2 合格 26cbe47269bc, 749b28cd923f |
| `3186:1` a cancelled load with no successor still halts when data restoration fails | `createDeferred@3187`、`realLoadFixture@3188`、`f.startLoad@3189` 補助 `createDeferred@553`、`realLoadFixture@3061` 接点 ファイルI/O・模擬ダイアログ環境・VM | `3194 match(f.operationCoordinator.getHalt().reason, 正規表現)`、`3195 equal(f.operationCoordinator.canBegin(文字列), false)` ／ 3194–3195 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,573,899,963,967,987 | 1 合格 |
| `3198:1` actual app halt persists through busy release and blocks saved actions and latest-turn generation | `makeRealAppSelectionSaveConnection@3199`、`configureLoadOwners@3199`、`f.startLoad@3200` 補助 `makeRealAppSelectionSaveConnection@1118`、`configureLoadOwners@2967` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 3206 | `3201 match(f.app.state.recoveryStop, 正規表現)`、`3209 equal(f.app.state.busy, true)` ／ 3201–3204,3208–3209 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987,1133–1134 | 1 合格 |
| `3212:1` actual app recovery halt also blocks an existing old turn and direct save-flow entry points | `makeRealAppSelectionSaveConnection@3213`、`configureLoadOwners@3214`、`f.startLoad@3216` 補助 `makeRealAppSelectionSaveConnection@1118`、`configureLoadOwners@2967` 接点 模擬ダイアログ環境・VM・ファイルI/O | `3217 notEqual(….dependencies.realOwners.latest.getTurn(), null)`、`3222 throws(関数, 正規表現)`、`3224 equal(f.requests.length, count)` ／ 3217–3219,3222–3224 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987,1133–1134 | 1 合格 |
| `3227:1` a save-screen close exception is post-commit and cannot restore the old slot | `realLoadFixture@3228`、`f.startLoad@3230` 補助 `realLoadFixture@3061`、`configureLoadOwners@2967` 接点 ファイルI/O・模擬ダイアログ環境・VM | `3231 deepEqual(f.app.state.currentSave, {slotId,revision,saveToken})`、`3234 match(f.operationCoordinator.getHalt().reason, 正規表現)` ／ 3231–3234 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987 | 1 合格 |
| `3237:1` real image-history preparation remains local until commit and secondary false still succeeds | `createDeferred@3238`、`realLoadFixture@3239`、`f.startLoad@3242` 補助 `createDeferred@553`、`realLoadFixture@3061` 接点 ファイルI/O・模擬ダイアログ環境・VM | `3244 deepEqual(plain(f.app.state.sceneImages), oldImages)`、`3251 deepEqual(plain(….sceneImages.items.map(関数)), [newImageId])` ／ 3244–3245,3248–3251 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,573,899,963,967,987 | 1 合格 |
| `3254:1` focus failure is optional, and a delayed focus task cannot enter a successor operation | `makeRealAppSelectionSaveConnection@3255`、`normal.startLoad@3258`、`makeRealAppSelectionSaveConnection@3263` 補助 `makeRealAppSelectionSaveConnection@1118`、`loadSaveDataFactory@701` 接点 ファイルI/O・模擬ダイアログ環境・VM | `3259 equal(normal.operationCoordinator.getHalt(), null)`、`3272 equal(f.operationCoordinator.isCurrent(next), true)` ／ 3259–3261,3267,3269,3271–3272 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514,899,963,967,987,1133–1134 | 1 合格 |
| `3275:1` high-low result changes only at successful load commit | `makeSave@3278`、`failed.apply@3280`、`makeSave@3282` 補助 `makeSave@157`、`compileLoadFunctions@56` 接点 ファイルI/O | `3280 rejects(failed.apply(), 正規表現)`、`3289 equal(absent.state.highLowResult, null)` ／ 3280–3281,3285,3289 ／ 委譲 test/browser-save-load.test.js:62,343,348,360,365–366,371–372,390,393,422,435,502,507–508,514 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `compileLoadFunctions@56` | `62 ok(start>=0&&end>start, 文字列)` | 62 |
| `normalizeState@342` | `343 equal(config, state.config)` | 343 |
| `createEmptyState@347` | `348 equal(config, state.config)` | 348 |
| `normalize@359` | `360 equal(config, state.config)` | 360 |
| `resolvePortrait@364` | `365 equal(restrictions, state.assetRestrictions)`、`366 equal(config, state.config)` | 365–366 |
| `resolveBackground@370` | `371 equal(restrictions, state.assetRestrictions)`、`372 equal(config, state.config)` | 371–372 |
| `restoreSavedStates@389` | `390 equal(savedStates, save.characterStates)`、`393 equal(options.isKnownCharacter(savedState.characterId), true)` | 390,393 |
| `normalizeState@421` | `422 deepEqual(rules, {maximum})` | 422 |
| `trimWorldlineTurns@434` | `435 deepEqual(options, {enqueueEvicted})` | 435 |
| `commitSaved@501` | `502 equal(prepared.items, save.sceneImageItems)`、`502 equal(prepared.ids, save.sceneImageIds)` | 502 |
| `restoreSaved@506` | `507 equal(items, save.sceneImageItems)`、`508 equal(ids, save.sceneImageIds)` | 507–508 |
| `replaceState@513` | `514 equal(story, state.story)` | 514 |
| `waitForCall@568` | `573 fail(書式(expected))` | 573 |
| `transformAppLoad@580` | `583 ok(start>=0&&end>start, 文字列)`、`586 notEqual(transformed, original.replace(正規表現,文字列))` | 583,586 |
| `transformSaveDataLoad@590` | `594 ok(match, 文字列)`、`600 notEqual(transformed, original)` | 594,600 |
| `transformSaveDataActionGuard@604` | `608 ok(match, 文字列)`、`611 notEqual(transformed, original)` | 608,611 |
| `replaceRequired@615` | `617 ok(occurrences>0, 書式(label))`、`621 notEqual(transformed, source)` | 617,621 |
| `makeControllerHarness@767` | `899 ok(loadCallback, 文字列)` | 899 |
| `beginExternalOperation@962` | `963 ok(useOperations, 文字列)` | 963 |
| `finishExternalOperation@966` | `967 ok(useOperations, 文字列)` | 967 |
| `startLoad@985` | `987 ok(button, 文字列)` | 987 |
| `connectAppSecondarySelection@1058` | `1064 ok(registration, 文字列)`、`1071 equal(name, 文字列)` | 1064,1071 |
| `makeRealAppSelectionSaveConnection@1118` | `1133 ok(coordinatorStart>=0&&coordinatorEnd>coordinatorStart)`、`1134 ok(saveStart>=0&&saveEnd>saveStart)` | 1133–1134 |
| `notifyInvalidDraft@1258` | `1258 fail(文字列)` | 1258 |
| `notifyUnavailableDraft@1259` | `1259 fail(文字列)` | 1259 |
| `notifyStartVisualFailure@1260` | `1260 fail(文字列)` | 1260 |
| `changePrimary@1268` | `1268 fail(文字列)` | 1268 |
| `alert@1282` | `1282 fail(文字列)` | 1282 |
| `startAppHomeChatAfterFailedLoad@1211` | `1290 ok(state.chatCustomizationDraft)`、`1296 deepEqual(plain(state.config.characters), registeredCharacters)` | 1290–1292,1294–1296 |
| `exerciseLoadGuard@2626` | `2647 ok(button, 文字列)`、`2659 fail(書式(guard))` | 2647,2656,2659 |

#### browser-save-reset.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-save-reset.test.js)。直接import `../test-support/app-dialog-fixture.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `character-profiles.js`、`character-sessions.js`、`chat-customization-draft.js`、`chat-start-flow.js`、`item-registrations.js`、`medium-memory-state.js`、`medium-memory-summary-flow.js`、`memory-scopes.js`、`save-flow.js`、`state-lifecycle.js`、`story-flow.js`、`synopsis.js`、`worldline-reset-flow.js`、`worldline.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `225:1` buildCurrentSaveState connects real lifecycle, trim, and character sessions | `modules.worldline.createTurn@240`、`createCharacterSessions@283`、`dialog.close@307` 補助 `createCharacterSessions@193`、`assembleSaveFlow@43` 接点 ファイルI/O 条件・反復 233,358,364 | `327 ok(callback, 文字列)`、`383 equal(…[…].memoryScopes[文字列][0].id, 文字列)` ／ 327,332–336,338–341,345–346,350–357,359,361–363,365,367–373,380–383 ／ 委譲 test/browser-save-reset.test.js:53 | 1 合格 |
| `390:1` save-flow serializes the shared medium-memory normalization | `modules.worldline.createTurn@404`、`createCharacterSessions@455`、`assembleSaveFlow@487` 補助 `createCharacterSessions@193`、`assembleSaveFlow@43` 接点 ファイルI/O | `491 equal(entry.summary, 文字列)`、`501 equal(JSON.stringify(save.mediumMemory).includes(文字列), false)` ／ 491–494,501 ／ 委譲 test/browser-save-reset.test.js:53 | 1 合格 |
| `849:1` full worldline reset applies state before background and finalizes after await | `makeResetHarness@852`、`fixture.sessions.getSessions@856`、`fixture.functions.resetWorldlineToInitialState@865` 補助 `makeResetHarness@504`、`createCharacterSessions@193` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 866 | `857 equal(….primary.memoryScopes[文字列][0].id, 文字列)`、`913 equal(fixture.state.dirty, false)` ／ 857,859,861,869–879,883–887,893–896,898–903,909,911–913 ／ 委譲 test/browser-save-reset.test.js:83,777,817 | 1 合格 |
| `916:1` chat start keeps but full worldline reset clears the real app summary outcome | `fs.readFileSync@919`、`memoryState.createEmptyState@935`、`fs.readFileSync@937` 補助 `createDeferred@123`、`makeResetHarness@504` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 918 | `940 ok(start>=0&&end>start)`、`990 equal(requests.length, 2)` ／ 940,967,979,982,985,990 ／ 委譲 test/browser-save-reset.test.js:83,777,817 | 1 合格 |
| `993:1` cancelled worldline reset drops its late background completion | `createDeferred@994`、`makeResetHarness@995`、`fixture.functions.resetWorldlineToInitialState@996` 補助 `createDeferred@123`、`makeResetHarness@504` 接点 ファイルI/O・模擬ダイアログ環境・VM | `999 equal(fixture.operationControl.cancel(), true)`、`1005 equal(fixture.state.dirty, true)` ／ 999,1001–1005 ／ 委譲 test/browser-save-reset.test.js:83,777,817 | 1 合格 |
| `1008:1` load replacement owns busy and the late reset cannot overwrite loaded state | `createDeferred@1009`、`makeResetHarness@1010`、`fixture.functions.resetWorldlineToInitialState@1011` 補助 `createDeferred@123`、`makeResetHarness@504` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1014 ok(load)`、`1023 equal(fixture.state.busy, false)` ／ 1014,1018–1021,1023 ／ 委譲 test/browser-save-reset.test.js:83,777,817 | 1 合格 |
| `1026:1` rejected load replacement leaves the reset owner able to finish | `createDeferred@1027`、`makeResetHarness@1028`、`fixture.functions.resetWorldlineToInitialState@1030` 補助 `createDeferred@123`、`makeResetHarness@504` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1032 equal(fixture.operationControl.beginLoad(), null)`、`1036 equal(fixture.state.busy, false)` ／ 1032,1034–1036 ／ 委譲 test/browser-save-reset.test.js:83,777,817 | 1 合格 |
| `1039:1` full worldline reset keeps false and exception background contracts | `makeResetHarness@1040`、`falseFixture.functions.resetWorldlineToInitialState@1041`、`falseFixture.calls.indexOf@1042` 補助 `makeResetHarness@504`、`createCharacterSessions@193` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1042 ok(falseFixture.calls.indexOf(文字列)<falseFixture.calls.indexOf(文字列))`、`1051 rejects(errorFixture.functions.resetWorldlineToInitialState(), 正規表現)`、`1058 equal(errorFixture.calls.includes(文字列), false)` ／ 1042,1044,1046,1051,1055–1058 ／ 委譲 test/browser-save-reset.test.js:83,777,817 | 1 合格 |
| `1061:1` worldline reset guards keep their caller contracts | `makeResetHarness@1062`、`missingCharacter.functions.resetWorldlineToInitialState@1064`、`makeResetHarness@1066` 補助 `makeResetHarness@504`、`createCharacterSessions@193` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1065 deepEqual(missingCharacter.calls, [])`、`1075 equal(busy.calls.length, 0)` ／ 1065,1069,1075 ／ 委譲 test/browser-save-reset.test.js:83,777,817 | 1 合格 |
| `1078:1` mode transitions preserve game redo and restore the remembered scene participant | `makeResetHarness@1079`、`fixture.getLatestTurn@1086`、`fixture.functions.setMode@1087` 補助 `makeResetHarness@504`、`createCharacterSessions@193` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1088 equal(fixture.state.secondaryCharacterId, null)`、`1111 deepEqual(plain(fixture.state.characterSessions), before)` ／ 1088–1091,1093–1096,1098–1102,1104–1106,1110–1111 ／ 委譲 test/browser-save-reset.test.js:83,777,817 | 1 合格 |
| `1114:1` story setup cancellation connects confirmation to the real worldline reset | `makeResetHarness@1115`、`cancelled.functions.cancelStorySetup@1117`、`makeResetHarness@1124` 補助 `makeResetHarness@504`、`createCharacterSessions@193` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1118 deepEqual(plain(cancelled.state), before)`、`1143 rejects(failed.functions.cancelStorySetup(), 正規表現)`、`1149 equal(failed.calls.includes(文字列), false)` ／ 1118–1120,1127–1129,1132,1134,1136,1138,1143,1147–1149 ／ 委譲 test/browser-save-reset.test.js:83,777,817 | 1 合格 |
| `1154:5` [entry] confirmation [change] keeps the real worldline, input and images untouched | `makeResetHarness@1155`、`h.functions.cancelStorySetup@1157`、`run@1160` 補助 `makeResetHarness@504`、`createCharacterSessions@193` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 1152–1153 条件・反復 1165–1167,1170–1172,1175,1179 | `1161 equal(h.dialogs.elements.dialog.open, true)`、`1184 equal(h.elements.messageInput.value, change===文字列&&entry===文字列?分岐)` ／ 1161–1164,1181–1184 ／ 委譲 test/browser-save-reset.test.js:83,777,817 | 12 合格 26e8f5686c1b, 16f34f79d9d2, b688828ddec9, ad11447c5b05, 46692ffe3f40, f43211b7d3e4, d0dff4206284, 9e301666cb02, c1ea5a17ee93, 74e191590c98, f94f01fe0df3, e1568430ec64 |
| `1187:3` [entry] confirmed duplicate click resets once through the existing operation owner | `makeResetHarness@1189`、`h.functions.cancelStorySetup@1191`、`run@1192` 補助 `makeResetHarness@504`、`createCharacterSessions@193` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 1152 | `1193 equal(h.dialogs.requests.length, 1)`、`1199 equal(h.state.busy, false)` ／ 1193,1195–1196,1198–1199 ／ 委譲 test/browser-save-reset.test.js:83,777,817 | 2 合格 af0c8ce766d7, a502a2c01241 |
| `1203:1` return-home click connects confirmation and the real worldline reset | `makeResetHarness@1204`、`makeResetHarness@1215`、`confirmed.functions.bindReturnHomeEvent@1216` 補助 `makeResetHarness@504`、`createCharacterSessions@193` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1208 deepEqual(plain(cancelled.state), before)`、`1241 equal(busy.calls.includes(文字列), false)` ／ 1208–1211,1219–1220,1223,1230–1233,1239–1241 ／ 委譲 test/browser-save-reset.test.js:83,777,817 | 1 合格 |
| `1244:1` chat start projects customized worldline into v27 save state | `makeResetHarness@1278`、`fixture.calls.includes@1284`、`fixture.calls.indexOf@1285` 補助 `makeResetHarness@504`、`assembleSaveFlow@43` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1282 equal(makeStartController(fixture).start(文字列), true)`、`1346 equal(JSON.stringify(save).includes(文字列), false)` ／ 1282,1284–1302,1327–1342,1344–1346 ／ 委譲 test/browser-save-reset.test.js:53,83,777,817 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `assembleSaveFlow@43` | `53 ok(start>=0&&end>start, 文字列)` | 53 |
| `assembleWorldlineResetFlow@76` | `83 ok(start>=0&&end>start, 文字列)` | 83 |
| `changePrimary@777` | `777 fail(文字列)` | 777 |
| `makeResetHarness@504` | `817 ok(storyResetWiring, 文字列)` | 817 |

#### browser-state-lifecycle.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-state-lifecycle.test.js)。本文と配信物に共通するファイル名 `item-registrations.js`、`state-lifecycle.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `19:1` load halt belongs to its owner and survives every normal finish or cancellation | `lifecycle.createOperationCoordinator@22`、`lifecycle.createOperationController@33` 条件・反復 20,25 | `25 equal(coordinator.cancel(operation), true)`、`43 equal(next.isLatest(), true)` ／ 25–31,37–40,42–43 | 1 合格 |
| `46:1` operation controller keeps completion ownership across cancellation | `lifecycle.createOperationController@47` | `50 equal(first.kind, load)`、`60 equal(controller.finish(second), true)` ／ 50–55,58–60 | 1 合格 |
| `63:1` operation controller requires explicit replacement and preserves invalidation reason | `lifecycle.createOperationController@64`、`load.isCurrent@73`、`reset.isCurrent@74` | `67 equal(controller.canSupersede({replaceKinds}), false)`、`82 equal(controller.finish(load), false)` ／ 67–68,73–77,79–82 | 1 合格 |
| `85:1` latest-turn checkpoint has an explicit field set and owns deep copies | 登録引数 85–147 | `111 deepEqual(checkpoint, {visualAnchor,primaryCharacterId,primaryCharacterName,…})`、`146 deepEqual(checkpoint.secretProfile[0].knownCharacterIds, [文字列])` ／ 111,138,140,144–146 | 1 合格 |
| `149:1` save projection preserves v27 field names without runtime-only state | `lifecycle.buildSave@172` | `174 deepEqual(Object.keys(save), [文字列,文字列,文字列,…])`、`216 equal(save.mediumMemory.version, 1)` ／ 174,198–202,204,206,212–216 | 1 合格 |
| `219:1` load projection selects current GET fields without changing valid values | `lifecycle.projectLoadedSave@240` 条件・反復 220–221 | `241 deepEqual(loaded, {primaryCharacterId,playStyle,story,…})` ／ 241 | 1 合格 |
| `264:1` load projection owns nested state independently of its GET input | `lifecycle.projectLoadedSave@282`、`loaded.story.selectedParticipantIds.push@293`、`loaded.secretProfile.?.knownCharacterIds.push@296` | `283 equal(loaded.story.phase, scene)`、`303 deepEqual(save, original)` ／ 283–292,303 | 1 合格 |
| `306:1` conversation reset and full worldline reset intentionally affect different fields | `lifecycle.createConversationReset@307`、`lifecycle.createInitialWorldline@324` | `311 deepEqual(conversation, {worldlineTurns,mediumMemory,worldEvents,…})`、`343 equal(initial.location, 文字列)` ／ 311,320–322,336–343 | 1 合格 |
| `346:1` story result history is deeply owned by checkpoint, save and load projections | `lifecycle.buildSave@349`、`lifecycle.projectLoadedSave@350` 条件・反復 358 | `359 deepEqual(projection.story, story)`、`361 deepEqual(story.loopBlockResults[0].backgroundIds, [文字列])` ／ 359,361 | 1 合格 |
| `365:1` operation coordinator connects ownership to busy state | `lifecycle.createOperationCoordinator@369` 条件・反復 373–374,377 | `386 equal(first.kind, 文字列)`、`395 deepEqual(calls.map(関数), [true,false])` ／ 386–395 | 1 合格 |
| `398:1` operation coordinator only replaces explicit kinds and ignores stale completion | `lifecycle.createOperationCoordinator@401` 条件・反復 404–405,408 | `417 equal(coordinator.canBegin(文字列), false)`、`440 equal(busy, false)` ／ 417–418,421,424,427–428,434–440 | 1 合格 |
| `443:1` operation coordinator preserves ownership when busy callbacks fail | `lifecycle.createOperationCoordinator@447` 条件・反復 450–451 | `457 equal(coordinator.begin(文字列), null)`、`468 equal(busy, false)` ／ 457,460,462–465,467–468 | 1 合格 |
| `471:1` operation start notification follows acquisition, precedes caller mutation and does not fire for blocked acquisition | `lifecycle.createOperationCoordinator@473` | `474 deepEqual(started, [文字列])`、`478 equal(busy, false)` ／ 474–475,477–478 | 1 合格 |
| `481:1` failed load replacement leaves reset ownership and busy intact | `lifecycle.createOperationCoordinator@485`、`reset.isSuperseded@505` 条件・反復 488–490,493 | `501 equal(coordinator.begin(文字列,{replaceKinds}), null)`、`511 equal(Chain, 文字列)` ／ 501,504–507,509–511 | 1 合格 |

#### browser-worldline.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-worldline.test.js)。。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `32:1` joint turns remain stored for B while becoming medium-memory candidates for A | 登録引数 32–51 | `43 deepEqual(partition.retained.map(関数), [SpreadElement,SpreadElement])`、`47 deepEqual(partition.mediumMemoryCandidates.map(関数), [SpreadElement,SpreadElement])` ／ 43,47 | 1 合格 |
| `53:1` excluded summary sources are replaced with other eligible raw turns | 登録引数 53–71 | `67 deepEqual(selected.map(関数), [文字列,文字列,文字列,…])` ／ 67 | 1 合格 |
| `73:1` worldline normalization preserves only valid situation markers | `worldline.createTurn@74`、`worldline.createTurn@78`、`worldline.createTurn@82` | `83 deepEqual(direction.situation, {version,inputKind})`、`85 equal(Object.hasOwn(legacy,文字列), false)` ／ 83–85 | 1 合格 |

#### character-save-compatibility.test.js

[基準版の試験](../../ゲーム本体/node-server/test/character-save-compatibility.test.js)。直接import `../src/domain/character-save-compatibility.js`。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `78:1` character change classification distinguishes add, update removals, and replacement | `definition@79`、`definition@82`、`definition@85` 補助 `definition@16` | `79 deepEqual(classifyCharacterChange(null,definition(文字列)), {removedCharacterIds,removedPortraits})`、`88 throws(関数, TypeError)` ／ 79,82,85,88 | 1 合格 |
| `91:1` reduced portraits use current restrictions while preserving snapshot references | `definition@92`、`definition@93`、`inspectSaveCharacterCompatibility@96` 補助 `definition@16`、`save@48` | `97 equal(check(save({assetRestrictions})).reason, references_would_break)`、`102 equal(check(save({assetRestrictions})).ok, true)` ／ 97–99,101–102 | 1 合格 |
| `105:1` unregister inspection keeps historical references while protecting live references and limits | `inspectSaveUnregisterCompatibility@111`、`save@111`、`inspectSaveUnregisterCompatibility@116` 補助 `save@48` | `111 equal(inspectSaveUnregisterCompatibility(save({recentTurns,itemRegistrations,characterProfiles,…}),options).ok, true)`、`122 equal(inspectSaveUnregisterCompatibility(save({mediumMemory}),options).reason, save_capacity_exceeded_after_unregister)` ／ 111,116,119,122 | 1 合格 |
| `127:1` blackjack dealer remains protected when not otherwise referenced | `save@137`、`inspectSaveUnregisterCompatibility@138`、`inspectSaveCharacterCompatibility@139` 補助 `save@48` | `138 equal(inspectSaveUnregisterCompatibility(candidate,options).reason, references_would_break)`、`141 equal(inspectSaveUnregisterCompatibility(save({blackjackResult}),options).reason, save_structure_unverifiable)` ／ 138–141 | 1 合格 |
| `144:1` roulette dealer remains protected when not otherwise referenced | `save@154`、`inspectSaveUnregisterCompatibility@155`、`inspectSaveCharacterCompatibility@156` 補助 `save@48` | `155 equal(inspectSaveUnregisterCompatibility(candidate,options).reason, references_would_break)`、`158 equal(inspectSaveUnregisterCompatibility(save({rouletteResult}),options).reason, save_structure_unverifiable)` ／ 155–158 | 1 合格 |
| `161:1` save compatibility rejects invalid synopsis contracts before character checks | `inspectSaveUnregisterCompatibility@169`、`inspectSaveCharacterCompatibility@170`、`save@173` 補助 `save@48` 条件・反復 177,186 | `173 deepEqual(reasons(save()), [文字列,文字列])`、`204 deepEqual(reasons(save({synopsis,playStyle,story})), [文字列,文字列])` ／ 173–175,183,197,202,204 | 1 合格 |
| `211:1` save compatibility recognizes only one coherent situation turn family | `save@224`、`inspectSaveUnregisterCompatibility@230`、`inspectSaveCharacterCompatibility@231` 補助 `save@48` | `230 equal(inspectSaveUnregisterCompatibility(candidate,options).reason, compatible)`、`245 equal(inspectSaveCharacterCompatibility(wrongScope,{removedCharacterIds,removedPortraits}).reason, save_structure_unverifiable)` ／ 230–231,234,238,243,245 | 1 合格 |
| `250:1` unregister inspection protects each existing live character field independently | `save@261`、`save@262`、`inspectSaveUnregisterCompatibility@266` 補助 `save@48` 条件・反復 265 | `266 equal(inspectSaveUnregisterCompatibility(save(fields),options).reason, references_would_break)` ／ 266 | 1 合格 |
| `271:1` unregister CLI validates input and inspects main and backup independently | `writeFile@285`、`writeFile@293`、`save@293` 補助 `save@48` 接点 ファイルI/O 条件・反復 286,317,334,347,351,367 | `297 deepEqual(….result.blocked.map(関数), [[文字列,文字列]])`、`380 deepEqual(result.result.blocked.map(関数), [[file,文字列]])` ／ 297,304,311,314,316,326–327,338,341,345,356–357,360–365,380 | 1 合格 |
| `385:1` save compatibility detects schema references and ignores matching prose | `inspectSaveCharacterCompatibility@387`、`save@387`、`inspectSaveCharacterCompatibility@388` 補助 `save@48` 条件・反復 417,443 | `387 equal(inspectSaveCharacterCompatibility(save(),portraitImpact).ok, false)`、`444 equal(inspectSaveCharacterCompatibility(save(fields),characterImpact).reason, save_structure_unverifiable)` ／ 387–388,419,421–423,426,444 | 1 合格 |
| `452:1` compatibility script inspects primary and backup files independently | `writeFile@457`、`save@457`、`writeFile@458` 補助 `save@48`、`definition@16` 接点 ファイルI/O 条件・反復 481 | `472 equal(result.ok, false)`、`500 deepEqual(result.blocked.map(関数), [[file,文字列]])` ／ 472–474,478–479,500 | 1 合格 |
| `505:1` high-low dealer remains protected when not otherwise referenced | `save@515`、`inspectSaveUnregisterCompatibility@516`、`inspectSaveCharacterCompatibility@517` 補助 `save@48` | `516 equal(inspectSaveUnregisterCompatibility(candidate,options).reason, references_would_break)`、`519 equal(inspectSaveUnregisterCompatibility(save({highLowResult}),options).reason, save_structure_unverifiable)` ／ 516–519 | 1 合格 |

#### character-unregister-save.test.js

[基準版の試験](../../ゲーム本体/node-server/test/character-unregister-save.test.js)。直接import `../src/bootstrap/cli.js`、`../src/domain/adventure-settings.js`、`../src/domain/character-save-compatibility.js`、`../src/domain/save-collection-limits.js`、`../src/domain/save-validation.js`、`../src/domain/worldline-turns.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `17:1` unregister protects relationship targets in a valid v27 save and accepts historical turns | `createCleanupScope@18`、`createCharacterRuntimeFixture@24`、`bootstrapOwnedRuntime@26` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 実ランタイム生成・製品関数を直接呼出・ファイルI/O | `85 equal(inspectSaveUnregisterCompatibility(baseline,options).ok, true)`、`91 rejects(validateSaveState(knownOnly,remaining))`、`370 equal(inspectSaveUnregisterCompatibility(customizationOnly,options).ok, true)` ／ 85,90–91,96,101–102,107–108,141–142,156,158,162,166,175,179–180,210,214–215,234,241–242,255,258,266,268,270,291–292,327,330,333,335,337,350,361,370 | 1 合格 |

#### persistence-integration.test.js

[基準版の試験](../../ゲーム本体/node-server/test/persistence-integration.test.js)。直接import `../src/api/game-api.js`、`../src/bootstrap/cli.js`、`../src/domain/adventure-settings.js`、`../src/domain/assets.js`、`../src/domain/character-save-compatibility.js`、`../src/domain/chat-response.js`、`../src/domain/chat-validation.js`、`../src/domain/save.js`、`../src/http/server.js`、`../src/services/adventure-settings-store.js`、`../src/services/world-catalog-store.js`、`../src/storage/atomic-file.js`、`../src/storage/read-write-lock.js`、`../test-support/background-audio-baseline.json`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`、`../test-support/script-function-source.js`、`../test-support/stage-one-adventure-fixture.js`。本文と配信物に共通するファイル名 `adventure-settings-configuration.js`、`adventure-settings.js`、`asset-restriction-flow.js`、`asset-restrictions.js`、`blackjack.js`、`character-mentions.js`、`character-profiles.js`、`chat-request.js`、`diagnostic-reporter.js`、`high-low.js`、`item-registrations.js`、`medium-memory-state.js`、`memory-scopes.js`、`roulette.js`、`save-flow.js`、`state-lifecycle.js`、`story-flow.js`、`story-mode.js`、`synopsis.js`、`visual-context.js`、`worldline.js`。VMで配信スクリプトまたは抜き出した関数を評価。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `247:2` [era] v27 saves retain root data and explicit selections through save and recovery | `createCleanupScope@248`、`minimumSave@257`、`minimumSave@258` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`minimumSave@199` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 外側反復 246 条件・反復 261,267,271,276,280 | `273 equal(created.status, 200)`、`342 equal(readFile(backup,文字列), bytes)` ／ 273,279–281,287,289–298,305–309,312–315,319–322,329–330,334,336–337,339–342 | 2 合格 a28415fd609a, ac9a7ed08c4e |
| `348:1` situation v27 survives restart and stays isolated across overwrite, recovery, and failures | `createCleanupScope@349`、`createIsolatedRuntime@350`、`minimumSave@351` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 511 | `406 equal(initial.save.playStyle, chat)`、`490 rejects(….runtime.model.saves.write(1,{expectedRevision,expectedSaveToken,save,…}), error.code=save_invalid/error.status=400)`、`527 equal(Object.hasOwn(afterFailure.document,文字列), false)` ／ 406–407,413–414,419,424–425,427–429,433–434,439–440,448–450,452–453,457,462–463,471–472,477–478,482–484,490,495,500,505,521,524,526–527 | 1 合格 |
| `864:1` v27 primary and backup project old background catalog revisions across a restart | `createCleanupScope@865`、`createBaselineBackgroundConfiguration@867`、`minimumSave@873` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 886,894,921,950,952,955 | `889 equal(written.status, 200)`、`958 deepEqual(save.assetRestrictions.disabledBackgroundIds, [文字列])` ／ 889,892–893,927–931,935–938,941,943–948,951–952,957–958 | 1 合格 |
| `994:1` atomic writes preserve the old file before commit and keep a committed primary after post-processing failure | `createCleanupScope@995`、`createIsolatedRuntime@996`、`writeFile@998` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 1003,1012 | `999 rejects(writeFileAtomically({targetPath,bytes,failureInjector}), 正規表現)`、`1017 equal(readFile(target,文字列), committed)` ／ 999,1006,1015–1017 | 1 合格 |
| `1072:1` primary rename retries reuse prepared bytes and commit each backup mode exactly once | `createCleanupScope@1073`、`createIsolatedRuntime@1074`、`writeFile@1079` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 1075–1076,1087,1132 | `1093 equal(readFile(target,文字列), 文字列)`、`1139 equal(readFile(target,文字列), first)` ／ 1093–1098,1108–1109,1111–1114,1117–1125,1135–1136,1139 ／ 委譲 test/persistence-integration.test.js:1047,1064–1065,1068 | 1 合格 |
| `1142:1` primary replacement retry limits preserve old files, final exception identity and cleanup | `createCleanupScope@1143`、`createIsolatedRuntime@1144`、`writeFile@1154` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 1152,1176 | `1161 equal(destination, target)`、`1166 rejects(writeFileAtomically({targetPath,bytes,backup}), 関数)`、`1181 equal(Object.isFrozen(finalError.atomicWrite), true)` ／ 1161,1163,1166,1168,1170–1174,1176,1178–1181 ／ 委譲 test/persistence-integration.test.js:1047 | 1 合格 |
| `1186:1` only actual primary replacement retries, while backup failure stays a committed warning | `createCleanupScope@1187`、`createIsolatedRuntime@1188`、`writeFile@1192` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 1191,1195–1196,1205,1207,1222,1240,1251,1259,1263 | `1194 rejects(writeFileAtomically({targetPath,bytes,validate,…}), 関数)`、`1274 equal(Object.hasOwn(injected,文字列), false)` ／ 1194,1198,1200–1201,1211–1213,1227–1229,1231–1233,1243–1244,1246–1250,1264–1266,1269–1274 ／ 委譲 test/persistence-integration.test.js:1047,1064–1065,1068 | 1 合格 |
| `1278:1` world edit keeps its queue and old catalog until the same replacement commits or fails | `createCleanupScope@1279`、`createIsolatedRuntime@1280`、`createWorldCatalogStore@1284` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 1281,1298,1307,1319 | `1308 fail(文字列)`、`1330 deepEqual(JSON.parse(readFile(書式(target),文字列)), primary)` ／ 1308,1310,1312–1315,1318,1320–1323,1325–1328,1330 ／ 委譲 test/persistence-integration.test.js:1047,1064–1065,1068 | 1 合格 |
| `1337:1` world updates are serialized, revision-checked, mirrored, and update dynamic catalogs | `createCleanupScope@1338`、`runtime.model.worldRegistry.byId.has@1354`、`readFile@1358` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`bootstrapOwnedRuntime@test-support/isolated-resources.js:77` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 | `1349 deepEqual(results.map(関数).toSorted(), [201,409])`、`1406 deepEqual(JSON.parse(readFile(….join(absoluteRoot,文字列),文字列)), JSON.parse(readFile(….join(absoluteRoot,文字列),文字列)))` ／ 1349,1352–1355,1360,1362–1363,1365–1366,1371–1372,1377,1382–1383,1385–1390,1397–1401,1405–1406 | 1 合格 |
| `1412:1` world edit rejects save and adventure references from both copies without changing deletion rules | `createCleanupScope@1413`、`readFile@1420`、`minimumSave@1425` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`minimumSave@199` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 1442 | `1429 equal(saved.status, 200)`、`1499 equal(deleted.status, 200)` ／ 1429,1431,1433,1435,1441,1447–1450,1454,1461–1462,1465–1468,1476,1478–1479,1484,1492–1493,1499 | 1 合格 |
| `1502:1` world edit and each reference writer serialize in both commit orders | `createCleanupScope@1503`、`createIsolatedRuntime@1506`、`createReadWriteLock@1507` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 1504–1505,1515,1547,1568,1573 | `1569 equal(secondSettled, false)`、`1575 rejects(secondPromise, {code})`、`1584 equal(adventure.blockingWorldSettings(worldId).length, kind===文字列?分岐)` ／ 1569,1575–1576,1580–1581,1583–1584 | 1 合格 |
| `1589:1` a world backup-only failure remains a successful committed update | `createCleanupScope@1590`、`createIsolatedRuntime@1591`、`createWorldCatalogStore@1593` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 1601 | `1609 equal(result.catalog.revision, 1)`、`1619 equal(JSON.parse(readFile(…(…,…),文字列)).revision, 2)` ／ 1609–1612,1616–1619 | 1 合格 |
| `1622:1` world edit before primary commit failure preserves catalog and registry | `createCleanupScope@1623`、`createIsolatedRuntime@1624`、`createWorldCatalogStore@1628` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 1636 | `1643 rejects(store.editWorld(created.createdWorldId,{expectedRevision,label,fields}), 正規表現)`、`1649 equal(activeRegistry.byId.get(created.createdWorldId).label, 文字列)` ／ 1643,1646–1649 | 1 合格 |
| `1652:1` a valid world backup restores a corrupt primary while two invalid copies stop startup | `createCleanupScope@1653`、`createInput@1655`、`writeFile@1669` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createInput@85` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 | `1677 equal(….model.worldRegistry.byId.has(catalog.worlds[0].id), true)`、`1693 rejects(bootstrapOwnedRuntime(context,{options,projectRoot,environment}), {code})` ／ 1677,1679–1681,1693 | 1 合格 |
| `1700:1` an adventure-settings backup restores a corrupt primary while two invalid copies stop startup | `createCleanupScope@1701`、`createInput@1703`、`bootstrapOwnedRuntime@1704` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createInput@85` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 | `1728 equal(recovered.model.adventureSettings.snapshot.revision, 1)`、`1744 rejects(bootstrapOwnedRuntime(context,{options,projectRoot,environment}), {code})` ／ 1728,1731–1732,1734,1744 | 1 合格 |
| `1749:1` applied adventure settings round-trip through the catalog and an immutable v27 save | `createCleanupScope@1750`、`createStartedAdventureOutput@1757`、`parameterizedStorySave@1763` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createStartedAdventureOutput@540` 接点 HTTP呼出・待受・製品関数を直接呼出・ファイルI/O・実ランタイム生成 | `1753 equal(initialCatalog.status, 200)`、`1906 deepEqual(….body.save.story.configurationSnapshot.configuration, catalogConfiguration)` ／ 1753–1754,1758–1759,1772,1774–1778,1787,1791–1793,1809–1810,1824,1829–1830,1832–1837,1840–1844,1849,1857,1864,1874,1886–1888,1904,1906 ／ 委譲 test/persistence-integration.test.js:165–170,663–667,749,757–762 | 1 合格 |
| `1913:1` normal customization settings and running saves preserve independent nonempty synopses | `createCleanupScope@1914`、`createStartedAdventureOutput@1923`、`created.body.catalog.settings.find@1935` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createStartedAdventureOutput@540` 接点 HTTP呼出・待受・ファイルI/O・製品関数を直接呼出・実ランタイム生成 | `1917 equal(initialCatalog.status, 200)`、`1980 equal(….read(2).document.synopsis, saveSynopsis)` ／ 1917–1918,1934,1938–1939,1941,1947,1962,1964–1967,1970,1975,1980 ／ 委譲 test/persistence-integration.test.js:165–170,663–667,749,757–762 | 1 合格 |
| `1983:1` all three poker-room settlements survive browser construction and isolated v27 save/load | `createCleanupScope@1984`、`minimumSave@1986`、`Function(文字列,readFileSync(path.join(gameRoot,文字列),文字列))@1988` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`minimumSave@199` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 1992,2048,2105,2110,2123,2147 | `1995 equal(game.start(100), true)`、`2158 equal(invalid.status, 400)` ／ 1995,1997,2028,2041–2042,2044–2047,2049–2050,2052,2061,2066,2069,2080–2084,2086,2088–2091,2093–2096,2106–2107,2118,2120,2123,2127–2128,2130–2132,2135,2137–2138,2141,2144,2148,2150,2152,2155,2158 | 1 合格 |
| `2162:1` save create, overwrite, backup, thumbnail, conflicts, and delete follow the v27 contract | `createCleanupScope@2163`、`buildBrowserSave@2165`、`minimumSave@2165` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`buildBrowserSave@193` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 | `2177 deepEqual(requests.map(関数).toSorted(), [200,409])`、`2238 equal(api(port,文字列).status, 404)` ／ 2177–2178,2180,2182,2184–2189,2191–2193,2198–2199,2203,2209–2210,2213–2216,2220,2225–2226,2228,2233,2237–2238 ／ 委譲 test/persistence-integration.test.js:165–170 | 1 合格 |
| `2241:1` the fixed stage-one v20 adventure save is rejected without migration | `createCleanupScope@2242`、`minimumSave@2244`、`createStageOneAdventureConfiguration@2245` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`minimumSave@199` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 | `2282 equal(written.status, 400)`、`2284 equal(api(port,文字列).status, 404)` ／ 2282–2284 | 1 合格 |
| `2287:1` v27 summary history survives writing and reading in separate new Node processes | `createCleanupScope@2288`、`createIsolatedRuntime@2289`、`parameterizedStorySave@2290` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 子プロセス・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 2307,2314 | `2320 deepEqual(runChild(true), save.story)`、`2321 deepEqual(runChild(false), save.story)` ／ 2320–2321 | 1 合格 |
| `2324:1` parameterized v27 choosing, scene, and results saves retain every phase and hide it from the list | `createCleanupScope@2325`、`parameterizedStorySave@2328`、`saves.entries@2330` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`parameterizedStorySave@778` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 2330,2354,2376,2406 | `2336 equal(written.status, 200)`、`2413 deepEqual(api(port,文字列).body, summaryBefore.body)` ／ 2336,2338,2340–2345,2347,2349,2351,2353,2355,2365,2367,2372,2374–2375,2377,2411–2413 | 1 合格 |
| `2418:1` real browser [presentationMode] ending output survives v27 HTTP save/load in every stable state and retains exact retry body | `createCleanupScope@2419`、`createBaselineBackgroundConfiguration@2421`、`parameterizedStorySave@2422` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16` 接点 HTTP呼出・待受・ファイルI/O・製品関数を直接呼出・実ランタイム生成 外側反復 2417 条件・反復 2434,2438,2471,2511,2515–2516,2554,2595,2598,2621,2653,2656,2665,2704 | `2451 fail(文字列)`、`2604 rejects(validateSaveState(invalid,runtime.model))`、`2748 equal(readFile(slotPath,文字列), originalBytes)` ／ 2451,2480,2484–2491,2496,2500–2503,2525,2534–2536,2541,2543–2544,2546,2559,2566–2567,2569,2582–2583,2585–2587,2592,2596–2597,2604,2614,2617,2619,2627,2630,2636,2641–2643,2651,2657,2661,2664,2674,2676,2681–2682,2687,2690,2693–2694,2723,2735–2739,2742,2744–2745,2747–2748 | 3 合格 14106c1899a0, 084cfbcae3fb, 17ede6c7cb95 |
| `2752:1` two-person parameter save restores distinct start, current, and candidate values for the next chat schema | `createCleanupScope@2753`、`parameterizedStorySave@2756`、`save.characterStates.push@2771` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`parameterizedStorySave@778` 接点 HTTP呼出・待受・製品関数を直接呼出・ファイルI/O・実ランタイム生成 | `2837 deepEqual(initialRequest.storyContext.characterParameters.values, ids.map(関数))`、`2913 deepEqual(responseSchema.prefixItems.map(関数), [[{id,minimum,maximum},{id,minimum,maximum}],[{id,minimum,maximum},{id,minimum,maximum}]])` ／ 2837,2865,2872–2874,2883–2885,2890,2892,2894–2897,2901,2908,2913 | 1 合格 |
| `2927:1` save timestamps are valid dates and an invalid primary savedAt falls back to backup | `createCleanupScope@2928`、`createIsolatedRuntime@2929`、`minimumSave@2931` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 製品関数を直接呼出・ファイルI/O・HTTP呼出・待受・実ランタイム生成 条件・反復 2935 | `2933 doesNotReject(validateSaveState(save,runtime.model))`、`2996 deepEqual(projectedBackup.recentTurns, recoveredGet.body.save.recentTurns)` ／ 2933,2938,2942,2962,2984–2985,2992–2993,2995–2996 | 1 合格 |
| `2999:1` GET normalizes accepted null world and turns before browser projection | `createCleanupScope@3000`、`minimumSave@3002`、`projectHttpSave@3014` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`minimumSave@199` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 | `3008 equal(written.status, 200)`、`3018 deepEqual(projected.playerProfile, {name,description})` ／ 3008,3010–3011,3013,3015,3017–3018 | 1 合格 |
| `3021:1` normalized tab conversation round-trips through v27 save validation and HTTP | `createCleanupScope@3022`、`minimumSave@3024`、`savedTurn@3025` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`minimumSave@199` 接点 HTTP呼出・待受・製品関数を直接呼出・ファイルI/O・実ランタイム生成 | `3029 doesNotReject(validateSaveState(save,runtime.model))`、`3037 equal(….save.recentTurns[0].assistant.content, completed.assistant.content)` ／ 3029,3033,3035–3037 | 1 合格 |
| `3040:1` canonical medium-memory editor text round-trips through v27 save, load, and resave | `createCleanupScope@3041`、`minimumSave@3043`、`runtime.model.characterRegistry.byId.get@3044` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`minimumSave@199` 接点 HTTP呼出・待受・製品関数を直接呼出・ファイルI/O・実ランタイム生成 | `3065 doesNotReject(validateSaveState(save,runtime.model))`、`3098 deepEqual(….body.save.mediumMemory.entries[0], memory)` ／ 3065,3070,3072,3074,3085,3095,3097–3098 | 1 合格 |
| `3101:1` v27 saves retain code-point-boundary choices, selected choice, and memories across load and resave | `createCleanupScope@3102`、`parameterizedStorySave@3104`、`savedTurn@3110` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`parameterizedStorySave@778` 接点 HTTP呼出・待受・製品関数を直接呼出・ファイルI/O・実ランタイム生成 | `3145 doesNotReject(validateSaveState(save,runtime.model))`、`3187 deepEqual(….body.save.mediumMemory.entries[0], loadedSave.mediumMemory.entries[0])` ／ 3145,3150,3152,3154–3158,3175–3176,3182,3184–3187 | 1 合格 |
| `3190:1` v27 saves allow retained raw turns to overlap a completed medium-memory source | `createCleanupScope@3191`、`createIsolatedRuntime@3192`、`minimumSave@3193` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 | `3217 equal(validated.recentTurns.length, 5)`、`3218 equal(….mediumMemory.entries[0].sourceTurns.length, 5)` ／ 3217–3218 | 1 合格 |
| `3221:1` the configured failed-summary cap remains below the save request limit | `createCleanupScope@3222`、`createIsolatedRuntime@3223`、`minimumSave@3224` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 | `3252 doesNotReject(validateSaveState(save,runtime.model))`、`3258 ok(requestBytes<model.rules.save.maxRequestBodyBytes, {requestBytes,maximum})` ／ 3252,3258 | 1 合格 |
| `3264:1` a save post-commit failure does not remove the committed document or thumbnail | `createCleanupScope@3265`、`createIsolatedRuntime@3266`、`createSaveRepository@3269` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 3271 | `3280 equal(response.save.revision, 1)`、`3282 equal(readFile(…(…,…)).then(関数), true)` ／ 3280–3282 | 1 合格 |
| `3285:1` save input failures remain 400 while local persistence failures are 500 | `createCleanupScope@3286`、`createIsolatedRuntime@3287`、`createSaveRepository@3290` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 3292,3319 | `3300 rejects(writeRepository.write(1,{expectedRevision,save,thumbnailDataUrl}), error.status=400/error.code=save_invalid)`、`3331 rejects(deleteRepository.deleteSlot(1,{expectedRevision,expectedSaveToken}), error.status=500/error.code=save_delete_failed/Chain=EBUSY)` ／ 3300,3305,3331 | 1 合格 |
| `3340:1` real reporter JSON reaches the isolated HTTP diagnostics store for four sensitive rejections | `createCleanupScope@3341`、`readFileSync@3353`、`vm.runInNewContext@3354` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 HTTP呼出・待受・ファイルI/O・VM・実ランタイム生成・製品関数を直接呼出 条件・反復 3355,3363–3364 | `3359 deepEqual(….all(pending).map(関数), [204,204,204,…])`、`3375 doesNotMatch(JSON.stringify([sent,records]), 正規表現)` ／ 3359,3362,3367–3368,3373–3375 | 1 合格 |
| `3378:1` runtime settings, usage persistence, client diagnostics, and scene-image deletion use isolated stores | `createCleanupScope@3379`、`readFile@3386`、`runtime.model.usageStore.record@3388` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 3428,3439 | `3384 deepEqual(setting.body, {enabled})`、`3467 equal(api(port,書式(sceneId)).status, 404)` ／ 3384–3386,3396–3397,3418,3422–3423,3427,3432,3435–3436,3438,3443–3444,3446,3463,3465–3467 | 1 合格 |
| `3473:1` Grok model selection persists from the mock catalog without external communication | `createCleanupScope@3474`、`createInput@3476`、`bootstrapOwnedRuntime@3483` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createInput@85` 接点 実ランタイム生成・製品関数を直接呼出・HTTP呼出・待受・ファイルI/O | `3495 equal(catalog.body.source, xai)`、`3504 equal(JSON.parse(readFile(…(…,…),文字列)).grokModel, selected.id)` ／ 3495,3501–3504 | 1 合格 |
| `3507:1` a save reference blocks custom-world deletion until the save is removed | `createCleanupScope@3508`、`minimumSave@3519` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`minimumSave@199` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 | `3523 equal(saved.status, 200)`、`3536 equal(removed.body.deletedWorldId, worldId)` ／ 3523,3527–3528,3535–3536 | 1 合格 |
| `3539:1` world deletion cannot pass save inspection while a referencing save is committing | `createCleanupScope@3540`、`createIsolatedRuntime@3541`、`createReadWriteLock@3542` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 3558 | `3591 rejects(deletePromise, {code})`、`3592 equal(activeRegistry.byId.has(created.createdWorldId), true)` ／ 3591–3592 | 1 合格 |
| `3595:1` a locked Windows target fails before commit and leaves the previous file | `createCleanupScope@3596`、`createIsolatedRuntime@3598`、`writeFile@3600` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・子プロセス・実ランタイム生成・製品関数を直接呼出 条件・反復 3597,3614,3625,3632,3645 | `3646 ok(writeError, 文字列)`、`3647 equal(readFile(target,文字列), 文字列)` ／ 3646–3647 | 1 合格 |
| `3650:1` fresh Node runtimes read and extend persisted world and save updates | `createCleanupScope@3651`、`createIsolatedRuntime@3652`、`fixture.runtime.model.worlds.create@3653` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 | `3663 equal(firstSave.save.revision, 1)`、`3693 equal(….read(1).document.revision, 2)` ／ 3663,3670–3672,3684,3691–3693 | 1 合格 |
| `3710:1` save repository fault matrix preserves previous backup and committed bytes | `createCleanupScope@3711`、`createIsolatedRuntime@3712`、`minimumSave@3713` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 3716,3724,3731,3766,3883 | `3733 rejects(repository.write(1,{expectedRevision,expectedSaveToken,save,…}), error.code=save_write_failed)`、`3900 deepEqual(summary, {slotId,slotName,occupied,…})` ／ 3733,3735,3740,3744–3748,3781–3783,3800,3804,3808–3811,3814–3815,3820–3821,3823–3824,3833,3837,3841–3844,3850,3854,3858–3861,3870,3872–3873,3875,3887,3891–3892,3894–3895,3898,3900 | 1 合格 |
| `3903:1` save validation preserves variants, error priority, frozen boundaries and asynchronous image references | `createCleanupScope@3904`、`createIsolatedRuntime@3905`、`minimumSave@3906` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 3928,3969,3984,4005,4030 | `3972 deepEqual(value, original)`、`4006 rejects(validateSaveState(input,model), 関数)`、`4040 rejects(validateSaveState({…,sceneImageIds},{…,sceneImages}), 関数)` ／ 3972–3974,3976–3983,3986,3989,3991–3994,4006,4008,4012,4033–4034,4037–4038,4040 | 1 合格 |
| `4045:1` real bootstrap pairs each save root with its current worlds and image metadata | `createCleanupScope@4046`、`first.runtime.model.worlds.create@4049`、`fixture.runtime.model.sceneImages.commit@4057` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`minimumSave@199` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 4055,4071 | `4076 equal(written.status, 200)`、`4106 deepEqual(api(second.port,文字列), secondLoaded)` ／ 4076,4078–4083,4091–4093,4097–4101,4104–4106 | 1 合格 |
| `4109:1` real bootstrap shares world-save exclusion without rewiring repositories | `createCleanupScope@4110`、`createIsolatedRuntime@4111`、`createIsolatedRuntime@4112` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 4126,4138,4148 | `4113 equal(Object.isFrozen(runtime.model), true)`、`4169 rejects(runtime.model.worlds.deleteWorld(created.createdWorldId,{expectedRevision}), {code})`、`4171 equal(….model.worldRegistry.byId.has(created.createdWorldId), true)` ／ 4113–4115,4117–4118,4145–4146,4151–4152,4154–4155,4163–4165,4167,4169,4171 | 1 合格 |
| `4174:1` save cleanup failures do not roll back committed save or deletion | `createCleanupScope@4175`、`createIsolatedRuntime@4176`、`createSaveRepository@4179` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 4190,4197 | `4199 equal(third.save.revision, 3)`、`4215 deepEqual(saveFiles(root), {…,…})` ／ 4199–4206,4208–4209,4212,4214–4215 | 1 合格 |
| `4218:1` save deletion preflight rejects I/O failures before any rename over HTTP | `createCleanupScope@4219`、`minimumSave@4222`、`post@4225` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`minimumSave@199` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 4235,4242,4248,4254,4258,4271,4275 | `4260 equal(result.status, 500)`、`4280 equal(readFile(path.join(root,文字列),文字列), 文字列)` ／ 4260–4263,4265,4267–4268,4270,4274,4277–4280 | 1 合格 |
| `4283:1` save inspection refuses ambiguous slots without changing their files or blocking other slots | `createCleanupScope@4284`、`minimumSave@4289`、`write@4295` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`minimumSave@199` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 4299,4304,4310,4314,4318,4325 | `4320 equal(list.status, 200)`、`4339 equal(…(…,…).body.save.saveToken, latest.saveToken)` ／ 4320–4321,4324,4326–4327,4334,4337,4339 | 1 合格 |
| `4342:1` save commit preserves a prior generation and replies from validated bytes despite a failed primary read | `createCleanupScope@4343`、`minimumSave@4349`、`requestLocal@4350` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`minimumSave@199` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 4359,4367,4371,4388,4391,4396 | `4373 equal(response.status, 500)`、`4413 deepEqual(loaded.body.save, written)` ／ 4373–4375,4380,4398–4399,4401–4404,4410,4412–4413 | 1 合格 |
| `4416:1` save deletion keeps absence, corruption, recovery and empty target results distinct over HTTP | `createCleanupScope@4417`、`minimumSave@4420`、`create@4425` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`minimumSave@199` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 4434,4440,4450,4456 | `4424 equal(remove({expectedRevision}).status, 404)`、`4477 equal(….body.slots[0].occupied, false)` ／ 4424,4428–4430,4442–4444,4446–4447,4458–4459,4461,4464–4466,4470,4472,4474,4476–4477 | 1 合格 |
| `4480:1` save delete cleanup warning crosses the real repository and HTTP boundary | `createCleanupScope@4481`、`minimumSave@4483`、`t.mock.method@4498` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`minimumSave@199` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 4484,4499,4507 | `4485 equal(api(port,書式(slot)).status, 200)`、`4513 equal(….body.slots.find(関数).occupied, false)` ／ 4485,4491,4508,4511–4513 | 1 合格 |
| `4518:1` save generation rejects references after slot reuse and backup recovery | `createCleanupScope@4519`、`createIsolatedRuntime@4520`、`createSaveRepository@4522` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 4534 | `4530 equal(second.revision, first.revision)`、`4540 rejects(operation(), error.status=409/error.code=save_conflict)`、`4561 deepEqual(saveFiles(root), afterRecovery)` ／ 4530–4531,4540–4541,4547–4550,4553–4555,4557,4559,4561 | 1 合格 |
| `4565:1` two HTTP clients cannot use an old save reference after slot reuse | `createCleanupScope@4566`、`minimumSave@4568`、`saveFiles@4580` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`minimumSave@199` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 4581 | `4571 equal(initial.status, 200)`、`4590 equal(….body.slots[0].saveToken, after.saveToken)` ／ 4571,4573,4577–4579,4584–4586,4589–4590 | 1 合格 |
| `4594:1` legacy v27 identity is stable across reads and restart without rewriting | `createCleanupScope@4595`、`createIsolatedRuntime@4596`、`createSaveRepository@4598` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedRuntime@107` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 | `4609 equal(firstRepository.summary(1).saveToken, primary.saveToken)`、`4618 rejects(restarted.deleteSlot(1,{expectedRevision,expectedSaveToken}), error.code=save_conflict)`、`4623 equal(typeofJSON.parse(…(…,…)).saveGeneration, string)` ／ 4609,4611–4613,4616–4618,4621–4623 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `assertLoadedItemRequest@140` | `165 equal(payload.synopsis, expectedSynopsis)`、`170 equal(….getSuggestionContext({value,characters,itemRegistrations}).candidates[0].name, projected.itemRegistrations[0].name)` | 165–170 |
| `createStartedAdventureOutput@540` | `663 equal(applyChanges(appliedRestrictions,文字列), true)`、`762 equal(configuration.assetRestrictions.disabledPortraits.length>0, true)` | 663–667,749,757–762 |
| `withAtomicReplacement@1021` | `1047 ok(waits.length<=3, 文字列)` | 1047 |
| `primaryRetryWaits@1062` | `1064 equal(failure.destination, target)`、`1068 ok(failures<=3, 文字列)` | 1064–1065,1068 |

#### repository-boundaries.test.js

[基準版の試験](../../ゲーム本体/node-server/test/repository-boundaries.test.js)。直接import `../src/bootstrap/runtime-model.js`、`../src/domain/runtime-model.js`、`../src/domain/save-validation.js`、`../src/domain/save.js`、`../src/domain/scene-image-validation.js`、`../src/domain/scene-images.js`、`../src/storage/save-repository.js`、`../src/storage/scene-image-repository.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `14:1` legacy save, image and runtime exports preserve their canonical identities |  条件・反復 20 | `15 deepEqual(Object.keys(save), [文字列,文字列])`、`29 equal(runtime.createRuntimeModel, runtimeAssembly.createRuntimeModel)` ／ 15–18,21,23–29 | 1 合格 |
| `32:1` canonical repository dependency graph does not return through legacy facades | `readFile@36`、`graph.set@39` 接点 ファイルI/O 条件・反復 35,40,44,47–48,55–56,59 | `47 equal(graph.has(facade), false)`、`54 equal(ancestors.has(node), false)` ／ 47,50,54 | 1 合格 |
| `62:1` image validation preserves normalized values, source ownership and rejection order | `images.validateSceneImageMetadata@67`、`images.validateSceneImageMetadata@80`、`images.validateSceneImageFavoriteStore@83` 条件・反復 77,87 | `68 equal(result.source, input)`、`90 throws(関数, {name,code,message})`、`93 throws(関数, {name,code,message})` ／ 68–76,80–81,84–86,90,93 | 1 合格 |
| `97:1` version 4 image metadata keeps a strict snapshot while exposing a common read shape | `images.validateSceneImageMetadata@142`、`images.validateSceneImageMetadata@158`、`images.validateSceneImageMetadata@163` 条件・反復 185,199 | `143 equal(result.source, input)`、`158 throws(関数, {name,code})`、`203 deepEqual(input, before)` ／ 143–149,154,158,163,168,173,179,184,196–197,201,203 | 1 合格 |
| `206:1` version 5 image metadata strictly distinguishes all sources and accepts situation compositions | `imageValidation.validateSceneImageMetadata@255`、`imageValidation.validateSceneImageMetadata@267`、`imageValidation.validateSceneImageMetadata@287` 条件・反復 274–276,281,294,316 | `256 equal(ending.source, metadata)`、`309 throws(関数, {code})`、`326 throws(関数, {name,code})` ／ 256–259,268–269,288–293,309–310,326 | 1 合格 |

#### runtime-concurrency-restart.test.js

[基準版の試験](../../ゲーム本体/node-server/test/runtime-concurrency-restart.test.js)。直接import `../src/api/game-api.js`、`../src/bootstrap/cli.js`、`../src/context/request-context.js`、`../src/domain/assets.js`、`../src/http/server.js`、`../src/services/diagnostics.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `199:1` delayed chat does not block static/status requests, concurrent replay is shared, and shutdown rejects new writes | `createCleanupScope@200`、`isolatedFixture@201`、`createGameApiHandler@206` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`isolatedFixture@33` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 212 | `226 deepEqual(localResponses.map(関数), [200,200])`、`237 rejects(api(fixture.port,文字列))` ／ 226,228–229,233,236–237 | 1 合格 |
| `245:1` concurrent diagnostic writes retain their own request context | `createCleanupScope@246`、`isolatedFixture@247`、`createDiagnosticLog@249` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`isolatedFixture@33` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 | `274 equal(byCode.get(文字列).http.requestId, 文字列)`、`277 equal(byCode.get(文字列).http.route, 文字列)` ／ 274–277 | 1 合格 |
| `280:1` successive Node runtimes read and update every persistent format | `createCleanupScope@281`、`isolatedFixture@282`、`createGameApiHandler@285` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`isolatedFixture@33` 接点 HTTP呼出・待受・実ランタイム生成・ファイルI/O・製品関数を直接呼出 条件・反復 291,353 | `302 equal(firstWorld.status, 201)`、`452 equal(saveBackup.revision, 1)` ／ 302–303,318–319,334,357,359–360,362–365,369,374,385,390–391,404,424–428,430–433,437,446,451–452 | 1 合格 |
| `456:1` save generations remain distinct through delete and recreate across runtime restarts | `createCleanupScope@457`、`isolatedFixture@458`、`minimumSave@459` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`isolatedFixture@33` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 条件・反復 482 | `471 rejects(secondRuntime.model.saves.write(1,{expectedRevision,expectedSaveToken,save,…}), error.status=409/error.code=save_conflict)`、`505 notEqual(upgraded.save.saveToken, legacyBefore.saveToken)` ／ 471,474,478,485–487,490–491,501–503,505 | 1 合格 |

### 会話・記憶・物語・設定

確定前の入力、送信した本文の構造、確定後の状態、再送・ロード時の同一性を比較する。生成文章の品質は合否の対象外。 登録・展開元 629 箇所、実行イベント 733 件。

#### adventure-settings.test.js

[基準版の試験](../../ゲーム本体/node-server/test/adventure-settings.test.js)。直接import `../src/api/game-api.js`、`../src/bootstrap/cli.js`、`../src/domain/adventure-settings.js`、`../src/http/server.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`、`../test-support/stage-one-adventure-fixture.js`。本文と配信物に共通するファイル名 `adventure-settings.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `61:1` v6 settings start empty and reject old configuration and catalog documents without touching old files | `createCleanupScope@62`、`createServer@63`、`createStandardAdventureConfiguration@64` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@30` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成・HTTP呼出・待受 条件・反復 74,85,90–91 | `65 equal(standard.version, 6)`、`68 throws(関数, 正規表現)`、`96 deepEqual(readFile(path.join(….paths.projectRoot,文字列)), oldFiles.find(関数)[1])` ／ 65–68,71,75–76,79,88–90,92,96 | 1 合格 |
| `100:1` v6 ending presentations round-trip through catalog; disabled fixed stage remains structural but cannot start or save | `createCleanupScope@101`、`createServer@101`、`createStandardAdventureConfiguration@102` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@30` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成・HTTP呼出・待受 | `112 equal(created.status, 201)`、`121 equal(rejected.status, 422)` ／ 112,114,117,119,121 | 1 合格 |
| `124:1` adventure world reference is blocking only while enabled | `createCleanupScope@125`、`createServer@126`、`request@127` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@30` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出・HTTP呼出・待受 | `135 equal(createdWorld.status, 201)`、`161 equal(request(port,書式(worldId)).status, 200)` ／ 135,142–143,149,151–152,160–161 | 1 合格 |
| `165:2` adventure-settings projects [era] settings and preserves explicit selections through recovery | `createCleanupScope@166`、`createServer@167`、`createBaselineBackgroundConfiguration@169` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@30` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 外側反復 164 条件・反復 182,198,223 | `177 deepEqual(visibleSelection(standard), added.filter(関数))`、`200 throws(関数, 正規表現)`、`251 deepEqual(visibleSelection(reloaded.snapshot.settings[0]), added.filter(関数))` ／ 177,186,200,212–217,221–224,227–231,235–237,240,243–246,248–251 | 2 合格 5db538cbe4a2, 99beb2855ecc |
| `256:1` adventure projects historical background selections without rewriting stored catalog entries | `createCleanupScope@257`、`createServer@258`、`createBaselineBackgroundConfiguration@258` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@30` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 条件・反復 311 | `274 equal(existing.version, 6)`、`326 throws(関数, 正規表現)`、`348 deepEqual(get(reloaded.snapshot,first.createdSettingId).configuration, selection)` ／ 274–275,313–315,317,320–323,326,330–331,334–336,340–341,344–346,348 | 1 合格 |
| `351:1` adventure settings catalog keeps standard read-only and custom CRUD conflict-safe | `createCleanupScope@352`、`createServer@353`、`request@354` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@30` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出・HTTP呼出・待受 | `355 equal(initial.status, 200)`、`401 deepEqual(….body.catalog.settings.map(関数), [文字列])` ／ 355–357,364,366–367,373,380,386–387,393,399–401 | 1 合格 |
| `404:1` adventure settings serialize concurrent creates and enforce the ten-setting limit | `createCleanupScope@405`、`createServer@406`、`request@407` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@30` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出・HTTP呼出・待受 条件・反復 420 | `417 deepEqual(concurrent.map(関数).toSorted(), [201,409])`、`431 equal(overflow.body.code, adventure_settings_limit)` ／ 417,424,430–431 | 1 合格 |
| `434:1` adventure settings validate custom blocks and background transition rules | `createCleanupScope@435`、`createServer@436`、`request@437` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@30` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出・HTTP呼出・待受 | `451 equal(created.status, 201)`、`483 equal(preferredRejected.status, 422)` ／ 451,464,475,483 | 1 合格 |
| `487:1` adventure settings persist ordered character parameters and reject invalid definitions | `createCleanupScope@488`、`createServer@489`、`request@490` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@30` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出・HTTP呼出・待受 条件・反復 521 | `507 equal(created.status, 201)`、`545 equal(unavailableRejected.status, 422)` ／ 507,509,520,528,537,545 | 1 合格 |
| `548:1` old stage-one configurations are rejected without migration | `createCleanupScope@549`、`createServer@550`、`createStageOneAdventureConfiguration@551` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@30` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成・HTTP呼出・待受 | `552 deepEqual(legacy.assetRestrictions.disabledBackgroundIds, STAGE_ONE_DEFAULT_DISABLED_BACKGROUND_IDS)`、`561 throws(関数, 正規表現)`、`580 equal(rejectedSave.status, 422)` ／ 552,557–558,561,564,580 | 1 合格 |

#### api-chat.test.js

[基準版の試験](../../ゲーム本体/node-server/test/api-chat.test.js)。直接import `../src/api/chat.js`、`../src/api/game-api.js`、`../src/api/request-support.js`、`../src/bootstrap/cli.js`、`../src/domain/assets.js`、`../src/domain/grok-response.js`、`../src/http/errors.js`、`../src/services/grok-client.js`、`../src/services/grok-gameplay.js`、`../src/services/request-replay-cache.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `208:1` chat support keeps the public Grok classifier export and the split handler ignores other routes | `createRuntime@219`、`invoke@220`、`createChatApiHandler@220` 補助 `createRuntime@36`、`invoke@167` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 | `209 equal(getGameApiGrokFailureCode, getRequestSupportGrokFailureCode)`、`226 equal(result.response.body, null)` ／ 209–211,214,217,224–226 | 1 合格 |
| `229:1` the real game handler returns demo conversation, free-dialogue, and story responses with unchanged metadata | `createRuntime@230`、`createGameApiHandler@231`、`invoke@232` 補助 `createRuntime@36`、`invoke@167` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 | `233 equal(conversation.handled, true)`、`285 deepEqual(story.response.body.characterParameterEndValues, [{characterId,values}])` ／ 233–237,249–250,283–285 | 1 合格 |
| `291:1` the real chat route accepts situation mode without player-only fields | `createRuntime@292`、`chatPayload@293`、`invoke@308` 補助 `createRuntime@36`、`chatPayload@83` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 条件・反復 299 | `309 equal(result.response.statusCode, 200)`、`312 equal(result.response.body.characterStates.length, 1)` ／ 309–312 | 1 合格 |
| `315:1` the real chat route rejects every new situation continue before Grok | `createRuntime@316`、`createGameApiHandler@318`、`withMockGrok@318` 補助 `createRuntime@36`、`withMockGrok@186` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 条件・反復 329,343–344 | `345 rejects(invoke(handler,{payload}), {status,code})`、`364 equal(calls, 1)` ／ 345,350,363–364 | 1 合格 |
| `367:1` the real chat route rejects old and situation turn-family mixing before Grok | `createRuntime@368`、`withMockGrok@370`、`mockChatResult@372` 補助 `createRuntime@36`、`withMockGrok@186` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 条件・反復 393 | `379 equal(invoke(handler,{payload}).response.statusCode, 200)`、`384 rejects(invoke(handler,{payload}), {status,code})`、`412 equal(calls, 2)` ／ 379,384,404,409,412 | 1 合格 |
| `415:1` chat method, JSON, content, and request-id validation retain their order and public errors | `createRuntime@416`、`createGameApiHandler@417`、`chatPayload@423` 補助 `createRuntime@36`、`chatPayload@83` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 条件・反復 435,442 | `436 rejects(invoke(handler,item.input), 関数)`、`473 ok(error.causeinstanceofError)` ／ 436,439–443,451,454–458,466,469–473 | 1 合格 |
| `479:1` chat failures preserve status, code, message, cause identity, and public details | `createRuntime@480`、`chatPayload@481`、`runtime.model.requestReplay.clear@513` 補助 `createRuntime@36`、`chatPayload@83` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 条件・反復 511 | `517 rejects(invoke(handler,{payload}), 関数)`、`550 deepEqual(error.details, {detail})` ／ 517,522–527,540,545–550 | 1 合格 |
| `556:1` memory response validation rejects before API success and connection verification | `createRuntime@557`、`chatPayload@560`、`createGrokGameplayService@593` 補助 `createRuntime@36`、`chatPayload@83` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 | `595 rejects(invoke(handler,{payload}), 関数)`、`608 equal(verifiedCalls, 0)` ／ 595,598–603,607–608 | 1 合格 |
| `611:1` situation memory rejects a synthetic added id as one batch without caching success | `createRuntime@612`、`chatPayload@614`、`createGrokGameplayService@641` 補助 `createRuntime@36`、`chatPayload@83` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 条件・反復 643 | `644 rejects(invoke(handler,{payload}), {status,code})`、`649 equal(verifiedCalls, 0)` ／ 644,648–649 | 1 合格 |
| `652:1` chat API accepts a valid non-explicit shared-event update | `createRuntime@653`、`chatPayload@655`、`createGrokGameplayService@691` 補助 `createRuntime@36`、`chatPayload@83` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 | `693 equal(result.response.statusCode, 200)`、`762 equal(….response.body.memoryUpdates[0].eventGroupId, ….response.body.memoryUpdates[1].eventGroupId)` ／ 693–696,760–762 | 1 合格 |
| `768:1` multiple past memories reach API output while a nonshared key rejects the entire response | `createRuntime@769`、`chatPayload@770`、`runtime.model.characterRegistry.entries.slice@772` 補助 `createRuntime@36`、`chatPayload@83` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 | `798 equal(result.response.statusCode, 200)`、`804 rejects(invoke(handler,{payload}), {status,code})`、`807 deepEqual(payload, before)` ／ 798–799,801–802,804,806–807 | 1 合格 |
| `810:1` the real replay cache uses raw request bytes, shares concurrent work, retries failure, and maps capacity errors | `createRuntime@811`、`createGameApiHandler@812`、`chatPayload@813` 補助 `createRuntime@36`、`chatPayload@83` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 条件・反復 850 | `817 equal(first.response.body.requestReplayed, false)`、`819 rejects(invoke(handler,{bodyText}), error.status=409/error.code=chat_request_reused)`、`894 equal(Chain, null)` ／ 817–819,840–841,855,860–861,878,883–886,890–894 | 1 合格 |
| `902:1` chat keeps subscriber cancellation separate from the shared operation signal and omits it without an id | `createRuntime@903`、`withMockGrok@905`、`mockChatResult@907` 補助 `createRuntime@36`、`withMockGrok@186` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 | `916 equal(idless.response.statusCode, 200)`、`936 rejects(first, Chain=AbortError/Chain=ABORT_ERR)`、`970 equal(allCancelledSignal.aborted, true)` ／ 916–917,936–939,942–943,968,970 | 1 合格 |
| `974:1` item validation fails before Grok; replay fingerprints include registrations and individual priority | `createRuntime@975`、`createChatApiHandler@977`、`withMockGrok@977` 補助 `createRuntime@36`、`withMockGrok@186` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 条件・反復 980,994 | `987 rejects(invoke(handler,{payload}), {status,code})`、`997 equal(calls, 1)` ／ 987–988,993,996–997 | 1 合格 |
| `1002:1` concurrent chat replay keeps the first real-time context after settings change | `createRuntime@1003`、`runtime.model.runtimeSettingsStore.setRealTimeEnabled@1004`、`withMockGrok@1009` 補助 `createRuntime@36`、`withMockGrok@186` 接点 実ランタイム生成・ファイルI/O・製品関数を直接呼出 条件・反復 1011 | `1019 equal(observed[0].sharedWithGrok, false)`、`1032 deepEqual(next.response.body.realTimeContext, observed[1])` ／ 1019,1025–1028,1030–1032 | 1 合格 |

#### api-gameplay.test.js

[基準版の試験](../../ゲーム本体/node-server/test/api-gameplay.test.js)。直接import `../src/api/game-api.js`、`../src/bootstrap/cli.js`、`../src/bootstrap/runtime.js`、`../src/domain/adventure-settings.js`、`../src/domain/medium-memory-api.js`、`../src/domain/settings.js`、`../src/domain/story.js`、`../src/http/errors.js`、`../src/services/grok-client.js`、`../src/services/grok-gameplay.js`、`../src/services/request-replay-cache.js`、`../test-support/background-audio-baseline.json`、`../test-support/character-runtime-fixture.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `52:1` version 4 ending current settings retain empty values and reject incomplete or unknown inputs | `createRuntime@53`、`createBaselineBackgroundConfiguration@53`、`endingRequest@54` 補助 `createRuntime@427`、`createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 66,90–91,93,97–98,100,110,114,120,123 | `64 deepEqual(validateStoryEndingRequest(raw,model).currentSettings, raw.currentSettings)`、`88 throws(関数)`、`125 throws(関数, 正規表現)` ／ 64–65,88,94,101,109,112,122,125 | 1 合格 |
| `131:1` ending validation accepts the complete prior background catalog and rejects other differences | `createRuntime@132`、`createBaselineBackgroundConfiguration@132`、`endingRequest@133` 補助 `createRuntime@427`、`createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 143,145,150,156 | `146 throws(関数, 正規表現)`、`161 throws(関数, 正規表現)` ／ 146,148,151,153,155,161 | 1 合格 |
| `166:1` version 3 requires every enabled background in order, while version 2 preserves old requests | `createRuntime@167`、`createBaselineBackgroundConfiguration@167`、`endingRequest@168` 補助 `createRuntime@427`、`createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 175,180 | `174 deepEqual(validateStoryEndingRequest(v2,model).availableBackgroundIds, v2.availableBackgroundIds)`、`180 throws(関数, 正規表現)`、`186 throws(関数, 正規表現)` ／ 174,179–180,182,186 | 1 合格 |
| `189:1` version 4 fixes selected hakoniwa backgrounds while version 3 retains its own catalog | `createRuntime@190`、`createBaselineBackgroundConfiguration@190`、`endingRequest@191` 補助 `createRuntime@427`、`createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 202 | `197 deepEqual(validateStoryEndingRequest(v3,model).availableBackgroundIds, v3.availableBackgroundIds)`、`199 throws(関数, 正規表現)`、`208 throws(関数, 正規表現)` ／ 197–199,201,206–208 | 1 合格 |
| `212:1` ending validation preserves historical disabled IDs and candidate order across a catalog change | `createRuntime@213`、`createBaselineBackgroundConfiguration@213`、`config.backgroundSets.find@225` 補助 `createRuntime@427`、`createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 249,257,262 | `252 deepEqual(validated.availableBackgroundIds, request.availableBackgroundIds)`、`259 throws(関数, 正規表現)`、`272 throws(関数, 正規表現)` ／ 252–256,259,263,270–272 | 1 合格 |
| `277:1` ending comparisons are inclusive, per-person, ordered and deadline-aware |  条件・反復 280,282 | `282 equal(endingConditionMatches(condition,value), accepted.includes(value))`、`294 equal(evaluateEnding(ending,[文字列,文字列]).status, waiting)` ／ 282,288–289,291–292,294 | 1 合格 |
| `297:1` ending request accepts only the specified judgement loop or an unset loop | `createRuntime@298`、`endingRequest@299`、`validateStoryEndingRequest@301` 補助 `createRuntime@427`、`endingRequest@32` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 | `301 throws(関数, 正規表現)`、`308 equal(validateStoryEndingRequest(raw,model).loop, 1)` ／ 301,303,305,308 | 1 合格 |
| `311:1` ending validates fixed inputs and response without accepting invented canon | `createRuntime@312`、`endingRequest@313`、`validateStoryEndingRequest@314` 補助 `createRuntime@427`、`endingRequest@32` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 317,323 | `314 deepEqual(raw, original)`、`321 throws(関数)`、`331 throws(関数)` ／ 314,316,321,326,330–331 | 1 合格 |
| `334:1` ending API uses one real gameplay call and exact replay; invalid response remains retryable | `createRuntime@335`、`endingRequest@336`、`validateStoryEndingRequest@338` 補助 `createRuntime@427`、`endingRequest@32` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 | `346 equal(first.response.body.requestReplayed, false)`、`354 rejects(invoke(handler,文字列), error.status=409/error.code=story_ending_request_reused)`、`362 equal(calls.length, 3)` ／ 346,348–354,357,359,361–362 | 1 合格 |
| `365:1` background ending validates frozen cast and current assets, fixes schema prompt and demo background | `createRuntime@366`、`createBaselineBackgroundConfiguration@366`、`endingRequest@367` 補助 `createRuntime@427`、`createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 381 | `378 equal(demo.background, backgroundId)`、`379 throws(関数)`、`413 throws(関数, 正規表現)` ／ 378–379,392,394,401–405,409,411,413 | 1 合格 |
| `489:1` options quotes canon only as player/system continuity, including skipped canon without invented facts | `createRuntime@490`、`endingRequest@491`、`validateStoryEndingRequest@491` 補助 `createRuntime@427`、`endingRequest@32` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 495 | `500 rejects(service.storyOptions(request), 関数)`、`506 match(body.messages[1].content, 正規表現)` ／ 500,502–506 | 1 合格 |
| `510:1` story options and endings quote a nonempty synopsis without promoting it to state | `createRuntime@511`、`validateStoryOptionsRequest@514`、`optionsRequest@514` 補助 `createRuntime@427`、`optionsRequest@555` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 | `521 rejects(optionsService.storyOptions(options), 関数)`、`538 match(endingBody.messages[1].content, 正規表現)` ／ 521,523–524,535,537–538 | 1 合格 |
| `572:1` new story options must match their response schema before text normalization | `createRuntime@573`、`validateStoryOptionsRequest@574`、`optionsRequest@574` 補助 `createRuntime@427`、`optionsRequest@555` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 589–590,594,598 | `578 deepEqual(item.required, [文字列,文字列,文字列])`、`599 throws(関数, error.code=grok_invalid_response)` ／ 578–580,586,599 | 1 合格 |
| `604:1` story options validate secrets before Grok and quote facts without character knowledge | `createRuntime@605`、`optionsRequest@607`、`validateStoryOptionsRequest@609` 補助 `createRuntime@427`、`optionsRequest@555` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 | `616 rejects(service.storyOptions(validated), 関数)`、`622 rejects(invoke(handler,文字列), error.status=400/error.code=story_options_request_invalid)` ／ 616,618–620,622 | 1 合格 |
| `696:1` split gameplay handlers ignore unrelated routes without writing |  条件・反復 706 | `719 equal(handled, false)`、`720 equal(response.ended, false)` ／ 719–720 | 1 合格 |
| `724:1` the real game handler connects encounter, options, and medium-memory demo behavior | `createRuntime@725`、`createGameApiHandler@726`、`createGameApiHandler@728` 補助 `createRuntime@427`、`invoke@467` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 条件・反復 773 | `747 equal(encounter.handled, true)`、`784 rejects(invoke(handler,文字列), error.status=409/error.code=medium_memory_request_reused)` ／ 747–751,756–758,766–768,780–781,784 | 1 合格 |
| `790:1` demo medium summary truncates at a Unicode code-point boundary | `createRuntime@791` 補助 `createRuntime@427`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 | `802 equal(summary.summary, boundary)`、`804 equal(Array.from(summary.summary).at(-1), 文字列)` ／ 802–804 | 1 合格 |
| `807:1` gameplay routes preserve validation order and route-specific failure details | `createRuntime@808`、`createGameApiHandler@809`、`invoke@811` 補助 `createRuntime@427`、`invoke@467` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 | `810 rejects(invoke(demoHandler,文字列), error.status=405/error.code=diagnostics_method)`、`862 equal(error.details, null)` ／ 810,814,818,828,838–843,853,858–862 | 1 合格 |
| `868:1` gameplay entries preserve their rejection and exception boundaries | `createRuntime@869`、`createGameApiHandler@870`、`invoke@873` 補助 `createRuntime@427`、`invoke@467` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 | `872 rejects(invoke(demoHandler,文字列), 関数)`、`1042 equal(error.cause, mediumDemoFailure)` ／ 872,875,884,888,891–895,901,910,917,922,925–929,941,946–950,961,968,973,980,985,988–992,1002,1007,1014,1030,1035,1042 | 1 合格 |
| `1048:1` diagnostic validation keeps allowed-properties, id, selection, then replay order | `createRuntime@1049`、`createGameApiHandler@1051`、`grokRuntime@1051` 補助 `createRuntime@427`、`grokRuntime@664` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 | `1063 rejects(invoke(handler,文字列), error.status=400/error.code=diagnostics_selection_invalid/Chain=DataValidationError)`、`1091 equal(calls, 1)` ／ 1063,1071,1078,1085,1091 | 1 合格 |
| `1094:1` each replaying gameplay entry uses one shared operation and separates subscriber signals | `createRuntime@1095`、`endingRequest@1097`、`validateStoryEndingRequest@1098` 補助 `createRuntime@427`、`endingRequest@32` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 1123,1164,1210 | `1143 rejects(left, Chain=AbortError)`、`1221 equal(retryCalls, 2)` ／ 1143–1147,1150,1152–1153,1190–1191,1194–1195,1199–1200,1214,1220–1221 | 1 合格 |
| `1225:1` replay fingerprints keep raw story and diagnostic bodies but canonicalize medium memory | `createRuntime@1226`、`replay.execute@1239`、`replay.clear@1241` 補助 `createRuntime@427`、`grokRuntime@664` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 条件・反復 1238 | `1258 rejects(invoke(handler,文字列), error.status=409/error.code=story_options_request_reused)`、`1286 equal(mediumFormatted.response.body.requestReplayed, true)` ／ 1258,1269–1270,1285–1286 | 1 合格 |
| `1289:1` each replaying gameplay entry exposes the real cache capacity boundary | `createRuntime@1290`、`endingRequest@1292`、`validateStoryEndingRequest@1293` 補助 `createRuntime@427`、`endingRequest@32` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 1313 | `1337 rejects(invoke(handler,item.path), error.status=503/error.code=request_queue_full)`、`1344 equal(completed.response.body.requestReplayed, false)` ／ 1337,1344 | 1 合格 |
| `1348:1` diagnostics reads the current world registry and applies character customization | `createRuntime@1349`、`createGameApiHandler@1367`、`.set@1370` 補助 `createRuntime@427`、`invoke@467` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 | `1385 equal(result.response.body.requestReplayed, false)`、`1391 match(receivedSources[1].content, 正規表現)` ／ 1385–1391 | 1 合格 |

#### api-updates.test.js

[基準版の試験](../../ゲーム本体/node-server/test/api-updates.test.js)。直接import `../src/api/game-api.js`、`../src/errors.js`、`../src/http/errors.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `136:1` split update handlers ignore unrelated routes without writing |  条件・反復 144 | `146 equal(factory({model})({request,response,parsedTarget,…}), false)`、`150 equal(target.body, null)` ／ 146,150 | 1 合格 |
| `154:1` the real game handler keeps read-only routes first, leaves unknown routes unhandled, and preserves the read-only error boundary | `runtime@155`、`createGameApiHandler@156`、`invoke@157` 補助 `runtime@44`、`invoke@32` | `164 equal(worlds.status, 200)`、`178 rejects(invoke(createGameApiHandler(failedRuntime),文字列), 関数)` ／ 164–167,172–173,178 | 1 合格 |
| `183:1` representative update operations wait for their dependency before responding | `runtime@251`、`item.install@252`、`invoke@254` 補助 `runtime@44`、`invoke@32` 条件・反復 248 | `258 deepEqual(events, [])`、`264 deepEqual(events, [文字列])` ／ 258,263–264 | 1 合格 |
| `268:1` settings preserve validation order, original model text, and distinct exception boundaries | `runtime@269`、`createGameApiHandler@270`、`invoke@271` 補助 `runtime@44`、`invoke@32` 条件・反復 276 | `273 deepEqual(enabled, {handled,status,body})`、`279 rejects(request, error.status=405)`、`331 rejects(invoke(handler,文字列), error.status=500/error.code=grok_model_selection_failed)` ／ 273–275,279–280,282,285,292–293,301–306,312,320,323–325,331 | 1 合格 |
| `337:1` world updates preserve status, arguments, await, methods, and outer errors | `runtime@338`、`createGameApiHandler@339`、`invoke@340` 補助 `runtime@44`、`invoke@32` | `344 deepEqual([created.status,eligibility.status,edited.status,…], [201,200,200,…])`、`351 rejects(invoke(handler,文字列), 関数)`、`380 rejects(invoke(createGameApiHandler(generalFailure),文字列), 関数)` ／ 344–345,351–354,357,359–360,366–368,374,380 | 1 合格 |
| `385:1` save updates preserve numeric slot conversion, raw JSON classes, and route boundaries | `runtime@386`、`createGameApiHandler@387`、`invoke@389` 補助 `runtime@44`、`invoke@32` 条件・反復 396 | `390 equal(output.headers[文字列], written.body.save.saveToken)`、`407 rejects(invoke(handler,文字列), error.status=405/error.code=save_method)`、`433 rejects(invoke(createGameApiHandler(failedDelete),文字列), 関数)` ／ 390,392,399–400,403,407,409,411,413–414,421,424–427,433 | 1 合格 |
| `438:1` client diagnostics use real validation and recording before a 204 response | `runtime@439`、`createGameApiHandler@440`、`invoke@441` 補助 `runtime@44`、`invoke@32` 条件・反復 448,475 | `442 deepEqual(accepted, {handled,status,body})`、`477 rejects(invoke(createGameApiHandler(rejected),文字列), error.status=400/error.code=client_diagnostic_invalid)`、`511 equal(responseFixture.calls.some(関数), true)` ／ 442–447,452,454–455,477,479,481,483,485,493–494,498,501,508,511 | 1 合格 |

#### browser-adventure-configuration.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-adventure-configuration.test.js)。直接import `../src/domain/adventure-settings.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `adventure-settings-configuration.js`、`adventure-settings.js`、`asset-restrictions.js`、`character-profiles.js`、`item-registrations.js`、`story-flow.js`、`synopsis.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `27:1` ending settings agree across Node and browser and reject orphaned references atomically | `loadAdventureConfiguration@28`、`browser.normalizeEnding@38`、`validateAdventureEnding@38` 補助 `loadAdventureConfiguration@101` 接点 製品関数を直接呼出 条件・反復 42,48,57–58,64 | `38 deepEqual(browser.normalizeEnding(input,allowed), validateAdventureEnding(input,allowed))`、`53 throws(関数)`、`94 deepEqual(input, before)` ／ 38–39,45,53–54,56,84–86,89–90,92–94 | 1 合格 |
| `264:1` app.jsの設定読込と構造反映は実story-flow組立てで再描画される | `validStructure@275`、`renders.push@306`、`renders.push@308` 補助 `validStructure@248` | `291 fail(文字列)`、`366 deepEqual(dirty, [true,true,true])` ／ 291,325,327,342–350,354,356,361–366 | 1 合格 |
| `369:1` pure adventure configuration creates defaults without shared state or input mutation | `loadAdventureConfiguration@370`、`adventureConfiguration.createDefaultStructure@381`、`adventureConfiguration.createDefaultStructure@385` 補助 `loadAdventureConfiguration@101` | `387 deepEqual(structure, {initialBackgroundId,dayTransition,blocks,…})`、`404 doesNotMatch(adventureConfigurationSource, 正規表現)` ／ 387,399–404 | 1 合格 |
| `407:1` pure adventure configuration normalizes current structural bounds and errors | `loadAdventureConfiguration@408`、`adventureConfiguration.normalizeStructure@420`、`adventureConfiguration.normalizeStructure@443` 補助 `loadAdventureConfiguration@101`、`validStructure@248` 条件・反復 435,450,464 | `421 deepEqual(normalized, {initialBackgroundId,dayTransition,blocks,…})`、`456 throws(関数, 正規表現)`、`476 throws(関数, 正規表現)` ／ 421,433,442,456,476 | 1 合格 |
| `483:1` block ids agree across browser and server at the existing character and length boundaries | `loadAdventureConfiguration@484`、`validStructure@502`、`inputFor@505` 補助 `loadAdventureConfiguration@101`、`validStructure@248` 接点 製品関数を直接呼出 条件・反復 504,513 | `509 deepEqual(browserValue.blocks, serverValue.blocks)`、`516 throws(関数, 正規表現)`、`518 deepEqual(input, before)` ／ 509–511,516–518 | 1 合格 |
| `522:1` pure adventure configuration repairs each unavailable background from its own origin | `loadAdventureConfiguration@523`、`validStructure@524`、`adventureConfiguration.repairUnavailableStructure@536` 補助 `loadAdventureConfiguration@101`、`validStructure@248` | `535 deepEqual(adventureConfiguration.repairUnavailableStructure(input,[文字列,文字列]), {initialBackgroundId,dayTransition,blocks,…})`、`569 throws(関数, 正規表現)` ／ 535,550,559–560,567–569 | 1 合格 |
| `575:1` pure adventure configuration normalizes sparse character parameters and repairs departed participants | `loadAdventureConfiguration@576`、`validStructure@587`、`adventureConfiguration.normalizeStructure@589` 補助 `loadAdventureConfiguration@101`、`validStructure@248` | `594 deepEqual(normalized.parameters, [{…,characterInitialValues}])`、`606 throws(関数, 正規表現)`、`611 throws(関数, 正規表現)` ／ 594,598,605–606,611 | 1 合格 |
| `618:1` browser parameter definitions keep the shared ID and block-start limit contract | `loadAdventureConfiguration@619`、`adventureConfiguration.normalizeStructure@630`、`validStructure@631` 補助 `loadAdventureConfiguration@101`、`validStructure@248` 条件・反復 637 | `636 equal(normalize(…(…)).parameters[0].id, 文字列.repeat(64))`、`638 throws(関数, 正規表現)`、`640 throws(関数, 正規表現)` ／ 636,638,640 | 1 合格 |
| `647:1` app adapters delegate defaults, validation, and repair to the pure configuration module | `createFixture@648`、`functions.createDefaultAdventureConfiguration@649`、`functions.normalizeAdventureConfigurationStructure@663` 補助 `createFixture@107`、`validStructure@248` 接点 ファイルI/O | `649 deepEqual(functions.createDefaultAdventureConfiguration(), {initialBackgroundId,dayTransition,blocks,…})`、`669 deepEqual(functions.repairUnavailableAdventureConfigurationStructure(unavailableConfiguration(),{disabledBackgroundIds,disabledPortraits}), {initialBackgroundId,dayTransition,blocks,…})` ／ 649,661–662,669 | 1 合格 |
| `689:1` repair load writes an explicit available draft for unavailable initial and day backgrounds | `createFixture@690`、`functions.applyAdventureConfiguration@694` 補助 `createFixture@107` 接点 ファイルI/O | `696 deepEqual(loaded, original)`、`698 deepEqual(state.adventureConfiguration, {initialBackgroundId,dayTransition,blocks,…})` ／ 696–698 | 1 合格 |
| `713:1` repair load fails before changing the setup draft when no background remains available | `createFixture@714`、`functions.applyAdventureConfiguration@719` 補助 `createFixture@107` 接点 ファイルI/O | `718 throws(関数, 正規表現)`、`722 deepEqual(state, before)` ／ 718,722 | 1 合格 |
| `725:1` explicit repair replaces only unavailable fixed ending stages with the repaired start stage | `createFixture@726`、`functions.applyAdventureConfiguration@737`、`functions.applyAdventureConfiguration@739` 補助 `createFixture@107` 接点 ファイルI/O | `737 throws(関数, 正規表現)`、`743 deepEqual(loaded, before)` ／ 737–740,742–743 | 1 合格 |
| `746:1` loading a narrowed roster synchronizes setup selection and its start snapshot | `createFixture@747`、`functions.applyAdventureConfiguration@766`、`functions.initializeStartedStoryState@776` 補助 `createFixture@107` 接点 ファイルI/O | `768 deepEqual(state.story.allowedCharacterIds, [文字列])`、`785 deepEqual(….configurationSnapshot.configuration.parameters[0].characterInitialValues, {primary})` ／ 768–769,771–774,777–780,783–785 | 1 合格 |
| `791:1` settings save and repair load filter secret knowledge to allowed available characters | `createFixture@792`、`validStructure@795`、`functions.applyAdventureConfiguration@804` 補助 `createFixture@107`、`validStructure@248` 接点 ファイルI/O | `797 deepEqual(draft.secretProfile, [{id,text,knownCharacterIds}])`、`806 deepEqual(loaded.secretProfile[0].knownCharacterIds, [文字列,文字列])` ／ 797,805–806 | 1 合格 |
| `809:1` setup roster removal prunes parameter overrides before a character can return | `createFixture@810`、`validStructure@814`、`functions.applyStorySetupRoster@826` 補助 `createFixture@107`、`validStructure@248` 接点 ファイルI/O | `827 equal(state.dirty, false)`、`844 deepEqual(….configurationSnapshot.configuration.parameters[0].characterInitialValues, {primary})` ／ 827–828,830–834,838–840,844 | 1 合格 |
| `850:1` setup roster removal rejects an ending reference and restores the visible selection | `createFixture@851`、`validStructure@857`、`functions.applyStorySetupRoster@862` 補助 `createFixture@107`、`validStructure@248` 接点 ファイルI/O | `863 deepEqual(state, before)`、`867 match(rosterView.status, 正規表現)` ／ 863–867 | 1 合格 |

#### browser-adventure-settings.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-adventure-settings.test.js)。直接import `../src/api/game-api.js`、`../src/bootstrap/cli.js`、`../src/domain/adventure-settings.js`、`../src/http/server.js`、`../src/services/adventure-settings-store.js`、`../test-support/app-dialog-fixture.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `adventure-settings-configuration.js`、`adventure-settings.js`、`collapsible-sections.js`、`story-flow.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `223:1` ending editor adds collision-free IDs without randomUUID and persists the applied configuration | `createCleanupScope@224`、`createCharacterRuntimeFixture@228`、`bootstrapOwnedRuntime@230` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 実ランタイム生成・製品関数を直接呼出・ファイルI/O・模擬ダイアログ環境・VM 条件・反復 266,269,289,294 | `257 deepEqual(app.getDraft(), saved)`、`298 deepEqual(app.getDraft(), committed)` ／ 257,260–265,267–268,270–271,276,287,293,295–296,298 | 1 合格 |
| `301:1` retired characters are repaired in the real ending editor before a v6 setting can be applied and saved | `createCleanupScope@302`、`bootstrapOwnedRuntime@312`、`createCharacterRuntimeFixture@319` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`bootstrapOwnedRuntime@test-support/isolated-resources.js:77` 接点 実ランタイム生成・製品関数を直接呼出・ファイルI/O・HTTP呼出・待受・模擬ダイアログ環境・VM 条件・反復 415–416,476,543,549,555,567,570,573,578 | `326 ok(fixed)`、`485 throws(関数, 正規表現)`、`610 equal(JSON.parse(…(…).init.body).expectedRevision, 2)` ／ 326,348–351,425–426,455–456,463,479–480,485,488–497,499,502,504–506,508,510–512,517,521–522,524–525,533,536–539,550,553–554,556,561–565,574–577,579,583–590,592–593,595–597,599–601,603,605,607–610 | 1 合格 |
| `613:1` ending editor applies only ending, preserves rejected input and cancels without changing the draft | `fixture@614`、`app.setDraft@617`、`app.controller.beginSetup@618` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 630 | `625 equal(loopWrap.children[0].textContent, 文字列)`、`661 equal(app.elements.endingSummary.textContent, 文字列)` ／ 625–626,628–629,631,634,638–641,645–651,655–656,660–661 | 1 合格 |
| `664:1` ending presentation editing keeps missing text implicit, isolates branch order, and cancels pending background changes | `fixture@671`、`app.setDraft@672`、`input.listeners.get(文字列)@677` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O | `679 equal(find(文字列,文字列).value, text)`、`696 deepEqual(app.getDraft(), saved)` ／ 679–681,683,688,692,696 | 1 合格 |
| `701:5` child discard after changed [collection] rejects old approval and permits a new [entry] confirmation | `fixture@704`、`app.controller.beginSetup@705`、`app.controller.open@705` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 699–700 条件・反復 734 | `713 equal(app.dialogs.elements.dialog.open, true)`、`734 equal(prevented, 3)` ／ 713,715–718,720,722–725,728–734 | 6 合格 5ef69b05b870, ee0ddb478426, 1cbb248ec566, fa8330148941, 6d860b5e245f, 3c30bb645900 |
| `739:1` outside-dialog adventure confirmations preserve setup and reject changed draft or a new setup | `fixture@741`、`app.controller.beginSetup@741`、`app.setDraft@742` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 740,746–747 | `744 equal(app.dialogs.elements.dialog.open, true)`、`750 equal(app.requests.some(関数), false)` ／ 744–745,749–750 | 1 合格 |
| `798:1` the expanded block editor's generated name and description are covered by the Tab outline | `fixture@799`、`app.controller.open@800`、`click@801` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O | `802 equal(blockBody(app).hidden, true)`、`823 match(tabRule[2], 正規表現)` ／ 802,804,807–809,811–812,815–817,820–821,823 | 1 合格 |
| `826:1` block uses an independent 40px disclosure button while parameters keep details | `fixture@827`、`app.controller.open@828`、`click@829` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 842 | `830 equal(blockElement(app).tagName, 文字列)`、`848 match(dialogsSource, 正規表現)` ／ 830–832,837–838,841,846–848 | 1 合格 |
| `851:1` block batch disclosure is visible only in its child view and changes no draft | `fixture@852`、`app.setDraft@855`、`app.controller.open@856` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O | `857 equal(app.elements.toggleAllBlocks.hidden, true)`、`886 equal(app.elements.toggleAllBlocks.hidden, true)` ／ 857,859–862,864–866,868–870,872–873,875–879,881,883,886 | 1 合格 |
| `889:1` block disclosure follows its ID through reorder, redraw, add and remove | `fixture@890`、`app.setDraft@893`、`app.controller.open@894` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O | `897 equal(blockBody(app,0).hidden, false)`、`915 deepEqual(app.getDraft(), draft)` ／ 897–899,901–905,907,910,912–915 | 1 合格 |
| `918:1` each block background master synchronizes only its own choices and preserves stable order | `fixture@919`、`app.setDraft@923`、`app.controller.open@924` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O | `928 equal(firstMaster.indeterminate, true)`、`958 deepEqual(….getDraft().blocks.map(関数), [[文字列,文字列],[文字列]])` ／ 928–930,933–938,940–944,948–949,952–954,956,958 | 1 合格 |
| `962:1` block counters, validation focus and separated actions use the card body | `fixture@963`、`app.controller.open@964`、`click@965` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O | `966 equal(blockCounter(app,文字列).textContent, 文字列)`、`984 equal(….getDraft().blocks[0].description, 文字列)` ／ 966–968,971–973,976,979–981,984 | 1 合格 |
| `1078:1` setup catalog remains first while the old world card is absent from setup and the editor | 登録引数 1078–1128 | `1084 ok(catalogStart>=0&&catalogStart<rosterStart, 文字列)`、`1127 match(controllerWiring, 正規表現)` ／ 1084–1085,1092–1093,1095–1099,1101–1117,1122–1127 | 1 合格 |
| `1130:1` adventure parent exposes four committed summaries and child actions sit outside the scrolling body |  条件・反復 1134 | `1133 equal(parent.match(正規表現)??[].length, 4)`、`1142 match(dialogsSource, 正規表現)` ／ 1133–1142 | 1 合格 |
| `1145:1` new setup hides retry until a failed catalog retrieval, then restores editing and retries | `fixture@1148`、`setting@1153`、`setting@1156` 補助 `fixture@111`、`setting@106` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1151–1152,1155,1164 | `1161 equal(app.elements.catalogDetails.open, false)`、`1209 deepEqual(….focus.filter(関数).map(関数), [true,false,true,…])` ／ 1161–1163,1168,1170,1172,1175–1180,1182,1186–1188,1192–1197,1204–1209 | 1 合格 |
| `1215:1` catalog name visibility correction is requested only for the active, enabled catalog input | `fixture@1217`、`app.controller.beginSetup@1218`、`app.controller.leaveSetup@1232` 補助 `fixture@111`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1221 equal(revealCalls, 0)`、`1234 equal(revealCalls, 1)` ／ 1221,1225,1229,1234 | 1 合格 |
| `1237:1` catalog updates discard stale POST, PUT, PATCH, and DELETE completions after setup restart | `setting@1240` 補助 `setting@106`、`fixture@111` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1031 equal(….requests.at(-1).init.method, method)`、`1075 equal(….elements.select.children[1].textContent, 文字列)` ／ 委譲 test/browser-adventure-settings.test.js:1031–1034,1038,1044,1049,1054,1063–1067,1073–1075 | 1 合格 |
| `1271:1` catalog failure preserves the setup and a stale completion cannot replace a newer setup | `fixture@1275`、`app.controller.beginSetup@1276`、`app.controller.leaveSetup@1277` 補助 `fixture@111`、`setting@106` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1283 equal(second, true)`、`1299 equal(failed.elements.dialog.open, true)` ／ 1283,1288–1289,1295–1297,1299 | 1 合格 |
| `1302:1` adventure settings requires explicit load and keeps standard read-only | `fixture@1303`、`app.controller.open@1304`、`click@1309` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1305 equal(app.elements.select.children.length, 2)`、`1312 doesNotMatch(source, 正規表現)` ／ 1305–1308,1310–1312 | 1 合格 |
| `1315:1` adventure settings switches the connected top-level dialog heading for every view | `fixture@1322`、`app.controller.open@1323`、`click@1326` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1316 match(indexSource, 正規表現)`、`1337 equal(app.elements.dialogHeading.textContent, 文字列)` ／ 1316,1320–1321,1324,1327,1329,1332,1335,1337 | 1 合格 |
| `1340:1` adventure child close button names its discard scope and restores the parent name | `fixture@1348`、`app.controller.open@1349`、`app.elements.close.getAttribute@1350` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1376 | `1341 match(indexSource, 正規表現)`、`1387 equal(app.elements.close.getAttribute(文字列), 文字列)` ／ 1341–1345,1350,1378,1381–1382,1386–1387 | 1 合格 |
| `1392:1` adventure settings uses dialog input for mutations and invalidates a stale overwrite source | `fixture@1393`、`app.controller.open@1394`、`click@1397` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1403,1407 | `1414 equal(app.requests.at(-1).url, 文字列)`、`1425 match(app.elements.status.textContent, 正規表現)` ／ 1414,1424–1425 | 1 合格 |
| `1428:1` a conflict refresh failure keeps the draft retriable without re-enabling overwrite | `setting@1432`、`fixture@1435`、`setting@1450` 補助 `setting@106`、`fixture@111` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1439–1440,1443,1455 | `1476 equal(getCalls, 2)`、`1522 equal(app.elements.overwrite.disabled, false)` ／ 1476–1485,1491,1493,1495,1497,1502–1503,1505,1510,1512,1516–1518,1520,1522 | 1 合格 |
| `1525:1` world catalog invalidation keeps stale settings blocked across setup reentry until a refreshed repair load | `setting@1534`、`setting@1535`、`setting@1541` 補助 `setting@106`、`fixture@111` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1556,1559,1565 | `1580 equal(app.controller.handleWorldCatalogChanged(), false)`、`1620 equal(….applied.at(-1).options.repairUnavailable, true)` ／ 1580–1582,1584–1585,1592,1596–1597,1602,1604,1606,1611–1615,1619–1620 | 1 合格 |
| `1624:1` world catalog invalidation waits behind an in-flight catalog request | `setting@1631`、`setting@1632`、`fixture@1638` 補助 `setting@106`、`fixture@111` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1647 equal(app.elements.load.disabled, true)`、`1665 equal(app.elements.refresh.hidden, false)` ／ 1647,1652,1654,1661–1663,1665 | 1 合格 |
| `1668:1` a stale conflict recovery network failure cannot change the newer setup retry state | `fixture@1673`、`setting@1679`、`app.controller.beginSetup@1691` 補助 `fixture@111`、`setting@106` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1676,1682 | `1699 equal(getCalls, 2)`、`1717 equal(app.elements.refresh.hidden, true)` ／ 1699,1703–1704,1708–1710,1716–1717 | 1 合格 |
| `1720:1` adventure settings exposes count, unavailable repair load, and close focus | `setting@1721`、`fixture@1724`、`setting@1725` 補助 `setting@106`、`fixture@111` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1731 match(app.elements.count.textContent, 正規表現)`、`1736 equal(app.focus.at(-1)[0], close)` ／ 1731–1732,1734,1736 | 1 合格 |
| `1740:1` each child applies immediately and committed values survive parent close and later cancels | `fixture@1741`、`app.controller.open@1742`、`click@1744` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1768,1776,1778–1780 | `1748 equal(app.elements.parent.hidden, false)`、`1790 equal(blockLabel(app).value, 文字列)` ／ 1748–1754,1759–1760,1765–1767,1773,1775,1782–1783,1787,1790 | 1 合格 |
| `1793:1` cancel, close and Escape preserve inputs on rejected confirmation and discard only uncommitted inputs | `fixture@1797`、`app.controller.open@1798`、`click@1799` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1794–1795,1801–1803 | `1808 equal(messages.length, 1)`、`1822 equal(app.elements.parent.hidden, false)` ／ 1808–1813,1816–1817,1819,1822 | 1 合格 |
| `1827:1` invalid start, block, common and individual parameter input stays local until corrected | `fixture@1829`、`app.controller.open@1830`、`click@1835` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1828,1834,1837,1848,1850,1859–1861 | `1847 equal(input.value, target===文字列?分岐)`、`1866 equal(app.applied.length, 1)` ／ 1847,1849–1850,1854–1860,1865–1866 | 1 合格 |
| `1870:1` block whitespace and normalized line endings never create a pending change | `fixture@1872`、`confirmations.push@1872`、`app.setDraft@1873` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1877 | `1878 equal(app.elements.applyEditor.disabled, false)`、`1891 deepEqual(confirmations, [])` ／ 1878,1880–1882,1884–1885,1887,1891 | 1 合格 |
| `1894:1` structural duplicate names focus the second offending input and expand its details | `fixture@1896`、`app.controller.open@1896`、`click@1897` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1895,1898,1905 | `1904 equal(second.checkValidity(), true)`、`1917 equal(app.applied.length, 1)` ／ 1904,1907,1911–1915,1917 | 1 合格 |
| `1921:1` adventure settings disables new saves at the ten-setting limit | `setting@1922`、`fixture@1925`、`setting@1925` 補助 `setting@106`、`fixture@111` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1927 equal(app.elements.saveAs.disabled, true)`、`1928 match(app.elements.count.textContent, 正規表現)` ／ 1927–1928 | 1 合格 |
| `1932:1` new and overwrite catalog requests contain committed item values and exclude cancelled inputs | `setting@1934`、`fixture@1935`、`setting@1940` 補助 `setting@106`、`fixture@111` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1947 | `1960 equal(request.init.method, action===文字列?分岐)`、`1966 equal(blockLabel(app).value, action+文字列)` ／ 1960–1964,1966 | 1 合格 |
| `1971:1` adventure settings confirms untracked draft replacement and keeps it on cancel | `fixture@1973`、`confirmations.push@1974`、`app.controller.open@1976` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1981 equal(app.applied.length, 0)`、`1983 match(confirmations[0], 正規表現)` ／ 1981–1983 | 1 合格 |
| `1986:1` adventure settings confirms before discarding setup-session important memories | `createTransientStateDetector@1998`、`fixture@2012`、`app.controller.open@2014` 補助 `createTransientStateDetector@39`、`fixture@111` 接点 模擬ダイアログ環境・VM・ファイルI/O | `2018 equal(app.applied.length, 0)`、`2021 match(appSource, 正規表現)` ／ 2018–2021 | 1 合格 |
| `2028:1` repair load does not retain a source until the repaired draft is saved | `setting@2029`、`fixture@2033`、`setting@2034` 補助 `setting@106`、`fixture@111` 接点 模擬ダイアログ環境・VM・ファイルI/O | `2041 equal(app.controller.getSnapshotSource(), null)` ／ 2041 | 1 合格 |
| `2044:1` an all-unavailable repair leaves the current draft unchanged | `setting@2045`、`fixture@2048`、`setting@2049` 補助 `setting@106`、`fixture@111` 接点 模擬ダイアログ環境・VM・ファイルI/O | `2057 deepEqual(app.getDraft(), before)`、`2059 match(app.elements.status.textContent, 正規表現)` ／ 2057–2059 | 1 合格 |
| `2062:1` block editor keeps edits isolated until explicit apply and enforces its bounds | `fixture@2063`、`app.controller.open@2064`、`click@2065` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 2074 | `2066 equal(app.getDraft().blocks.length, 1)`、`2075 equal(app.elements.addBlock.disabled, true)` ／ 2066,2068–2069,2071–2072,2075 | 1 合格 |
| `2079:1` item apply uses latest unrelated values and stale setup operations cannot commit | `fixture@2080`、`app.controller.open@2081`、`click@2082` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O | `2086 equal(app.getDraft().initialBackgroundId, park)`、`2098 deepEqual(app.getDraft(), before)` ／ 2086–2088,2094–2095,2098 | 1 合格 |
| `2101:1` each item boundary merges into newer unrelated structure instead of its entry copy | `fixture@2104`、`app.setDraft@2105`、`app.controller.open@2106` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 2103,2108–2110,2112–2114,2120–2122 | `2119 equal(app.applied.at(-1).item, view)`、`2123 deepEqual(result.playerProfile, newer.playerProfile)` ／ 2119–2123 | 1 合格 |
| `2127:1` busy, interaction lock, changed roster or background set and closed views cannot apply | `fixture@2133`、`app.controller.open@2134`、`click@2135` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 2128,2137–2141,2145 | `2143 deepEqual(app.getDraft(), before)`、`2149 equal(app.controller.isCatalogBusy(), false)` ／ 2143–2144,2146,2149 | 1 合格 |
| `2154:1` block editor clears its pending state when registered inputs return to the start draft | `fixture@2155`、`app.controller.open@2156`、`click@2157` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O | `2164 equal(app.elements.editorChanged.textContent, 文字列)`、`2187 equal(app.applied.length, 0)` ／ 2164–2165,2168–2169,2173,2176,2180,2183–2184,2187 | 1 合格 |
| `2190:1` block editor restores its clean state after reselecting a first or middle preferred background | `fixture@2205`、`app.setDraft@2206`、`app.controller.open@2207` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 2204 | `2213 equal(app.elements.applyEditor.disabled, false)`、`2220 equal(app.applied.length, 0)` ／ 2213,2217–2218,2220 | 1 合格 |
| `2224:1` parameter editor keeps sparse values isolated, restores clean state, and opens only new definitions | `fixture@2235`、`app.setDraft@2238`、`app.controller.open@2239` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 2267 | `2242 equal(first.open, false)`、`2268 equal(app.elements.addParameter.disabled, true)` ／ 2242–2243,2248,2251,2257,2259,2264–2265,2268 | 1 合格 |
| `2271:1` parameter editor refreshes inherited values without changing explicit overrides | `fixture@2282`、`app.setDraft@2285`、`app.controller.open@2286` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O | `2297 equal(inheritedInput.value, 文字列)`、`2300 deepEqual(app.getDraft().parameters[0], {…,defaultInitialValue})` ／ 2297–2298,2300 | 1 合格 |
| `2306:1` parameter editor preserves explicit values while common values are typed | `fixture@2318`、`app.setDraft@2321`、`app.controller.open@2325` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 2337 | `2346 equal(typedEditor.inherited.value, pasted)`、`2354 deepEqual(….app.getDraft().parameters[0], ….app.getDraft().parameters[0])` ／ 2346–2347,2354 | 1 合格 |
| `2362:1` parameter editor retains same-valued explicit input until apply normalization | `fixture@2373`、`app.setDraft@2376`、`app.controller.open@2377` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O | `2388 equal(….children[1].children[1].value, 文字列)`、`2414 equal(….children[2].children[1].value, 文字列)` ／ 2388–2389,2391,2402,2406,2412–2414 | 1 合格 |
| `2417:1` parameter editor applies all-common reset explicitly and retains uncommitted values on cancel or validation failure | `fixture@2429`、`app.setDraft@2432`、`app.controller.open@2433` 補助 `fixture@111`、`click@221` 接点 模擬ダイアログ環境・VM・ファイルI/O | `2442 equal(….children[1].children[1].value, 文字列)`、`2470 equal(inherited.value, 文字列)` ／ 2442–2443,2445,2456,2466,2468–2470 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `assertStaleMutationIsDiscarded@1000` | `1031 equal(….requests.at(-1).init.method, method)`、`1075 equal(….elements.select.children[1].textContent, 文字列)` | 1031–1034,1038,1044,1049,1054,1063–1067,1073–1075 |

#### browser-character-profiles.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-character-profiles.test.js)。直接import `../test-support/app-dialog-fixture.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `character-profiles.js`、`item-registrations.js`、`latest-turn.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `156:1` actual app profile wiring applies one copied field atomically and preserves every unrelated state | `appFixture@157`、`f.elements.openCharacterProfilesButton.dispatch@158`、`f.input@160` 補助 `appFixture@48`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `159 equal(f.elements.applyCharacterProfilesButton.disabled, true)`、`170 deepEqual({…,characterProfiles,dirty}, before)` ／ 159,163,165,167,169–170 ／ 委譲 test/browser-character-profiles.test.js:113–114 | 1 合格 |
| `173:1` empty copying and selected reset keep the other field and other people | `controllerFixture@174`、`f.controller.open@175`、`f.input@176` 補助 `controllerFixture@11`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `178 deepEqual(source, before)`、`190 deepEqual(source, before)` ／ 178,180–182,186,188–190 | 1 合格 |
| `193:1` one invalid person prevents all changes and processing locks retain the draft | `controllerFixture@194`、`f.controller.open@194`、`f.input@195` 補助 `controllerFixture@11`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `198 deepEqual(f.getProfiles(), before)`、`208 equal(f.applied.length, 0)` ／ 198–201,204,206–208 | 1 合格 |
| `211:1` cancel, Escape and a failed confirmation retain inputs unless discard is confirmed | `controllerFixture@212`、`f.controller.open@212`、`f.input@214` 補助 `controllerFixture@11`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `213 equal(f.parent.closes, 1)`、`232 equal(f.applied.length, 0)` ／ 213,216–219,221–225,229–232 | 1 合格 |
| `236:3` actual app [target] profile edits apply only to that draft | `appFixture@237`、`f.controller.open@237`、`f.input@238` 補助 `appFixture@48`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 235 | `240 equal(….getDraft().characterProfiles.aa.description, 文字列)`、`241 equal(f.invalidations(), 0)` ／ 240–241 ／ 委譲 test/browser-character-profiles.test.js:113–114 | 2 合格 7fa9b59355a4, 91d4ea009bfc |
| `245:1` normalized no-change and selected empty reset stay disabled without a discard confirmation | `controllerFixture@246`、`f.controller.open@247`、`f.input@248` 補助 `controllerFixture@11`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `249 equal(f.elements.applyButton.disabled, true)`、`261 deepEqual(source, before)` ／ 249–250,252–255,257–258,260–261 | 1 合格 |
| `264:1` history bulk copy keeps each current occupation and does not apply to a future person | `controllerFixture@265`、`f.controller.open@266`、`f.input@267` 補助 `controllerFixture@11`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `269 equal(f.elements.pastExperience.value, 文字列)`、`282 deepEqual(source, before)` ／ 269–270,272,274–275,277,280–282 | 1 合格 |
| `286:3` story [phase] settings entry and actual profile controller update current values only | `appFixture@287`、`f.elements.menuSettingsButton.dispatch@290`、`f.elements.settingsCustomizationButton.dispatch@292` 補助 `appFixture@48`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 285 | `288 equal(f.storyApp.isDraft(), false)`、`309 equal(f.elements.customizationDialog.open, true)` ／ 288–289,291,293,295,298,300,302–306,308–309 ／ 委譲 test/browser-character-profiles.test.js:113–114 | 2 合格 66210308e2bd, 596aaa6d01ac |
| `313:5` story [phase] real [lock] lock rejects parent/profile entry and pending profile apply | `appFixture@314`、`f.storyApp.setBusy@316`、`f.storyApp.setBusy@317` 補助 `appFixture@48`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 285,312 条件・反復 316 | `321 equal(f.storyApp.isLocked(), true)`、`344 equal(f.elements.characterProfilesDialog.open, true)` ／ 321–324,327–329,337,339–344 ／ 委譲 test/browser-character-profiles.test.js:113–114 | 4 合格 70250ae77991, 4148b3268e0a, c28f86322505, 6a9ded4927d9 |
| `350:3` story [phase] real app busy refresh keeps the normal settings menu unavailable | `appFixture@351` 補助 `appFixture@48`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 349 | `352 equal(f.elements.moreButton.disabled, true)`、`357 deepEqual(f.state, before)` ／ 352–357 ／ 委譲 test/browser-character-profiles.test.js:113–114 | 2 合格 0836c37e6dd0, 0b935e8b6392 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `notifyStartCustomizationChanged@113` | `113 fail(文字列)` | 113 |
| `setCustomizationDraft@114` | `114 fail(文字列)` | 114 |

#### browser-character-sessions.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-character-sessions.test.js)。。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `96:1` character sessions exclusively retain each character visual and scoped memories | `createFixture@97`、`fixture.controller.get@98`、`fixture.controller.setImportantMemories@101` 補助 `createFixture@61`、`createMemoryScopes@21` | `110 equal(fixture.controller.getControlTargetId(), 文字列)`、`137 equal(fixture.controller.restorePrimaryLegacyState, undefined)` ／ 110–111,114–115,119,126,130,134–137 | 1 合格 |
| `140:1` serialized character state restores without a separate primary alias | `createFixture@141`、`fixture.controller.get@142`、`fixture.controller.setImportantMemories@145` 補助 `createFixture@61`、`createMemoryScopes@21` | `156 equal(restored.outfit, 文字列)`、`173 equal(fixture.controller.getCharacterRelationship(文字列,文字列), 文字列)` ／ 156–158,161–162,169–173 | 1 合格 |
| `179:1` setup world changes move every character scope atomically and never revive an older target scope | `createFixture@180`、`fixture.controller.get@183`、`fixture.controller.get@184` 補助 `createFixture@61`、`createMemoryScopes@21` | `216 notEqual(movedFirst, first)`、`264 deepEqual(returned.characterRelationshipScopes, {…})` ／ 216–219,223,226,229,233,236,257,261,264 | 1 合格 |
| `269:1` setup world scope move commits nothing when any character cannot be normalized | `characterSessions.createController@290`、`createMemoryScopes@297`、`normalizeMemories@302` 補助 `createMemoryScopes@21`、`normalizeMemories@44` 条件・反復 299 | `317 throws(関数, 正規表現)`、`325 deepEqual(sessions, original)` ／ 317,324–325 | 1 合格 |
| `328:1` real memory state keeps sequential updates with one source read per owner and normalizes every stored scope | `modules.importantMemoryState.createState@338`、`characterSessions.createController@347`、`memoryState.applyUpdates@375` | `391 equal(result.added, 3)`、`408 deepEqual(controller.getImportantMemories(b).map(関数), [])` ／ 391–393,398,404,408 | 1 合格 |

#### browser-chat-customization-settings.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-chat-customization-settings.test.js)。直接import `../test-support/app-dialog-fixture.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `asset-restriction-flow.js`、`asset-restrictions.js`、`character-profiles.js`、`character-settings.js`、`character-visuals.js`、`chat-customization-draft.js`、`chat-customization-settings.js`、`customization-start-visual-editor.js`、`important-memories.js`、`important-memory-state.js`、`item-registrations.js`、`synopsis.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `83:1` real app character lookup and cards separate runtime and start draft values | `.runInNewContext@85`、`api.renderCharacterChoices@135`、`api.renderCharacterChoices@143` | `118 ok(baseStart>=0&&baseEnd>baseStart)`、`177 deepEqual(state.config.characters, registered)` ／ 118–120,136–141,144–150,155,171,177 | 1 合格 |
| `180:1` real character form commits refresh start cards and isolate saved edits | `loadModules@181`、`vm.runInNewContext@186`、`readFileSync@186` 補助 `loadModules@63`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・ファイルI/O・模擬ダイアログ環境 条件・反復 185,212 | `222 ok(start>=0&&end>start, startText)`、`357 equal(state.latestTurn.editable, false)` ／ 222,271–274,283,290–291,297–299,304–306,309,311–312,314–315,328,330,335,346–349,354–357 | 1 合格 |
| `372:1` draft validation matches F1 character and world-event rejection boundaries | `loadModules@373`、`modules.chatCustomizationDraft.createInitial@374` 補助 `loadModules@63`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 392 | `379 equal(availabilityFor(modules,invalidName).usable, false)`、`411 equal(availabilityFor(modules,valid).usable, true)` ／ 379,383,390,400,411 | 1 合格 |
| `414:1` start and saved-edit drafts validate secret text in normalized UTF-16 units only | `loadModules@415`、`modules.chatCustomizationDraft.createInitial@416` 補助 `loadModules@63`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 419 | `426 equal(JSON.stringify(draft), JSON.stringify(before))`、`437 equal(check(文字列).usable, true)` ／ 426,430–435,437 | 1 合格 |
| `441:1` initial chat customization draft owns all characters and maps both memory tracks to the final world | `loadModules@442`、`modules.chatCustomizationDraft.createInitial@443` 補助 `loadModules@63`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `446 deepEqual(Object.keys(draft.characterVisuals), [文字列,文字列])`、`457 equal(….aa.memoryScopes[文字列][0].text, 文字列)` ／ 446–447,454–457 | 1 合格 |
| `460:1` runtime projection owns every character and is a pure v1 snapshot of the fixed world | `loadModules@461`、`modules.assetRestrictions.normalize@480`、`modules.chatCustomizationDraft.createFromRuntime@485` 補助 `loadModules@63`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `488 equal(JSON.stringify(inputs), JSON.stringify(before))`、`509 equal(….aa.memoryScopes[文字列][0].text, 文字列)` ／ 488–501,508–509 | 1 合格 |
| `512:1` unavailable references stay visible until an explicit repair removes or initializes them | `loadModules@513`、`modules.chatCustomizationDraft.createInitial@514`、`modules.chatCustomizationDraft.initializeCharacter@533` 補助 `loadModules@63`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `528 equal(availability.usable, false)`、`535 equal(modules.chatCustomizationDraft.getAvailability(draft,{config,defaultWorldId,hasWorld}).usable, true)` ／ 528–531,534–535 | 1 合格 |
| `540:1` editing available fields preserves unavailable references and missing memory entries | `loadModules@541`、`modules.chatCustomizationDraft.createInitial@542`、`modules.assetRestrictions.normalize@565` 補助 `loadModules@63`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `568 equal(merged.playerRelationships.aa, 文字列)`、`584 deepEqual([SpreadElement], [])` ／ 568–578,583–584 | 1 合格 |
| `587:1` editing one restriction preserves the other array including unknown references and order | `loadModules@588`、`modules.chatCustomizationDraft.createInitial@589` 補助 `loadModules@63`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `603 deepEqual(clone(backgroundEdit.assetRestrictions.disabledPortraits), draft.assetRestrictions.disabledPortraits)`、`609 deepEqual(clone(portraitEdit.assetRestrictions.disabledPortraits), [draft.assetRestrictions.disabledPortraits[0]])` ／ 603–604,608–609 | 1 合格 |
| `612:1` world selection exposes a changed default until the user explicitly repairs it | `loadModules@613`、`modules.chatCustomizationDraft.createInitial@614` 補助 `loadModules@63`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `621 equal(availability.usable, false)`、`641 equal(modules.chatCustomizationDraft.getAvailability(repairedToWorld,{config,defaultWorldId,hasWorld}).usable, true)` ／ 621–622,627–630,633,636,641 | 1 合格 |
| `646:1` empty edited content is unavailable before save or start | `loadModules@647`、`modules.chatCustomizationDraft.createInitial@648` 補助 `loadModules@63`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `664 equal(result.usable, false)`、`665 deepEqual(new Set, new Set)` ／ 664–665 | 1 合格 |
| `731:1` restricted visual preparation isolates background and portrait with guarded commits | `loadVisualController@732`、`loadVisualController@753` 補助 `loadVisualController@670` | `735 deepEqual(loadedSources, [文字列])`、`758 deepEqual(failures.audioCalls, [])` ／ 735–737,739–740,742–745,748–752,754–758 | 1 合格 |
| `761:1` portrait restriction flow uses the actually loaded default without touching background or audio | `loadVisualController@768`、`visual.modules.assetRestrictions.normalize@769`、`.runInNewContext@788` 補助 `loadVisualController@670` 条件・反復 762,764,808,812 | `804 ok(visual.loadedSources.some(関数))`、`828 equal(notified, 0)` ／ 804–807,809–811,813–816,818–820,822–828 | 1 合格 |
| `833:1` draft visual preparation rejects the exact disabled request without runtime fallback | `loadVisualController@834`、`modules.assetRestrictions.normalize@835`、`modules.assetRestrictions.normalize@844` 補助 `loadVisualController@670` | `836 equal(controller.prepareVisualsForDraft([{targetKey,characterId,next,…}],blocked), null)`、`847 equal(prepared[0].expression, normal)` ／ 836,845–847 | 1 合格 |
| `850:1` visual display exceptions restore the previous DOM state and return false | `loadVisualController@851`、`controller.applyPreparedVisual@856` 補助 `loadVisualController@670` | `856 equal(controller.applyPreparedVisual(prepared[0],true), false)`、`862 ok(modules.characterVisuals)` ／ 856–862 | 1 合格 |
| `937:1` saved catalog confirmation waits and rejects draft, selection, revision and setup lifetime changes | `controllerFixture@939`、`app.controller.beginSetup@939`、`….elements.load.listeners.get(文字列)@940` 補助 `controllerFixture@865`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 938,943–946 | `942 equal(app.dialogs.elements.dialog.open, true)`、`949 equal(app.requests.some(関数), false)` ／ 942,948–949 | 1 合格 |
| `953:1` runtime overwrite sends its captured ID and revision only once after approval | `controllerFixture@954`、`app.controller.beginRuntime@954`、`….elements.overwrite.listeners.get(文字列)@955` 補助 `controllerFixture@865`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM | `958 equal(app.requests.filter(関数).length, 0)`、`963 equal(JSON.parse(…[…].init.body).expectedRevision, 4)` ／ 958,962–963 | 1 合格 |
| `966:1` actual app parent waits for the real saved editor's cancelEdit and rejects a newer parent lifetime | `controllerFixture@968`、`app.controller.beginRuntime@968`、`app.setEditDraft@969` 補助 `controllerFixture@865`、`loadModules@63` 接点 VM・ファイルI/O・模擬ダイアログ環境 条件・反復 967,985 | `984 equal(closed, 0)`、`987 equal(returned, changedParent?分岐)` ／ 984,987 | 1 合格 |
| `1185:1` catalog selection is inert, explicit load owns overwrite, and mutations carry the current revision | `controllerFixture@1186`、`app.controller.beginSetup@1187`、`….elements.load.listeners.get(文字列)@1192` 補助 `controllerFixture@865`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1188 equal(app.getDraft().marker, initial)`、`1199 equal(app.elements.status.textContent, 文字列)` ／ 1188,1191,1193,1197–1199 | 1 合格 |
| `1202:1` standard setting is loadable only before start and never exposes mutation operations | `controllerFixture@1224`、`setup.controller.beginSetup@1234`、`setup.getDraft@1244` 補助 `controllerFixture@865`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1235 equal(setup.elements.select.value, standard)`、`1278 equal(runtime.requests.filter(関数).length, 0)` ／ 1235–1244,1248,1251,1258–1259,1265–1270,1276–1278 | 1 合格 |
| `1281:1` catalog failures preserve the draft and disable stale load or overwrite | `controllerFixture@1297`、`app.controller.beginSetup@1300`、`….elements.load.listeners.get(文字列)@1303` 補助 `controllerFixture@865`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1307 deepEqual(app.getDraft(), loaded)`、`1329 equal(unavailable.elements.refresh.hidden, false)` ／ 1307–1310,1323,1327–1329 | 1 合格 |
| `1332:1` runtime catalog saves current state without exposing load and edits a separate draft | `controllerFixture@1333`、`app.controller.beginRuntime@1334`、`app.getRuntimeDraft@1339` 補助 `controllerFixture@865`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1335 equal(app.elements.load.hidden, true)`、`1358 equal(app.getRuntimeDraft().marker, runtime)` ／ 1335–1336,1339,1344–1346,1349–1350,1353,1357–1358 | 1 合格 |
| `1361:1` saved visual child applies only to the real edit branch until outer save or cancel | `savedVisualEditConnectionFixture@1362`、`app.controller.beginRuntime@1363`、`app.router.openVisual@1370` 補助 `savedVisualEditConnectionFixture@991`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1369 equal(app.controller.getMode(), edit)`、`1410 deepEqual(app.getActualRuntime(), app.actualRuntimeSnapshot)` ／ 1369,1372,1374–1378,1380–1386,1393–1397,1402,1404–1410 ／ 委譲 test/browser-chat-customization-settings.test.js:1058–1060 | 1 合格 |
| `1413:1` actual editor assembly updates only the normal and situation start drafts | `savedVisualEditConnectionFixture@1415`、`app.getActualRuntime@1417`、`app.router.openVisual@1418` 補助 `savedVisualEditConnectionFixture@991`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 1414 | `1420 equal(app.router.getSelectedCharacterId(), bb)`、`1434 equal(app.requests.filter(関数).length, 0)` ／ 1420,1424,1426,1428–1429,1432–1434 ／ 委譲 test/browser-chat-customization-settings.test.js:1058–1060 | 1 合格 |
| `1438:1` real app wiring copies into both start drafts without touching the catalog or unrelated state | `savedVisualEditConnectionFixture@1440`、`app.getActualRuntime@1442`、`app.router.openVisual@1444` 補助 `savedVisualEditConnectionFixture@991`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 1439 | `1447 deepEqual(app.getActualRuntime(), before)`、`1458 equal(app.requests.filter(関数).length, 0)` ／ 1447–1448,1455,1457–1458 ／ 委譲 test/browser-chat-customization-settings.test.js:1058–1060 | 1 合格 |
| `1462:1` real saved editor copy remains isolated through cancel and persists only through outer save | `savedVisualEditConnectionFixture@1463`、`app.controller.beginRuntime@1464`、`app.router.openVisual@1470` 補助 `savedVisualEditConnectionFixture@991`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 1468,1478 | `1472 deepEqual(app.controller.getCatalog(), original)`、`1497 deepEqual(app.router.getCustomizationDraft(), saved)` ／ 1472–1473,1475–1477,1479–1481,1486,1488–1490,1492–1493,1497 ／ 委譲 test/browser-chat-customization-settings.test.js:1058–1060 | 1 合格 |
| `1604:1` five real app commits preserve every target, merge result and notification order across modes | `customizationApplyFixture@1605`、`fixture.setContext@1623`、`fixture.getEditDraft@1626` 補助 `customizationApplyFixture@1502`、`loadModules@63` 接点 VM・ファイルI/O・模擬ダイアログ環境 条件・反復 1621,1624,1632–1633,1636–1637,1639,1647,1651–1652,1656 | `1642 deepEqual(events, [文字列,書式(name),SpreadElement])`、`1671 deepEqual(submitted, input)` ／ 1642–1644,1663,1665–1666,1668–1671 ／ 委譲 test/browser-chat-customization-settings.test.js:1552,1569,1576,1584 | 1 合格 |
| `1676:1` real app secret metadata distinguishes untouched text, changed text and restored edited text | `customizationApplyFixture@1683`、`fixture.setContext@1684`、`fixture.getEditDraft@1685` 補助 `customizationApplyFixture@1502`、`loadModules@63` 接点 VM・ファイルI/O・模擬ダイアログ環境 条件・反復 1677–1678 | `1688 deepEqual(clone(draft.secretProfile), [{id,text,knownCharacterIds}])`、`1693 deepEqual(fixture.events, [文字列,文字列])` ／ 1688,1691–1693 ／ 委譲 test/browser-chat-customization-settings.test.js:1552,1569,1576,1584 | 1 合格 |
| `1698:1` real parent entry and catalog callbacks preserve the eight updates, guards and nested runtime notifications | `loadModules@1699`、`modules.chatCustomizationDraft.createInitial@1713`、`modules.chatCustomizationSettings.createController@1748` 補助 `loadModules@63`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 1728,1732,1764,1818,1820–1824 | `1704 equal(This, controller)`、`1889 equal(elements.customizationDialog.open, true)` ／ 1704,1733,1737,1792,1804,1806–1808,1812–1814,1816,1826–1827,1834–1836,1838–1839,1849–1850,1852,1856–1857,1861–1862,1866,1868–1869,1873,1877–1878,1886,1888–1889 | 1 合格 |
| `1892:1` app manual commit routing preserves runtime, start, saved edit, and story targets | `loadModules@1893`、`modules.chatCustomizationDraft.createInitial@1895`、`runtimeMemories.splice@1942` 補助 `loadModules@63`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・VM・模擬ダイアログ環境 条件・反復 1956,1970 | `1914 ok(modeStart>=0&&modeEnd>modeStart&&memoryStart>=0&&memoryEnd>memoryStart)`、`2198 equal(draftNotifications, 12)` ／ 1914,1994,2084,2086–2090,2094–2097,2105–2107,2113–2115,2120–2124,2131,2134–2137,2139–2142,2144–2145,2151–2152,2159–2163,2169,2175,2177,2182,2184,2186,2191–2192,2194–2198 | 1 合格 |
| `2201:1` runtime overwrite names the target and cancellation sends no PUT | `controllerFixture@2202`、`app.controller.beginRuntime@2203`、`….elements.overwrite.listeners.get(文字列)@2211` 補助 `controllerFixture@865`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM | `2213 match(confirmation, 正規表現)`、`2214 equal(app.requests.some(関数), false)` ／ 2213–2214 | 1 合格 |
| `2218:3` saved edit keeps dirty draft on network rejection and saves only after manual retry: [message] | `controllerFixture@2220`、`app.controller.beginRuntime@2221`、`app.getRuntimeDraft@2223` 補助 `controllerFixture@865`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 2217 | `2230 equal(app.requests.length, before+1)`、`2249 equal(app.controller.isBusy(), false)` ／ 2230–2232,2234–2239,2241,2243–2249 | 2 合格 9a9f22d81fef, aa581a1808b8 |
| `2253:1` catalog network, HTTP validation and malformed JSON responses have distinct guidance | `controllerFixture@2255`、`app.controller.beginRuntime@2256`、`app.getRuntimeDraft@2261` 補助 `controllerFixture@865`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM | `2257 match(app.elements.status.textContent, 正規表現)`、`2275 equal(app.controller.isBusy(), false)` ／ 2257–2258,2267,2270–2275 | 1 合格 |
| `2278:1` edit conflict keeps the draft and requires an explicit reload before another PUT | `controllerFixture@2297`、`app.controller.beginRuntime@2298`、`app.setEditDraft@2302` 補助 `controllerFixture@865`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM | `2306 equal(app.getEditDraft().marker, local)`、`2314 equal(app.elements.saveEdit.disabled, false)` ／ 2306–2307,2311,2313–2314 | 1 合格 |
| `2317:1` deleted edit target keeps the draft, blocks stale PUT, and still permits save-as | `controllerFixture@2336`、`app.controller.beginRuntime@2337`、`app.setEditDraft@2341` 補助 `controllerFixture@865`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM | `2345 equal(app.getEditDraft().marker, 文字列)`、`2354 equal(app.requests.some(関数), true)` ／ 2345–2346,2350,2354 | 1 合格 |
| `2358:3` failed catalog refresh after [status] permits local edit discard but keeps stale load and overwrite blocked | `controllerFixture@2360`、`app.controller.beginRuntime@2361`、`app.setEditDraft@2362` 補助 `controllerFixture@865`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 2357 | `2365 match(app.elements.editStatus.textContent, 正規表現)`、`2386 equal(app.elements.overwrite.disabled, true)` ／ 2365–2367,2369,2371–2374,2377–2378,2380–2382,2385–2386 | 2 合格 783a0b003876, 3f1316dfa3ed |
| `2389:3` actual app parent waits for edit discard after [status] and failed catalog refresh | `controllerFixture@2391`、`app.controller.beginRuntime@2392`、`app.setEditDraft@2393` 補助 `controllerFixture@865`、`loadModules@63` 接点 VM・ファイルI/O・模擬ダイアログ環境 外側反復 2357 | `2411 equal(app.dialogs.elements.dialog.open, true)`、`2418 deepEqual(app.requests, requests)` ／ 2411–2412,2414,2416–2418 | 2 合格 53a3aa162cc9, ad9d857eeb75 |
| `2422:1` dirty edit cancellation is explicit and late catalog responses are ignored after leave | `controllerFixture@2423`、`app.controller.beginRuntime@2424`、`app.setEditDraft@2428` 補助 `controllerFixture@865`、`loadModules@63` 接点 ファイルI/O・模擬ダイアログ環境・VM | `2430 equal(app.controller.cancelEdit(), false)`、`2451 equal(delayed.controller.isBusy(), false)` ／ 2430–2432,2434–2436,2448–2451 | 1 合格 |
| `2454:1` real customization rendering separates runtime repair state and all three medium-memory labels | `.values.set@2461`、`.values.set@2462`、`Function(SpreadElement,書式(extractScriptFunctionSource(appSource,文字列),appSource.slice(start,end)))@2499` 条件・反復 2547 | `2457 ok(start>=0&&end>start)`、`2565 doesNotMatch(elements.settingsImportantMemorySummary.textContent, 正規表現)` ／ 2457,2504–2508,2512–2517,2521–2527,2533–2540,2544,2550,2552,2554,2559,2565 | 1 合格 |
| `2569:1` shared world selection routes adventure setup through the story state boundary | `apply@2596`、`apply@2599` | `2572 ok(start>=0&&end>start)`、`2600 deepEqual(calls, [[文字列,文字列],[文字列]])` ／ 2572,2596–2597,2599–2600 | 1 合格 |
| `2604:1` the real page keeps the catalog inside the shared customization dialog | `openCustomization.indexOf@2639`、`openCustomization.indexOf@2640` | `2605 match(indexSource, 正規表現)`、`2674 match(settingsSource, 正規表現)` ／ 2605–2607,2609,2615–2634,2639,2641–2642,2647–2662,2664–2674 | 1 合格 |
| `2677:1` profile-only missing person is kept unavailable until explicit character repair | `loadModules@2678`、`modules.chatCustomizationDraft.createInitial@2679` 補助 `loadModules@63`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM | `2683 equal(availability().usable, false)`、`2690 equal(modules.chatCustomizationDraft.getAvailability(repaired,{config,defaultWorldId,hasWorld}).usable, true)` ／ 2683–2684,2686,2688–2690 | 1 合格 |
| `2694:1` real parent redraw and registered world change reject edits during delayed catalog saves | `loadModules@2696`、`modules.chatCustomizationDraft.createInitial@2705`、`requests.push@2720` 補助 `loadModules@63`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 2695,2698,2721,2759,2762–2763,2778,2792 | `2744 ok(start>=0&&end>start&&listenerStart>=0&&listenerEnd>listenerStart)`、`2803 deepEqual(state, before)` ／ 2744,2758,2767–2772,2777,2780–2783,2787–2791,2795–2798,2801–2803 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `savedVisualEditConnectionFixture@991` | `1058 ok(modeStart>=0&&modeEnd>modeStart)`、`1060 ok(visualStart>=0&&visualEnd>visualStart)` | 1058–1060 |
| `renderSummary@1551` | `1552 equal(This, controller)` | 1552 |
| `setDirty@1569` | `1569 equal(value, true)` | 1569 |
| `setCharacterRelationship@1575` | `1576 notEqual(source, target)` | 1576 |
| `customizationApplyFixture@1502` | `1584 ok(start>=0&&end>start)` | 1584 |

#### browser-chat-flow.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-chat-flow.test.js)。直接import `../src/bootstrap/cli.js`、`../src/domain/adventure-settings.js`、`../src/domain/memory.js`、`../src/domain/save-validation.js`、`../src/domain/story.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `adventure-settings.js`、`character-mentions.js`、`character-sessions.js`、`chat-flow.js`、`chat-request.js`、`checkpoint-restore.js`、`important-memories.js`、`important-memory-state.js`、`item-registrations.js`、`latest-turn.js`、`medium-memory-state.js`、`medium-memory-summary-flow.js`、`memory-scopes.js`、`save-flow.js`、`state-lifecycle.js`、`story-mode.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `28:1` app connects the form and latest-turn requests to one chat flow instance | `fs.readFileSync@29` 接点 ファイルI/O | `30 equal(appSource.match(正規表現)??[].length, 1)`、`35 ok(html.indexOf(文字列)<html.indexOf(文字列))` ／ 30–35 | 1 合格 |
| `738:1` app form and latest regeneration use the assembled chat flow and free history track | `run.deps.elements.messageForm.listeners.get@741`、`waitForAppRequest@742`、`run.latestTurnController.getTurn@746` 補助 `waitForAppRequest@573`、`createRealMemoryWiring@210` 接点 ファイルI/O・VM | `743 equal(prevented, 1)`、`751 equal(run.calls.filter(関数).length, 2)` ／ 743–746,748–751 ／ 委譲 test/browser-chat-flow.test.js:554,563,578 | 1 合格 |
| `754:1` real app chat waits for its shared summary controller without releasing chat busy | `requests.push@759`、`run.deps.elements.messageForm.listeners.get@764`、`setImmediate@766` 補助 `createRealMemoryWiring@210` 接点 ファイルI/O・VM 条件・反復 760,765,777 | `768 deepEqual(requests.map(関数), [文字列,文字列])`、`782 equal(requests.length, 2)` ／ 768,771–773,780–782 ／ 委譲 test/browser-chat-flow.test.js:554,563 | 1 合格 |
| `785:1` blackjack projection is consumed only after transactional chat commit | `run.deps.window.CharacterChatModules.chatFlow.createController@798`、`flow.sendCurrentMessage@799` 接点 VM 条件・反復 786 | `800 equal(run.state.blackjackResult.pendingConversation, scenario!==文字列)`、`801 equal(run.state.worldlineTurns.length, scenario===文字列?分岐)` ／ 800–801 | 1 合格 |
| `805:1` blackjack projection remains pending across failed HTTP and uses the same retry body | `run.deps.window.CharacterChatModules.chatFlow.createController@820`、`flow.sendCurrentMessage@821`、`flow.performChatRequest@825` 接点 VM | `822 equal(run.state.blackjackResult.pendingConversation, true)`、`830 equal(run.state.worldlineTurns.length, 1)` ／ 822,824,826–830 | 1 合格 |
| `833:1` redo of an older turn keeps a newer blackjack settlement and its pending state | `run.deps.captureLatestTurnCheckpoint@839`、`run.deps.window.CharacterChatModules.chatFlow.createController@842`、`flow.performChatRequest@845` 接点 VM | `846 equal(JSON.parse(….request.body).blackjackResult.id, oldRecord.id)`、`849 equal(run.state.worldlineTurns.length, 1)` ／ 846–849 | 1 合格 |
| `854:1` roulette projection is consumed only after transactional chat commit | `run.deps.window.CharacterChatModules.chatFlow.createController@867`、`flow.sendCurrentMessage@868` 接点 VM 条件・反復 855 | `869 equal(run.state.rouletteResult.pendingConversation, scenario!==文字列)`、`870 equal(run.state.worldlineTurns.length, scenario===文字列?分岐)` ／ 869–870 | 1 合格 |
| `874:1` roulette projection remains pending across failed HTTP and uses the same retry body | `run.deps.window.CharacterChatModules.chatFlow.createController@889`、`flow.sendCurrentMessage@890`、`flow.performChatRequest@894` 接点 VM | `891 equal(run.state.rouletteResult.pendingConversation, true)`、`899 equal(run.state.worldlineTurns.length, 1)` ／ 891,893,895–899 | 1 合格 |
| `902:1` redo of an older turn keeps a newer roulette settlement and its pending state | `run.deps.captureLatestTurnCheckpoint@908`、`run.deps.window.CharacterChatModules.chatFlow.createController@911`、`flow.performChatRequest@914` 接点 VM | `915 equal(JSON.parse(….request.body).rouletteResult.id, oldRecord.id)`、`918 equal(run.state.worldlineTurns.length, 1)` ／ 915–918 | 1 合格 |
| `921:1` app form failure retry reuses the pending request through the assembled chat flow | `run.deps.elements.messageForm.listeners.get@926`、`waitForAppRequest@927`、`run.messages.filter@933` 補助 `waitForAppRequest@573`、`createRealMemoryWiring@210` 接点 ファイルI/O・VM | `929 ok(pending)`、`946 equal(run.calls.filter(関数).length, 1)` ／ 929–936,938,941–946 ／ 委譲 test/browser-chat-flow.test.js:554,563,578 | 1 合格 |
| `949:1` app form and latest-turn entries commit one normalized tab text | `run.deps.elements.messageForm.listeners.get@955`、`waitForAppRequest@956`、`run.latestTurnController.redo@962` 補助 `waitForAppRequest@573`、`createRealMemoryWiring@210` 接点 ファイルI/O・VM | `957 equal(JSON.parse(…[…].request.body).text, 文字列)`、`973 ok(run.calls.includes(文字列))` ／ 957–961,963–965,967–968,971–973 ／ 委譲 test/browser-chat-flow.test.js:554,563,578 | 1 合格 |
| `976:1` invalid control input and reply keep retryable state without success history | `invalidInput.flow.sendCurrentMessage@978`、`invalidInput.calls.includes@982`、`invalidInput.flow.sendCurrentMessage@984` 接点 VM | `979 equal(invalidInput.requests.length, 0)`、`1019 equal(….state.worldlineTurns[0].assistant.content, 文字列)` ／ 979–982,985–986,999–1000,1004–1007,1012–1013,1019 | 1 合格 |
| `1022:1` situation continuation phrases always use the normal direction path | `run.flow.sendCurrentMessage@1034`、`run.state.worldlineTurns.at@1040` 接点 VM 条件・反復 1023 | `1036 deepEqual(body.situation, {version,inputKind})`、`1040 equal(….worldlineTurns.at(-1).situation.inputKind, direction)` ／ 1036–1038,1040 | 1 合格 |
| `1044:1` situation request preparation failures preserve direction drafts without side effects | `run.deps.window.CharacterChatModules.chatFlow.createController@1055`、`flow.sendCurrentMessage@1057`、`run.calls.includes@1065` 接点 VM 条件・反復 1045,1064 | `1059 equal(run.input.value, input)`、`1068 equal(run.calls.includes(文字列), true)` ／ 1059–1063,1065,1067–1068 | 1 合格 |
| `1072:1` app redo uses the real checkpoint preparation for the current one-person mode | `run.deps.elements.messageForm.listeners.get@1077`、`waitForAppRequest@1078`、`run.latestTurnController.getTurn@1079` 補助 `waitForAppRequest@573`、`createRealMemoryWiring@210` 接点 ファイルI/O・VM | `1080 equal(original.mode, scene)`、`1090 equal(run.state.failedRequest.kind, regenerate)` ／ 1080,1084–1085,1088–1090 ／ 委譲 test/browser-chat-flow.test.js:554,563,578 | 1 合格 |
| `1093:1` app redo waits for the real checkpoint image before replacing the old conversation | `run.deps.elements.messageForm.listeners.get@1095`、`waitForAppRequest@1096`、`run.latestTurnController.getTurn@1097` 補助 `waitForAppRequest@573`、`createRealMemoryWiring@210` 接点 ファイルI/O・VM 条件・反復 1101 | `1104 equal(run.calls.includes(文字列), true)`、`1122 ok(….messages[1].node.querySelector(文字列))` ／ 1104–1107,1110,1112–1113,1120–1122 ／ 委譲 test/browser-chat-flow.test.js:554,563,578 | 1 合格 |
| `1125:1` app redo and edit commit add, update, and delete through the real memory components | `configureStoryRun@1190`、`run.latestTurnController.redo@1204`、`run.latestTurnController.getTurn@1213` 補助 `configureStoryRun@696`、`assertStorySaveState@644` 接点 ファイルI/O・VM・製品関数を直接呼出 条件・反復 1135,1228,1230 | `1197 deepEqual(checkpointMemories, plain(existing))`、`1233 deepEqual(Array.from(memories), [])` ／ 1197,1199,1201,1209–1215,1219,1223,1229,1231,1233 ／ 委譲 test/browser-chat-flow.test.js:554,563,650–651 | 1 合格 |
| `1239:1` two successful sends commit memory once and project it into the next request | `run.chatFlow.sendCurrentMessage@1253`、`run.chatFlow.sendCurrentMessage@1260` 補助 `createRealMemoryWiring@210` 接点 ファイルI/O・VM | `1252 deepEqual(plain(….characterSessions.hero.memoryScopes[文字列]), [])`、`1267 equal(run.state.failedRequest, null)` ／ 1252,1254,1256–1258,1261,1263–1267 ／ 委譲 test/browser-chat-flow.test.js:554,563 | 1 合格 |
| `1270:1` app retry commits the server accepted interleaved shared group once and sends both owners next | `validateMemoryUpdates@1285`、`run.chatFlow.sendCurrentMessage@1308`、`run.latestTurnController.getTurn@1314` 補助 `waitForAppRequest@573`、`createRealMemoryWiring@210` 接点 製品関数を直接呼出・ファイルI/O・VM | `1310 ok(pending)`、`1339 equal(run.state.worldlineTurns.length, 2)` ／ 1310–1314,1316,1319–1320,1323–1325,1328–1332,1336–1339 ／ 委譲 test/browser-chat-flow.test.js:554,563,578 | 1 合格 |
| `1342:1` app latest-turn redo reapplies interleaved shared updates from its pre-send checkpoint | `run.chatFlow.sendCurrentMessage@1373`、`run.latestTurnController.getTurn@1374`、`run.state.characterSessions.hero.memoryScopes.?.find@1378` 補助 `createRealMemoryWiring@210` 接点 ファイルI/O・VM 条件・反復 1360 | `1375 ok(oldTurn, kind)`、`1394 equal(run.latestTurnController.getTurn().assistantText, 文字列)` ／ 1375–1377,1381–1384,1387–1392,1394 ／ 委譲 test/browser-chat-flow.test.js:554,563 | 1 合格 |
| `1398:1` app rejects a late shared capacity failure without committing either owner or the turn | `run.chatFlow.sendCurrentMessage@1417`、`run.latestTurnController.getTurn@1421`、`run.chatFlow.discardFailedRequest@1424` 補助 `createRealMemoryWiring@210` 接点 ファイルI/O・VM | `1418 ok(run.state.failedRequest)`、`1428 equal(run.state.dirty, false)` ／ 1418–1423,1425–1428 ／ 委譲 test/browser-chat-flow.test.js:554,563 | 1 合格 |
| `1431:1` real memory failures retain state and re-send the retained request | `configureStoryRun@1466`、`run.latestTurnController.redo@1473`、`run.latestTurnController.getTurn@1477` 補助 `configureStoryRun@696`、`assertStorySaveState@644` 接点 ファイルI/O・VM・製品関数を直接呼出 条件・反復 1484 | `1475 ok(pending, scenario.name)`、`1532 ok(cancelledPending, 書式(scenario.name))` ／ 1475–1477,1480,1499–1500,1503,1513–1514,1516–1517,1519,1524,1526,1528,1530,1532 ／ 委譲 test/browser-chat-flow.test.js:554,563,578,650–651 | 1 合格 |
| `1536:1` real story cancellation restores choosing or rolls back false and exceptional checkpoint visuals | `makeValidStoryState@1541`、`makeValidStoryState@1567`、`run.latestTurnController.setTurn@1602` 補助 `makeValidStoryState@602`、`assertStorySaveState@644` 接点 ファイルI/O・VM・製品関数を直接呼出 条件・反復 1537,1612 | `1605 ok(pending)`、`1632 equal(run.requests[1].request.body, run.requests[0].request.body)` ／ 1605,1613–1616,1621–1626,1629,1631–1632 ／ 委譲 test/browser-chat-flow.test.js:554,563,650–651 | 1 合格 |
| `1636:1` send commits once through the public flow and preserves the POST body | `run.flow.sendCurrentMessage@1638`、`run.calls.filter@1642`、`run.calls.filter@1643` 接点 VM | `1639 equal(run.requests.length, 1)`、`1647 equal(run.state.busy, false)` ／ 1639–1647 | 1 合格 |
| `1650:1` successful non-demo chats resynchronize connection state before refreshing latest-turn actions | `run.calls.push@1662`、`run.flow.sendCurrentMessage@1667`、`run.calls.filter@1668` 接点 VM 条件・反復 1651 | `1660 equal(run.state.worldlineTurns.length, 1)`、`1676 equal(demo.calls.includes(文字列), false)` ／ 1660–1661,1668–1671,1676 | 1 合格 |
| `1679:1` blocked send and edit do not create another request | `run.flow.sendCurrentMessage@1688`、`edit.flow.sendCurrentMessage@1694` 接点 VM 条件・反復 1680,1685–1686 | `1689 equal(run.requests.length, 0)`、`1696 equal(edit.calls.filter(関数).length, 1)` ／ 1689–1691,1695–1696 | 1 合格 |
| `1699:1` public send records game/free tracks and participants in all four modes | `run.flow.sendCurrentMessage@1708` 接点 VM 条件・反復 1700,1707 | `1709 equal(run.requests.length, 1)`、`1714 deepEqual(Array.from(turn.participantCharacterIds), scenario.expectedParticipants)` ／ 1709–1710,1712–1714 | 1 合格 |
| `1718:1` failed request retains the exact body and its buttons retry once or cancel | `run.requests.push@1722`、`run.deps.window.CharacterChatModules.chatFlow.createController@1728`、`flow.sendCurrentMessage@1729` 接点 VM | `1731 ok(pending)`、`1745 equal(cancel.messages[0].node.removed, true)` ／ 1731–1732,1736–1739,1744–1745 | 1 合格 |
| `1748:1` memory rejection and visual false preserve their distinct commit boundaries | `rejected.flow.sendCurrentMessage@1750`、`visual.flow.sendCurrentMessage@1756` 接点 VM | `1751 equal(rejected.state.worldlineTurns.length, 0)`、`1758 ok(visual.calls.includes(文字列))` ／ 1751–1753,1757–1758 | 1 合格 |
| `1761:1` redo and edit prepare memory updates from their request checkpoint before restoring it | `run.flow.performChatRequest@1804`、`run.calls.findIndex@1811`、`run.calls.indexOf@1813` 接点 VM 条件・反復 1767 | `1806 equal(contexts.length, 1)`、`1814 ok(run.calls.indexOf(文字列)<run.calls.indexOf(文字列))` ／ 1806–1810,1813–1814 | 1 合格 |
| `1818:1` invalid redo memory updates retain the established turn before checkpoint restoration | `run.flow.performChatRequest@1853`、`run.calls.includes@1857`、`run.calls.includes@1858` 接点 VM | `1855 deepEqual(run.state.worldlineTurns, [{id}])`、`1860 strictEqual(run.state.failedRequest, pending)` ／ 1855–1860 | 1 合格 |
| `1863:1` visuals use current participants while the committed turn uses checkpoint participants | `run.flow.sendCurrentMessage@1877`、`run.calls.find@1878` 接点 VM | `1878 deepEqual(….find(関数)[1].map(関数), [文字列])`、`1880 deepEqual(run.state.worldlineTurns[0].participantCharacterIds, [文字列,文字列])` ／ 1878,1880 | 1 合格 |
| `1883:1` story history records only an actually applied response background | `run.flow.sendCurrentMessage@1890` 接点 VM 条件・反復 1884 | `1891 deepEqual(Array.from(….state.story.currentBackgroundIds??[]), applied?分岐)` ／ 1891 | 1 合格 |
| `1895:1` two-person partial visual failure notifies once and commits the displayed background once | `run.flow.sendCurrentMessage@1911`、`run.calls.filter@1912`、`run.calls.filter@1913` 接点 VM | `1912 equal(run.calls.filter(関数).length, 2)`、`1917 equal(run.state.failedRequest, null)` ／ 1912–1917 | 1 合格 |
| `1920:1` commit waits for visuals before messages, worldline, memory, summary, and receive sound | `run.flow.sendCurrentMessage@1923`、`run.messages.filter@1925`、`run.calls.includes@1927` 接点 VM 条件・反復 1924 | `1925 equal(run.messages.filter(関数).length, 0)`、`1933 ok(order.every(関数))` ／ 1925–1928,1933 | 1 合格 |
| `1936:1` story scene preparation completes before input clearing and chat POST | `run.flow.sendCurrentMessage@1939`、`wait.resolve@1943` 接点 VM | `1941 equal(run.input.value, 文字列)`、`1945 equal(run.requests.length, 1)` ／ 1941–1942,1945 | 1 合格 |
| `1948:1` busy and another failed request reject entry without changing the retained request | `run.flow.sendCurrentMessage@1952`、`run.flow.sendCurrentMessage@1956`、`run.flow.performChatRequest@1957` 接点 VM | `1953 equal(run.requests.length, 0)`、`1959 equal(run.requests.length, 0)` ／ 1953,1958–1959 | 1 合格 |
| `1962:1` empty reply, HTTP error, and visual exceptions before commit keep a manual retry | `run.flow.sendCurrentMessage@1971`、`run.calls.includes@1974`、`run.messages.filter@1975` 接点 VM 条件・反復 1969,1976 | `1972 ok(run.state.failedRequest, JSON.stringify(option))`、`1978 equal(run.calls.includes(文字列), false)` ／ 1972–1975,1977–1978 | 1 合格 |
| `1983:1` story start failure retains input and never registers a communication failure | `run.flow.sendCurrentMessage@1988`、`run.calls.includes@1992` 接点 VM | `1989 equal(run.input.value, 文字列)`、`1992 ok(run.calls.includes(文字列))` ／ 1989–1992 | 1 合格 |
| `1995:1` a committed free or story turn survives summary and display failures without a second POST | `createCleanupScope@1996`、`createCharacterRuntimeFixture@2000`、`bootstrapOwnedRuntime@2002` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 実ランタイム生成・製品関数を直接呼出・VM・ファイルI/O 条件・反復 2019,2025,2058,2089,2106,2139,2155,2158 | `2097 equal(postCommit, true)`、`2181 deepEqual([SpreadElement], [previous,replacementBackground])` ／ 2097–2098,2100–2105,2107–2111,2115–2117,2120–2122,2132,2134,2137–2138,2140–2141,2149–2150,2153–2154,2166–2168,2170–2173,2176–2178,2180–2181 | 1 合格 |
| `2226:1` offline and unknown chats retain a latest turn only when status resynchronizes to Grok | `run.calls.push@2232`、`createRun@2241`、`grok.run.flow.sendCurrentMessage@2242` 接点 VM・ファイルI/O 条件・反復 2240 | `2247 ok(recoveredTurn, initialMode)`、`2268 equal(demoActions.every(関数), true)` ／ 2247–2249,2254,2266–2268 | 1 合格 |
| `2271:1` real latest-turn edit and regenerate use the same flow transport | `run.flow.sendCurrentMessage@2274`、`run.messages.?.node.querySelector@2276`、`userAction.onclick@2277` 接点 VM・ファイルI/O | `2275 equal(run.requests.length, 1)`、`2287 equal(run.requests[2].request.body, …[…].request.body.replace(文字列,文字列))` ／ 2275,2278,2281–2284,2286–2287 | 1 合格 |
| `2290:1` regeneration waits for checkpoint restoration before replacing old messages | `run.deps.window.CharacterChatModules.chatFlow.createController@2294`、`flow.performChatRequest@2302`、`run.calls.includes@2304` 接点 VM 条件・反復 2303 | `2304 equal(run.calls.includes(文字列), false)`、`2317 ok(failure.state.failedRequest)` ／ 2304–2305,2308–2309,2315–2317 | 1 合格 |
| `2320:1` canceling a failed story send restores its choosing checkpoint before redraw | `run.calls.push@2325`、`run.deps.window.CharacterChatModules.chatFlow.createController@2327`、`flow.discardFailedRequest@2332` 接点 VM | `2334 equal(run.calls.includes(文字列), false)`、`2340 equal(run.state.failedRequest, null)` ／ 2334–2336,2339–2340 | 1 合格 |
| `2343:1` failed story cancellation retains its request and controls when checkpoint restoration fails | `run.requests.push@2358`、`run.flow.sendCurrentMessage@2365`、`run.deps.window.CharacterChatModules.chatFlow.createController@2379` 接点 VM | `2367 ok(pending)`、`2394 equal(run.state.failedRequest, null)` ／ 2367,2382–2387,2390,2392–2394 | 1 合格 |
| `2409:1` real app validator rejects four kinds before normal/choosing side effects and allows repeats | `validate@2412`、`realReferenceValidator@2415`、`run.chatFlow.sendCurrentMessage@2418` 補助 `realReferenceValidator@2398`、`createRealMemoryWiring@210` 接点 ファイルI/O・VM 条件・反復 2410 | `2419 deepEqual(run.state, before)`、`2423 equal(run.requests.length, 1)` ／ 2419–2421,2423 ／ 委譲 test/browser-chat-flow.test.js:554,563 | 1 合格 |
| `2427:1` latest edit and regeneration validate original checkpoint before preparation and retain established turn | `validate@2430`、`realReferenceValidator@2433`、`run.latestTurnController.setTurn@2439` 補助 `realReferenceValidator@2398`、`createRealMemoryWiring@210` 接点 ファイルI/O・VM 条件・反復 2428,2440,2444 | `2440 equal(run.latestTurnController.isEditing(), true)`、`2452 equal(validate(accepted,checkpoint), true)` ／ 2440,2446–2449,2452 ／ 委譲 test/browser-chat-flow.test.js:554,563 | 1 合格 |
| `2457:1` failed real flow retries exact serialized item snapshot even if current state changes | `run.chatFlow.sendCurrentMessage@2461`、`run.chatFlow.performChatRequest@2466` 補助 `createRealMemoryWiring@210` 接点 ファイルI/O・VM | `2463 ok(pending)`、`2469 equal(run.state.failedRequest, null)` ／ 2463,2467–2469 ／ 委譲 test/browser-chat-flow.test.js:554,563 | 1 合格 |
| `2472:1` high-low projection is consumed only after transactional chat commit | `run.deps.window.CharacterChatModules.chatFlow.createController@2485`、`flow.sendCurrentMessage@2486` 接点 VM 条件・反復 2473 | `2487 equal(run.state.highLowResult.pendingConversation, scenario!==文字列)`、`2488 equal(run.state.worldlineTurns.length, scenario===文字列?分岐)` ／ 2487–2488 | 1 合格 |
| `2493:1` high-low projection remains pending across failed HTTP and uses the same retry body | `run.deps.window.CharacterChatModules.chatFlow.createController@2508`、`flow.sendCurrentMessage@2509`、`flow.performChatRequest@2513` 接点 VM | `2510 equal(run.state.highLowResult.pendingConversation, true)`、`2518 equal(run.state.worldlineTurns.length, 1)` ／ 2510,2512,2514–2518 | 1 合格 |
| `2522:1` redo of an older turn keeps a newer high-low settlement and its pending state | `run.deps.captureLatestTurnCheckpoint@2528`、`run.deps.window.CharacterChatModules.chatFlow.createController@2531`、`flow.performChatRequest@2534` 接点 VM | `2535 equal(JSON.parse(….request.body).highLowResult.id, oldRecord.id)`、`2538 equal(run.state.worldlineTurns.length, 1)` ／ 2535–2538 | 1 合格 |
| `2542:1` actual checkpoint projects high-low only to the matching one-person conversation | `Function(SpreadElement,code+文字列)@2547` 条件・反復 2549 | `2548 equal(capture().highLowProjection, record)`、`2550 equal(capture().highLowProjection, null)` ／ 2548–2550 | 1 合格 |
| `2553:1` cancelling a failed chat request keeps high-low pending | `run.deps.window.CharacterChatModules.chatFlow.createController@2556`、`flow.sendCurrentMessage@2556`、`flow.discardFailedRequest@2556` 接点 VM | `2556 ok(run.state.failedRequest)`、`2556 deepEqual(run.state.highLowResult.record, record)` ／ 2556 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `appWiredHarness@347` | `554 ok(…&&…&&…>…&&chatEnd>storyFlowEnd&&formStart>=0&&formEnd>formStart)`、`563 ok(summaryStart>=0&&summaryEnd>summaryStart)` | 554,563 |
| `waitForAppRequest@573` | `578 fail(書式(count))` | 578 |
| `assertStorySaveState@644` | `650 equal(validated.phase, story.phase)`、`651 deepEqual(plain(validated.choices), plain(story.choices))` | 650–651 |

#### browser-chat-request.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-chat-request.test.js)。直接import `../src/domain/assets.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `147:1` history, medium memories, and pending turns keep their selection order | 登録引数 147–177 | `166 deepEqual(selected.historyTurns.map(関数), [文字列,文字列,文字列,…])`、`176 deepEqual(input, before)` ／ 166,170,173,176 | 1 合格 |
| `179:1` two-person scene history preserves the per-participant minimum | `modules.mediumMemoryState.createEmptyState@188` | `196 deepEqual(selected.historyTurns.map(関数), [文字列,文字列,文字列,…])`、`200 equal(selected.historyTurns.filter(関数).length, 3)` ／ 196,200 | 1 合格 |
| `299:1` personal ending projection follows actual participants and does not enter ordinary turns | `makePayloadInput@300`、`builder.buildPayload@304`、`builder.buildPayload@309` 補助 `makePayloadInput@205` | `305 deepEqual(both.storyContext.endingEvent, event)`、`312 equal(Object.hasOwn(builder.buildPayload(input).storyContext,文字列), false)` ／ 305–307,309,312 | 1 合格 |
| `315:1` next request keeps newer source summaries and short history after old retries | `modules.mediumMemoryState.normalizeState@316`、`builder.buildPayload@339`、`makePayloadInput@339` 補助 `makePayloadInput@205` | `348 deepEqual(historyContext.historyTurns.map(関数), [文字列,文字列,文字列,…])`、`371 deepEqual(input, before)` ／ 348,352,359,363,370–371 | 1 合格 |
| `374:1` buildPayload preserves the exact story request object and JSON order | `makePayloadInput@375`、`builder.buildPayload@377` 補助 `makePayloadInput@205` | `427 deepEqual(payload, expected)`、`429 deepEqual(input, before)` ／ 427–429 | 1 合格 |
| `432:1` story chat sends only snapshot parameter definitions and frozen block-start values | `makePayloadInput@433`、`builder.buildPayload@453` 補助 `makePayloadInput@205` | `454 deepEqual(payload.storyContext.characterParameters, {definitions,values})`、`472 deepEqual(input, before)` ／ 454,471–472 | 1 合格 |
| `480:3` [mode] omits empty optional references and keeps supplied identifiers | `makePayloadInput@481`、`makePayloadInput@488`、`makePayloadInput@492` 補助 `makePayloadInput@205` 外側反復 475 | `497 equal(payload.requestId, 書式(mode))`、`506 equal(Chain??null, null)` ／ 497–504,506 | 3 合格 86bdb36205ea, e6041b66da05, 09947f299fc4 |
| `899:3` app connection resolves [connectionCase.name] inputs and final payload | `makeConnectionFixture@900` 補助 `makeConnectionFixture@529`、`requestDigest@745` 外側反復 881 | `758 deepEqual(harness.historyInput, {worldlineTurns,mediumMemory,participantCharacterIds,…})`、`517 ok(match, 文字列)` ／ 委譲 test/browser-chat-request.test.js:517,648,652,657,668,673–674,679–680,686–687,692,704,708–711,717,723–725,758,767–771,773–776,778–780,782–784,786–791,796,798,800–802,804,806–808,810,812,814,816–818,820,825,827,830,833,837,839,843–845,847,851–852,856–858,862,867,871,873–874 | 7 合格 07da65a7c1b7, 880a488e29d0, 58d2e2f5ffd0, 89d2c3bc2e55, 8a1e18d3e277, 93bc341c2ef6, 67ab780614d3 |
| `905:1` app connection uses both directions from an existing secondary session | `makeConnectionFixture@906` 補助 `makeConnectionFixture@529`、`compileBuildChatRequestPayload@521` | `931 equal(harness.createdSessions.length, 0)`、`952 deepEqual(payload.participantStates[1].importantMemories, [])` ／ 931–932,936,938–939,941,946,948,952 ／ 委譲 test/browser-chat-request.test.js:517,648,652,657,668,673–674,679–680,686–687,692,704,708–711,717,723–725 | 1 合格 |
| `955:1` app connection behavior tolerates harmless local rewrites | `makeConnectionFixture@956`、`fs.readFileSync@961`、`extractBuildChatRequestPayload@962` 補助 `makeConnectionFixture@529`、`extractBuildChatRequestPayload@510` 接点 ファイルI/O | `974 notEqual(harmlessFunction, originalFunction)`、`984 deepEqual(actual, expected)` ／ 974,984 ／ 委譲 test/browser-chat-request.test.js:517,648,652,657,668,673–674,679–680,686–687,692,704,708–711,717,723–725,758,767–771,773–776,778–780,782–784,786–791,796,798,800–802,804,806–808,810,812,814,816–818,820,825,827,830,833,837,839,843–845,847,851–852,856–858,862,867,871,873–874 | 1 合格 |
| `1038:3` app connection contract rejects incorrect [wiringCase.name] wiring | `makeConnectionFixture@1039`、`fs.readFileSync@1044`、`extractBuildChatRequestPayload@1045` 補助 `makeConnectionFixture@529`、`extractBuildChatRequestPayload@510` 接点 ファイルI/O 外側反復 1037 | `1050 notEqual(mutatedFunction, originalFunction)`、`1054 throws(関数, {name,message})` ／ 1050,1054 ／ 委譲 test/browser-chat-request.test.js:517,648,652,657,668,673–674,679–680,686–687,692,704,708–711,717,723–725,758,767–771,773–776,778–780,782–784,786–791,796,798,800–802,804,806–808,810,812,814,816–818,820,825,827,830,833,837,839,843–845,847,851–852,856–858,862,867,871,873–874 | 7 合格 20062edcc39e, 3ce656b4141c, 2dc0f87109c3, 698760e189ec, 6b44a3c1f20f, f4082ae7d5d4, e42c5c58b86d |
| `1061:1` app connection tests reject incorrectly wired world inputs | `makeConnectionFixture@1062`、`fs.readFileSync@1067` 補助 `makeConnectionFixture@529`、`compileBuildChatRequestPayload@521` 接点 ファイルI/O | `1072 notEqual(mutatedSource, source)`、`1075 throws(関数, 正規表現)` ／ 1072,1075 ／ 委譲 test/browser-chat-request.test.js:517,648,652,657,668,673–674,679–680,686–687,692,704,708–711,717,723–725 | 1 合格 |
| `1086:1` fixed legacy request detects a leaked situation identifier | `makeConnectionFixture@1088`、`requestDigest@1098` 補助 `makeConnectionFixture@529`、`requestDigest@745` | `1096 throws(関数, {name,message})`、`1097 equal(requestDigest(inMemoryMutation), expectedDigest)` ／ 1096–1097 ／ 委譲 test/browser-chat-request.test.js:517,648,652,657,668,673–674,679–680,686–687,692,704,708–711,717,723–725,758,767–771,773–776,778–780,782–784,786–791,796,798,800–802,804,806–808,810,812,814,816–818,820,825,827,830,833,837,839,843–845,847,851–852,856–858,862,867,871,873–874 | 1 合格 |
| `1107:1` P1 real app passes checkpoint availability through the real asset builder and Node validator | `makeConnectionFixture@1108`、`validateAssetAvailability@1122` 補助 `makeConnectionFixture@529`、`compileBuildChatRequestPayload@521` 接点 製品関数を直接呼出 | `1123 deepEqual(actual, {backgroundIds,characterPortraits})`、`1132 equal(JSON.stringify(first), frozenBody)` ／ 1123,1130–1132 ／ 委譲 test/browser-chat-request.test.js:517,648,652,657,668,673–674,679–680,686–687,692,704,708–711,717,723–725 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `extractBuildChatRequestPayload@510` | `517 ok(match, 文字列)` | 517 |
| `getCheckpointActiveCharacterIds@647` | `648 equal(checkpoint, fixture.checkpoint)` | 648 |
| `getContextTrack@651` | `652 equal(mode, fixture.checkpoint.mode)` | 652 |
| `create@656` | `657 equal(characterId, fixture.checkpoint.secondaryCharacterId)` | 657 |
| `getSessionRelationship@667` | `668 equal(world, fixture.requestWorld)` | 668 |
| `getSessionCharacterRelationships@672` | `673 equal(characterId, session.characterId)`、`674 equal(world, fixture.requestWorld)` | 673–674 |
| `getImportantMemories@678` | `679 equal(world, fixture.requestWorld)`、`680 equal(contextTrack, fixture.contextTrack)` | 679–680 |
| `getWorldSnapshot@685` | `686 equal(enabled, fixture.checkpoint.worldEnabled)`、`687 equal(id, fixture.checkpoint.worldId)` | 686–687 |
| `selectHistoryContext@691` | `692 equal(input.contextTrack, fixture.contextTrack)` | 692 |
| `getCharacterReferenceCustomizations@703` | `704 equal(customizations, fixture.checkpoint.characterCustomizations)` | 704 |
| `getTopicCharacterStates@707` | `708 equal(items, fixture.checkpoint.itemRegistrations)`、`711 equal(customizations, fixture.checkpoint.characterCustomizations)` | 708–711 |
| `normalize@716` | `717 equal(events, fixture.checkpoint.worldEvents)` | 717 |
| `buildAvailability@722` | `723 equal(restrictions, fixture.checkpoint.assetRestrictions)`、`725 equal(actualConfig, config)` | 723–725 |
| `assertAppConnection@749` | `758 deepEqual(harness.historyInput, {worldlineTurns,mediumMemory,participantCharacterIds,…})`、`874 equal(harness.normalizedImportantMemories.length, 1)` | 758,767–771,773–776,778–780,782–784,786–791,796,798,800–802,804,806–808,810,812,814,816–818,820,825,827,830,833,837,839,843–845,847,851–852,856–858,862,867,871,873–874 |

#### browser-chat-start-flow.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-chat-start-flow.test.js)。直接import `../test-support/app-dialog-fixture.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `asset-restrictions.js`、`character-profiles.js`、`character-settings.js`、`chat-customization-draft.js`、`chat-start-flow.js`、`item-registrations.js`、`participant-change-flow.js`、`state-lifecycle.js`、`synopsis.js`、`world-settings.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `230:1` initial and customized start drafts use one public start transaction | `initial.controller.start@233` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `233 equal(initial.controller.start(文字列), true)`、`248 deepEqual(plain(custom.state.config.characters), registered)` ／ 233–237,241–245,247–248 ／ 委譲 test/browser-chat-start-flow.test.js:212 | 1 合格 |
| `251:1` actual start controller commits situation context without greeting or synthetic history | `fixture.controller.start@254`、`fixture.events.some@262`、`fixture.events.includes@264` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `255 equal(started, true)`、`264 equal(fixture.events.includes(文字列), true)` ／ 255–262,264 ／ 委譲 test/browser-chat-start-flow.test.js:212 | 1 合格 |
| `267:1` missing, invalid, and newly unavailable drafts stop before state mutation | `invalid.controller.start@278`、`invalid.events.includes@280`、`fixture.controller.start@287` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 282,288–289,291 | `270 equal(missing.controller.start(文字列), false)`、`297 deepEqual(plain(fixture.state), {…,busy,config})` ／ 270,272,278,280,294–297 ／ 委譲 test/browser-chat-start-flow.test.js:212,221–227 | 1 合格 |
| `301:1` strict visual preparation failures preserve the draft and old worldline | `fixture.controller.start@306`、`fixture.events.find@308`、`fixture.events.includes@312` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 302 | `306 equal(fixture.controller.start(文字列), false)`、`312 equal(fixture.events.includes(文字列), true)` ／ 306,309,311–312 ／ 委譲 test/browser-chat-start-flow.test.js:212,221–227 | 1 合格 |
| `316:1` visual false and exception restore every tentative start field | `fixture.controller.start@325`、`fixture.events.includes@327`、`fixture.buttons.every@328` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 317,321 | `319 equal(state.character.name, 文字列)`、`328 equal(fixture.buttons.every(関数), true)` ／ 319–320,325,327–328 ／ 委譲 test/browser-chat-start-flow.test.js:212,221–227 | 1 合格 |
| `332:1` cancel during preparation or apply drops late completion | `canCommit@339`、`fixture.controller.start@343`、`setImmediate@344` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 333 | `345 equal(fixture.controller.isPending(), true)`、`354 equal(Chain, 文字列)` ／ 345–348,350,352,354 ／ 委譲 test/browser-chat-start-flow.test.js:212,221–227 | 1 合格 |
| `358:1` an older cancelled start cannot finish or release a later start | `fixture.controller.start@364`、`fixture.controller.cancel@365`、`fixture.controller.start@366` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `365 equal(fixture.controller.cancel(), true)`、`374 equal(fixture.state.busy, false)` ／ 365,368–371,373–374 | 1 合格 |
| `377:1` world deletion ownership blocks start before visual preparation | `fixture.coordinator.begin@380`、`fixture.controller.start@382`、`fixture.events.some@383` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `381 ok(deletion)`、`383 equal(fixture.events.some(関数), false)` ／ 381–383 ／ 委譲 test/browser-chat-start-flow.test.js:221–227 | 1 合格 |
| `388:1` customized start commits every field and resets conversation after visual success | `fixture.controller.start@391`、`fixture.events.indexOf@418`、`fixture.events.indexOf@419` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 396 | `391 equal(fixture.controller.start(文字列), true)`、`424 equal(fixture.events.filter(関数).length, 1)` ／ 391,393–395,398,400–424 ／ 委譲 test/browser-chat-start-flow.test.js:212 | 1 合格 |
| `432:3` real shared [failure] start notification waits without committing and releases only after acknowledgement | `h.dialogs.elements.confirm.fire@448` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 431 | `440 equal(h.dialogs.elements.dialog.open, true)`、`452 ok(h.buttons.every(関数))` ／ 440–447,449–452 | 3 合格 e0a3d1ee7a00, e449781446a0, 00a92bc60abb |
| `456:1` old start notification completion cannot roll back or unlock a newer start |  補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `462 equal(h.controller.isPending(), true)`、`472 equal(h.events.filter(関数).length, 1)` ／ 462–464,466–472 | 1 合格 |
| `475:1` start notification display failure is visible and retryable without a busy leak |  補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `479 equal(h.controller.start(文字列), false)`、`487 equal(h.state.busy, false)` ／ 479–482,485–487 | 1 合格 |
| `490:1` app loads and assembles chat start after home setup and routes only home selection | `Function(SpreadElement,書式(…(…,…))+書式(…(…),…(…))+文字列)@543` | `492 ok(html.indexOf(script)>html.indexOf(文字列))`、`562 deepEqual(calls.slice(-4), [文字列,文字列,文字列,…])` ／ 492–493,497–499,507–510,548,550,553,557,559,562 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `customizedDraft@191` | `212 equal(fixture.availability(draft).usable, true)` | 212 |
| `assertPreserved@220` | `221 deepEqual(plain(fixture.state), {…,busy})`、`227 equal(fixture.events.includes(文字列), false)` | 221–227 |

#### browser-important-memory-state.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-important-memory-state.test.js)。直接import `../src/domain/memory.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `103:1` state can be created before config and reads current rules on each operation | `importantMemoryState.createState@106`、`state.normalize@114`、`state.normalize@116` | `114 equal(state.normalize([memory(文字列,文字列)]).length, 1)`、`116 deepEqual(state.normalize([memory(文字列,文字列)]), [])` ／ 114,116 | 1 合格 |
| `119:1` normalize filters invalid and sensitive values without changing its input | `createFixture@120`、`fixture.state.normalize@140`、`fixture.state.isSensitiveText@150` 補助 `createFixture@43` | `140 deepEqual(fixture.state.normalize(source), [memory(文字列,文字列),memory(文字列,文字列),memory(文字列,文字列)])`、`151 equal(fixture.state.isSensitiveText(文字列), false)` ／ 140,149–151 | 1 合格 |
| `154:1` normalize keeps ID and code-point text boundaries and rejects inherited categories | `Object.create@156`、`importantMemoryState.createState@158`、`state.normalize@163` | `163 deepEqual(state.normalize([…(…,…),…(…,…),…(…,…),…]).map(関数), [validId])`、`170 equal(state.normalize([memory(文字列,文字列)]).length, 1)` ／ 163,170 | 1 合格 |
| `173:1` automatic updates retain a code-point boundary and reject one additional code point atomically | `createFixture@174`、`fixture.setRules@175`、`apply@177` 補助 `createFixture@43`、`apply@88` | `181 equal(accepted.result.rejectedBatch, false)`、`193 deepEqual(memoriesByCharacter, before)` ／ 181–182,192–193 | 1 合格 |
| `196:1` manual helpers preserve Japanese duplicate matching and fixed creation | `createFixture@197`、`fixture.state.hasDuplicateText@199`、`fixture.state.hasDuplicateText@200` 補助 `createFixture@43` | `199 equal(fixture.state.hasDuplicateText(memories,文字列), true)`、`209 equal(fixture.idCalls.length, 1)` ／ 199–201,208–209 | 1 合格 |
| `212:1` standalone updates preserve order, primary fallback, and one working copy per owner | `createFixture@213`、`apply@218` 補助 `createFixture@43`、`apply@88` | `228 deepEqual(result, {added,updated,deleted,…})`、`242 equal(fixture.idCalls.length, 0)` ／ 228,235–236,240–242 | 1 合格 |
| `245:1` reply update limit is applied before processing | `createFixture@246`、`fixture.setRules@247`、`apply@249` 補助 `createFixture@43`、`apply@88` | `254 equal(result.added, 0)`、`256 deepEqual(memoriesByCharacter, {a,b})` ／ 254–256 | 1 合格 |
| `259:1` browser duplicate and final-count checks match the server and reject atomically | `createFixture@260`、`apply@262`、`createFixture@268` 補助 `createFixture@43`、`apply@88` | `265 equal(duplicateResult.result.rejectedBatch, true)`、`312 equal(dryRun.timeCalls.length, 0)` ／ 265–266,277–278,287–288,298–301,308–312 | 1 合格 |
| `315:1` shared add updates all participants atomically with one timestamp | `createFixture@316`、`apply@325` 補助 `createFixture@43`、`apply@88` | `326 deepEqual(result, {added,updated,deleted,…})`、`339 equal(fixture.idCalls.length, 2)` ／ 326,333–336,338–339 | 1 合格 |
| `342:1` shared add reuses duplicates and the first existing canonical group | `createFixture@343`、`apply@348` 補助 `createFixture@43`、`apply@88` | `355 equal(result.updated, 1)`、`359 equal(fixture.idCalls.length, 0)` ／ 355–359 | 1 合格 |
| `362:1` shared canonical ID follows update member order regardless of participant order | `validateMemoryUpdates@377`、`createFixture@384`、`fixture.setRules@385` 補助 `createFixture@43` 接点 製品関数を直接呼出 条件・反復 369,405 | `383 equal(normalized[0].eventGroupId, normalized[1].eventGroupId)`、`415 equal(fixture.timeCalls.length, 1)` ／ 383,393–398,400–404,408–411,414–415 | 1 合格 |
| `419:1` one-person shared update and two-person shared update keep all-or-nothing results | `createFixture@420`、`apply@422`、`createFixture@429` 補助 `createFixture@43`、`apply@88` | `426 equal(oneResult.updated, 1)`、`446 equal(twoMemories.b[0].eventGroupId, 文字列)` ／ 426–427,441–442,446 | 1 合格 |
| `449:1` shared groups reject duplicate owners, mismatched text, and truncation | `createFixture@466`、`apply@468`、`createFixture@474` 補助 `createFixture@43`、`apply@88` 条件・反復 450 | `469 equal(result.rejectedSharedEventGroup, true)`、`483 deepEqual(truncatedMemories, {a,b})` ／ 469–471,481–483 | 1 合格 |
| `486:1` standalone and adjacent shared members keep array processing order | `createFixture@487`、`fixture.setRules@488`、`apply@501` 補助 `createFixture@43`、`apply@88` | `502 equal(result.added, 4)`、`506 equal(fixture.timeCalls.length, 3)` ／ 502–506 | 1 合格 |
| `509:1` server accepted shared members use their actual array positions at the 30 item boundary | `validateMemoryUpdates@537`、`validateMemoryUpdates@541`、`createFixture@547` 補助 `createFixture@43` 接点 製品関数を直接呼出 条件・反復 527,536,559 | `538 equal(normalized[raw.findIndex(関数)].eventGroupId, normalized[raw.findIndex(関数)].eventGroupId)`、`541 throws(関数, {code})`、`567 equal(fixture.timeCalls.length, 0)` ／ 538,541,556–558,560–562,564–567 | 1 合格 |
| `572:1` shared add observes intervening duplicate removal and does not restore a later deletion | `validateMemoryUpdates@588`、`createFixture@589`、`fixture.setRules@590` 補助 `createFixture@43`、`apply@88` 接点 製品関数を直接呼出 | `593 equal(result.rejectedBatch, false)`、`609 equal(after.b.length, 1)` ／ 593–597,607–609 | 1 合格 |
| `612:1` server and browser accept a duplicate cleared by an intervening standalone update | `validateMemoryUpdates@628`、`validateMemoryUpdates@629`、`createFixture@631` 補助 `createFixture@43`、`apply@88` 接点 製品関数を直接呼出 | `629 throws(関数, {code})`、`639 deepEqual(original, {a,b})` ／ 629,635–639 | 1 合格 |
| `642:1` later shared member supplies canonical ID without losing the common time | `createFixture@643`、`fixture.state.prepareUpdates@651`、`apply@657` 補助 `createFixture@43`、`apply@88` | `653 equal(dry.rejectedBatch, false)`、`666 equal(fixture.timeCalls.length, 1)` ／ 653–656,658–666 | 1 合格 |
| `669:1` a late invalid shared member discards earlier standalone work without ID or clock calls | `createFixture@670`、`apply@673` 補助 `createFixture@43`、`apply@88` | `680 equal(result.rejectedBatch, true)`、`686 equal(fixture.timeCalls.length, 0)` ／ 680–686 | 1 合格 |
| `689:1` shared updates interleave with a standalone add and preserve later canonical membership | `createFixture@690`、`apply@697` 補助 `createFixture@43`、`apply@88` | `704 equal(result.rejectedBatch, false)`、`714 equal(fixture.idCalls.length, 1)` ／ 704–705,707–714 | 1 合格 |
| `768:3` shared group rejects atomically when [rejection.name] | `createFixture@769`、`rejection.setup@770`、`apply@772` 補助 `createFixture@43`、`apply@88` 外側反復 717 | `777 equal(result.rejectedSharedEventGroup, true)`、`783 equal(fixture.idCalls.length, 0)` ／ 777–783 | 4 合格 87880a023bec, 6b97bfda4366, 1265aba54715, 6402f25918ac |
| `908:1` summary count follows available tracks while hidden free memories remain intact | `createUiFixture@909`、`situation.controller.renderSummary@915`、`createUiFixture@919` 補助 `createUiFixture@824` | `916 equal(situation.elements.summaryCount.textContent, 文字列)`、`925 equal(chat.elements.summaryCount.textContent, 文字列)` ／ 916–917,925 | 1 合格 |
| `1026:1` real sessions prepare multi-operation memories without mutating scopes before one commit | `createRealSessionFixture@1027`、`fixture.getSessions@1028`、`fixture.getSessions@1029` 補助 `createRealSessionFixture@928`、`createUiFixture@824` | `1046 equal(prepared.rejectedBatch, false)`、`1091 strictEqual(fixture.getSessions().a.memoryScopes, rejectedScope)` ／ 1046–1053,1057,1061,1065–1066,1070,1074,1088–1091 | 1 合格 |
| `1094:1` UI connection keeps automatic mutation, render, and notification ordering | `createUiFixture@1095`、`fixture.controller.applyUpdates@1096`、`fixture.events.indexOf@1102` 補助 `createUiFixture@824` | `1105 ok(automaticIndex>=0)`、`1139 deepEqual(fixture.events, [])` ／ 1105–1108,1117–1118,1131–1132,1139 | 1 合格 |
| `1142:1` manual add uses manual mutation without automatic mutation | `createUiFixture@1143`、`fixture.elements.addForm.dispatch@1146`、`fixture.events.filter@1148` 補助 `createUiFixture@824` | `1147 equal(….a.memoryScopes[文字列][0].text, 文字列)`、`1149 equal(fixture.events.includes(文字列), false)` ／ 1147–1149 | 1 合格 |
| `1152:1` manual memory add and edit commit normalized text and preserve rejected drafts | `createUiFixture@1153`、`fixture.elements.addText.dispatch@1156`、`fixture.elements.addForm.dispatch@1157` 補助 `createUiFixture@824` | `1158 equal(….sessions.a.memoryScopes[文字列].length, 0)`、`1189 equal(fixture.events.filter(関数).length, 2)` ／ 1158–1161,1166–1167,1171–1173,1181–1183,1187–1189 | 1 合格 |
| `1192:1` important-memory editor counts code points without native UTF-16 maxlength | `createUiFixture@1193`、`fixture.elements.addText.dispatch@1197`、`fixture.elements.addForm.dispatch@1199` 補助 `createUiFixture@824` | `1195 equal(fixture.elements.addText.maxLength, -1)`、`1220 equal(….a.memoryScopes[文字列][0].text, 文字列)` ／ 1195,1198,1200,1205–1208,1216,1220 | 1 合格 |

#### browser-medium-memories.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-medium-memories.test.js)。直接import `../test-support/app-dialog-fixture.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `88:1` source hashes distinguish situation input kinds without changing legacy input | 登録引数 88–98 | `92 notEqual(medium.hashSourceTurns([legacy]), medium.hashSourceTurns([direction]))`、`94 equal(medium.hashSourceTurns([legacy]), medium.hashSourceTurns([{…,situation}]))` ／ 92–94 | 1 合格 |
| `262:1` a failed batch is isolated while later turns continue automatically | `medium.createEmptyState@263` | `273 deepEqual(state.pendingStreams.map(関数), [{status,turns},{status,turns}])`、`307 equal(state.entries.length, 2)` ／ 273,280,284,288–291,300,306–307 | 1 合格 |
| `310:1` real editor buttons use the app's one summary controller for retry and resummary | `fs.readFileSync@311`、`medium.createEmptyState@315`、`window.CharacterChatModules.mediumMemorySummaryFlow.createController@321` 補助 `createEditorFixture@183`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 344–345,347,351 | `314 ok(retry&&rerun, 文字列)`、`371 equal(shared.entries[0].summary, 文字列)` ／ 314,353,355–359,362,366–367,370–371 | 1 合格 |
| `377:1` multiple failures remain independent and a retry targets one batch | `medium.createEmptyState@378` | `388 equal(state.pendingStreams.length, 2)`、`405 deepEqual(….pendingStreams[0].turns.map(関数), [文字列,文字列,文字列,…])` ／ 388–391,404–405 | 1 合格 |
| `410:1` legacy v18 failed streams split after the attempted batch | `medium.normalizeState@411` | `425 deepEqual(state.pendingStreams.map(関数), [{status,turns},{status,turns}])` ／ 425 | 1 合格 |
| `434:1` pending turns are deduplicated and sorted before the newest context limit | `medium.normalizeState@467` | `475 deepEqual(selected.map(関数), [文字列,文字列,文字列,…])`、`479 deepEqual(source, before)` ／ 475,479 | 1 合格 |
| `482:1` invalid pending-turn timestamps stay before valid timestamps without throwing | `medium.normalizeState@483` | `504 deepEqual(selected.map(関数), [文字列,文字列])` ／ 504 | 1 合格 |
| `507:1` failed batches stop at the configured limit and can be explicitly discarded | `medium.createEmptyState@509` 条件・反復 511 | `521 equal(medium.countFailedBatches(state,limitedRules), 2)`、`544 equal(state.pendingStreams.some(関数), false)` ／ 521–522,532–533,542–544 | 1 合格 |
| `547:1` reserved source turns are not enqueued twice after a load-time recalculation | `medium.normalizeState@549` | `568 equal(recalculated.entries.length, 1)`、`569 equal(recalculated.pendingStreams.length, 0)` ／ 568–569 | 1 合格 |
| `572:1` joint summaries are retained while either participant still has room | `medium.normalizeState@590` | `595 deepEqual(state.entries.map(関数), [文字列,文字列])` ／ 595 | 1 合格 |
| `598:1` editor save canonicalizes tabs and rejects other controls before mutation | `createEditorFixture@599`、`control.dispatch@609`、`controls.save.dispatch@611` 補助 `createEditorFixture@183`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 603,629,638 | `614 equal(saved.summary, 文字列)`、`651 match(rejected.elements.status.textContent, 正規表現)` ／ 614–619,622–624,645–651 | 1 合格 |
| `658:1` medium-memory editor uses code-point limits and retains one-code-point 🌸 without native maxlength | `medium.normalizeEditableText@665`、`createEditorFixture@666`、`control.dispatch@680` 補助 `createEditorFixture@183`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 675,677 | `665 equal(medium.normalizeEditableText(文字列,2), 文字列)`、`697 deepEqual(saved.unresolvedItems, [文字列])` ／ 665,678,684–686,695–697 | 1 合格 |
| `703:1` source-turn time, not summary processing time, determines stable retention order | `medium.normalizeState@743`、`medium.normalizeState@762` | `745 deepEqual(state.entries.map(関数), [文字列,文字列,文字列,…])`、`769 deepEqual(tied.entries.map(関数), [文字列,文字列])` ／ 745,752,755,760,769 | 1 合格 |
| `775:1` old failed retries cannot displace newer source batches from the five-entry context | `medium.createEmptyState@777` 条件・反復 783,798,812 | `785 deepEqual(failed.sourceTurns.map(関数), Array.from({length},関数))`、`829 deepEqual(….selectChatContextForApi(state,{activeCharacterIds,contextTrack,world,…}).entries.map(関数), [文字列,文字列,文字列,…])` ／ 785,807,810,820–822,829 | 1 合格 |
| `839:1` chat context prefers raw history only for complete source overlap | `medium.normalizeState@841` | `868 deepEqual(medium.selectChatContextForApi(state,{…,historyTurnIds}), {entries,excludeTurnIds})`、`879 deepEqual(medium.selectPendingTurnsForApi(state,{…,excludeTurnIds}), [])` ／ 868,877–879 | 1 合格 |
| `885:1` complete raw overlap is removed before the five-entry context limit is selected | `medium.normalizeState@903` | `922 deepEqual(selected.entries.map(関数), [文字列,文字列,文字列,…])` ／ 922 | 1 合格 |
| `927:1` failed batch source ids are available for coordinated raw-history deletion | `medium.createEmptyState@928` | `933 deepEqual(medium.getFailedBatchTurnIds(state,key), [文字列,文字列,文字列,…])`、`936 equal(medium.discardFailedBatch(state,key).pendingStreams.length, 0)` ／ 933,936 | 1 合格 |

#### browser-medium-memory-summary-flow.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-medium-memory-summary-flow.test.js)。本文と配信物に共通するファイル名 `medium-memory-state.js`、`medium-memory-summary-flow.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `71:1` situation summaries carry root identity and every source input kind | `medium.createEmptyState@77`、`h.requests.?.body.sourceTurns.map@84` 接点 ファイルI/O・VM | `81 equal(h.requests.length, 1)`、`86 deepEqual(….state.mediumMemory.entries[0].sourceTurns, h.requests[0].body.sourceTurns)` ／ 81–84,86 | 1 合格 |
| `90:1` a replaced worldline ignores delayed summary success without releasing new busy state | `h.setWorldlineGeneration@98` 接点 ファイルI/O・VM | `97 equal(h.state.busy, true)`、`105 equal(h.events.some(関数), false)` ／ 97,100–102,104–105 | 1 合格 |
| `108:1` an old automatic loop stops at every worldline boundary after delayed success or failure |  条件・反復 109–110 | 下位ケースの成否を集約 111 | 1 合格 |
| `111:13` [boundary]: [outcome] | `h.setWorldlineGeneration@119` 接点 ファイルI/O・VM 外側反復 109–110 | `117 equal(h.requests.length, 1)`、`132 deepEqual(h.events.slice(eventCount), [])` ／ 117,129–132 | 6 合格 08ba2601e8c2, ecf71937a6eb, 6550fc22e131, 9873a2b44763, c53a51583500, fcb91c6e5b0f |
| `138:1` summary success and success outcome reuse | `h.requests.?.body.sourceTurns.map@152`、`h.reset@157` 接点 ファイルI/O・VM | `141 equal(h.requests.length, 1)`、`160 equal(….state.mediumMemory.entries[0].summary, 文字列)` ／ 141–146,149–152,154–155,159–160 | 1 合格 |
| `163:1` failed outcome suppresses automatic resend but permits manual retry | `h.reset@175` 接点 ファイルI/O・VM | `167 equal(h.requests.length, 1)`、`184 equal(h.state.busy, false)` ／ 167–168,170–171,173–174,177–184 | 1 合格 |
| `187:1` resummary failure preserves its entry |  接点 ファイルI/O・VM | `193 equal(h.actions.resummarize(before.id), false)`、`198 equal(h.state.busy, false)` ／ 193–195,197–198 | 1 合格 |
| `201:1` resummary keeps entry identity and never reads or writes the outcome cache | `h.reset@216` 接点 ファイルI/O・VM | `208 equal(h.actions.resummarize(before.id), true)`、`219 equal(….state.mediumMemory.entries[0].summary, 文字列)` ／ 208–209,211–215,218–219 | 1 合格 |
| `223:1` no candidate or missing entry leaves transport and shared state untouched | `medium.createEmptyState@224` 接点 ファイルI/O・VM | `227 equal(h.actions.resummarize(文字列), false)`、`230 equal(h.events.some(関数), false)` ／ 227–230 | 1 合格 |
| `233:1` parse and HTTP errors retain the original source turns and request ID |  接点 ファイルI/O・VM 条件・反復 234 | `240 equal(h.requests.length, 1)`、`246 equal(h.events.some(関数), true)` ／ 240–243,245–246 | 1 合格 |
| `250:1` existing entry reuse precedes a failed outcome and cache keys include scope and source hash | `h.reset@254`、`h.reset@266` 接点 ファイルI/O・VM | `253 equal(h.requests.length, 1)`、`268 equal(h.requests.length, 2)` ／ 253,264–265,268 | 1 合格 |
| `271:1` manual lock refuses both entries without changing busy ownership |  接点 ファイルI/O・VM 条件・反復 274 | `277 equal(h.actions.retryPending(key), false)`、`281 equal(h.events.some(関数), false)` ／ 277–281 | 1 合格 |
| `286:1` automatic processing is capped at ten batches and continues after one failure | `medium.createEmptyState@287` 接点 ファイルI/O・VM | `292 equal(h.requests.length, 10)`、`295 equal(h.requests.length, 11)` ／ 292–293,295 | 1 合格 |
| `298:1` cache retains one hundred outcomes and reading the oldest does not refresh its order | `h.reset@301`、`h.reset@305`、`h.reset@308` 接点 ファイルI/O・VM 条件・反復 300 | `304 equal(h.requests.length, 100)`、`313 equal(h.requests.length, 102)` ／ 304,307,310,313 | 1 合格 |
| `316:1` cached result is copied on storage and on reuse | `h.reset@322` 接点 ファイルI/O・VM | `324 equal(h.requests.length, 1)`、`325 equal(….state.mediumMemory.entries[0].summary, 文字列)` ／ 324–325 | 1 合格 |
| `328:1` recording the same cache key again moves it to the newest position | `h.reset@335`、`h.reset@339`、`h.reset@349` 接点 ファイルI/O・VM 条件・反復 334 | `332 equal(h.requests.length, 1)`、`359 equal(….state.mediumMemory.entries[0].summary, 文字列)` ／ 332–333,338,341–342,346–348,351,354–355,358–359 | 1 合格 |
| `362:1` a matching source hash in a different stream scope does not reuse the outcome | `h.reset@365` 接点 ファイルI/O・VM | `368 equal(h.requests.length, 2)` ／ 368 | 1 合格 |
| `371:1` failed batch limit and rules are read when each operation runs | `h.setRules@375`、`h.setRules@381` 接点 ファイルI/O・VM | `376 equal(h.actions.blockNewChat(), true)`、`382 equal(h.actions.blockNewChat(), false)` ／ 376,378–379,382 | 1 合格 |
| `385:1` automatic processing stops when a failure reaches the limit mid-loop | `h.requests.?.body.sourceTurns.map@395`、`control.requests.?.body.sourceTurns.map@416` 接点 ファイルI/O・VM | `394 equal(h.requests.length, 1)`、`420 equal(control.state.mediumMemory.entries.length, 1)` ／ 394–395,398–400,404,407–408,415–416,418,420 | 1 合格 |
| `423:1` manual completion uses current state and rules after the response arrives | `h.setRules@438` 接点 ファイルI/O・VM | `429 equal(h.requests.length, 1)`、`450 equal(Chain, 文字列)` ／ 429–430,443–448,450 | 1 合格 |
| `454:1` manual pre-request exception propagates and still releases its own busy state |  接点 ファイルI/O・VM | `461 rejects(h.actions.retryPending(key), 関数)`、`465 equal(h.requests.length, 0)` ／ 461–462,464–465 | 1 合格 |
| `468:1` factory construction does not read state or rules or start UI work | `fs.readFileSync@469`、`vm.runInNewContext@471`、`context.window.CharacterChatModules.mediumMemorySummaryFlow.createController@474` 接点 ファイルI/O・VM | `482 deepEqual(Object.keys(controller), [文字列,文字列,文字列,…])`、`485 equal(calls, 0)` ／ 482,485 | 1 合格 |

#### browser-message-references.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-message-references.test.js)。本文と配信物に共通するファイル名 `character-mentions.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `55:1` character selection revalidates changed catalog, participants and busy state | `h.list.fire@64` 接点 VM 条件・反復 56,61–63 | `60 equal(row.textContent, 文字列)`、`65 equal(h.input.value, 文字列)` ／ 60,65 | 1 合格 |
| `70:3` second character replaces overlapping short name via [selection] | `h.input.setSelectionRange@74`、`h.input.fire@74`、`h.input.addEventListener@76` 接点 VM 外側反復 69 条件・反復 79 | `75 deepEqual(h.list.children.map(関数), [文字列])`、`85 equal(h.list.children.length, 0)` ／ 75,78,81–85 | 2 合格 321fedb15e2b, 800af7cce7b6 |
| `89:1` real app registers one controller with mixed names, keyboard, IME and tap selection | `h.input.fire@94`、`h.input.fire@96`、`h.input.fire@97` 接点 VM | `91 equal(h.list.children.length, 4)`、`107 equal(h.list.children.length, 0)` ／ 91–96,100–101,103,105–107 | 1 合格 |
| `110:1` choosing enables only items; busy, failed, changed owners and stale blur cannot select old rows | `h.input.fire@114`、`h.controller.close@114`、`h.input.focus@114` 接点 VM 条件・反復 115 | `112 equal(h.list.children.length, 0)`、`120 equal(h.list.children[0].textContent, 文字列)` ／ 112–113,115,117–120 | 1 合格 |
| `123:1` candidate insertion respects maxlength, independent limits and repeats | `h.input.fire@125`、`h.input.fire@128` 接点 VM | `125 equal(h.input.value, 文字列)`、`128 equal(h.input.value, 文字列)` ／ 125,127–128 | 1 合格 |
| `133:5` long third item survives a short-name match and resolves after [selection], choosing=[choosing] | `h.input.setSelectionRange@144`、`h.input.fire@145`、`h.input.addEventListener@149` 接点 VM 外側反復 131–132 条件・反復 138,150 | `140 deepEqual(h.list.children.map(関数), [文字列])`、`170 deepEqual(h.list.children.map(関数), [文字列])` ／ 140,146–147,152,157–159,161–163,165,168,170 | 4 合格 64ecacf13820, db49fd627980, 4aff7eb5edfe, d52a10ee3661 |

#### browser-participant-change-flow.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-participant-change-flow.test.js)。直接import `../test-support/app-dialog-fixture.js`。本文と配信物に共通するファイル名 `character-visuals.js`、`participant-change-flow.js`、`state-lifecycle.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `190:1` playing primary change uses effective character and preserves registration and history | `fixture.controller.changePrimary@193`、`fixture.events.filter@202`、`fixture.events.indexOf@203` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `193 equal(fixture.controller.changePrimary(文字列), true)`、`204 equal(fixture.state.dirty, true)` ／ 193–204 ／ 委譲 test/browser-participant-change-flow.test.js:132 | 1 合格 |
| `207:1` scene swap applies both images and keeps the former primary as secondary | `fixture.controller.changePrimary@215`、`fixture.events.filter@220`、`fixture.events.filter@222` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `215 equal(fixture.controller.changePrimary(文字列), true)`、`239 deepEqual(plain(fixture.sessions), sessions)` ／ 215–220,222,224–239 ／ 委譲 test/browser-participant-change-flow.test.js:132 | 1 合格 |
| `242:1` scene swap keeps primary success when only secondary image fails | `fixture.controller.changePrimary@248`、`fixture.events.includes@253`、`fixture.events.filter@254` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 244 | `248 equal(fixture.controller.changePrimary(文字列), true)`、`254 equal(fixture.events.filter(関数).length, 1)` ／ 248–254 ／ 委譲 test/browser-participant-change-flow.test.js:132 | 1 合格 |
| `257:1` scene swap keeps primary success when secondary preparation fails | `fixture.controller.changePrimary@262`、`fixture.events.includes@265` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `262 equal(fixture.controller.changePrimary(文字列), true)`、`265 ok(fixture.events.includes(文字列))` ／ 262–265 ／ 委譲 test/browser-participant-change-flow.test.js:132 | 1 合格 |
| `269:3` primary [failure] restores all visible and worldline state | `requests.map@274`、`elements.characterImage.setAttribute@280`、`fixture.controller.changePrimary@287` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 268 条件・反復 272–273,282 | `287 equal(fixture.controller.changePrimary(文字列), false)`、`293 equal(fixture.state.busy, false)` ／ 287–293 ／ 委譲 test/browser-participant-change-flow.test.js:132 | 4 合格 a41a4e77134f, ad3bb156a7bb, 101d2ae3ddff, e276bf51d6cd |
| `297:1` secondary add, replace and leave update participant and latest turn once each | `fixture.controller.changeSecondary@299`、`fixture.controller.changeSecondary@302`、`fixture.controller.changeSecondary@304` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `299 equal(fixture.controller.changeSecondary(文字列), true)`、`309 equal(fixture.events.filter(関数).length, 3)` ／ 299–309 ／ 委譲 test/browser-participant-change-flow.test.js:132 | 1 合格 |
| `313:3` secondary [failure] restores previous participant, image and background | `requests.map@318`、`elements.secondaryCharacterImage.setAttribute@324`、`fixture.controller.changeSecondary@332` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 312 条件・反復 316–317,326 | `332 equal(fixture.controller.changeSecondary(文字列), false)`、`338 equal(fixture.events.includes(文字列), false)` ／ 332–338 ／ 委譲 test/browser-participant-change-flow.test.js:132 | 4 合格 c35e6d984fff, 10ed86617b5f, dd640f15bd24, 605ede0cc85e |
| `342:1` busy, failed request and non-scene guards reject changes before visual preparation | `fixture.controller.changeSecondary@344`、`fixture.controller.changeSecondary@347`、`fixture.controller.changePrimary@348` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `344 equal(fixture.controller.changeSecondary(文字列), false)`、`354 equal(fixture.events.some(関数), false)` ／ 344,347–348,351–354 ／ 委譲 test/browser-participant-change-flow.test.js:132 | 1 合格 |
| `358:1` failed change removes only a session created for its candidate |  補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `361 equal(primary.controller.changePrimary(文字列), false)`、`369 ok(secondary.sessions.a)` ／ 361–363,367–369 ／ 委譲 test/browser-participant-change-flow.test.js:132 | 1 合格 |
| `372:1` cancelled primary preparation cannot mutate or release a later owner | `requests.map@376`、`fixture.controller.changePrimary@379`、`fixture.controller.isPrimaryPending@380` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 375 | `380 equal(fixture.controller.isPrimaryPending(), true)`、`389 equal(fixture.events.filter(関数).length, 1)` ／ 380–381,384–389 ／ 委譲 test/browser-participant-change-flow.test.js:132 | 1 合格 |
| `392:1` second selection is rejected while image preparation owns the operation | `requests.map@396`、`fixture.controller.changeSecondary@398`、`fixture.controller.isSecondaryPending@399` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `399 equal(fixture.controller.isSecondaryPending(), true)`、`404 equal(fixture.controller.isSecondaryPending(), false)` ／ 399–401,403–404 ／ 委譲 test/browser-participant-change-flow.test.js:132 | 1 合格 |
| `407:1` cancel during primary apply restores the tentative state and drops late image work | `canCommit@411`、`fixture.controller.changePrimary@414`、`setImmediate@415` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `416 equal(fixture.state.character.id, 文字列)`、`422 equal(fixture.events.some(関数), false)` ／ 416,418,420–422 ／ 委譲 test/browser-participant-change-flow.test.js:132 | 1 合格 |
| `426:3` primary [failure] notification awaits acknowledgement after rollback and session cleanup | `h.dialogs.elements.close.fire@438` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 425 | `433 equal(h.dialogs.elements.dialog.open, true)`、`440 deepEqual(snapshot(h), before)` ／ 433–440 ／ 委譲 test/browser-participant-change-flow.test.js:132 | 3 合格 3bf193866d51, 3f8e49a42777, cf73d063101f |
| `444:1` actual app and direct controller share one failed-request notice without acquiring operation ownership | `h.dialogs.elements.confirm.fire@457` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `454 equal(h.dialogs.elements.dialog.open, true)`、`461 equal(h.controller.isPrimaryPending(), false)` ／ 454–456,459–461 ／ 委譲 test/browser-participant-change-flow.test.js:132 | 1 合格 |
| `464:1` late primary notification cannot unlock a newer visual operation |  補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `473 equal(old, false)`、`477 equal(h.state.busy, false)` ／ 473–475,477 ／ 委譲 test/browser-participant-change-flow.test.js:132 | 1 合格 |
| `480:1` primary notice display failure falls back visibly and does not retain operation ownership |  補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `483 equal(h.controller.changePrimary(文字列), false)`、`486 ok(h.events.some(関数))` ／ 483–486 ／ 委譲 test/browser-participant-change-flow.test.js:132 | 1 合格 |
| `489:1` app loads and assembles the flow after latest-turn callbacks and routes only playing changes | `Function(SpreadElement,書式(source))@530` 条件・反復 522 | `491 ok(scriptPosition>html.indexOf(文字列))`、`537 equal(captured.invalidateLatestTurn, dependencies.invalidateLatestTurn)` ／ 491–492,494,496,498–501,533–537 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `makeHarness@50` | `132 ok(helperStart>=0&&helperEnd>helperStart)` | 132 |

#### browser-secret-profile.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-secret-profile.test.js)。直接import `../test-support/app-dialog-fixture.js`。本文と配信物に共通するファイル名 `chat-customization-draft.js`、`secret-profile.js`、`synopsis.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `115:1` secret profile rejects direct hidden open and submit until the situation lock is released | `fixture@117`、`app.controller.open@120`、`app.elements.form.dispatch@122` 補助 `fixture@50`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `121 equal(app.elements.dialog.open, false)`、`134 equal(app.saved[0].text, 文字列)` ／ 121,123–124,128,133–134 | 1 合格 |
| `150:1` secret discard waits, preserves the draft on cancel, and rejects a previous open's approval | `fixture@151`、`app.controller.open@152`、`input.dispatch@154` 補助 `fixture@50`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `157 equal(app.elements.dialog.open, true)`、`165 equal(app.applied, 0)` ／ 157,159,165 | 1 合格 |
| `168:1` each text edit clears rechecked knowledge and commits atomically | `fixture@169`、`f.controller.open@170`、`input.dispatch@173` 補助 `fixture@50`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `174 deepEqual(f.saved[0].knownCharacterIds, [文字列])`、`183 deepEqual(f.saved, [{id,text,knownCharacterIds}])` ／ 174–175,180,182–183 | 1 合格 |
| `186:1` child secret edit history applies hidden recognition removal after change or restore | `fixture@197`、`changed.controller.open@200`、`changedInput.dispatch@203` 補助 `fixture@50`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・模擬ダイアログ環境・ファイルI/O | `205 deepEqual(changed.saved[0].knownCharacterIds, [])`、`275 deepEqual(new Set, new Set)` ／ 205,217,219–220,234,236–237,249–250,264,266,275 | 1 合格 |
| `279:1` item and global masters track mixed knowledge and change only their draft scope | `fixture@280`、`f.controller.open@284`、`.?.dispatch@290` 補助 `fixture@50`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `285 deepEqual(f.masters().map(関数), [[false,false],[false,true]])`、`317 deepEqual(f.saved.map(関数), [[],[文字列]])` ／ 285,287–288,291–292,296–297,301,304–305,308–309,312–313,316–317 | 1 合格 |
| `320:1` individual edits, text changes, add and remove keep both master levels in sync | `fixture@321`、`f.controller.open@322`、`.?.dispatch@325` 補助 `fixture@50`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `323 deepEqual([….masters()[0].checked,….masters()[0].indeterminate], [true,false])`、`345 deepEqual(f.saved, [{id,text,knownCharacterIds}])` ／ 323,326–327,331–332,335,338,340,342–345 | 1 合格 |
| `348:1` empty entry cannot apply and focuses its expanded text input | `fixture@349`、`f.controller.open@350`、`f.elements.addButton.dispatch@353` 補助 `fixture@50`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `351 equal(f.elements.allKnownCheckbox.disabled, true)`、`359 equal(….elements.items.querySelector(文字列).focused, true)` ／ 351–352,355,357–359 | 1 合格 |
| `362:1` entry and text limits reject overflow without touching committed secrets | `fixture@363`、`f.controller.open@364`、`f.elements.addButton.dispatch@365` 補助 `fixture@50`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 365,370 | `366 equal(f.elements.items.children.length, 10)`、`378 deepEqual(f.saved, [])` ／ 366–367,369,376–378 | 1 合格 |
| `381:1` adding entries works when the browser has no crypto.randomUUID | `fixture@382`、`f.controller.open@383`、`f.elements.addButton.dispatch@384` 補助 `fixture@50`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `388 equal(ids.length, 2)`、`390 ok(ids.every(関数))` ／ 388–390 | 1 合格 |

#### browser-situation-mode.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-situation-mode.test.js)。直接import `../test-support/browser-situation-fixture.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `20:1` home exposes six ordered actions and routes situation independently | `readFile@21`、`loadSituationBrowserModules@37`、`modules.homeScreen.createController@43` 補助 `loadSituationBrowserModules@test-support/browser-situation-fixture.js:103` 接点 ファイルI/O・VM | `32 ok(current>previous, 書式(id))`、`56 equal(…(…).filter(関数).every(関数), true)` ／ 32,35,54,56 | 1 合格 |
| `60:1` situation request projection keeps common context and removes player-only fields | `loadSituationBrowserModules@61`、`modules.chatRequest.createBuilder@62`、`builder.buildPayload@103` 補助 `loadSituationBrowserModules@test-support/browser-situation-fixture.js:103` 接点 VM・ファイルI/O | `104 equal(payload.playStyle, situation)`、`126 equal(chat.participantStates[0].relationship, 文字列)` ／ 104–109,111,117,123–126 | 1 合格 |
| `129:1` situation save projection owns version while old saves keep their shape | `loadSituationBrowserModules@130`、`lifecycle.buildSave@159`、`lifecycle.projectLoadedSave@162` 補助 `loadSituationBrowserModules@test-support/browser-situation-fixture.js:103` 接点 VM・ファイルI/O | `160 equal(situation.situationVersion, 1)`、`171 throws(関数, 正規表現)` ／ 160–161,163–166,170–171 | 1 合格 |
| `175:1` latest situation turn offers edit and regeneration as a new direction | `loadSituationBrowserModules@176`、`modules.latestTurn.createController@191`、`requests.push@211` 補助 `loadSituationBrowserModules@test-support/browser-situation-fixture.js:103` 接点 VM・ファイルI/O 条件・反復 228 | `222 equal(userAction.classList.contains(文字列), false)`、`231 deepEqual(structuredClone(request.situation), {version,inputKind})` ／ 222–223,225,227,229,231 | 1 合格 |
| `235:1` actual app availability wiring follows latest direction edit without a continuation control | `loadSituationBrowserModules@236`、`readSituationAppFunction@256`、`modules.latestTurn.createController@268` 補助 `loadSituationBrowserModules@test-support/browser-situation-fixture.js:103`、`readSituationAppFunction@test-support/browser-situation-fixture.js:126` 接点 VM・ファイルI/O | `296 equal(send.disabled, false)`、`317 equal(send.disabled, false)` ／ 296,298–300,302–303,308–310,315–317 | 1 合格 |
| `320:1` actual situation rendering shows the empty guide for the current character scope | `loadSituationBrowserModules@321`、`readSituationAppFunction@323`、`readSituationAppFunction@324` 補助 `loadSituationBrowserModules@test-support/browser-situation-fixture.js:103`、`readSituationAppFunction@test-support/browser-situation-fixture.js:126` 接点 VM・ファイルI/O 条件・反復 349 | `392 equal(elements.messages.children.length, 0)`、`413 equal(elements.situationEmptyState.classList.contains(文字列), true)` ／ 392–393,396–398,401–402,405–406,412–413 | 1 合格 |
| `416:1` P3 UI keeps scene controls, exposes diagnostics, and omits a continuation control | `readFile@418`、`readFile@419`、`readFile@420` 接点 ファイルI/O | `422 match(app, 正規表現)`、`430 match(app, 正規表現)` ／ 422–430 | 1 合格 |
| `433:1` actual app situation lock covers start, runtime, and saved edit but releases for old modes | `readSituationAppFunction@435`、`readSituationAppFunction@436`、`readSituationAppFunction@437` 補助 `readSituationAppFunction@test-support/browser-situation-fixture.js:126` 接点 ファイルI/O | `453 equal(isLocked(), true)`、`464 equal(isLocked(), false)` ／ 453,457–458,460,464 | 1 合格 |
| `467:1` manual fixture support stays inert on import | 登録引数 467–469 | `468 equal(typeofstartManualSituationFixture, function)` ／ 468 | 1 合格 |
| `498:1` manual fixture retains its inputs and every stop failure after preparation fails | `writeFile@505`、`writeFile@521`、`originalRead.call@525` 補助 `startManualSituationFixture@test-support/browser-situation-fixture.js:546`、`recoverSituationServers@481` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 条件・反復 507–508,519,528,533,552,554,558,561,582–583,589,593,598,605 | `555 ok(projectRoot)`、`570 rejects(readFile(path.join(projectRoot,文字列)), {code})`、`599 match(path.basename(sibling), 正規表現)` ／ 555–557,559–561,564–565,567,569–570,572,584–585,599 | 1 合格 |
| `608:1` manual fixture cleans partial acquisition after the mock has started | `originalCreate.apply@622`、`startManualSituationFixture@628`、`readFile@633` 補助 `startManualSituationFixture@test-support/browser-situation-fixture.js:546`、`recoverSituationServers@481` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 条件・反復 616,621,627,641–642,648,652 | `628 rejects(startManualSituationFixture(文字列), 正規表現)`、`644 match(path.basename(projectRoot), 正規表現)` ／ 628–633,643–644 | 1 合格 |
| `655:1` manual mock limits its retryable communication failure to current chat input | `mock.close@657`、`fetch@658`、`post@675` 補助 `currentUserInput@test-support/browser-situation-fixture.js:193`、`mockChatResponse@test-support/browser-situation-fixture.js:198` 接点 HTTP呼出・待受 | `675 equal(post(chatBody,文字列).status, 503)`、`695 match(diagnosticEnvelope.choices[0].message.content, 正規表現)` ／ 675–676,685,687,693,695 | 1 合格 |
| `698:1` manual mock restores its synthetic failed image for an image-only retry | `startManualSituationFixture@699`、`fixture.close@700`、`fixture.urls.find@701` 補助 `startManualSituationFixture@test-support/browser-situation-fixture.js:546`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 HTTP呼出・待受・ファイルI/O・製品関数を直接呼出・実ランタイム生成 | `703 equal(historicalSave.save.playStyle, situation)`、`808 equal(fixture.restoreFailedImage(), false)` ／ 703–705,707–708,711,723,762–763,766,771,773,776,783,788,790,794–795,803–804,806–808 | 1 合格 |

#### browser-story-choices.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-story-choices.test.js)。直接import `../src/domain/story.js`、`../test-support/app-dialog-fixture.js`、`../test-support/script-function-source.js`、`../test-support/stage-one-adventure-fixture.js`、`../test-support/story-ui-fixture.js`。本文と配信物に共通するファイル名 `adventure-settings-configuration.js`、`adventure-settings.js`、`api-client.js`、`asset-restrictions.js`、`character-profiles.js`、`character-sessions.js`、`character-visuals.js`、`collapsible-sections.js`、`item-registrations.js`、`memory-scopes.js`、`scene-images.js`、`state-lifecycle.js`、`story-flow.js`、`story-mode.js`、`synopsis.js`、`viewport.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `65:1` browser ending evaluation mirrors Node boundaries and keeps loop count independent of capped day | `mode.normalizeState@78`、`mode.createEmptyState@78`、`mode.createEndingState@81` 条件・反復 68,70,91,101 | `70 equal(mode.endingConditionMatches(condition,value), matchNodeEnding(condition,value))`、`106 deepEqual(mode.completeBlock(next,config).ending, {…,status,presented})` ／ 70,83–85,87,96–99,106 | 1 合格 |
| `110:1` ending judgement loops use only the current values and agree in browser and Node |  条件・反復 119 | `120 deepEqual(evaluate(ending,[文字列,文字列]), empty(文字列))`、`130 deepEqual(evaluate(guarded,[文字列,文字列]), empty(文字列))` ／ 120–127,130 | 1 合格 |
| `210:3` actual app ending [mode] captures final A after A-B-A, not history tail B or next-day C | `h.elements.storyAdvanceButton.dispatch@213`、`h.dialogs.elements.cancel.fire@214`、`h.elements.storyResultNextButton.dispatch@223` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 209 | `215 deepEqual(h.state, before)`、`233 equal(….elements.storyResult.classList.contains(文字列), true)` ／ 215,218–219,221,224–227,229–233 ／ 委譲 test/browser-story-choices.test.js:156–159,161–162,653,722,735,788 | 2 合格 6efc037eca46, 240a3fcb70ab |
| `237:1` disabled fixed ending background rejects completion atomically before any API or latest-turn invalidation | `h.elements.storyAdvanceButton.dispatch@240`、`h.dialogs.elements.confirm.fire@241` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM | `242 deepEqual(h.state, before)`、`244 match(h.calls.at(-1), 正規表現)` ／ 242–244 ／ 委譲 test/browser-story-choices.test.js:653,722,735,788 | 1 合格 |
| `247:1` a background ending can show a different single central person with breathing master off | `h.elements.storyResultNextButton.dispatch@252` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM | `253 equal(h.elements.storyEndingStage.children.length, 2)`、`260 equal(h.storyFlow.getNextStoryBlockPlan().backgroundId, park)` ／ 253,255–258,260 ／ 委譲 test/browser-story-choices.test.js:156–159,161–162,653,722,735,788 | 1 合格 |
| `264:3` ending image failure [failedSource] retains canon and actions; retry loads images only | `loads.push@267`、`h.elements.storyResultNextButton.dispatch@270`、`h.storyModeController.renderResult@281` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 263 条件・反復 267 | `271 match(h.elements.storyEndingPresentationStatus.textContent, 正規表現)`、`289 equal(h.bodies.length, 1)` ／ 271–278,281,284–285,287–289 ／ 委譲 test/browser-story-choices.test.js:156–159,161–162,653,722,735,788 | 3 合格 95aee7fdfb0a, 5e23b06a1eac, 045ec90aa1d6 |
| `294:3` old ending image completion is discarded after [replacement] | `h.elements.storyResultNextButton.dispatch@298` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 293 条件・反復 297,302,310 | `299 equal(h.state.busy, false)`、`316 equal(h.bodies.length, 1)` ／ 299–301,314–316 ／ 委譲 test/browser-story-choices.test.js:156–159,161–162,653,722,735,788 | 3 合格 0f10106b25dd, a6280446835c, f9f232d53152 |
| `322:3` actual app [mode] freezes reach settings B, resets and unseen candidates before first send C | `h.elements.storyResultNextButton.dispatch@367`、`h.elements.storyResultNextButton.dispatch@369` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 321 条件・反復 356 | `350 equal(h.bodies.length, 0)`、`370 equal(h.bodies[1], fixed)` ／ 350–352,355–359,368,370 ／ 委譲 test/browser-story-choices.test.js:156–159,161–162,653,722,735,788 | 3 合格 d734cd2b3369, bece64b11855, de36bf43f991 |
| `375:3` ending [failure] failure preserves the entire pre-reach state | `h.elements.storyAdvanceButton.dispatch@383`、`h.dialogs.elements.confirm.fire@386` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 374 条件・反復 378–379,381,384,390 | `377 fail(文字列)`、`392 equal(h.calls.filter(関数).length, 1)` ／ 377,387–390,392 ／ 委譲 test/browser-story-choices.test.js:156–159,161–162,653,722,735,788 | 4 合格 c7feef1aa8e6, 5b543ac07ee5, a3476fba4394, 9b75347ba83a |
| `396:1` a reached ending without a fixed request uses the old backgrounds while a new ending uses the current selection | `previouslyReached.elements.storyResultNextButton.dispatch@433`、`legacy.configurationSnapshot.configuration.assetRestrictions.disabledBackgroundIds.includes@439`、`previouslyReached.elements.storyResultNextButton.dispatch@440` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 409 | `421 equal(current.requestVersion, 5)`、`441 deepEqual(bodies[1], bodies[0])` ／ 421–425,434–437,441 ／ 委譲 test/browser-story-choices.test.js:156–159,161–162,653,722,735,788 | 1 合格 |
| `444:1` actual ending flow waits for summary, locks one request, retries identical body and commits only success | `h.elements.storyResultNextButton.dispatch@454`、`h.elements.storyResultNextButton.dispatch@456`、`h.elements.storyEndingSkipButton.dispatch@457` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 448 | `447 equal(url, 文字列)`、`473 equal(h.elements.storyResultNextButton.textContent, 文字列)` ／ 447,451,455,458,460–461,465–470,472–473 ／ 委譲 test/browser-story-choices.test.js:156–159,161–162,653,722,735,788 | 1 合格 |
| `478:5` ending HTTP [status] [nonJson?分岐] failure retains Japanese guidance, retry and skip | `Object.create@490`、`h.elements.storyResultNextButton.dispatch@502`、`h.elements.storyResultNextButton.dispatch@516` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 476–477 | `483 equal(url, 文字列)`、`531 deepEqual(….state.story.ending.event.participantCharacterIds, [])` ／ 483,503–506,509–514,517–521,526–531 ／ 委譲 test/browser-story-choices.test.js:156–159,161–162,653,722,735,788 | 4 合格 559a4a54c682, fee79aaf4769, edd4be86d528, 170c7be7913f |
| `536:1` actual ending skip cancellation is inert and confirmed skip stores no invented experience | `h.elements.storyResultNextButton.dispatch@538`、`h.elements.storyEndingSkipButton.dispatch@540`、`h.dialogs.elements.cancel.fire@541` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM | `541 deepEqual(h.state.story, before)`、`546 deepEqual(….state.story.ending.event.participantCharacterIds, [])` ／ 541,544–546 ／ 委譲 test/browser-story-choices.test.js:156–159,161–162,653,722,735,788 | 1 合格 |
| `549:1` actual ending ignores a response whose story was replaced during the request | `h.elements.storyResultNextButton.dispatch@553` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM | `556 equal(newer.ending.status, decided)`、`556 equal(newer.ending.event, null)` ／ 556 ／ 委譲 test/browser-story-choices.test.js:156–159,161–162,653,722,735,788 | 1 合格 |
| `812:3` ending [mode] name notice uses full safe text, one request and restores focus without changing story or scroll | `h.dialogs.requests.filter@829`、`nameButton.fire@830`、`h.dialogs.requests.filter@831` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 811 条件・反復 815,837–838 | `824 equal(….elements.storyResult.classList.contains(文字列), true)`、`844 equal(h.bodies.length, bodyCount)` ／ 824–827,831–834,836,841–844 ／ 委譲 test/browser-story-choices.test.js:156–159,161–162,653,722,735,788 | 3 合格 355953ec5cb6, e7d559d3655e, 08812787a8df |
| `848:3` ending [mode] main controls keep order and route once; exceptions use the auxiliary row | `h.storyModeController.renderResult@858`、`e.storyEndingImageButton.dispatch@861`、`e.storyResultSaveButton.dispatch@861` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 811 条件・反復 884,886 | `859 deepEqual(visibleActions(e.storyResultMainActions), [e.storyEndingImageButton,e.storyResultNextButton,e.storyResultSaveButton])`、`899 equal(h.dialogs.requests.length, requests)` ／ 859–860,862,864–865,867–868,870–872,875–878,880–882,889–891,895–897,899 ／ 委譲 test/browser-story-choices.test.js:156–159,161–162,653,722,735,788 | 3 合格 10f800e30348, 89f84579299f, 88ac8b2ffca0 |
| `904:3` ending name notice is invalidated after [invalidation], including when queued | `e.storyEndingNameButton.fire@909`、`h.dialogs.requests.at@910`、`e.storyResult.close@912` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 903 条件・反復 906,908,912,914–915,921,925 | `919 equal(oldNotice.signal.aborted, true)`、`927 equal(h.dialogs.requests.length, count)` ／ 919–920,923,927 ／ 委譲 test/browser-story-choices.test.js:156–159,161–162,653,722,735,788 | 4 合格 e71982b906b8, e9e482e9934b, 1388a9c48535, f38f3fa097c2 |
| `934:1` actual app busy wiring leaves ending image requests editable but locks all generation controls while busy | `….elements.sceneImageRequestForm.listeners.get(文字列)@979`、`h.elements.sceneImageRequestForm.listeners.get@979`、`h.setBusy@990` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM 条件・反復 943 | `948 equal(url, 文字列)`、`1029 equal(h.elements.sceneImageRequestInput.value, 文字列)` ／ 948,981–987,992,994,997–998,1007–1008,1010–1012,1015–1018,1020–1021,1024–1026,1028–1029 ／ 委譲 test/browser-story-choices.test.js:653,722,735,788 | 1 合格 |
| `1034:1` actual app [withPresentation?分岐] ending image wiring passes the event, delegates preview and invalidates before the next loop | `optionRequests.push@1070`、`validChoices@1071`、`imageOptions.onSceneImageGenerated@1130` 補助 `validChoices@1225`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 1033 条件・反復 1105,1115 | `1064 equal(url, 文字列)`、`1154 equal(h.elements.storyEndingImage.src, undefined)` ／ 1064–1067,1069,1074,1118–1122,1125–1127,1131,1134–1137,1140–1154 ／ 委譲 test/browser-story-choices.test.js:653,722,735,788 | 2 合格 57ad7e10dbbc, 722f0474d443 |
| `1159:3` actual app scene-end [change] preserves conversation, parameters and latest turn | `h.elements.storyAdvanceButton.dispatch@1161`、`h.elements.storyAdvanceButton.dispatch@1164`、`h.dialogs.elements.confirm.dispatch@1170` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 1158 条件・反復 1165–1167,1169 | `1162 equal(h.dialogs.elements.dialog.open, true)`、`1172 deepEqual(h.calls, [])` ／ 1162–1164,1172 ／ 委譲 test/browser-story-choices.test.js:653,722,735,788 | 5 合格 539d97417998, a5af998b8d93, 2f43435dbfe8, ba34ea86abe0, 0536c5818257 |
| `1176:1` actual scene-end confirmation commits parameters once and waits for a separate next operation | `h.elements.storyAdvanceButton.dispatch@1178`、`h.elements.storyAdvanceButton.dispatch@1179`、`h.dialogs.elements.confirm.fire@1180` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1181 equal(h.completions(), 1)`、`1184 deepEqual(h.calls, [文字列])` ／ 1181–1184 ／ 委譲 test/browser-story-choices.test.js:653,722,735,788 | 1 合格 |
| `1188:3` actual candidate-button [change] never overwrites a newer input or sends a request | `h.elements.storyChoices.children.?.dispatch@1190`、`h.elements.messageInput.dispatch@1194`、`h.elements.messageInput.dispatch@1195` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM 外側反復 1187 条件・反復 1193,1197–1199,1201 | `1191 equal(h.dialogs.elements.dialog.open, true)`、`1207 equal(h.elements.messageInput.focusCount??0, 0)` ／ 1191–1192,1205–1207 ／ 委譲 test/browser-story-choices.test.js:653,722,735,788 | 6 合格 3bdaddab92fe, 190d315af3a0, 1edcb1ffe064, ca567e0da298, 5370e8528808, 35dcded3cc7f |
| `1211:1` actual candidate acceptance transcribes exactly one choice without sending or focusing the input | `h.elements.storyChoices.children.?.dispatch@1213`、`h.elements.storyChoices.children.?.dispatch@1214`、`h.dialogs.elements.confirm.fire@1216` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90`、`validChoices@1225` 接点 ファイルI/O・模擬ダイアログ環境・VM | `1215 equal(h.dialogs.requests.length, 1)`、`1222 equal(h.dialogs.requests.length, 1)` ／ 1215,1217–1219,1222 ／ 委譲 test/browser-story-choices.test.js:653,722,735,788 | 1 合格 |
| `1289:1` fixed world retention keeps both tracks and directed ownership for each participant | `Function(文字列,fs.readFileSync(path.join(gameRoot,文字列),文字列))@1291`、`fs.readFileSync@1291`、`windowObject.CharacterChatModules.characterSessions.createController@1303` 接点 ファイルI/O 条件・反復 1293,1317 | `1315 deepEqual(world, worldBefore)`、`1326 deepEqual(session.characterRelationshipScopes, {key})` ／ 1315–1316,1319–1321,1325–1326 | 1 合格 |
| `1333:1` story option request keeps exact JSON order and one-entry request ID replay | `createRequestFixture@1334`、`fixture.functions.prepareStoryOptionsRequest@1340`、`fixture.functions.prepareStoryOptionsRequest@1341` 補助 `createRequestFixture@1239`、`validChoices@1225` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1342 equal(second.bodyText, first.bodyText)`、`1366 equal(….parse(….bodyText).secretProfile[0].text, 文字列)` ／ 1342–1344,1359,1362,1365–1366 | 1 合格 |
| `1369:1` real api client preserves replay after failure and prioritizes JSON parse errors | `createRequestFixture@1373`、`validChoices@1378`、`fixture.functions.requestStoryOptions@1382` 補助 `createRequestFixture@1239`、`validChoices@1225` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1377 | `1382 rejects(fixture.functions.requestStoryOptions(story), 関数)`、`1405 rejects(httpFailure.functions.requestStoryOptions(story), 正規表現)` ／ 1382–1386,1396,1400,1405 | 1 合格 |
| `1408:1` story option validation uses request-time backgrounds and rejects each invalid shape | `createRequestFixture@1410`、`fixture.functions.requestStoryOptions@1413`、`fixture.setAllowed@1417` 補助 `createRequestFixture@1239`、`validChoices@1225` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1416,1444 | `1422 deepEqual(requesting, validChoices(文字列))`、`1445 throws(関数, 正規表現)` ／ 1422,1429,1445 | 1 合格 |
| `1452:1` result phase disables the message controls while the result action is the sole advance path | `functions.refreshMessageSendAvailability@1459` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1459 equal(functions.refreshMessageSendAvailability(), true)`、`1461 equal(elements.messageInput.disabled, true)` ／ 1459–1461 | 1 合格 |
| `1584:1` prepare choices exposes waiting state before delayed choices and preserves unrelated story fields | `createPrepareFixture@1586`、`fixture.functions.prepareStoryChoices@1587`、`setImmediate@1589` 補助 `createPrepareFixture@1464`、`validChoices@1225` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1588 | `1590 equal(fixture.state.busy, true)`、`1612 equal(fixture.calls.at(-1), 文字列)` ／ 1590–1600,1607–1612 | 1 合格 |
| `1615:1` prepare choices selects the first anchor and rejects missing anchors | `createPrepareFixture@1616`、`createPrepareFixture@1621` 補助 `createPrepareFixture@1464`、`validChoices@1225` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1618 equal(fallback.state.character.id, primary)`、`1622 rejects(missing.functions.prepareStoryChoices(), 正規表現)`、`1626 deepEqual(missing.calls, [文字列,文字列,文字列])` ／ 1618–1619,1622,1626 | 1 合格 |
| `1629:1` morning background false, throw, and delay stop before choice reset or request | `createPrepareFixture@1634`、`fixture.functions.prepareStoryChoices@1636`、`fixture.calls.some@1641` 補助 `createPrepareFixture@1464`、`validChoices@1225` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1630,1648 | `1635 rejects(fixture.functions.prepareStoryChoices(fixture.options), expected)`、`1657 equal(delayed.state.story.phase, choosing)` ／ 1635,1640–1642,1650–1651,1657 | 1 合格 |
| `1660:1` choice request rejection keeps the waiting state and always clears busy | `createPrepareFixture@1662`、`fixture.functions.prepareStoryChoices@1664` 補助 `createPrepareFixture@1464`、`validChoices@1225` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1663 rejects(fixture.functions.prepareStoryChoices(), 関数)`、`1670 equal(fixture.state.busy, false)` ／ 1663,1667–1670 | 1 合格 |
| `1832:1` public next-block choice request rejects parse and HTTP failures without committing | `createPublicChoiceFixture@1837`、`fixture.flow.prepareNextStoryBlock@1838`、`fixture.calls.filter@1842` 補助 `createPublicChoiceFixture@1673`、`validChoices@1225` 条件・反復 1833 | `1838 rejects(fixture.flow.prepareNextStoryBlock(), expected)`、`1844 equal(fixture.calls.some(関数), false)` ／ 1838–1844 | 1 合格 |
| `1848:1` public next-block choice request keeps summary pending and validates request-time backgrounds | `createPublicChoiceFixture@1850`、`fixture.flow.prepareNextStoryBlock@1852`、`setImmediate@1854` 補助 `createPublicChoiceFixture@1673`、`validChoices@1225` 条件・反復 1853 | `1855 equal(fixture.state.story, fixture.previousStory)`、`1870 ok(fixture.calls.findIndex(関数)<fixture.calls.indexOf(文字列))` ／ 1855–1858,1860–1861,1867–1870 | 1 合格 |
| `1874:1` public next-block morning background failure suppresses choice commit after one request | `createPublicChoiceFixture@1876`、`fixture.flow.prepareNextStoryBlock@1877`、`fixture.calls.filter@1881` 補助 `createPublicChoiceFixture@1673`、`validChoices@1225` 条件・反復 1875 | `1877 rejects(fixture.flow.prepareNextStoryBlock())`、`1883 equal(fixture.calls.includes(文字列), true)` ／ 1877–1883 | 1 合格 |
| `1887:1` public next-block preparation resolves the current allowed background without rewriting its snapshot | `createRuntimeBackgroundFixture@1888`、`request.availableBackgroundIds.includes@1894`、`createRuntimeBackgroundFixture@1906` 補助 `createRuntimeBackgroundFixture@1729`、`loadAssetRestrictionsModule@1233` 条件・反復 1901 | `1892 equal(request.currentBackground, 文字列)`、`1908 rejects(fixture.flow.prepareNextStoryBlock(), expected)`、`1922 equal(unavailable.state.busy, false)` ／ 1892–1898,1908–1914,1919–1922 | 1 合格 |
| `1946:1` result controller uses a modal, preserves focus during redraw, and exposes only its two actions | `windowObject.CharacterChatModules.storyMode.createEmptyState@1959`、`createStoryControllerElements@1971`、`windowObject.CharacterChatModules.storyMode.createController@1988` 補助 `createStoryControllerElements@test-support/story-ui-fixture.js:68` | `2008 equal(elements.result.open, true)`、`2051 equal(elements.resultTitle.focusCount, nonResultFocusCount)` ／ 2008–2010,2013–2015,2019,2021,2025–2027,2035–2038,2041–2042,2046–2047,2050–2051 | 1 合格 |
| `2054:1` ending result image action is available only for generated text and keeps preview inside the result | `windowObject.CharacterChatModules.storyMode.createEmptyState@2068`、`windowObject.CharacterChatModules.storyMode.createEndingState@2094`、`createStoryControllerElements@2108` 補助 `createStoryControllerElements@test-support/story-ui-fixture.js:68` 条件・反復 2109 | `2135 equal(elements.endingImageButton.classList.contains(文字列), false)`、`2169 equal(elements.endingImageButton.classList.contains(文字列), true)` ／ 2135–2136,2138–2140,2145–2148,2150,2157–2160,2162,2165,2169 | 1 合格 |
| `2172:1` real story controller, setMode, and character sessions own the prepared waiting state | `windowObject.CharacterChatModules.storyMode.createEmptyState@2198`、`windowObject.CharacterChatModules.characterSessions.createController@2214`、`createStoryControllerElements@2227` 補助 `createStoryControllerElements@test-support/story-ui-fixture.js:68`、`validChoices@1225` 接点 模擬ダイアログ環境・VM・ファイルI/O | `2291 equal(state.mode, scene)`、`2298 equal(state.busy, false)` ／ 2291–2298 | 1 合格 |
| `2442:1` story setup initialization has independent guards and preserves unrelated state | `functions.beginStorySetup@2513`、`functions.beginStorySetup@2520` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 2504,2506–2510 | `2514 deepEqual(state, guarded)`、`2536 equal(catalogBeginCalls, 1)` ／ 2514–2515,2521–2536 | 1 合格 |
| `2539:1` uncustomized setup starts with an available default snapshot and its first choice request | `createCallerFixture@2540`、`fixture.functions.beginStorySetup@2542`、`fixture.functions.getAdventureConfigurationDraft@2543` 補助 `createCallerFixture@2301`、`validChoices@1225` 接点 模擬ダイアログ環境・VM・ファイルI/O | `2548 equal(draft.initialBackgroundId, 文字列)`、`2583 equal(request.currentBackground, 文字列)` ／ 2548–2549,2553–2555,2560,2563,2576–2577,2581–2583 | 1 合格 |
| `2586:1` story setup caller awaits actual choice preparation before closing or reopening setup | `createCallerFixture@2587`、`success.functions.startStoryFromSetup@2588`、`validChoices@2591` 補助 `createCallerFixture@2301`、`validChoices@1225` 接点 模擬ダイアログ環境・VM・ファイルI/O | `2589 equal(success.state.story.status, playing)`、`2599 rejects(failed.functions.startStoryFromSetup({allowedCharacterIds}), 関数)`、`2607 ok(failed.calls.indexOf(文字列)<failed.calls.indexOf(文字列))` ／ 2589–2593,2599,2603–2607 | 1 合格 |
| `2610:1` custom snapshot blocks start from their first configured id and request definition | `createCallerFixture@2626`、`fixture.functions.startStoryFromSetup@2627` 補助 `createCallerFixture@2301`、`validChoices@1225` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 2611 | `2629 equal(fixture.state.story.blockIndex, 0)`、`2633 equal(request.currentBackground, configuration.initialBackgroundId)` ／ 2629–2633 | 1 合格 |
| `2637:1` new story starts reject a block preference disabled by the current asset settings | `functions.normalizeAdventureConfigurationStructure@2654`、`createCallerFixture@2670`、`fixture.functions.startStoryFromSetup@2681` 補助 `createCallerFixture@2301`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `2654 throws(関数, 正規表現)`、`2687 equal(fixture.requestBodies.length, 0)` ／ 2654,2664,2680,2686–2687 | 1 合格 |
| `2690:1` story start keeps validation and anchor failures outside setup recovery | `createCallerFixture@2691`、`invalidWorld.functions.startStoryFromSetup@2696`、`invalidWorld.calls.includes@2702` 補助 `createCallerFixture@2301`、`validChoices@1225` 接点 模擬ダイアログ環境・VM・ファイルI/O | `2695 rejects(invalidWorld.functions.startStoryFromSetup({allowedCharacterIds}), 正規表現)`、`2713 equal(missingAnchor.calls.includes(文字列), false)` ／ 2695,2701–2702,2705,2711–2713 | 1 合格 |
| `2716:1` story block progression covers all five blocks, next day, cap, and input immutability | `storyModule.createEmptyState@2728`、`validChoices@2733`、`validChoices@2734` 補助 `validChoices@1225` 条件・反復 2744,2747 | `2748 equal(current.phase, 文字列)`、`2769 equal(capped.blockId, morning)` ／ 2748–2749,2751,2754–2758,2760,2763,2768–2769 | 1 合格 |
| `2772:1` story state preserves code-point-boundary choices and selected choices | `storyModule.normalizeState@2791`、`storyModule.createEmptyState@2792`、`storyModule.normalizeState@2804` | `2800 deepEqual(accepted.choices, [boundary])`、`2810 equal(rejected.selectedChoice, null)` ／ 2800–2801,2809–2810 | 1 合格 |
| `2813:1` story parameters use frozen block starts, replace pending candidates, and commit once at block end | `storyModule.normalizeState@2839`、`storyModule.createEmptyState@2840`、`storyModule.applyPendingCharacterParameterEndValues@2855` | `2850 deepEqual(initial.characterParameterValues, {primary,secondary})`、`2868 throws(関数, 正規表現)`、`2894 deepEqual(next.pendingCharacterParameterValues, completed.characterParameterValues)` ／ 2850,2854,2862,2864,2868,2877–2879,2887–2889,2891–2894 | 1 合格 |
| `2897:1` advance caller confirms a local result without requesting the next block | `createCallerFixture@2898`、`createCallerFixture@2910` 補助 `createCallerFixture@2301`、`validChoices@1225` 接点 模擬ダイアログ環境・VM・ファイルI/O | `2904 equal(normal.state.story.blockId, morning)`、`2920 equal(morning.calls.includes(文字列), false)` ／ 2904–2908,2917–2920 | 1 合格 |
| `2923:1` advance cancellation is inert and result confirmation is network-free | `createCallerFixture@2924`、`createCallerFixture@2933` 補助 `createCallerFixture@2301`、`validChoices@1225` 接点 模擬ダイアログ環境・VM・ファイルI/O | `2929 deepEqual(cancelled.state.story, before)`、`2938 equal(completed.calls.includes(文字列), false)` ／ 2929–2931,2937–2938 | 1 合格 |
| `2941:35` next [loop?分岐] retries with the full aggregate and commits only on success | `createCallerFixture@2943`、`fixture.functions.advanceStoryBlock@2965`、`fixture.calls.includes@2968` 補助 `createCallerFixture@2301`、`validChoices@1225` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 2941 | `2966 deepEqual(fixture.state.story, before)`、`2979 equal(fixture.requestBodies[1], fixture.requestBodies[0])` ／ 2966–2968,2971–2979 | 2 合格 cf8f3499a6ff, 8ca359ca374f |
| `3066:1` actual app wiring connects setup start, choice, and advance events to real story state | `onConfirm@3074`、`storyModule.createEmptyState@3128`、`windowObject.CharacterChatModules.characterSessions.createController@3172` 補助 `createStoryControllerElements@test-support/story-ui-fixture.js:68`、`createAdventureSettingsAppElements@1925` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 3092,3267,3279–3280,3283,3331,3348,3350,3369,3376,3380,3497,3635,3871 | `3420 equal(elements.customizationStartWorldSettingSelect.value, off)`、`4052 equal(resetCount(), resetsBefore+2)` ／ 3420,3432,3435,3442,3444,3449–3450,3457,3461–3462,3465,3469–3470,3476,3478,3486–3490,3493–3495,3501,3505–3506,3510–3512,3522–3523,3526,3534,3546,3554–3555,3560–3563,3570,3584,3589,3594,3600,3604,3616–3617,3623,3642,3648,3650–3652,3682–3683,3685,3687,3693–3694,3699,3706–3707,3709,3711,3717–3718,3737,3754,3756,3766,3773–3776,3778,3780–3781,3788,3791,3794,3798,3801,3804–3805,3815,3819–3820,3827–3830,3834,3844,3846,3856–3857,3862,3866–3867,3873–3874,3876–3881,3883,3885,3887,3889,3893,3899–3906,3911–3912,3916–3919,3924–3929,3932–3933,3935,3940–3942,3945–3947,3953–3956,3959–3960,3973,3977–3989,3994–3996,3998–4006,4020,4023–4024,4027–4030,4034–4039,4043–4046,4051–4052 ／ 委譲 test/browser-story-choices.test.js:3006,3010,3019 | 1 合格 |
| `4056:1` loop aggregates completed scenes in first appearance order and resets only on circulation | `m.normalizeState@4063`、`m.createEmptyState@4063` 条件・反復 4060,4065 | `4071 deepEqual(state, original)`、`4095 deepEqual(next.loopBackgroundIds, [])` ／ 4071–4078,4081–4082,4086,4089–4095 | 1 合格 |
| `4100:1` loop parameter deltas use the initial and final confirmed values across all definitions | `m.normalizeState@4109`、`m.createEmptyState@4109`、`m.applyPendingCharacterParameterEndValues@4114` 補助 `createStoryControllerElements@test-support/story-ui-fixture.js:68` 条件・反復 4104 | `4124 equal(summary.phase, 文字列)`、`4159 deepEqual(next.loopStartCharacterParameterValues, summary.characterParameterValues)` ／ 4124–4128,4139–4140,4142–4147,4151–4152,4155,4157,4159 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `module/hook` | `26 ok(replayDeclaration, 文字列)` | 26 |
| `completeEndingLoop@153` | `156 equal(h.state.story.phase, 文字列)`、`162 equal(h.elements.storyResultNextButton.textContent, 文字列)` | 156–159,161–162 |
| `confirm@653` | `653 fail(文字列)` | 653 |
| `openEndingRequest@722` | `722 fail(文字列)` | 722 |
| `manualProgressHarness@652` | `735 fail(書式(name))` | 735 |
| `installEndingResultDom@775` | `788 ok(index>=0, 文字列)` | 788 |
| `compileActualStoryWiring@2982` | `3006 ok(wiringStart>=0&&wiringEnd>wiringStart, 文字列)`、`3019 ok(worldSelectionBindingStart>=0&&worldSelectionBindingEnd>worldSelectionBindingStart, 文字列)` | 3006,3010,3019 |

#### browser-story-encounter.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-story-encounter.test.js)。直接import `../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `api-client.js`、`asset-restrictions.js`、`character-mentions.js`、`character-sessions.js`、`chat-flow.js`、`chat-request.js`、`important-memory-state.js`、`item-registrations.js`、`medium-memory-state.js`、`memory-scopes.js`、`save-flow.js`、`state-lifecycle.js`、`story-flow.js`、`story-mode.js`、`visual-context.js`、`worldline.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `252:1` story encounter request fixes exact defaults, order, and request-time background scope | `createRequestFixture@254`、`fixture.functions.requestStoryEncounter@275`、`fixture.functions.prepareStoryEncounterRequest@288` 補助 `createRequestFixture@208` 接点 ファイルI/O | `275 deepEqual(fixture.functions.requestStoryEncounter(story), {participantCharacterIds,background})`、`295 deepEqual(fixture.functions.normalizeStoryEncounter({participantCharacterIds,background},prepared.availableBackgroundIds), {participantCharacterIds,background})` ／ 275,279–281,285,293–295 | 1 合格 |
| `304:1` real api client preserves network, parse, HTTP, and response validation behavior | `createRequestFixture@306`、`network.functions.requestStoryEncounter@308`、`createRequestFixture@314` 補助 `createRequestFixture@208` 接点 ファイルI/O | `307 rejects(network.functions.requestStoryEncounter({}), 関数)`、`347 deepEqual(valid.functions.normalizeStoryEncounter({participantCharacterIds,background},[文字列]), {participantCharacterIds,background})` ／ 307,311,319,323,330,333,340,347 | 1 合格 |
| `356:1` action text resolution preserves explicit selection and deterministic name/background rules |  接点 ファイルI/O | `384 deepEqual(functions.resolveStoryParticipantsFromAction(文字列), [文字列,文字列])`、`390 equal(functions.resolveStoryBackgroundFromAction(文字列), null)` ／ 384,386–387,389–390 | 1 合格 |
| `639:1` real request, sessions, mode switch, visuals, and story state connect in order | `createConnectedFixture@640`、`fixture.functions.beginStorySceneFromAction@641`、`fixture.calls.find@675` 補助 `createConnectedFixture@393`、`createClassList@112` 接点 ファイルI/O | `645 deepEqual(checkpoint, {id})`、`702 equal(fixture.calls.filter(関数).length, 1)` ／ 645–656,659–663,671–675,694–702 | 1 合格 |
| `705:1` begin action passes resolved people and background to the real encounter request | `createConnectedFixture@711`、`fixture.functions.beginStorySceneFromAction@715`、`fixture.calls.find@716` 補助 `createConnectedFixture@393`、`createClassList@112` 接点 ファイルI/O 条件・反復 706 | `717 deepEqual(request.requestedParticipantIds, scenario.people)`、`719 deepEqual(scenario, before)` ／ 717–719 | 1 合格 |
| `723:1` visual preparation failure leaves encounter display state unchanged | `createConnectedFixture@724`、`fixture.functions.applyStoryEncounter@733`、`fixture.calls.includes@746` 補助 `createConnectedFixture@393`、`createClassList@112` 接点 ファイルI/O | `732 rejects(fixture.functions.applyStoryEncounter({participantCharacterIds,background}), 正規表現)`、`746 equal(fixture.calls.includes(文字列), false)` ／ 732,739,746 | 1 合格 |
| `749:1` one-person encounter applies only the primary and clears the secondary display | `createConnectedFixture@750`、`fixture.functions.applyStoryEncounter@755`、`fixture.calls.filter@762` 補助 `createConnectedFixture@393`、`createClassList@112` 接点 ファイルI/O | `759 equal(fixture.state.secondaryCharacterId, null)`、`768 equal(fixture.state.story.phase, choosing)` ／ 759–761,765,767–768 | 1 合格 |
| `771:1` primary and secondary apply failures stop at their respective visual | `createConnectedFixture@772`、`primaryFailure.functions.applyStoryEncounter@776`、`createConnectedFixture@788` 補助 `createConnectedFixture@393`、`createClassList@112` 接点 ファイルI/O | `775 rejects(primaryFailure.functions.applyStoryEncounter({participantCharacterIds,background}), 正規表現)`、`802 deepEqual(secondaryFailure.state.story.currentBackgroundIds, [文字列])` ／ 775,782,786,795,799–802 | 1 合格 |
| `805:1` begin failure restores before rendering and preserves the original error | `createConnectedFixture@807`、`fixture.functions.beginStorySceneFromAction@811`、`fixture.calls.indexOf@814` 補助 `createConnectedFixture@393`、`createClassList@112` 接点 ファイルI/O | `810 rejects(fixture.functions.beginStorySceneFromAction(文字列,文字列), 関数)`、`816 equal(fixture.calls.includes(文字列), false)` ／ 810,814–816 | 1 合格 |
| `819:1` each delayed visual stage blocks later state and work until it settles | `createConnectedFixture@821`、`setImmediate@824`、`createConnectedFixture@837` 補助 `createConnectedFixture@393`、`createClassList@112` 接点 ファイルI/O 条件・反復 823,841 | `825 equal(preparing.state.busy, true)`、`862 equal(applying.state.busy, false)` ／ 825–828,843–846,850–853,861–862 | 1 合格 |
| `865:1` prepare, primary, and secondary visual exceptions stop their exact later stages | `createConnectedFixture@868`、`createConnectedFixture@882`、`fixture.functions.beginStorySceneFromAction@884` 補助 `createConnectedFixture@393`、`createClassList@112` 接点 ファイルI/O 条件・反復 870,880 | `872 rejects(preparePromise, 関数)`、`890 equal(fixture.calls.includes(文字列), target===文字列)` ／ 872,877–878,883,887–890 | 1 合格 |
| `898:1` restore rejection replaces the encounter error, skips render, and still clears busy | `createConnectedFixture@901`、`fixture.calls.push@904`、`fixture.functions.beginStorySceneFromAction@909` 補助 `createConnectedFixture@393`、`createClassList@112` 接点 ファイルI/O | `908 rejects(fixture.functions.beginStorySceneFromAction(文字列,文字列), 関数)`、`913 equal(fixture.state.busy, false)` ／ 908,912–913 | 1 合格 |
| `1150:1` real save flow preserves code-point-boundary story and memory data through load and rebuild | `createConnectedFixture@1159`、`buildStorySave@1208`、`projectCodePointBoundarySaveData@1209` 補助 `createConnectedFixture@393`、`buildStorySave@1018` 接点 ファイルI/O | `1209 deepEqual(projectCodePointBoundarySaveData(save), expected)`、`1218 deepEqual(projectCodePointBoundarySaveData(rebuilt), expected)` ／ 1209,1218 | 1 合格 |
| `1280:1` real save and load preserve three story phases through the next real send entry | `createConnectedFixture@1290`、`buildStorySave@1341`、`compileConnectedSend@1343` 補助 `createConnectedFixture@393`、`buildStorySave@1018` 接点 ファイルI/O・VM 条件・反復 1286,1331,1406 | `1345 equal(sourceConnected.performed.length, 1)`、`1407 ok(….find(関数).importantMemories.some(関数), scenario.label)` ／ 1345,1368–1372,1374,1376,1385–1386,1388–1391,1393,1395,1400,1403,1407 | 1 合格 |
| `1414:1` real save and load keep fixed story backgrounds separate from current asset restrictions | `createConnectedFixture@1415`、`buildStorySave@1438`、`createConnectedFixture@1446` 補助 `createConnectedFixture@393`、`buildStorySave@1018` 接点 ファイルI/O | `1439 deepEqual(save.assetRestrictions, source.state.assetRestrictions)`、`1465 deepEqual(target.state.story.configurationSnapshot, source.state.story.configurationSnapshot)` ／ 1439–1440,1451,1453,1455,1459–1465 | 1 合格 |
| `1469:1` real send waits for real encounter and visuals before clearing or preparing chat | `createConnectedFixture@1472`、`compileConnectedSend@1476`、`connected.functions.sendCurrentMessage@1477` 補助 `createConnectedFixture@393`、`compileConnectedSend@916` 接点 ファイルI/O・VM 条件・反復 1478 | `1480 equal(fixture.elements.messageInput.value, 文字列)`、`1505 ok(fixture.calls.indexOf(文字列)<fixture.calls.indexOf(文字列))` ／ 1480–1482,1490–1493,1500–1505 | 1 合格 |
| `1508:1` real send restores input after an encounter failure but commits after only the secondary image fails | `createConnectedFixture@1510`、`compileConnectedSend@1513`、`connectedEncounter.functions.sendCurrentMessage@1514` 補助 `createConnectedFixture@393`、`compileConnectedSend@916` 接点 ファイルI/O・VM | `1515 equal(encounterFailure.elements.messageInput.value, 文字列)`、`1528 deepEqual(imageFailure.state.story.currentBackgroundIds, [文字列])` ／ 1515–1519,1524–1528 | 1 合格 |
| `1530:1` app story-flow assembly and chat send reach the encounter public entry | `createConnectedFixture@1532`、`Function(SpreadElement,書式(appSource.slice(assemblyStart,assemblyEnd)))@1571`、`compileConnectedSend@1577` 補助 `createConnectedFixture@393`、`compileConnectedSend@916` 接点 ファイルI/O・VM | `1548 fail(文字列)`、`1582 equal(fixture.elements.messageInput.value, 文字列)` ／ 1548,1570,1575,1579–1582 | 1 合格 |
| `1586:1` real story name detection masks item spans but preserves full-catalog @ ownership and selected choices |  接点 ファイルI/O 条件・反復 1604 | `1598 deepEqual(functions.resolveStoryParticipantsFromAction(文字列), [])`、`1612 deepEqual(prepared.selectedChoice, state.story.selectedChoice)` ／ 1598–1602,1605–1606,1611–1612 | 1 合格 |

#### browser-summary-disclosure.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-summary-disclosure.test.js)。直接import `../test-support/story-ui-fixture.js`。本文と配信物に共通するファイル名 `checkpoint-restore.js`、`save-flow.js`、`story-flow.js`、`story-mode.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `106:81` 文字列+failure | `makeFixture@107`、`fixture.prepare@108`、`fixture.controller.render@112` 補助 `makeFixture@14`、`createStoryControllerElements@test-support/story-ui-fixture.js:68` 外側反復 106 | `108 rejects(fixture.prepare())`、`117 deepEqual(fixture.state.story.loopBlockResults, [])` ／ 108–111,113,115–117 ／ 委譲 test/browser-summary-disclosure.test.js:37,40 | 4 合格 65b394cf76f5, 6f869af3fa32, c5beca1552a4, 827376248d30 |
| `119:1` summary rollback preserves closed disclosure while finalized load resets it | `makeFixture@120`、`controller.render@123`、`controller.render@126` 補助 `makeFixture@14`、`createStoryControllerElements@test-support/story-ui-fixture.js:68` | `124 equal(ui.resultAllParameters.open, true)`、`188 equal(ui.resultAllParameters.open, true)` ／ 124,127,176–177,180,188 ／ 委譲 test/browser-summary-disclosure.test.js:37,40 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `makeFixture@14` | `37 equal(ui.resultAllParameters.open, true)`、`40 equal(ui.resultAllParameters.open, false)` | 37,40 |

#### browser-synopsis.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-synopsis.test.js)。直接import `../src/domain/synopsis.js`、`../test-support/app-dialog-fixture.js`。本文と配信物に共通するファイル名 `synopsis.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `37:1` browser synopsis normalization matches the Node contract | `vm.runInNewContext@39`、`browser.normalize@42`、`normalizeNodeSynopsis@42` 接点 VM・製品関数を直接呼出 条件・反復 41 | `42 equal(browser.normalize(value,{maxCharacters}), normalizeNodeSynopsis(value,{maxCharacters}))`、`45 equal(browser.validate(文字列,{maxCharacters}).valid, false)` ／ 42,44–45 | 1 合格 |
| `48:1` synopsis reset clears only the draft and is enabled for saved text | `createFixture@49`、`fixture.controller.open@50`、`fixture.elements.resetButton.dispatch@55` 補助 `createFixture@11`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・模擬ダイアログ環境・ファイルI/O | `51 equal(fixture.elements.resetButton.disabled, false)`、`64 equal(empty.elements.resetButton.disabled, true)` ／ 51–53,56–60,64 | 1 合格 |
| `67:1` synopsis dialog keeps the shared initial heading focus | `createFixture@68`、`fixture.controller.open@69` 補助 `createFixture@11`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・模擬ダイアログ環境・ファイルI/O | `70 equal(fixture.context.document.activeElement, fixture.elements.dialog.heading)`、`71 notEqual(fixture.context.document.activeElement, fixture.elements.input)` ／ 70–71 | 1 合格 |
| `74:1` browser and Node synopsis validation reject forbidden controls at every edge | `vm.runInNewContext@76`、`browser.validate@81`、`normalizeNodeSynopsis@82` 補助 `createFixture@11`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・製品関数を直接呼出・模擬ダイアログ環境・ファイルI/O 条件・反復 79–80 | `81 equal(browser.validate(value,{maxCharacters}).valid, false)`、`82 throws(関数, error.code=synopsis_invalid)`、`94 equal(fixture.elements.input.value, invalidDraft)` ／ 81–82,91–94 | 1 合格 |
| `97:1` synopsis editor keeps normalized no-op drafts local and commits only changed values | `createFixture@98`、`fixture.controller.open@99`、`fixture.elements.input.dispatch@102` 補助 `createFixture@11`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・模擬ダイアログ環境・ファイルI/O | `100 equal(fixture.elements.dialog.open, true)`、`112 equal(fixture.current, 文字列)` ／ 100,103–105,109–112 | 1 合格 |
| `115:1` cancel confirmation preserves input and readonly mode cannot edit | `createFixture@116`、`fixture.controller.open@117`、`fixture.elements.input.dispatch@119` 補助 `createFixture@11`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・模擬ダイアログ環境・ファイルI/O | `122 equal(….dialogs.requests.at(-1).kind, confirm)`、`135 equal(readonly.elements.input.value, 文字列)` ／ 122,125–126,133–135 | 1 合格 |

#### browser-world-settings.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-world-settings.test.js)。直接import `../test-support/app-dialog-fixture.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `character-sessions.js`、`chat-customization-settings.js`、`memory-scopes.js`、`state-lifecycle.js`、`story-flow.js`、`world-settings.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `235:1` all save modes lock real event entrances and keep ownership through the captured completion | `createDirectController@238`、`submit@244`、`inputField@251` 補助 `createDirectController@132`、`submit@212` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 236,248,256,286 | `245 equal(app.state.busy, true)`、`303 equal(inputField(app).value, 文字列)` ／ 245–247,249,251–252,264–270,272–275,283–285,287,290–291,294–298,302–303 | 1 合格 |
| `307:1` save failures preserve input and only create/copy conflicts load a fresh catalog | `createDirectController@312`、`submit@329`、`inputField@336` 補助 `createDirectController@132`、`submit@212` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 308–309,315,323–324 | `331 equal(gets, reload?分岐)`、`342 equal(app.requests.filter(関数).length, 1)` ／ 331–339,341–342 | 1 合格 |
| `347:1` callback exceptions release saves without rolling back a successful mutation | `createDirectController@348`、`savedResult@348`、`submit@350` 補助 `createDirectController@132`、`savedResult@225` 接点 模擬ダイアログ環境・VM・ファイルI/O | `351 equal(app.state.busy, false)`、`356 equal(app.requests.filter(関数).length, 1)` ／ 351–356 | 1 合格 |
| `359:1` lost save ownership and replaced parent contexts cannot affect later state or release another owner | `createDirectController@364`、`submit@370`、`savedResult@371` 補助 `createDirectController@132`、`submit@212` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 360,371–372 | `376 equal(app.coordinator.cancel(operation), true)`、`388 equal(app.requests.filter(関数).length, 1)` ／ 376,378,383–388 | 1 合格 |
| `392:1` startup catalog loads accept current failures and a newer request with a smaller revision | `createDirectController@394`、`app.controller.loadCatalog@396`、`app.controller.loadCatalog@398` 補助 `createDirectController@132`、`createCoordinator@106` 接点 模擬ダイアログ環境・VM・ファイルI/O | `395 equal(app.elements.dialog.open, false)`、`398 rejects(app.controller.loadCatalog(), 正規表現)`、`402 equal(app.controller.getCatalog().revision, 1)` ／ 395–396,398–399,401–402 | 1 合格 |
| `405:1` success callback context commits are captured before await and do not admit later parent replacements | `createDirectController@409`、`savedResult@409`、`submit@418` 補助 `createDirectController@132`、`savedResult@225` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 406,413,419–420,430 | `419 equal(app.state.busy, true)`、`437 match(app.elements.status.textContent, outcome===文字列?分岐)` ／ 419,426–429,431–433,435–437 | 1 合格 |
| `442:1` obsolete GET success, HTTP/parse failures and exceptions cannot touch catalog callbacks or current UI | `createDirectController@448`、`app.controller.loadCatalog@450`、`app.controller.open@451` 補助 `createDirectController@132`、`inputField@213` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 443–445,452,461,463 | `461 equal(app.elements.status.textContent, 文字列)`、`473 equal(app.elements.status.textContent, status)` ／ 461,468–473 | 1 合格 |
| `479:1` mutation start and success both invalidate older GETs including after a failed mutation | `createDirectController@485`、`app.controller.open@491`、`app.controller.loadCatalog@496` 補助 `createDirectController@132`、`submit@212` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 480–482,493,499,509 | `501 equal(oldLoad, null)`、`517 equal(app.state.busy, false)` ／ 501–502,511,513–517 | 1 合格 |
| `752:1` world confirmation acquires no operation until approval and rejects selected target, revision and parent changes | `createDirectController@754`、`app.controller.open@755`、`….elements.delete.listeners.get(文字列)@756` 補助 `createDirectController@132`、`settle@78` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 753,758–760,764 | `757 equal(app.state.busy, false)`、`764 equal(JSON.parse(…[…].init.body).expectedRevision, 1)` ／ 757,763–764 | 1 合格 |
| `768:1` world edit checks references before opening and keeps each reason distinct | `createDirectController@769`、`app.controller.loadCatalog@783`、`settle@787` 補助 `createDirectController@132`、`settle@78` 接点 模擬ダイアログ環境・VM・ファイルI/O | `788 equal(….elements.editor.classList.contains(文字列), true)`、`798 equal(….requests.at(-1).init.method, undefined)` ／ 788–798 | 1 合格 |
| `801:1` world edit refusal names each single catalog reference from the real nested details shape | `createDirectController@814`、`app.controller.loadCatalog@824`、`settle@828` 補助 `createDirectController@132`、`settle@78` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 802 | `829 match(app.elements.status.textContent, expected)`、`831 equal(….elements.editor.classList.contains(文字列), true)` ／ 829–831 | 1 合格 |
| `835:1` preset and active fixed worlds cannot open edit while copy remains available | `createActualAppWorldFixture@836`、`app.controller.loadCatalog@839`、`app.requests.some@850` 補助 `createActualAppWorldFixture@523`、`createCoordinator@106` 接点 模擬ダイアログ環境・ファイルI/O・VM | `842 equal(app.elements.edit.disabled, true)`、`850 equal(app.requests.some(関数), false)` ／ 842–843,846–848,850 ／ 委譲 test/browser-world-settings.test.js:202,701 | 1 合格 |
| `853:1` world edit fixes its id, uses normalized no-change state, and retains input after save refusal | `createDirectController@865`、`app.controller.loadCatalog@874`、`app.requests.at@893` 補助 `createDirectController@132`、`createCoordinator@106` 接点 模擬ダイアログ環境・VM・ファイルI/O | `878 equal(….elements.editor.classList.contains(文字列), false)`、`919 equal(….elements.editor.classList.contains(文字列), true)` ／ 878–882,884,887,890,893–895,898–902,909–910,917–919 | 1 合格 |
| `922:1` world deletion owns the shared operation through post-delete completion | `createDirectController@926`、`app.controller.loadCatalog@934`、`….elements.delete.listeners.get(文字列)@940` 補助 `createDirectController@132`、`settle@78` 接点 模擬ダイアログ環境・VM・ファイルI/O | `930 equal(worldId, 文字列)`、`960 equal(app.controller.hasWorld(文字列), false)` ／ 930,942–944,947,954–955,959–960 | 1 合格 |
| `963:1` world deletion rejects competing ownership and preserves state on request failure | `createDirectController@964`、`blocked.controller.loadCatalog@965`、`….elements.delete.listeners.get(文字列)@968` 補助 `createDirectController@132`、`createCoordinator@106` 接点 模擬ダイアログ環境・VM・ファイルI/O | `969 equal(blocked.requests.filter(関数).length, 0)`、`995 equal(exceptional.state.busy, false)` ／ 969,983–985,987,995 | 1 合格 |
| `998:1` actual app wiring repairs affected setup state and awaits the availability refresh | `createActualAppWorldFixture@1001`、`app.controller.loadCatalog@1005`、`….elements.delete.listeners.get(文字列)@1010` 補助 `createActualAppWorldFixture@523`、`settle@78` 接点 模擬ダイアログ環境・ファイルI/O・VM | `1012 equal(app.state.busy, true)`、`1040 equal(app.requests.filter(関数).length, 1)` ／ 1012–1013,1019,1026–1029,1031,1034,1036,1039–1040 ／ 委譲 test/browser-world-settings.test.js:202,701 | 1 合格 |
| `1043:1` actual app wiring revalidates saved settings after deleting an unselected setup world | `createActualAppWorldFixture@1046`、`app.controller.loadCatalog@1055`、`….elements.delete.listeners.get(文字列)@1059` 補助 `createActualAppWorldFixture@523`、`settle@78` 接点 模擬ダイアログ環境・ファイルI/O・VM | `1067 equal(app.state.pendingStartWorldValue, 文字列)`、`1081 equal(app.state.busy, false)` ／ 1067–1070,1072,1074,1076,1078,1081 ／ 委譲 test/browser-world-settings.test.js:202,701 | 1 合格 |
| `1084:1` actual app wiring selects a newly created world for adventure setup | `createActualAppWorldFixture@1086`、`app.controller.open@1104` 補助 `createActualAppWorldFixture@523`、`createCoordinator@106` 接点 模擬ダイアログ環境・ファイルI/O・VM | `1113 equal(app.state.worldEnabled, true)`、`1119 match(app.elements.status.textContent, 正規表現)` ／ 1113–1115,1118–1119 ／ 委譲 test/browser-world-settings.test.js:202,701 | 1 合格 |
| `1122:1` actual app wiring keeps a deleted world reference in the chat customization draft | `createActualAppWorldFixture@1123`、`app.controller.loadCatalog@1133`、`….elements.delete.listeners.get(文字列)@1135` 補助 `createActualAppWorldFixture@523`、`createCoordinator@106` 接点 模擬ダイアログ環境・ファイルI/O・VM | `1137 deepEqual(app.state.chatCustomizationDraft.world, {enabled,id})`、`1139 ok(app.calls.includes(文字列))` ／ 1137–1139 ／ 委譲 test/browser-world-settings.test.js:202,701 | 1 合格 |
| `1142:1` actual app save wiring selects only the appropriate draft and preserves live worldline state | `createActualAppWorldFixture@1146`、`app.controller.open@1158`、`submit@1161` 補助 `createActualAppWorldFixture@523`、`submit@212` 接点 模擬ダイアログ環境・ファイルI/O・VM 条件・反復 1143,1166–1168 | `1162 equal(app.state.busy, true)`、`1173 match(app.elements.status.textContent, scenario===文字列?分岐)` ／ 1162–1163,1169–1173 ／ 委譲 test/browser-world-settings.test.js:202,701 | 1 合格 |
| `1178:1` actual app same-ID editing keeps counts, start selection and live state unchanged | `createActualAppWorldFixture@1179`、`savedResult@1184`、`app.controller.open@1185` 補助 `createActualAppWorldFixture@523`、`savedResult@225` 接点 模擬ダイアログ環境・ファイルI/O・VM | `1189 deepEqual(app.state, before)`、`1193 equal(app.calls.some(関数), false)` ／ 1189–1193 ／ 委譲 test/browser-world-settings.test.js:202,701 | 1 合格 |
| `1196:1` actual app creation and copy through real story flow and sessions restore controls after a scoped move | `createActualAppWorldFixture@1209`、`app.controller.open@1215`、`submit@1218` 補助 `createActualAppWorldFixture@523`、`submit@212` 接点 模擬ダイアログ環境・ファイルI/O・VM 条件・反復 1197,1200,1226,1239 | `1219 equal(app.state.busy, true)`、`1249 equal(app.elements.dialog.open, false)` ／ 1219–1220,1222,1232–1238,1240,1242–1244,1246,1248–1249 ／ 委譲 test/browser-world-settings.test.js:202,701 | 1 合格 |
| `1253:1` confirmation and foreign busy reject save entry before sending | `createDirectController@1254`、`submit@1257`、`app.requests.filter@1258` 補助 `createDirectController@132`、`submit@212` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1258 equal(app.requests.filter(関数).length, 0)`、`1266 equal(app.state.busy, false)` ／ 1258,1263–1264,1266 | 1 合格 |
| `1269:1` failed mutations do not revive a still pending earlier GET | `createDirectController@1274`、`app.controller.open@1277`、`app.controller.loadCatalog@1281` 補助 `createDirectController@132`、`submit@212` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1270,1278,1282,1290 | `1284 equal(app.state.busy, false)`、`1290 equal(inputField(app).value, 文字列)` ／ 1284,1286–1290 | 1 合格 |
| `1294:1` closing without reopening discards the manager GET while retaining the last catalog | `createDirectController@1297`、`app.controller.loadCatalog@1299`、`app.controller.open@1300` 補助 `createDirectController@132`、`createCoordinator@106` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1302 equal(app.elements.dialog.open, false)`、`1305 equal(app.elements.status.textContent, 文字列)` ／ 1302–1305 | 1 合格 |
| `1313:1` same-ID saves await real app setting reevaluation and restore controls after success or failure | `createActualAppWorldFixture@1318`、`settingsCatalog@1323`、`app.settingsController.beginRuntime@1327` 補助 `createActualAppWorldFixture@523`、`settingsCatalog@1308` 接点 模擬ダイアログ環境・ファイルI/O・VM 条件・反復 1314–1315,1326,1338–1339,1349,1353 | `1333 equal(loads, 2)`、`1356 equal(app.catalogElements.refresh.disabled, false)` ／ 1333–1340,1343–1352,1354–1356 ／ 委譲 test/browser-world-settings.test.js:202,701 | 1 合格 |
| `1362:1` actual busy entrances restore character buttons in both release orders without clearing pending | `createActualAppWorldFixture@1366`、`settingsCatalog@1366`、`app.settingsController.beginSetup@1369` 補助 `createActualAppWorldFixture@523`、`settingsCatalog@1308` 接点 模擬ダイアログ環境・ファイルI/O・VM 条件・反復 1363–1364,1373–1374,1379,1381,1384 | `1377 equal(app.appElements.customizationStartWorldSettingSelect.disabled, true)`、`1388 equal(app.pending.primary, pending===文字列)` ／ 1377,1379–1380,1383–1384,1386–1388 ／ 委譲 test/browser-world-settings.test.js:202,701 | 1 合格 |
| `1393:1` same-ID post-save waits still reject replaced parents and lost operation ownership | `createDirectController@1396`、`savedResult@1397`、`submit@1399` 補助 `createDirectController@132`、`savedResult@225` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1394,1401 | `1400 equal(app.state.busy, true)`、`1414 equal(app.requests.filter(関数).length, 1)` ／ 1400,1403–1404,1409–1414 | 1 合格 |
| `1418:1` deleting an unselected world through real settings reevaluation allows character selection after close | `createActualAppWorldFixture@1420`、`settingsCatalog@1421`、`app.settingsController.beginSetup@1426` 補助 `createActualAppWorldFixture@523`、`settingsCatalog@1308` 接点 模擬ダイアログ環境・ファイルI/O・VM 条件・反復 1438 | `1430 equal(app.elements.dialog.open, false)`、`1441 equal(gets, 2)` ／ 1430–1431,1433–1434,1436–1441 ／ 委譲 test/browser-world-settings.test.js:202,701 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `assembleAppWorldController@199` | `202 ok(start>=0&&end>start, 文字列)` | 202 |
| `createActualAppWorldFixture@523` | `701 ok(begin>0&&end>begin)` | 701 |

#### chat-customization-settings.test.js

[基準版の試験](../../ゲーム本体/node-server/test/chat-customization-settings.test.js)。直接import `../src/api/game-api.js`、`../src/bootstrap/cli.js`、`../src/domain/chat-customization-settings.js`、`../src/http/server.js`、`../src/services/chat-customization-settings-store.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`。本文と配信物に共通するファイル名 `asset-restrictions.js`、`chat-customization-draft.js`、`chat-customization-settings.js`、`synopsis.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `113:1` standard chat customization follows browser initial fallback order | `createStandardChatCustomizationConfiguration@147`、`browserInitialConfiguration@148` 補助 `browserInitialConfiguration@42` 接点 VM | `148 deepEqual(standard, browserInitialConfiguration(model))`、`155 deepEqual(standard.characterVisuals[文字列], {outfit,expression})` ／ 148–152,155 | 1 合格 |
| `160:1` chat customization settings CRUD preserves every planned configuration field | `createCleanupScope@161`、`createServer@162`、`request@163` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@82` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出・HTTP呼出・待受・VM 条件・反復 184,242 | `164 equal(initial.status, 200)`、`180 rejects(access(path.join(root,文字列)), {code})`、`291 equal(….body.catalog.settings[0].id, standard)` ／ 164,166–178,180–181,190–191,193–194,197–198,225–227,229–231,248–249,252–255,260–262,268–269,274–275,277–279,283,288–291 | 1 合格 |
| `294:1` chat customization settings reject unavailable and malformed state without changing the catalog | `createCleanupScope@295`、`createServer@296`、`validConfiguration@297` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@82` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出・HTTP呼出・待受 条件・反復 313 | `319 equal(result.status, 422)`、`322 deepEqual(customSettings(current.body), [])` ／ 319,321–322 | 1 合格 |
| `326:1` null memory collections and world events are rejected without erasing stored content | `createCleanupScope@327`、`createServer@328`、`validConfiguration@329` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@82` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出・HTTP呼出・待受 条件・反復 331,350 | `341 equal(result.status, 422)`、`364 deepEqual(customSettings(after)[0].configuration, configuration)` ／ 341–342,348,360,362–364 | 1 合格 |
| `368:1` chat customization settings serialize creates and enforce the ten-setting limit | `createCleanupScope@369`、`createServer@370`、`validConfiguration@371` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@82` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出・HTTP呼出・待受 条件・反復 378 | `376 deepEqual(concurrent.map(関数).toSorted(), [201,409])`、`389 equal(overflow.body.code, chat_customization_settings_limit)` ／ 376,382,388–389 | 1 合格 |
| `392:1` chat customization world references block edits but not deletion and then become unavailable | `createCleanupScope@393`、`createServer@394`、`request@395` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@82` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出・HTTP呼出・待受 | `403 equal(world.status, 201)`、`463 equal(rejected.status, 422)` ／ 403,410,412–413,426–427,431,435–436,440,443–445,454,457–459,463 | 1 合格 |
| `467:2` chat-customization-settings projects [era] settings and preserves explicit selections through recovery | `createCleanupScope@468`、`createServer@469`、`createBaselineBackgroundConfiguration@471` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@82` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 外側反復 466 条件・反復 484,501,525 | `479 deepEqual(visibleSelection(standard), added.filter(関数))`、`503 throws(関数, 正規表現)`、`553 deepEqual(visibleSelection(reloaded.snapshot.settings[0]), added.filter(関数))` ／ 479,488,503,514–519,523–526,529–533,537–539,542,545–548,550–553 | 2 合格 ab8e113d6315, 1acac244707a |
| `558:1` chat customization projects historical background selections without rewriting stored catalog entries | `createCleanupScope@559`、`createServer@560`、`createBaselineBackgroundConfiguration@560` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createServer@82` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出・HTTP呼出・待受 条件・反復 606 | `576 equal(existing.version, 4)`、`621 throws(関数, 正規表現)`、`643 deepEqual(get(reloaded.snapshot,first.createdSettingId).configuration, selection)` ／ 576–577,608–610,612,615–618,621,625–626,629–631,635–636,639–641,643 | 1 合格 |
| `646:1` chat customization settings recover from the mirror and stop when both copies are invalid | `createCleanupScope@647`、`createCharacterRuntimeFixture@651`、`createRuntime@654` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 | `661 equal(customSettings(….chatCustomizationSettings.snapshot)[0].name, 文字列)`、`665 rejects(createRuntime(context,relativeRoot), {code})` ／ 661–662,665 | 1 合格 |
| `670:1` chat customization store keeps its old revision and content when an atomic write fails | `createCleanupScope@671`、`createCharacterRuntimeFixture@675`、`createRuntime@678` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 685 | `687 rejects(store.create({expectedRevision,name,configuration}), 正規表現)`、`695 rejects(access(filePath), {code})` ／ 687,692–695 | 1 合格 |
| `698:1` stored unavailable references remain structurally readable | `createCleanupScope@699`、`createCharacterRuntimeFixture@703`、`createRuntime@706` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 | `722 equal(catalog.settings.length, 1)`、`755 rejects(runtime.model.chatCustomizationSettings.create({expectedRevision,name,configuration}), {code})` ／ 722,724–725,731–732,753–755 | 1 合格 |

#### chat-demo.test.js

[基準版の試験](../../ゲーム本体/node-server/test/chat-demo.test.js)。直接import `../src/bootstrap/cli.js`、`../src/domain/assets.js`、`../src/domain/chat-demo.js`、`../src/domain/chat.js`、`../src/domain/visual-transitions.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `109:1` chat.js re-exports the exact demo function | 登録引数 109–111 | `110 equal(chatEntry.getDemoChatResponse, chatDemo.getDemoChatResponse)` ／ 110 | 1 合格 |
| `113:1` free dialogue returns early without consuming randomness | `createModel@114`、`request@115` 補助 `createModel@24`、`request@52` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `118 equal(observed.calls, 0)`、`122 equal(Object.isFrozen(observed.value.characterStates), true)` ／ 118–122 | 1 合格 |
| `125:1` new expression and outfit rules apply to combined conversation input | `createModel@126`、`request@134` 補助 `createModel@24`、`request@52` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 127 | `139 equal(observed.calls, 1)`、`142 deepEqual(input, before)` ／ 139–142 | 1 合格 |
| `146:1` demo keeps an available requested outfit when its requested expression is unavailable | `createModel@147`、`request@148` 補助 `createModel@24`、`request@52` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `155 equal(observed.value.outfit, dress)`、`156 equal(observed.value.expression, normal)` ／ 155–156 | 1 合格 |
| `159:1` new visual rules also apply to scene descriptions | `createModel@160`、`request@161` 補助 `createModel@24`、`request@52` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `168 equal(observed.calls, 2)`、`172 equal(observed.value.characterStates[0].outfit, dress)` ／ 168–172 | 1 合格 |
| `175:1` fictional assertive and gentle demo branches keep each character's identity and player substitution | `createModel@176`、`request@179` 補助 `createModel@24`、`request@52` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 177–178,185 | `181 equal(observed.calls, 1)`、`188 ok(observed.value.reply.includes(entry.id))` ／ 181–184,186–188 | 1 合格 |
| `194:1` new background rules keep specific locations ahead of general rules | `createModel@195`、`request@214` 補助 `createModel@24`、`request@52` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 196 | `219 equal(observed.calls, 1)`、`221 deepEqual(input, before)` ／ 219–221 | 1 合格 |
| `225:1` new background rules fall back when the requested asset is unavailable | `createModel@226`、`request@227` 補助 `createModel@24`、`request@52` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `234 equal(observed.value.background, fallbackBackground)` ／ 234 | 1 合格 |
| `237:1` demo applies concrete adoption but keeps delegated and continuation backgrounds current | `createModel@238`、`request@244` 補助 `createModel@24`、`request@52` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 239 | `245 equal(input.visualTransitionPlan.background.authority, expectedAuthority)`、`247 equal(observed.value.background, expectedBackground)` ／ 245,247 | 1 合格 |
| `251:1` conversation rules keep first background, casual recheck, and allowed fallbacks | `createModel@252`、`request@253` 補助 `createModel@24`、`request@52` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `265 equal(observed.calls, 1)`、`269 deepEqual(input, before)` ／ 265–269 | 1 合格 |
| `272:1` two-person scene uses two random draws, customized name, player name, and story boundary | `createModel@273`、`request@276` 補助 `createModel@24`、`request@52` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 275 | `282 equal(observed.calls, 2)`、`291 equal(Object.isFrozen(observed.value.characterStates[1]), true)` ／ 282–291 | 1 合格 |
| `295:1` story demo returns unchanged absolute values for every configured character parameter | `createModel@296`、`request@297`、`input.participantCharacterIds.map@300` 補助 `createModel@24`、`request@52` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `307 deepEqual(response.characterParameterEndValues, input.storyContext.characterParameters.values)`、`308 deepEqual(input, before)` ／ 307–308 | 1 合格 |
| `311:1` single-person scene consumes one random draw and keeps the selected location | `createModel@312`、`request@313` 補助 `createModel@24`、`request@52` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `318 equal(observed.calls, 1)`、`320 equal(observed.value.background, input.location)` ／ 318–320 | 1 合格 |

#### chat-prompt.test.js

[基準版の試験](../../ゲーム本体/node-server/test/chat-prompt.test.js)。直接import `../src/bootstrap/cli.js`、`../src/domain/assets.js`、`../src/domain/characters.js`、`../src/domain/chat-prompt.js`、`../src/domain/chat-response.js`、`../src/domain/chat-validation.js`、`../src/domain/chat.js`、`../src/domain/prompts.js`、`../src/domain/settings.js`、`../src/domain/visual-outcome.js`、`../src/domain/visual-transitions.js`、`../src/http/body.js`、`../src/services/grok-gameplay.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`、`../test-support/prompt-budget-fixture.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `63:1` each mode quotes only current participant profile fields and removes cleared fields | `createModel@64`、`makeRequest@66`、`request.participantStates.forEach@67` 補助 `createModel@59`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 65 | `74 match(settings, 正規表現)`、`83 throws(関数, {code})` ／ 74–76,80,83 | 1 合格 |
| `87:1` synopsis is quoted as start context only and stays absent when empty | `createModel@88`、`makeRequest@89`、`validateChatRequest@91` 補助 `createModel@59`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `92 equal(validated.synopsis, 文字列)`、`101 doesNotMatch(empty.messages[2].content, 正規表現)` ／ 92,95–98,101 | 1 合格 |
| `154:1` ending canon projects personal experience only after encounter and only to present centers | `createModel@155`、`makeRequest@160`、`validateChatRequest@162` 補助 `createModel@59`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `163 deepEqual(validated.storyContext.endingExperienceCharacterIds, [center])`、`177 equal(….messages[3].content.includes(event.body), false)` ／ 163,166–168,176–177 | 1 合格 |
| `305:1` secret facts project only the current participants' knowledge in the third system message | `createModel@306`、`makeRequest@307`、`chatPrompt.createGrokChatBody@312` 補助 `createModel@59`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `315 ok(match)`、`322 match(thirdSystem, 正規表現)` ／ 315–316,321–322 | 1 合格 |
| `325:1` all chat modes keep secret effects and first-time reactions together in both system rules | `createModel@326`、`makeRequest@334`、`chatPrompt.createGrokChatBody@339` 補助 `createModel@59`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 333,341 | `340 equal(systems.length>=3, true)`、`352 match(systems[2].content, 正規表現)` ／ 340,343–349,351–352 | 1 合格 |
| `412:1` chat.js re-exports the exact prompt builder function | 登録引数 412–414 | `413 equal(chatEntry.createGrokChatBody, chatPrompt.createGrokChatBody)` ／ 413 | 1 合格 |
| `416:1` representative requests retain prompt sections, ordering, body shape, and input | `createModel@417`、`makeRequest@428`、`chatPrompt.createGrokChatBody@454` 補助 `createModel@59`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 427,430,438,507,524 | `455 deepEqual(Object.keys(body), [文字列,文字列,文字列,…])`、`558 notDeepEqual(requestData, before)` ／ 455,458–463,465–466,468–473,475,477,479,482,485–486,488,490,492–494,496–498,505–506,508–515,517–524,526–529,536–538,540–544,546–550,552,554,556–558 | 1 合格 |
| `628:1` representative request sizes remain within the updated prompt budgets | `createRuntime@629`、`createBaselineBackgroundConfiguration@629`、`createPromptBudgetModel@630` 補助 `createRuntime@34`、`createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 632,661,690,692,701–702 | `634 deepEqual(Object.keys(sections), PERSONALITY_SECTION_DEFINITIONS.map(関数))`、`716 deepEqual(candidateMeasurements, measurements)` ／ 634–636,638,663–664,669,677–681,687,709–710,716 ／ 委譲 test/chat-prompt.test.js:616,618–620,622 | 1 合格 |
| `721:1` legacy story background authority reaches only the turn context with arrival and history limits | `createModel@722`、`makeRequest@723`、`chatPrompt.createGrokChatBody@724` 補助 `createModel@59`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 726,735 | `738 deepEqual(systems.slice(0,3), stablePrefix)`、`742 match(systems[3].content, 正規表現)` ／ 738–742 | 1 合格 |
| `746:1` stable system-message prefixes change only at their owning boundary | `createModel@747`、`makeRequest@748`、`chatPrompt.createGrokChatBody@753` 補助 `createModel@59`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 780–781,815,822,833,838 | `755 equal(baselineSystem.length, 4)`、`841 deepEqual(systems[3], registrySystems[0][3])` ／ 755,761,775–776,817–818,825,829,832,834,839–841 | 1 合格 |
| `845:1` assembled memory rules match explicit operations and automatic shared-event schemas in every mode | `createModel@846`、`makeRequest@866`、`chatPrompt.createGrokChatBody@869` 補助 `createModel@59`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 863–864,878,882,884,896 | `871 match(system, 正規表現)`、`901 deepEqual(requestData, before)` ／ 871–875,881,886,890–895,897,900–901 | 1 合格 |
| `906:1` history keeps limit, order, metadata, and story time boundaries | `createModel@907`、`makeRequest@908`、`chatPrompt.createGrokChatBody@923` 補助 `createModel@59`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 925 | `924 equal(body.messages.length, 4+limit*2+1)`、`949 equal(…(…).slice(0,-1).some(関数), false)` ／ 924,926–927,930–940,945,949 | 1 合格 |
| `953:1` story parameter prompts keep frozen values as quoted data and add their response contract only when configured | `createModel@954`、`makeRequest@955`、`validateChatRequest@974` 補助 `createModel@59`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `978 match(system, 正規表現)`、`988 doesNotMatch(assembledSystemText(plainBody), 正規表現)` ／ 978–981,983,987–988 | 1 合格 |
| `991:1` configured affinity parameters remain allowed without inventing built-in features or formal relationships | `createModel@992`、`makeRequest@996`、`validateChatRequest@1015` 補助 `createModel@59`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 993–994 | `1019 match(system, 正規表現)`、`1040 equal(文字列in….response_format.json_schema.schema.properties, false)` ／ 1019–1024,1026,1028,1030,1032–1033,1035,1038–1040 | 1 合格 |
| `1045:1` current world and runtime settings are read again for each body | `createModel@1046`、`makeRequest@1047`、`chatPrompt.createGrokChatBody@1068` 補助 `createModel@59`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `1069 match(assembledSystemText(first), 正規表現)`、`1086 throws(関数, {name,code,message})` ／ 1069–1071,1076–1079,1081,1083,1086 | 1 合格 |
| `1093:1` real gameplay service captures the real prompt body and parses its response | `createModel@1094`、`makeRequest@1095`、`createGrokGameplayService@1111` 補助 `createModel@59`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `1112 equal(captured.model, base.runtimeSettings.grokModel)`、`1116 deepEqual(verifiedModels, [base.runtimeSettings.grokModel])` ／ 1112–1116 | 1 合格 |
| `1120:1` only referenced items enter fourth system; individual priority and maximum input keep existing budgets | `createRuntime@1121`、`makeRequest@1123`、`chatPrompt.createGrokChatBody@1128` 補助 `createRuntime@34`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 1130,1139,1146 | `1133 deepEqual(body.messages.slice(0,3), empty.messages.slice(0,3))`、`1151 ok(requestBytes<DEFAULT_REQUEST_BODY_BYTES, 文字列)` ／ 1133–1134,1138–1143,1145,1148,1151 | 1 合格 |
| `1156:1` diagnostic catalogs and selected system sources use the same compiled chat parts; story keeps legacy | `createModel@1157`、`makeRequest@1171`、`chatPrompt.createGrokChatBody@1172` 補助 `createModel@59`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 1169,1180,1184 | `1173 equal(selected.content, 書式(common.content,modeWorld.content))`、`1216 ok(!storyMode.content.includes(chatOpening))` ／ 1173–1179,1181–1183,1186,1188,1192–1194,1203–1204,1209–1210,1213–1216 | 1 合格 |
| `1220:1` P1 rebuilt registrations preserve bodies within mode-specific legacy boundaries | `createRuntime@1221`、`validateGameConfiguration@1233`、`validateVisualTransitionConfiguration@1240` 補助 `createRuntime@34`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 1230,1245,1250,1262,1268,1276,1300,1315 | `1256 deepEqual(raw, input)`、`1319 deepEqual({gameModel,entries}, before)` ／ 1256–1257,1260–1261,1263–1264,1266,1269,1273–1275,1277–1279,1281–1282,1288,1290,1294,1297–1298,1304–1306,1313,1316–1317,1319 | 1 合格 |
| `1322:1` P1 legacy projection hides disabled requests and keeps local plans and expression conditions | `createModel@1323`、`makeRequest@1325`、`raw.assetAvailability.backgroundIds.filter@1327` 補助 `createModel@59`、`makeRequest@211` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 1324 | `1331 equal(request.visualTransitionPlan.background.requestedBackgroundId, park)`、`1338 equal(body.messages.at(-1).content, raw.message)` ／ 1331–1332,1334–1338 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `assertPromptBudget@614` | `616 deepEqual(….messages.slice(0,3).map(関数), [文字列,文字列,文字列])`、`622 ok(metrics[key]<scenario.baseline[key], 書式(scenario.label,key,metrics[key],scenario.baseline[key]))` | 616,618–620,622 |

#### chat-response.test.js

[基準版の試験](../../ゲーム本体/node-server/test/chat-response.test.js)。直接import `../src/bootstrap/cli.js`、`../src/domain/assets.js`、`../src/domain/chat-response.js`、`../src/domain/chat-validation.js`、`../src/domain/chat.js`、`../src/domain/grok-response.js`、`../src/domain/memory.js`、`../src/domain/story.js`、`../src/domain/visual-outcome.js`、`../src/services/grok-gameplay.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `148:1` sensitive memory rejection survives the parser cause without changing the public error | `createModel@149`、`requestWithMemory@151`、`requestWithMemory@165` 補助 `createModel@34`、`requestWithMemory@140` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 150,166,169 | `155 throws(関数, 関数)`、`177 throws(関数, error.code=grok_memory_update_invalid)` ／ 155–161,169–170,173,177 | 1 合格 |
| `182:1` sensitive diagnosis failures do not replace the original Grok validation error | `createModel@183`、`requestWithMemory@184`、`createGrokGameplayService@193` 補助 `createModel@34`、`requestWithMemory@140` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 188,191 | `193 rejects(createGrokGameplayService(model).chat(req), {code})`、`196 doesNotMatch(JSON.stringify(entries), 正規表現)` ／ 193–196 | 1 合格 |
| `233:1` shared keys are restricted by output category in ordinary and full-owner schema branches | `createModel@234`、`rawRequest@238`、`validateChatRequest@244` 補助 `createModel@34`、`rawRequest@67` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 236–237,240,250,252,255,258–259,264,272 | `251 equal(variant.additionalProperties, false)`、`275 throws(関数, {code})`、`283 throws(関数, {code})` ／ 251,253–255,268–269,273,275,279–280,283 | 1 合格 |
| `292:1` shared add and update candidates preserve explicit and automatic participant groups | `createModel@293`、`rawRequest@297`、`validateChatRequest@303` 補助 `createModel@34`、`rawRequest@67` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 294–296,300,309,316 | `309 ok(variants.some(関数))`、`318 throws(関数, {code})`、`319 throws(関数, {code})` ／ 309,314–315,317–319 | 1 合格 |
| `327:1` independent valid memory candidates are accepted but mixed duplicates reject atomically | `createModel@328`、`rawRequest@329`、`validateChatRequest@333` 補助 `createModel@34`、`rawRequest@67` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `338 equal(parse([valid]).memoryUpdates.length, 1)`、`339 throws(関数, {code})`、`344 deepEqual(request, before)` ／ 338–339,341,343–344 | 1 合格 |
| `347:1` memory intent classification is Unicode-normalized and conservative |  条件・反復 382,389 | `384 equal(actual.add, expected.add)`、`390 equal(actual.requiresUpdate, expected.requiresUpdate)` ／ 384–388,390 | 1 合格 |
| `395:1` memory response validation authorizes only the requested operation and rejects the whole response | `createModel@396`、`requestWithMemory@399`、`chatResponse.createChatResponseFormat@400` 補助 `createModel@34`、`requestWithMemory@140` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 582 | `401 deepEqual(….memoryUpdates.items.anyOf.map(関数), [文字列,文字列])`、`558 throws(関数, error.code=grok_memory_update_invalid)`、`791 deepEqual(deleteAndAdd.memoryUpdates.map(関数), [文字列,文字列])` ／ 401,403,406,415,426,436,451,458,463,474,479,489,498,521,551–552,558,573–574,681,685,791 | 1 合格 |
| `794:1` memory schema ties existing IDs to owners, categories, and delete-before-add capacity | `createModel@795`、`rawRequest@796`、`validateChatRequest@806` 補助 `createModel@34`、`rawRequest@67` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `813 equal(forOwner(firstId,文字列).length, 2)`、`844 equal(automaticSchema.items.anyOf.some(関数), false)` ／ 813–815,817,819,822,826–827,831,833–834,840,844 | 1 合格 |
| `848:1` chat.js re-exports the exact response functions | 登録引数 848–852 | `849 equal(chatEntry.createChatResponseFormat, chatResponse.createChatResponseFormat)`、`851 equal(chatEntry.parseChatContent, chatResponse.parseChatContent)` ／ 849–851 | 1 合格 |
| `854:1` response schemas retain participants, portrait order, memories, and story fields | `createModel@855`、`request@862`、`chatResponse.createChatResponseFormat@864` 補助 `createModel@34`、`request@125` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 856,869 | `866 equal(format.type, json_schema)`、`913 deepEqual(value, before)` ／ 866–868,870–874,880–882,888–892,902–903,905,909,911–913 | 1 合格 |
| `917:1` legacy story: response schema and parser enforce the per-turn visual transition plan | `createModel@918`、`legacyRawRequest@919`、`validateChatRequest@921` 補助 `createModel@34`、`legacyRawRequest@229` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `925 equal(….prefixItems[0].enum.some(関数), true)`、`1022 equal(entry.enum.some(関数), false)` ／ 925,927,929,936–938,944–946,953,964,966,973,984,1002,1004,1010–1011,1022 | 1 合格 |
| `1026:1` legacy story: declarative destinations flow from validation through schema, parser, and demo | `createModel@1027`、`legacyRawRequest@1029`、`validateChatRequest@1031` 補助 `createModel@34`、`legacyRawRequest@229` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 1028,1036 | `1032 equal(value.visualTransitionPlan.background.authority, specific)`、`1045 equal(chatEntry.getDemoChatResponse(value,model).background, park)` ／ 1032–1033,1035,1040,1042,1045 | 1 合格 |
| `1049:1` legacy story: reported background clauses stay out of validation, schema, parser, and demo destinations | `createModel@1050`、`legacyRawRequest@1059`、`validateChatRequest@1061` 補助 `createModel@34`、`legacyRawRequest@229` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 1051–1052,1067 | `1063 equal(value.visualTransitionPlan.background.authority, destination?分岐)`、`1073 equal(chatEntry.getDemoChatResponse(value,model).background, destination??value.location)` ／ 1063–1065,1068,1071,1073 | 1 合格 |
| `1078:1` legacy story: delegated background schema permits only available ids and parser rechecks them | `createModel@1079`、`legacyRawRequest@1080`、`validateChatRequest@1083` 補助 `createModel@34`、`legacyRawRequest@229` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `1084 equal(requestData.visualTransitionPlan.background.authority, delegated)`、`1091 equal(chatResponse.parseChatContent(structuredContent(requestData,{background,reply}),requestData).background, raw.currentVisual.background)` ／ 1084,1086–1088,1091 | 1 合格 |
| `1096:1` structured story and important-memory responses preserve code-point boundaries | `createModel@1097`、`request@1102`、`chatResponse.createChatResponseFormat@1103` 補助 `createModel@34`、`request@125` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 1115,1128 | `1104 equal(….choices.items.properties.id.pattern, STORY_CHOICE_ID_PATTERN)`、`1116 throws(関数, error.code=grok_invalid_response)`、`1171 throws(関数, error.code=grok_memory_update_invalid)` ／ 1104–1105,1114,1116,1129,1133,1144,1154,1170–1171 | 1 合格 |
| `1182:1` story parameter requests and responses require ordered absolute values within frozen bounds | `createModel@1183`、`rawRequest@1184`、`validateChatRequest@1199` 補助 `createModel@34`、`rawRequest@67` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `1201 deepEqual(schema.required, [文字列,文字列,文字列,…])`、`1227 throws(関数, error.code=grok_invalid_response)`、`1238 throws(関数, error.code=grok_invalid_response)` ／ 1201,1205–1207,1220,1227,1238 | 1 合格 |
| `1244:1` story parameter schema fixes participant and parameter IDs to their parser positions | `createModel@1245`、`rawRequest@1246`、`validateChatRequest@1258` 補助 `createModel@34`、`rawRequest@67` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 1264,1277 | `1261 equal(parameters.minItems, 2)`、`1289 throws(関数, error.code=grok_invalid_response)` ／ 1261–1263,1265–1269,1276,1289 | 1 合格 |
| `1294:1` story parameter schema keeps exact ordered counts, per-position bounds, and no-parameter absence | `createModel@1295`、`rawRequest@1300`、`definitions.map@1317` 補助 `createModel@34`、`rawRequest@67` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 1297–1299,1361,1377–1378,1390 | `1328 ok(schema.required.includes(文字列), label)`、`1371 throws(関数, error.code=grok_invalid_response)`、`1395 equal(schema.required.includes(文字列), false)` ／ 1328–1332,1334–1336,1338–1341,1346–1347,1352–1353,1360,1367,1371,1375,1382,1394–1395 | 1 合格 |
| `1399:1` response parsing preserves accepted data, corrections, freezes, and input | `createModel@1400`、`request@1401` 補助 `createModel@34`、`request@125` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `1414 equal(result.reply, 文字列)`、`1432 deepEqual(value, before)` ／ 1414–1415,1420,1425–1432 | 1 合格 |
| `1435:1` structured replies normalize tabs and reject controls before truncation | `createModel@1436`、`request@1437` 補助 `createModel@34`、`request@125` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `1440 equal(normalized.reply, 文字列)`、`1441 throws(関数, error.code=grok_invalid_response)`、`1444 throws(関数, error.code=grok_invalid_response)` ／ 1440–1441,1444 | 1 合格 |
| `1449:1` response parsing rejects independent malformed response conditions | `createModel@1450`、`request@1451`、`request@1452` 補助 `createModel@34`、`request@125` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 1463 | `1464 throws(action, error.code=grok_invalid_response)` ／ 1464 | 1 合格 |
| `1469:1` reply limiting retains grapheme and sentence-boundary behavior | 登録引数 1469–1475 | `1470 equal(chatResponse.limitReplyLength(文字列,4), 文字列)`、`1474 equal(chatResponse.limitReplyLength(文字列,4), 文字列)` ／ 1470–1474 | 1 合格 |
| `1477:1` real Grok gameplay service uses the real builder and parser boundary | `createModel@1478`、`request@1479`、`createGrokGameplayService@1493` 補助 `createModel@34`、`request@125` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `1495 equal(captured.category, chat)`、`1501 rejects(service.chat(value), {code})`、`1502 equal(verified, 1)` ／ 1495–1499,1501–1502 | 1 合格 |
| `1505:1` legacy story: visual reply diagnostics never change responses or expose conversation data | `createModel@1506`、`legacyRawRequest@1507`、`raw.assetAvailability.characterPortraits.map@1515` 補助 `createModel@34`、`legacyRawRequest@229` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 1524,1538,1552 | `1546 equal(externalCalls, 1)`、`1564 equal(returned[0].reply, 文字列)` ／ 1546–1549,1559,1562–1564 | 1 合格 |
| `1568:1` structured reply requires an actual string in both visual response families | `createModel@1569`、`request@1571` 補助 `createModel@34`、`request@125` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 1570,1573 | `1575 throws(関数, error.code=grok_invalid_response)`、`1579 equal(chatResponse.parseChatContent(structuredContent(value,{reply}),value).reply, 文字列)` ／ 1575,1579 | 1 合格 |

#### chat-situation.test.js

[基準版の試験](../../ゲーム本体/node-server/test/chat-situation.test.js)。直接import `../src/bootstrap/cli.js`、`../src/domain/assets.js`、`../src/domain/characters.js`、`../src/domain/chat-demo.js`、`../src/domain/chat-prompt.js`、`../src/domain/chat-response.js`、`../src/domain/chat-situation-memory.js`、`../src/domain/chat-validation.js`、`../src/domain/medium-memory-api.js`、`../src/domain/settings.js`、`../src/domain/visual-outcome.js`、`../src/domain/visual-transitions.js`、`../test-support/browser-situation-fixture.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `185:1` situation preserves complete requests outside precedence rules and empty settings | `createRuntime@186`、`createBaselineBackgroundConfiguration@186`、`rawRequest@206` 補助 `createRuntime@42`、`createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 200,215,258,262,264,269 | `232 equal(…(…).update(….stringify(body)).digest(文字列), expectedHashes[name])`、`276 deepEqual(request, before)` ／ 232,237,240,242,250–253,257,274,276 | 1 合格 |
| `280:1` situation sends effective nonempty sections and scopes precedence to the first system | `createModel@281`、`rawRequest@282`、`validate@298` 補助 `createModel@59`、`rawRequest@94` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 321 | `307 equal(Object.hasOwn(settings,文字列), false)`、`336 deepEqual(effective, effectiveBefore)` ／ 307–308,311,313–315,317–320,322–323,330–336 | 1 合格 |
| `339:1` P1 fixed situation request metrics with world and older turns | `createRuntime@340`、`createBaselineBackgroundConfiguration@340`、`rawRequest@341` 補助 `createRuntime@42`、`createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 343 | `349 equal(…(…).update(….stringify(body)).digest(文字列), 文字列)`、`361 deepEqual(createGrokChatBody(request,model), body)` ／ 349,352,359–361 | 1 合格 |
| `380:1` situation sensitive rejection preserves action in the cause without mutating the request | `createModel@381`、`validate@382`、`rawRequest@382` 補助 `createModel@59`、`validate@173` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 384 | `387 throws(関数, 関数)`、`403 equal(JSON.stringify(request), before)` ／ 387–389,393,396,400,403 | 1 合格 |
| `406:1` situation request and prompt exclude player-only and shared-event data | `createModel@407`、`rawRequest@408`、`validate@409` 補助 `createModel@59`、`rawRequest@94` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `410 equal(request.playStyle, situation)`、`431 deepEqual(body.response_format, createChatResponseFormat(request,model))` ／ 410–413,416–419,422–423,425–431 | 1 合格 |
| `434:1` situation request rejects all new continue forms, invalid kind, player data, mixing, and length | `createModel@435`、`rawRequest@436`、`validate@438` 補助 `createModel@59`、`rawRequest@94` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 453–454 | `438 throws(関数, {code})`、`460 doesNotThrow(関数)` ／ 438,442,446,450,452,455,460 | 1 合格 |
| `465:1` chat and situation requests reject turn-family mixing in both directions | `createModel@466`、`rawRequest@467`、`validate@474` 補助 `createModel@59`、`rawRequest@94` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 472–473 | `474 equal(Object.hasOwn(validate(old,model),文字列), false)`、`478 throws(関数, {code})`、`485 throws(関数, {code})` ／ 474,478,481,485 | 1 合格 |
| `488:1` situation turn markers require the scene game scope | `createModel@489`、`rawRequest@490`、`validate@493` 補助 `createModel@59`、`rawRequest@94` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 497 | `493 throws(関数)`、`501 throws(関数, {code})` ／ 493,501 | 1 合格 |
| `512:1` situation direction uses the shared visual outcome contract and rejects player placeholders | `createModel@513`、`validate@515`、`rawRequest@515` 補助 `createModel@59`、`validate@173` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 514 | `517 deepEqual(schema.properties.visualOutcome, createVisualOutcomeSchema(request,model))`、`568 throws(関数)`、`583 throws(関数)` ／ 517,521,525,553–554,557–558,560,566,568,583 | 1 合格 |
| `586:1` manual situation mock scopes tokens to the current input and aligns text with visual outcomes | `createModel@587`、`validate@588`、`rawRequest@588` 補助 `createModel@59`、`validate@173` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 638,665 | `610 notEqual(directOutfit.parsed.characterStates[0].outfit, currentOutfit)`、`677 match(result.response.reply, 正規表現)` ／ 610–611,613–614,616–617,619–621,632,634,636,644–646,652–653,655–656,660,662–663,674,676–677 | 1 合格 |
| `681:1` situation memory accepts only ungrouped other memories and demo stays player-free | `createModel@682`、`validate@683`、`rawRequest@683` 補助 `createModel@59`、`validate@173` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `685 match(schemaText, 正規表現)`、`703 throws(関数)`、`719 equal(demo.characterStates.length, 1)` ／ 685–687,690,703,710,718–719 | 1 合格 |
| `722:1` situation medium-memory request preserves root and per-turn identity | `createModel@723`、`validateMediumMemorySummaryRequest@731`、`createMediumMemoryReplayBody@740` 補助 `createModel@59`、`createRuntime@42` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `741 equal(replay.playStyle, situation)`、`750 throws(関数, {code})`、`760 match(oldDemo.summary, 正規表現)` ／ 741–743,750,755–756,760 | 1 合格 |
| `763:1` situation memory rejects synthetic ids and aligns full-owner schema with validation | `createModel@764`、`validate@765`、`rawRequest@765` 補助 `createModel@59`、`validate@173` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `772 throws(関数)`、`811 throws(関数)` ／ 772,776,790,795,802,804–805,811 | 1 合格 |
| `815:1` situation returns only the enabled isekai destination in context and response schema | `createRuntime@816`、`createBaselineBackgroundConfiguration@816`、`model.gameModel.gameConfig.backgroundSets.find@817` 補助 `createRuntime@42`、`createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 819 | `825 deepEqual(settings.availableBackgrounds.map(関数), [raw.location,SpreadElement])`、`828 deepEqual(added.filter(関数), selection)` ／ 825,828 | 1 合格 |
| `832:1` situation returns only the enabled hakoniwa destination in context and response schema | `createRuntime@833`、`createBaselineBackgroundConfiguration@833`、`model.gameModel.gameConfig.backgroundSets.find@834` 補助 `createRuntime@42`、`createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 836 | `842 deepEqual(settings.availableBackgrounds.map(関数), [raw.location,SpreadElement])`、`845 deepEqual(added.filter(関数), selection)` ／ 842,845 | 1 合格 |
| `850:1` P1 situation projects only available labels and per-person portrait pairs | `createRuntime@851`、`rawRequest@853`、`raw.assetAvailability.characterPortraits.forEach@855` 補助 `createRuntime@42`、`rawRequest@94` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 862,874,887 | `861 deepEqual(settings.availableBackgrounds, [{id,label}])`、`902 notDeepEqual(changed.response_format, body.response_format)` ／ 861,863–865,891–894,896,900–902 | 1 合格 |

#### chat-validation.test.js

[基準版の試験](../../ゲーム本体/node-server/test/chat-validation.test.js)。直接import `../src/bootstrap/cli.js`、`../src/domain/assets.js`、`../src/domain/chat-validation.js`、`../src/domain/chat.js`、`../src/domain/visual-transitions.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `205:1` chat.js preserves the exact validation function and error class exports | 登録引数 205–210 | `206 equal(chatEntry.validateChatRequest, chatValidation.validateChatRequest)`、`209 ok(errorinstanceofchatEntry.ChatValidationError)` ／ 206–207,209 | 1 合格 |
| `212:1` representative modes preserve normalized output, JSON, freezing, and input | `createModel@213`、`makeRequest@219`、`chatValidation.validateChatRequest@221` 補助 `createModel@24`、`makeRequest@94` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 214,243 | `226 deepEqual(request, before)`、`251 equal(Object.isFrozen(value), true)` ／ 226–229,231–232,234–239,241,251 | 1 合格 |
| `255:1` chat validation creates the only accepted visual transition plan | `createModel@256`、`makeRequest@257`、`chatValidation.validateChatRequest@259` 補助 `createModel@24`、`makeRequest@94` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `260 deepEqual(accepted.visualTransitionPlan.characters[0].allowedOutfitIds, [accepted.currentVisual.outfit,文字列])`、`300 throws(関数, {code})` ／ 260,262,264–265,271–272,274,286–287,289,295,300 | 1 合格 |
| `305:1` chat request normalizes tabs before history while rejecting other controls | `createModel@306`、`makeRequest@307`、`chatValidation.validateChatRequest@309` 補助 `createModel@24`、`makeRequest@94` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `310 equal(result.message, 文字列)`、`313 throws(関数, error.code=chat_message_invalid)`、`316 throws(関数, error.code=chat_message_invalid)` ／ 310–311,313,316 | 1 合格 |
| `320:1` story character parameters require complete ordered scene data and are omitted otherwise | `createModel@321`、`makeRequest@322`、`chatValidation.validateChatRequest@339` 補助 `createModel@24`、`makeRequest@94` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 357 | `340 deepEqual(request, before)`、`358 throws(関数, {code})`、`384 throws(関数, {code})` ／ 340–342,352,358,365,371,384 | 1 合格 |
| `389:1` topic characters reserve longest mention ranges before choosing unique nonparticipants | `createModel@390`、`makeRequest@402`、`chatValidation.validateChatRequest@409` 補助 `createModel@24`、`makeRequest@94` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 414 | `395 ok(long&&short&&third, 文字列)`、`448 throws(関数, {code})`、`472 throws(関数, {code})` ／ 395,429,436,440,448,460,472 | 1 合格 |
| `477:1` isolated failures preserve error classification, cause, and validation order | `createModel@478`、`makeRequest@479`、`chatValidation.validateChatRequest@534` 補助 `createModel@24`、`makeRequest@94` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 528 | `533 deepEqual(errorObservation(関数), entry.expected)` ／ 533 | 1 合格 |
| `542:1` items are mandatory, server-derived and masked only for visual name detection | `createModel@543`、`makeRequest@544`、`chatValidation.validateChatRequest@551` 補助 `createModel@24`、`makeRequest@94` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 561 | `552 equal(result.message, raw.message)`、`569 throws(関数, {code})` ／ 552–553,555,558,560,569 | 1 合格 |

#### domain-scope-contracts.test.js

[基準版の試験](../../ゲーム本体/node-server/test/domain-scope-contracts.test.js)。直接import `../src/domain/player-profile.js`、`../src/domain/scope-identity.js`、`../src/domain/worlds.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `20:1` world scope identity ignores an internal world id while world settings are disabled | 登録引数 20–46 | `21 equal(worldScopeKey({enabled,id}), off)`、`38 equal(worldStatesMatch({enabled,id},{enabled,id}), false)` ／ 21–23,30,38 | 1 合格 |
| `48:1` participant scope identity is independent of participant order | 登録引数 48–54 | `49 equal(participantScopeKey([文字列,文字列]), participantScopeKey([文字列,文字列]))`、`53 equal(participantScopeKey([文字列,文字列]), 文字列)` ／ 49,53 | 1 合格 |
| `56:1` player profile validation is shared without weakening its boundaries | `validatePlayerProfile@61`、`validatePlayerProfile@69`、`validatePlayerProfile@73` 接点 製品関数を直接呼出 | `61 deepEqual(validatePlayerProfile({name,description},rules), {name,description})`、`68 throws(関数, 正規表現)`、`72 throws(関数, 正規表現)` ／ 61,68,72 | 1 合格 |

#### domain-validation.test.js

[基準版の試験](../../ゲーム本体/node-server/test/domain-validation.test.js)。直接import `../src/bootstrap/cli.js`、`../src/domain/assets.js`、`../src/domain/memory.js`、`../src/domain/realtime.js`、`../src/domain/story.js`、`../src/domain/validation.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `49:1` memory validators preserve ordinary Japanese text and reject secrets | `runtime@50`、`validateImportantMemories@53`、`validateImportantMemories@63` 補助 `runtime@37`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 77 | `61 equal(memories.length, 1)`、`63 throws(関数)`、`93 deepEqual(summary.ongoingTopics, [文字列])` ／ 61–63,74–75,78,82,93 | 1 合格 |
| `96:1` structured response text uses code-point boundaries while ordinary text keeps UTF-16 limits | `runtime@97`、`truncateCodePoints@105`、`normalizeText@106` 補助 `runtime@37`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 135,137–139 | `104 equal(countCodePoints(文字列), 2)`、`106 throws(関数, 正規表現)`、`152 throws(関数, 正規表現)` ／ 104–107,111,121–122,132–134,140,151–152 | 1 合格 |
| `158:1` asset validation leaves one usable background and portrait per character | `runtime@159`、`validateAssetRestrictions@162`、`getAssetAvailability@166` 補助 `runtime@37`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `172 equal(validateAssetAvailability(availability,gameModel).characterPortraits.length, 1)`、`178 throws(関数)` ／ 172,178 | 1 合格 |
| `184:1` real-time and story validators accept structurally valid snapshot blocks | `runtime@185`、`createJapanRealTimeContext@187`、`validateStorySaveState@201` 補助 `runtime@37`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `192 equal(realTime.localDate, 文字列)`、`306 throws(関数, 正規表現)`、`357 throws(関数, 正規表現)` ／ 192–194,229,247,277,300,306,322,326,337–338,349,356–357 | 1 合格 |
| `363:1` automatic story encounters use unbiased deterministic percentage buckets | `runtime@364` 補助 `runtime@37`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 393,398 | `390 deepEqual(first, getStoryEncounter(baseRequest,twentyPercentModel))`、`410 equal(getStoryEncounter({…,allowedCharacterIds},withChance(100)).participantCharacterIds.length, 1)` ／ 390,400,402,404,406,410 | 1 合格 |

#### gameplay-api-integration.test.js

[基準版の試験](../../ゲーム本体/node-server/test/gameplay-api-integration.test.js)。直接import `../src/api/game-api.js`、`../src/bootstrap/cli.js`、`../src/domain/adventure-settings.js`、`../src/domain/assets.js`、`../src/domain/chat-customization-settings.js`、`../src/domain/chat-validation.js`、`../src/domain/chat.js`、`../src/domain/story.js`、`../src/http/server.js`、`../src/services/grok-gameplay.js`、`../test-support/app-dialog-fixture.js`、`../test-support/background-audio-baseline.json`、`../test-support/browser-situation-fixture.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `adventure-settings.js`、`asset-restrictions.js`、`blackjack.js`、`character-mentions.js`、`character-profiles.js`、`character-sessions.js`、`character-settings.js`、`character-visuals.js`、`chat-customization-draft.js`、`chat-customization-settings.js`、`chat-flow.js`、`chat-request.js`、`chat-start-flow.js`、`checkpoint-restore.js`、`collapsible-sections.js`、`high-low.js`、`important-memories.js`、`important-memory-state.js`、`item-registrations.js`、`medium-memory-state.js`、`medium-memory-summary-flow.js`、`memory-scopes.js`、`participant-change-flow.js`、`roulette.js`、`save-flow.js`、`scene-images.js`、`state-lifecycle.js`、`story-flow.js`、`story-mode.js`、`synopsis.js`、`visual-context.js`、`world-events.js`、`worldline.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `534:1` demo HTTP resolves fixed background names and registered IDs across catalog changes |  条件・反復 553,559–560,567,576 | 下位ケースの成否を集約 554 | 1 合格 |
| `554:11` name | `createCleanupScope@555`、`createBaselineBackgroundConfiguration@556`、`backgroundSets.find@558` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 外側反復 553 条件・反復 559–560,567,576 | `579 equal(response.status, 200)`、`580 equal(response.body.background, expected)` ／ 579–580 | 5 合格 4b8d9974fc28, 67d37aed71ec, d17a2af48879, 2ce9d6e4d294, 5fd3be9bbc7c |
| `586:1` ending real HTTP mock validates one structured call, replay, failure retry and usage category | `createCleanupScope@587`、`startMockXai@588`、`createRuntimeServer@595` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 589,646,658 | `614 ok(added.every(関数))`、`667 equal(mock.state.requests.length, initialCount+1)` ／ 614–615,618,620,622,625,627–629,631–632,638–639,641–642,644–645,660–661,664–667 | 1 合格 |
| `671:1` one selected isekai location reaches the real prompt, schema, and accepted movement | `createCleanupScope@672`、`startMockXai@674`、`createRuntimeServer@690` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 675,693 | `699 equal(response.status, 200)`、`703 deepEqual(added.filter(関数), selection)` ／ 699–700,702–703 | 1 合格 |
| `707:1` one selected hakoniwa location reaches the real prompt, schema, and accepted movement | `createCleanupScope@708`、`startMockXai@710`、`createRuntimeServer@726` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 711,729 | `735 equal(response.status, 200)`、`739 deepEqual(added.filter(関数), selection)` ／ 735–736,738–739 | 1 合格 |
| `754:1` manual input commits reach the real app request, demo API, v27 save, and catalog | `createCleanupScope@755`、`createRuntimeServer@756`、`loadManualBrowserModules@759` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createRuntimeServer@491` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受・VM 条件・反復 950 | `809 equal(memoryMutations, 1)`、`981 equal(getChatCustomizationConfigurationAvailability(validated,model).usable, true)` ／ 809–810,812,816–817,835–836,838,842–843,871–872,896–899,903,905–908,920,966–970,972,980–981 | 1 合格 |
| `984:1` situation runtime keeps one data chain through start, atomic chat, summary, save, load, and next request | `createCleanupScope@985`、`startMockXai@986`、`createRuntimeServer@1014` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受・VM 条件・反復 987,1009,1151–1152,1157,1168,1171,1183,1188,1341,1535,1576,1638,1702,1770,1814,1843 | `1228 equal(startController.start(participants[0]), true)`、`1743 throws(関数, assert.AssertionError)`、`1857 equal(mock.state.requests.length, countAfterWorldOn)` ／ 1228–1233,1505–1513,1518,1520–1521,1525–1527,1532,1538–1539,1542–1543,1572–1573,1583–1586,1592–1593,1596–1598,1603–1605,1607,1612–1615,1617–1620,1648–1649,1654,1656–1660,1662–1663,1666,1668–1670,1672,1683–1691,1693–1695,1697,1705–1707,1710,1717–1720,1722,1724–1728,1735–1738,1743,1746,1751–1752,1756–1757,1759,1765–1769,1771,1778,1780,1783–1788,1796,1806,1808,1820–1821,1823,1825,1827,1835–1836,1849,1852,1855–1857 | 1 合格 |
| `1860:1` legacy chat and story requests keep fixed complete Grok bodies | `createCleanupScope@1861`、`startMockXai@1862`、`createRuntimeServer@1863` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 1905 | `1915 equal(response.status, 200)`、`1925 deepEqual(actualDigests, Object.fromEntries(cases.map(関数)))` ／ 1915,1922–1923,1925 | 1 合格 |
| `1930:1` HTTP shared order survives browser commit, v27 reload, swapped owners, and free track | `createCleanupScope@1931`、`startMockXai@1933`、`createRuntimeServer@1949` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・VM・製品関数を直接呼出 条件・反復 1934 | `1966 equal(response.status, 200)`、`2149 equal(acceptedFree.status, 200)` ／ 1966–1967,1969,1972–1975,2035–2038,2040,2043–2045,2048–2050,2071,2075,2077,2079–2085,2087–2088,2094–2096,2106,2137–2138,2141,2145–2146,2149 | 1 合格 |
| `2152:1` stage 7 demo chat covers every character and mode with strict participant states | `createCleanupScope@2153`、`createRuntimeServer@2154`、`chatPayload@2164` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createRuntimeServer@491` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 2156,2158 | `2171 equal(result.status, 200)`、`2190 equal(generallyInvalid.body.code, chat_request_invalid)` ／ 2171–2174,2180–2181,2189–2190 | 1 合格 |
| `2193:1` HTTP chat normalizes tab input and accepts the completed turn as next history | `createCleanupScope@2194`、`createRuntimeServer@2195`、`chatPayload@2197` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createRuntimeServer@491` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 | `2201 equal(accepted.status, 200)`、`2216 equal(rejected.body.code, chat_message_invalid)` ／ 2201,2210,2215–2216 | 1 合格 |
| `2219:1` HTTP chat accepts canonical medium-memory editor text | `createCleanupScope@2220`、`createRuntimeServer@2221`、`chatPayload@2226` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createRuntimeServer@491` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 | `2239 equal(response.status, 200)` ／ 2239 | 1 合格 |
| `2242:1` stage 7 accepts unset relationships and validates directional character references | `createCleanupScope@2243`、`createRuntimeServer@2244`、`chatPayload@2251` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createRuntimeServer@491` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 2277 | `2259 equal(unsetResponse.status, 200)`、`2322 equal(response.body.code, expectedCode)` ／ 2259,2275,2321–2322 | 1 合格 |
| `2326:1` stage 7 browser mention resolver reserves longest ranges before selecting unique nonparticipants | `loadCharacterMentions@2327` 補助 `loadCharacterMentions@744` 接点 ファイルI/O・VM 条件・反復 2348 | `2339 deepEqual(Array.from(mentions.resolveMentionedCharacterIds(文字列,characters)), [文字列,文字列])`、`2440 deepEqual(Array.from(mentions.getSuggestionContext({value,caret,characters,…}).candidates,関数), [文字列])` ／ 2339,2359,2372,2379,2386,2395,2412,2416,2423,2430,2440 | 1 合格 |
| `2452:1` R03B browser mentions flow through HTTP validation and prompt filtering | `createCleanupScope@2453`、`startMockXai@2454`、`createRuntimeServer@2455` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・VM・製品関数を直接呼出 | `2461 ok(long&&short, 文字列)`、`2548 match(separatePrompt, 正規表現)` ／ 2461,2503,2510,2512–2515,2524–2526,2535,2545,2547–2548 | 1 合格 |
| `2551:1` stage 7 browser character customization keeps explicit empty optional sections | `readFile@2552`、`vm.runInNewContext@2557`、`settings.normalizeCustomizationSections@2574` 接点 ファイルI/O・VM 条件・反復 2599,2631 | `2582 deepEqual({…}, {basicSettings,interests,speechStyle,…})`、`2639 equal(settings.normalizeDisplayName(invalidName,40), 文字列)` ／ 2582,2590–2591,2595,2606,2610,2615,2618,2625,2629–2630,2638–2639 | 1 合格 |
| `2643:1` stage 7 validates detailed topic references as nonparticipant mention data | `createCleanupScope@2644`、`createRuntimeServer@2645`、`chatPayload@2653` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createRuntimeServer@491` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 2718 | `2673 equal(accepted.status, 200)`、`2727 equal(rejected.body.code, chat_topic_characters_invalid)` ／ 2673–2674,2726–2727 | 1 合格 |
| `2731:1` stage 7 story encounter, options, and medium summary are deterministic and replay-safe | `createCleanupScope@2732`、`createRuntimeServer@2733`、`mediumRequest@2821` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createRuntimeServer@491` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 2762,2772,2777 | `2756 deepEqual(firstEncounter, secondEncounter)`、`2862 equal(freeWithGameMemory.body.code, chat_medium_memories_invalid)` ／ 2756–2760,2767–2769,2778,2786,2806–2808,2813,2818–2819,2826–2828,2833,2842,2861–2862 | 1 合格 |
| `2865:1` poker-room settlements reach the turn context as past events and reject other scopes before Grok | `createCleanupScope@2866`、`startMockXai@2867`、`createRuntimeServer@2868` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・VM・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 2881,2942,2956,2961,2981,2992,2995,3000 | `2875 notEqual(base.location, casinoContext.backgroundId)`、`3012 equal(mock.state.requests.length, count)` ／ 2875,2884,2886,2890,2895,2918–2919,2922–2926,2930–2933,2935,2937,2943–2944,2946–2954,2964–2965,2968,2983,2994–2995,2998,3007–3008,3011–3012 | 1 合格 |
| `3015:1` stage 7 mock Grok expands world, relationship, memory, story, schema, and diagnostics | `createCleanupScope@3016`、`startMockXai@3017`、`createRuntimeServer@3018` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 | `3024 ok(nonSelectedModelId)`、`3346 ok(mock.state.requests.every(関数))` ／ 3024,3027–3029,3032–3034,3089,3097,3107,3109–3116,3118–3119,3124–3127,3129–3131,3133–3143,3147,3151–3157,3162,3170,3174–3180,3210–3211,3216,3220–3226,3232–3233,3239–3241,3251–3252,3262–3264,3274,3283–3284,3290–3292,3297–3298,3313–3318,3328–3329,3334–3335,3344–3346 | 1 合格 |
| `3350:1` HTTP chat carries delegated candidates without publishing authority or extra requests | `createCleanupScope@3351`、`startMockXai@3352`、`createRuntimeServer@3364` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 3354 | `3371 equal(response.status, 200)`、`3380 equal(….response_format.json_schema.schema.properties.background, undefined)` ／ 3371–3374,3377–3380 | 1 合格 |
| `3383:1` legacy story mixed unavailable outfit and available background are enforced before public response | `createCleanupScope@3384`、`startMockXai@3385`、`createRuntimeServer@3398` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 3387,3437 | `3415 equal(response.status, 200)`、`3443 equal(diagnosticText.includes(secret), false)` ／ 3415–3419,3423,3425,3427,3433–3434,3443 | 1 合格 |
| `3447:1` stage 3 parameter story chat uses dynamic bounds and remains retryable after an incomplete candidate | `createCleanupScope@3448`、`startMockXai@3449`、`createRuntimeServer@3450` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 | `3495 equal(rejected.status, 502)`、`3548 equal(zeroRejected.body.code, chat_story_context_invalid)` ／ 3495–3496,3499–3501,3511,3515–3519,3531,3534–3537,3547–3548 | 1 合格 |
| `3552:3` parameter story chat rejects [invalidOrder] participant IDs and retries the same request | `createCleanupScope@3553`、`startMockXai@3554`、`createRuntimeServer@3557` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 外側反復 3551 | `3593 equal(rejected.status, 502)`、`3610 equal(….state.requests.filter(関数).length, 2)` ／ 3593–3594,3596–3598,3607–3610 | 2 合格 1ad1bd089741, ef175d96a97d |
| `3615:1` stage 7 semantic summary failure keeps the request retryable | `createCleanupScope@3616`、`startMockXai@3617`、`createRuntimeServer@3620` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 | `3626 equal(failed.status, 502)`、`3634 equal(….state.requests.filter(関数).length, 2)` ／ 3626–3627,3632–3634 | 1 合格 |
| `3638:1` local Grok boundary responses use matching schemas and remain retryable after rejection | `createCleanupScope@3639`、`startMockXai@3654`、`createRuntimeServer@3702` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 3657,3667,3676–3677 | `3739 equal(optionsFailure.status, 502)`、`3850 deepEqual(calls, {options,storyChat,memory,…})` ／ 3739–3740,3744–3746,3769–3770,3772–3774,3782–3785,3790–3791,3795–3796,3805–3806,3814–3815,3819–3821,3827–3828,3833–3834,3837–3839,3847–3848,3850 | 1 合格 |
| `3853:1` real app final-scene capture and ending builder reach local Grok with fixed stage, current portraits and exact replay | `createCleanupScope@3854`、`startMockXai@3856`、`createRuntimeServer@3862` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 模擬ダイアログ環境・ファイルI/O・実ランタイム生成・HTTP呼出・待受・VM・製品関数を直接呼出 条件・反復 3857,3882,3911,4005,4016,4034,4038,4051 | `3931 fail(文字列)`、`4062 deepEqual(….json_schema.schema.properties.background.enum, [stage])` ／ 3931–3932,3948,3950,3952,3958,3960–3961,3980–3983,3985,3988–3989,3997–3998,4001–4002,4004,4006,4008–4022,4024,4027,4030,4032,4054–4055,4059–4062 | 1 合格 |
| `4066:1` medium summary replay ignores only saved world display labels | `createCleanupScope@4067`、`startMockXai@4068`、`createRuntimeServer@4069` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 | `4079 equal(custom.status, 201)`、`4113 equal(….state.requests.filter(関数).length, 1)` ／ 4079,4088–4089,4100–4102,4111–4113 | 1 合格 |
| `4117:1` HTTP chat sends current-memory schema and records one safe validation diagnostic | `createCleanupScope@4118`、`startMockXai@4120`、`createRuntimeServer@4137` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 4122,4168 | `4143 equal(first.status, 200)`、`4170 equal(diagnosticText.includes(secret), false)` ／ 4143–4144,4153–4156,4160–4161,4165–4166,4170 | 1 合格 |
| `4174:1` HTTP chat and situation report sensitive add and update without exposing contents | `createCleanupScope@4175`、`startMockXai@4177`、`createRuntimeServer@4194` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 4178,4184,4193,4195,4201,4218 | `4208 equal(response.status, 502)`、`4219 equal(serialized.includes(secret), false)` ／ 4208–4211,4216,4219 | 1 合格 |
| `4224:1` HTTP chat preserves the original validation failure when diagnostics storage fails | `createCleanupScope@4225`、`startMockXai@4226`、`createRuntimeServer@4227` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 | `4234 equal(failed.status, 502)`、`4239 equal(….state.requests.filter(関数).length, 2)` ／ 4234–4236,4238–4239 | 1 合格 |
| `4243:1` HTTP chat records an empty Grok reply without response contents | `createCleanupScope@4244`、`startMockXai@4245`、`createRuntimeServer@4250` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 | `4254 equal(failed.status, 502)`、`4258 equal(records.filter(関数).length, 1)` ／ 4254–4255,4258 | 1 合格 |
| `4261:1` chat responses require complete JSON and remain retryable after rejection | `createCleanupScope@4262`、`startMockXai@4263`、`createRuntimeServer@4266` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成・HTTP呼出・待受 | `4272 throws(関数, {code})`、`4292 equal(….state.requests.filter(関数).length, 2)` ／ 4272,4275,4283–4284,4290–4292 | 1 合格 |
| `4296:1` invalid Grok control reply is not cached and tab reply is safe on retry | `createCleanupScope@4297`、`startMockXai@4298`、`createRuntimeServer@4299` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 | `4304 equal(failed.status, 502)`、`4310 equal(….state.requests.filter(関数).length, 2)` ／ 4304–4305,4307–4310 | 1 合格 |
| `4315:1` actual browser request through HTTP sends only present profiles in all chat modes and referenced items in all modes; clears old values | `createCleanupScope@4316`、`startMockXai@4317`、`createRuntimeServer@4323` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 4318,4326,4336–4337,4364–4365,4381,4392 | `4368 deepEqual(checkpoint, before)`、`4394 ok(payload.participantStates.every(関数))` ／ 4368–4371,4374,4376,4380,4382–4383,4386–4388,4390–4394 | 1 合格 |
| `4401:1` P1 real HTTP rejects disabled targets, keeps unavailable null and replays fixed requests | `createCleanupScope@4402`、`startMockXai@4404`、`createRuntimeServer@4417` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 4405,4407,4419,4424,4438 | `4432 equal(success.status, 200)`、`4456 equal(mock.state.requests.length, calls)` ／ 4432–4433,4435–4437,4442–4446,4452,4455–4456 | 1 合格 |
| `4461:1` P1 options and ending HTTP bodies ignore unused registry additions | `createCleanupScope@4462`、`startMockXai@4463`、`createRuntimeServer@4468` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成・HTTP呼出・待受 条件・反復 4464,4482 | `4487 deepEqual(….state.requests.at(-1).body, original)`、`4489 deepEqual(request, before)` ／ 4487–4489 | 1 合格 |
| `4494:1` HTTP chat replay preserves the real time sent before a setting change | `createCleanupScope@4495`、`startMockXai@4496`、`createRuntimeServer@4497` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 4510 | `4500 equal(enabled.status, 200)`、`4522 doesNotMatch(assembledSystemText(requests()[1].body), 正規表現)` ／ 4500,4504,4506,4508,4510–4511,4513,4515–4517,4519–4522 | 1 合格 |
| `4526:1` typed Grok response failures never cache success and allow the same request to retry |  条件・反復 4527,4533,4535,4537,4540,4547,4549,4591–4592 | 下位ケースの成否を集約 4528 | 1 合格 |
| `4528:11` kind | `createCleanupScope@4529`、`startMockXai@4532`、`state.requests.filter@4534` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@337` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 外側反復 4527 条件・反復 4533,4535,4537,4540,4547,4549,4591–4592 | `4573 equal(model.grokConnectionVerified, false)`、`4606 equal(….body.session.categories[category].successCount, 2)` ／ 4573,4575–4582,4585,4587–4591,4593–4594,4598–4599,4602–4604,4606 | 4 合格 31e06f7d89fe, c082456a7766, a793ab8fcc2a, c478361e6869 |

#### message-references.test.js

[基準版の試験](../../ゲーム本体/node-server/test/message-references.test.js)。直接import `../src/domain/chat-references.js`。本文と配信物に共通するファイル名 `character-mentions.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `33:3` mixed references reserve UTF-16 spans: [text] |  外側反復 20 条件・反復 43 | `35 deepEqual(plain(browser.resolveMessageReferences(text,characters)), result)`、`47 deepEqual(result.itemReferences, itemIds.map(関数))` ／ 35–39,41–42,45,47 | 11 合格 32d879a7a1b7, cb553af3d1c1, 910c33bf02ff, 424caef1318d, 4c5e3f936c84, 9a4fc4ad5fdc, 34aee23b26ed, f776db0e038f, 91afc2a0758c, 3975991ce5d3, 9b93048b28a3 |
| `51:1` one suggestion context respects reserved ranges, types and independent limits | 登録引数 51–61 | `53 equal(get(文字列).marker, 文字列)`、`60 equal(get(文字列), null)` ／ 53–60 | 1 合格 |
| `63:1` item candidates count the complete replacement, including short names outside the edited fragment |  条件・反復 71 | `72 deepEqual(candidates(value), [文字列])`、`80 deepEqual(candidates(repeatedShort), [文字列])` ／ 72,74,76–78,80 | 1 合格 |
| `83:1` character candidates count the complete replacement without changing send limits | 登録引数 83–101 | `90 deepEqual(get(fragment), [文字列])`、`100 deepEqual(plain(browser.resolveMessageReferences(文字列,catalog).characterIds), [文字列,文字列])` ／ 90–96,98–100 | 1 合格 |

#### secret-profile.test.js

[基準版の試験](../../ゲーム本体/node-server/test/secret-profile.test.js)。直接import `../src/domain/secret-profile.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `9:1` secret profile keeps stable order and sparse known characters | `validateSecretProfile@10` 接点 製品関数を直接呼出 | `13 deepEqual(result, [{id,text,knownCharacterIds}])`、`19 deepEqual(restrictSecretProfileCharacters(result,[文字列]), [{id,text,knownCharacterIds}])` ／ 13,16–19 | 1 合格 |
| `24:1` secret profile rejects missing, extra, duplicate and unknown input | `validateSecretProfile@43` 接点 製品関数を直接呼出 条件・反復 42 | `43 throws(関数)` ／ 43 | 1 合格 |

#### synopsis.test.js

[基準版の試験](../../ゲーム本体/node-server/test/synopsis.test.js)。直接import `../src/domain/synopsis.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `12:1` synopsis normalization is multiline, tab-safe, trimmed, and bounded by UTF-16 units | `normalizeSynopsis@13`、`normalizeSynopsis@14`、`normalizeSynopsis@15` 接点 製品関数を直接呼出 | `13 equal(normalizeSynopsis(文字列), 文字列)`、`15 throws(関数, error.code=synopsis_invalid)`、`17 equal(isValidSynopsis(文字列,rules), true)` ／ 13–17 | 1 合格 |
| `20:1` synopsis rejects missing, forbidden-control, and invalid-rule inputs | `normalizeSynopsis@22`、`isValidSynopsis@23`、`normalizeSynopsis@28` 接点 製品関数を直接呼出 条件・反復 21,26–27 | `22 throws(関数, error.code=synopsis_invalid)`、`31 throws(関数, error.code=synopsis_invalid)` ／ 22–23,28,31 | 1 合格 |

### 対局・ゲーム進行

計算器の境界値・偽結果拒否と、ボタンやタイマーを経由した決済の一回性には別々の失敗経路がある。 登録・展開元 68 箇所、実行イベント 68 件。

#### blackjack.test.js

[基準版の試験](../../ゲーム本体/node-server/test/blackjack.test.js)。直接import `../src/domain/blackjack-result.js`。本文と配信物に共通するファイル名 `blackjack.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `18:1` aces adjust and decks have unique cards | 登録引数 18–22 | `19 equal(score([card(文字列),card(文字列,文字列),card(文字列)]), 21)`、`21 equal(new Set.size, 52)` ／ 19–21 | 1 合格 |
| `23:1` blackjack, draw and ordinary win settle once | `g.settle@27` | `25 equal(g.start(10), true)`、`31 equal(w.snapshot().result.change, 50)` ／ 25–27,29,31 ／ 委譲 test/blackjack.test.js:13 | 1 合格 |
| `33:1` dealer stands on soft 17 and player bust loses | 登録引数 33–38 | `35 equal(g.snapshot().dealer.length, 2)`、`37 equal(b.snapshot().result.change, -20)` ／ 35,37 ／ 委譲 test/blackjack.test.js:13 | 1 合格 |
| `39:1` unfinished bet is returned and completed results counted once | `g.settle@42`、`u.settle@44` | `41 equal(g.next(), true)`、`44 equal(u.snapshot().chips, 100)` ／ 41–42,44 ／ 委譲 test/blackjack.test.js:13 | 1 合格 |
| `46:1` dealer natural wins and a three-card 21 continues through dealer play | 登録引数 46–59 | `49 equal(natural.snapshot().result.outcome, loss)`、`58 equal(twentyOne.snapshot().chips, 120)` ／ 49–50,53–58 ／ 委譲 test/blackjack.test.js:13 | 1 合格 |
| `60:1` insufficient balance and rejected repeated actions cannot create a settlement twice | `g.settle@71`、`g.settle@72` | `62 equal(g.start(15), false)`、`72 equal(g.settle(), null)` ／ 62,64–66,68–72 ／ 委譲 test/blackjack.test.js:13 | 1 合格 |
| `78:1` blackjack settlement validates exact fields, ownership, and numeric bounds | `validateBlackjackResult@79`、`validateBlackjackRecord@81`、`validateBlackjackRecord@83` 接点 製品関数を直接呼出 条件・反復 80 | `79 equal(validateBlackjackResult({record,pendingConversation},model).record.endChips, 115)`、`81 throws(関数)`、`85 throws(関数)` ／ 79,81,83–85 | 1 合格 |
| `87:1` bet multiples and maximum payout remain within safe integer balances |  条件・反復 88,91 | `88 equal(g.start(amount), true)`、`93 equal(canBet(10,Number.MAX_SAFE_INTEGER-14), false)` ／ 88,90–93 ／ 委譲 test/blackjack.test.js:13 | 1 合格 |
| `95:1` cumulative settlement bounds accept expanded bets and terminate for huge counts | `validateBlackjackRecord@96`、`validateBlackjackRecord@97`、`validateBlackjackRecord@98` 接点 製品関数を直接呼出 条件・反復 96–97 | `96 doesNotThrow(関数)`、`97 throws(関数)`、`99 throws(関数)` ／ 96–99 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `gameWith@9` | `13 notEqual(index, -1)` | 13 |

#### browser-blackjack-flow.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-blackjack-flow.test.js)。直接import `../src/domain/blackjack-result.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `asset-restrictions.js`、`blackjack-flow.js`、`blackjack.js`、`casino-portrait.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `62:1` bet selection accumulates, clears, respects balance and commits once | `setup@64`、`core.createGame@64`、`app.controller.open@65` 補助 `setup@24` 接点 VM・ファイルI/O 条件・反復 71 | `67 equal(app.elements.wagerAmount.textContent, 文字列)`、`83 equal(decks, 1)` ／ 67–70,72,74–75,78,80–81,83 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `85:1` 115 chips allows selecting 110 but rejects an additional 10 | `setup@87`、`core.createGame@87`、`app.controller.open@88` 補助 `setup@24` 接点 VM・ファイルI/O 条件・反復 90 | `89 equal(game.snapshot().chips, 115)`、`93 equal(game.snapshot().bet, 110)` ／ 89,91–93 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `95:1` table protects an unfinished round, settles once, and releases its owner | `setup@96`、`core.createGame@96`、`app.controller.open@97` 補助 `setup@24` 接点 VM・ファイルI/O | `97 equal(app.controller.open(), true)`、`123 equal(app.elements.portrait.hidden, true)` ／ 97,101,103,106–109,111–115,117–119,121–123 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `125:1` dealer winning without player bust highlights the dealer hand | `setup@126`、`core.createGame@126`、`app.controller.open@127` 補助 `setup@24` 接点 VM・ファイルI/O | `130 match(app.elements.roundResult.textContent, 正規表現)`、`132 equal(….elements.dealerHand.classList.contains(文字列), true)` ／ 130–132 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `134:1` round highlight ends after one second without losing the result or balance | `setup@139`、`core.createGame@139`、`app.controller.open@140` 補助 `setup@24` 接点 VM・ファイルI/O 条件・反復 135 | `144 equal(….elements.playerHand.classList.contains(文字列), true)`、`151 equal(app.elements.next.disabled, false)` ／ 144–145,147–151 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `154:1` reduced motion keeps the readable result and allows continuing immediately | `setup@155`、`core.createGame@155`、`app.controller.open@156` 補助 `setup@24` 接点 VM・ファイルI/O | `157 match(app.elements.roundResult.textContent, 正規表現)`、`160 equal(app.timers.length, 0)` ／ 157–160 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `162:1` in-progress blackjack cannot close or refund before its result | `setup@163`、`core.createGame@163`、`app.controller.open@164` 補助 `setup@24` 接点 VM・ファイルI/O 条件・反復 166 | `165 equal(app.elements.close.disabled, true)`、`171 equal(app.hasOwner(), false)` ／ 165,167–171 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `173:1` natural blackjack remains locked while dealing and unlocks once the result is shown | `setup@174`、`core.createGame@174`、`app.controller.open@175` 補助 `setup@24` 接点 VM・ファイルI/O | `176 equal(app.elements.close.disabled, true)`、`179 equal(app.settled.length, 1)` ／ 176–179 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `182:1` Escape keydown is consumed twice during play and exits once after animation | `setup@185`、`core.createGame@185`、`app.controller.open@186` 補助 `setup@24` 接点 VM・ファイルI/O 条件・反復 183,189 | `188 equal(prevented, 2)`、`193 equal(app.settled.length, 1)` ／ 188,190–193 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `197:1` blackjack rotation preserves an unfinished hand and blocks exit after return | `setup@198`、`core.createGame@198`、`app.controller.open@199` 補助 `setup@24` 接点 VM・ファイルI/O | `200 equal(app.elements.close.disabled, true)`、`202 equal(app.settled.length, 1)` ／ 200–202 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `205:1` draft in a later round closes and settles the previous round once | `setup@206`、`core.createGame@206`、`app.controller.open@207` 補助 `setup@24` 接点 VM・ファイルI/O | `209 equal(app.elements.close.disabled, false)`、`210 equal(app.settled[0].result.losses, 1)` ／ 209–210 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `212:1` table setup failure releases its operation owner | `setup@213`、`app.controller.open@214` 補助 `setup@24` 接点 VM・ファイルI/O | `214 throws(関数, 正規表現)`、`216 equal(app.elements.dialog.open, false)` ／ 214–216 | 1 合格 |
| `218:1` face crop uses validated source pixels and suppresses missing, mismatched and failed images | `setup@219`、`good.controller.open@221`、`good.images.?.onload@221` 補助 `setup@24` 接点 VM・ファイルI/O | `222 equal(good.elements.portrait.hidden, false)`、`230 equal(drawn.length, 1)` ／ 222–223,225,227–230 | 1 合格 |
| `232:1` deal, hit, reveal and dealer draw are presented in order with one sound per event | `setup@234`、`core.createGame@234`、`app.controller.open@235` 補助 `setup@24` 接点 VM・ファイルI/O | `236 equal(app.elements.playerCards.children.length, 0)`、`266 equal(app.elements.next.disabled, false)` ／ 236–238,240–248,251–252,255–257,259–266 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `268:1` animation deadlines allow bet, deal and outcome to finish, including natural blackjack | `setup@273`、`core.createGame@273`、`app.controller.open@274` 補助 `setup@24` 接点 VM・ファイルI/O 条件・反復 269,278,280 | `276 ok(times.at(-1)-times[0]>=350)`、`284 equal(app.settled.length, 1)` ／ 276–278,280–281,284 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `287:1` hiding during a deal cancels later sounds and keeps the committed round | `setup@288`、`core.createGame@288`、`app.controller.open@289` 補助 `setup@24` 接点 VM・ファイルI/O | `292 deepEqual(app.sounds, before)`、`293 equal(app.elements.hit.disabled, false)` ／ 292–293 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `295:1` rotation during the first deal drops delayed effects and keeps the committed round | `setup@296`、`core.createGame@296`、`app.controller.open@297` 補助 `setup@24` 接点 VM・ファイルI/O | `299 equal(first.classList.contains(文字列), true)`、`304 equal(app.elements.hit.disabled, false)` ／ 299,301–304 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `306:1` a delayed callback sees the rotation gate before its change event | `setup@307`、`core.createGame@307`、`app.controller.open@308` 補助 `setup@24` 接点 VM・ファイルI/O | `310 deepEqual(app.sounds, before)`、`310 equal(app.elements.playerCards.children.length, 2)` ／ 310 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `312:1` outcome sounds and sound failures do not change settlement | `setup@317`、`core.createGame@317`、`app.controller.open@318` 補助 `setup@24` 接点 VM・ファイルI/O 条件・反復 313,319 | `320 equal(app.sounds.at(-1), expected)`、`323 equal(app.settled.length, 1)` ／ 320,322–323 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `326:1` all outcomes keep result and balance after animations until next round | `setup@332`、`core.createGame@332`、`app.controller.open@333` 補助 `setup@24` 接点 VM・ファイルI/O 条件・反復 327 | `335 match(app.elements.roundResult.textContent, label)`、`337 equal(app.elements.roundResult.textContent, 文字列)` ／ 335–337 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `340:1` central outcome labels and expiry follow each committed result | `setup@347`、`core.createGame@347`、`app.controller.open@348` 補助 `setup@24` 接点 VM・ファイルI/O 条件・反復 341,349 | `350 equal(app.elements.outcome.hidden, false)`、`355 deepEqual(app.sounds, sounds)` ／ 350–352,354–355 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `358:1` outcome remains independent of wait, next round, closing and stale expiry | `setup@360`、`core.createGame@360`、`app.controller.open@361` 補助 `setup@24` 接点 VM・ファイルI/O | `362 equal(app.elements.outcome.textContent, 文字列)`、`371 equal(app.settled.length, 1)` ／ 362–371 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `373:1` hidden page and rotation dismiss an outcome without replay | `setup@375`、`core.createGame@375`、`app.controller.open@376` 補助 `setup@24` 接点 VM・ファイルI/O 条件・反復 374,378 | `377 equal(app.elements.outcome.hidden, false)`、`381 match(app.elements.roundResult.textContent, 正規表現)` ／ 377,380–381 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |
| `384:1` real app entry allows the three casino venues and respects chat and asset restrictions | `fs.readFileSync@385`、`fs.readFileSync@387`、`Function(文字列,fs.readFileSync(path.join(publicRoot,文字列),文字列))@389` 接点 ファイルI/O 条件・反復 395–396,402 | `398 equal(predicate(), true)`、`410 equal(predicate(), false)` ／ 398,407,409–410 | 1 合格 |
| `413:1` minigame menu rechecks entry after showing the three games in the poker room | `fs.readFileSync@414`、`Function(SpreadElement,書式(extractScriptFunctionSource(source,文字列),extractScriptFunctionSource(source,文字列),extractScriptFunctionSource(source,文字列),listener(文字列),listener(文字列),gameListeners,keydown))@432`、`elements.menuMinigameButton.click@436` 接点 ファイルI/O 条件・反復 442,452 | `437 deepEqual(starts, [])`、`456 deepEqual(starts, games)` ／ 437–438,440,445,448,451,454,456 | 1 合格 |
| `459:1` real app table wiring resolves normal portrait and emits a valid save result | `fs.readFileSync@460`、`Function(SpreadElement,書式(extractScriptFunctionSource(source,文字列),extractScriptFunctionSource(source,文字列),block))@474`、`config.commitSettlement@483` 接点 ファイルI/O・製品関数を直接呼出 | `462 ok(block)`、`487 equal(dirty, true)` ／ 462,476–479,481–482,485–487 | 1 合格 |
| `490:1` real app menu opens the poker-room table and displays its settlement after moving | `fs.readFileSync@491`、`fs.readFileSync@497`、`requests.push@502` 接点 ファイルI/O・VM 条件・反復 494,505,510–511 | `520 ok(compiled.blackjackFlow)`、`536 equal(requests.length, 0)` ／ 520,522–523,525,527–532,535–536 ／ 委譲 test/browser-blackjack-flow.test.js:57 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `deckFor@55` | `57 notEqual(i, -1)` | 57 |

#### browser-high-low-flow.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-high-low-flow.test.js)。本文と配信物に共通するファイル名 `high-low-flow.js`、`high-low.js`、`state-lifecycle.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `22:1` bet, unrevealed card, blocked escape and one settlement | `setup@23`、`a.controller.open@23`、`a.e.clear.click@23` 補助 `setup@9` 接点 VM・ファイルI/O | `23 equal(a.controller.open(), true)`、`26 equal(a.settled.length, 1)` ／ 23–26 | 1 合格 |
| `28:1` hidden interruption presents the fixed result without replay | `setup@29`、`a.controller.open@29`、`a.e.start.click@29` 補助 `setup@9` 接点 VM・ファイルI/O | `29 match(a.e.offer.textContent, 正規表現)`、`29 equal(a.e.close.disabled, true)` ／ 29 | 1 合格 |
| `33:1` real app menu rechecks eligibility before opening the table | `fs.readFileSync@34`、`setup@36`、`elements.menuHighLowButton.click@38` 補助 `setup@9` 接点 ファイルI/O・VM | `35 ok(listener)`、`38 equal(closed, 2)` ／ 35,38 | 1 合格 |
| `40:1` reduced motion resolves immediately and suppresses stale callbacks | `setup@41`、`a.controller.open@41`、`a.e.start.click@41` 補助 `setup@9` 接点 VM・ファイルI/O | `41 equal(a.e.choice1.disabled, false)`、`41 equal(a.settled.length, 1)` ／ 41 | 1 合格 |
| `43:1` rotation during reveal retains result and never replays audio | `setup@44`、`a.controller.open@44`、`a.e.start.click@44` 補助 `setup@9` 接点 VM・ファイルI/O | `44 equal(a.sounds.length, soundCount)`、`44 equal(a.e.close.disabled, true)` ／ 44 | 1 合格 |
| `48:1` resolved balances have no pending payout and insufficient funds direct settlement | `setup@49`、`a.controller.open@49`、`a.e.start.click@49` 補助 `setup@9` 接点 VM・ファイルI/O | `49 match(a.e.offer.textContent, 正規表現)`、`51 match(c.e.offer.textContent, 正規表現)` ／ 49–51 | 1 合格 |
| `53:1` both choices exceeding limit lead to cashout | `setup@54`、`a.controller.open@54`、`a.e.start.click@54` 補助 `setup@9` 接点 VM・ファイルI/O | `54 equal(a.e.choice1.disabled, true)`、`54 match(a.e.message.textContent, 正規表現)` ／ 54 | 1 合格 |
| `56:1` cashout and loss block all exits through chip movement but not outcome lifetime | `setup@58`、`a.controller.open@58`、`a.e.start.click@58` 補助 `setup@9` 接点 VM・ファイルI/O 条件・反復 57,60 | `59 equal(reveal.d, 600)`、`62 equal(a.e.dialog.open, false)` ／ 59–62 | 1 合格 |
| `65:1` correct indicator and sound differ from final win and loss | `setup@66`、`a.controller.open@66`、`a.e.start.click@66` 補助 `setup@9` 接点 VM・ファイルI/O | `66 equal(….e.nextCard.classes.has(文字列), true)`、`67 deepEqual(b.sounds, [文字列,文字列,文字列,…])` ／ 66–67 | 1 合格 |
| `71:1` real shared casino eligibility and ownership guard high-low entry | `fs.readFileSync@72`、`vm.runInNewContext@76`、`fs.readFileSync@76` 補助 `setup@9` 接点 ファイルI/O・VM 条件・反復 77–78,88,90 | `72 ok(match)`、`91 throws(関数)`、`91 equal(setup({canOpen,coordinator}).controller.open(), true)` ／ 72,81–82,84,88–91 | 1 合格 |
| `93:1` interrupting chip movement restores results without replay or double settlement | `setup@94`、`a.controller.open@94`、`a.e.start.click@94` 補助 `setup@9` 接点 VM・ファイルI/O 条件・反復 94–95 | `94 equal(a.e.close.disabled, true)`、`96 equal(a.settled.length, 1)` ／ 94,96 | 1 合格 |
| `100:1` chip visuals remain bounded without limiting the wager or next round | `setup@101`、`a.controller.open@101`、`a.e.start.click@101` 補助 `setup@9` 接点 VM・ファイルI/O 条件・反復 102,105 | `101 match(a.e.balance.textContent, 正規表現)`、`105 match(a.e.balance.textContent, 正規表現)` ／ 101–105 | 1 合格 |

#### browser-roulette-flow.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-roulette-flow.test.js)。本文と配信物に共通するファイル名 `roulette-flow.js`、`roulette.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `31:1` draft amounts, clearing, limit, hidden result and single landing | `setup@32`、`a.controller.open@32`、`a.e.clear.click@33` 補助 `setup@11` 接点 VM・ファイルI/O 条件・反復 33 | `32 equal(a.controller.open(), true)`、`35 equal(a.sounds.filter(関数).length, 1)` ／ 32–35 | 1 合格 |
| `37:1` close, Escape and settlement are ignored during spin and do not reveal early | `setup@38`、`a.controller.open@38`、`a.e.spin.click@38` 補助 `setup@11` 接点 VM・ファイルI/O 条件・反復 40 | `39 equal(a.e.close.disabled, true)`、`43 equal(a.settled[0].endChips, 70)` ／ 39,41–43 | 1 合格 |
| `45:1` Escape keydown is intercepted twice and exits once after landing | `setup@46`、`a.controller.open@46`、`a.e.spin.click@46` 補助 `setup@11` 接点 VM・ファイルI/O | `48 equal(prevented, 2)`、`49 equal(a.settled.length, 1)` ／ 48–49 | 1 合格 |
| `51:1` reduced motion reveals immediately; hidden interruptions never replay | `setup@52`、`a.controller.open@52`、`a.e.spin.click@52` 補助 `setup@11` 接点 VM・ファイルI/O | `52 match(a.e.result.textContent, 正規表現)`、`53 match(b.e.result.textContent, 正規表現)` ／ 52–53 | 1 合格 |
| `57:1` rotation hides geometry then restores only board scroll and never replays result | `setup@58`、`a.controller.open@58`、`a.e.spin.click@62` 補助 `setup@11` 接点 VM・ファイルI/O | `62 equal(a.timers[0].d, 200)`、`67 equal(measurements, 1)` ／ 62–67 | 1 合格 |
| `70:1` losing entire balance directs to settlement instead of impossible edits | `setup@71`、`a.controller.open@71`、`a.e.spin.click@71` 補助 `setup@11` 接点 VM・ファイルI/O | `72 match(a.e.balance.textContent, 正規表現)`、`73 equal(a.e.resultControls.hidden, false)` ／ 72–73 | 1 合格 |
| `77:1` entry rechecks permission, setup failure releases owner and empty exit preserves prior results | `setup@78`、`blocked.controller.open@78`、`blocked.controller.open@79` 補助 `setup@11` 接点 VM・ファイルI/O | `78 equal(blocked.controller.open(), false)`、`81 throws(関数)`、`81 throws(関数)` ／ 78–81 | 1 合格 |
| `84:1` old callbacks do not affect the next round or later visit | `setup@85`、`a.controller.open@85`、`a.e.spin.click@85` 補助 `setup@11` 接点 VM・ファイルI/O 条件・反復 87 | `87 match(a.e.result.textContent, 正規表現)`、`90 equal(a.settled.length, 1)` ／ 87–90 | 1 合格 |
| `94:1` real app menu rechecks entry and opens the real roulette table without a request | `fs.readFileSync@95`、`setup@98`、`elements.menuRouletteButton.click@100` 補助 `setup@11` 接点 ファイルI/O・VM | `97 ok(listener)`、`103 equal(requests, 0)` ／ 97,100–101,103 | 1 合格 |

#### high-low.test.js

[基準版の試験](../../ゲーム本体/node-server/test/high-low.test.js)。直接import `../src/domain/high-low-result.js`。本文と配信物に共通するファイル名 `high-low.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `8:1` rank choices and same-rank rules |  条件・反復 9,14,16–17 | `13 deepEqual(Array.from(choices,関数).sort(), expected)`、`19 equal(count, item.count)` ／ 13,19 | 1 合格 |
| `23:1` unrounded fraction is retained and settlement is once | `hl.createGame@23`、`game.settle@23` | `23 equal(game.start(10), true)`、`23 equal(game.settle(), null)` ／ 23 | 1 合格 |
| `24:1` redraw retains balance and unplayable selection does not draw | `hl.createGame@24`、`game.settle@24` | `24 equal(game.redraw(), true)`、`24 equal(game.snapshot().result.change, -40)` ／ 24 | 1 合格 |
| `26:1` settled game is validated and tampering is rejected | `hl.createGame@27`、`game.settle@29`、`validateHighLowRecord@30` 接点 製品関数を直接呼出 条件・反復 31 | `30 equal(validateHighLowRecord(record,model).endChips, 120)`、`31 throws(関数)` ／ 30–31 | 1 合格 |
| `33:1` rounding is half up, 500 is allowed and 501 rejected | 登録引数 33–38 | `35 equal(exact500.payout, 500)`、`37 equal(hl.offer(2,文字列).allowed, false)` ／ 35–37 | 1 合格 |
| `39:1` fixed cards may recur and 49 correct predictions respect the cap | `hl.createGame@40` 条件・反復 46 | `41 equal(game.redraw(), true)`、`47 equal(hl.offer(2,文字列).allowed, false)` ／ 41–44,46–47 | 1 合格 |
| `49:1` 49 actual predictions can be accepted; the 50th is unavailable | `hl.createGame@50`、`game.settle@53` 条件・反復 52 | `51 equal(game.start(10), true)`、`53 equal(game.settle().bestStreak, 49)` ／ 51–53 | 1 合格 |

#### roulette.test.js

[基準版の試験](../../ゲーム本体/node-server/test/roulette.test.js)。直接import `../src/domain/roulette-result.js`。本文と配信物に共通するファイル名 `roulette.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `12:1` wheel order, alternating colors and all bet classifications | `roulette.validBet@24` 条件・反復 15,19 | `14 deepEqual(Array.from(roulette.wheel), order)`、`24 equal(roulette.validBet({kind,value}), false)` ／ 14,17–18,21,24 | 1 合格 |
| `26:1` payouts, zero, safe limits and one-time settlement | `roulette.createGame@28`、`game.settle@30`、`validateRouletteRecord@31` 接点 製品関数を直接呼出 条件・反復 27 | `29 equal(game.spin(bet,stake), true)`、`37 equal(game.settle(), null)` ／ 29–32,34,36–37 | 1 合格 |
| `39:1` server rejects forged last spins, totals and balances | `roulette.createGame@40`、`game.settle@41`、`validateRouletteRecord@42` 接点 製品関数を直接呼出 条件・反復 42 | `42 throws(関数)` ／ 42 | 1 合格 |
| `47:1` array-valued bet kinds are rejected before outcome classification | `roulette.createGame@48`、`game.settle@50`、`validateRouletteRecord@51` 接点 製品関数を直接呼出 | `49 equal(game.spin({kind,value},30), true)`、`51 throws(関数)`、`52 equal(roulette.validBet({kind,value}), false)` ／ 49,51–52 | 1 合格 |

### 外部通信・画像・診断

送出前後・応答検証・再送・保存・削除を分ける。モックの呼出回数やローカルHTTPで送信内容を観測できる。実サービスの応答・課金結果は実測外。 登録・展開元 171 箇所、実行イベント 207 件。

#### api-scene-images.test.js

[基準版の試験](../../ゲーム本体/node-server/test/api-scene-images.test.js)。直接import `../src/api/game-api.js`、`../src/bootstrap/cli.js`、`../src/bootstrap/runtime.js`、`../src/domain/scene-image-request.js`、`../src/domain/scene-image-validation.js`、`../src/errors.js`、`../src/http/errors.js`、`../src/services/external-api-gate.js`、`../src/services/grok-client.js`、`../src/services/novelai-client.js`、`../src/services/request-replay-cache.js`、`../src/services/scene-image-generator.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `159:1` unsent image requests recover with the same fingerprint after preparation, queue and cancellation failures | `createRuntime@160`、`createExternalApiGate@163`、`createNovelAiClient@168` 補助 `createRuntime@42`、`sceneRequest@81` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 条件・反復 162,181–182,184,186,197,199 | `185 equal(gate.activeCount, 1)`、`202 rejects(first, error.name=AbortError)`、`214 equal(commits, 1)` ／ 185–186,202,204,206–207,213–214 | 1 合格 |
| `223:1` send record refusal keeps its busy error and releases the gate before fetch | `createRuntime@224`、`createExternalApiGate@225`、`createNovelAiClient@227` 補助 `createRuntime@42` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 | `230 rejects(client.generate({promptResult,referenceBase64Values,seed,…}), error.status=503/error.code=scene_image_busy)`、`234 equal(gate.pendingCount, 0)` ／ 230,234。送信済み記録の上限は候補3 | 1 合格 |
| `246:1` split scene-image handler ignores unrelated routes | `createSceneImagesApiHandler({model})@249`、`createSceneImagesApiHandler@249` | `256 equal(handled, false)`、`257 equal(response.body, null)` ／ 256–257 | 1 合格 |
| `260:1` read-only image routes stay ahead of the split update handler | `createRuntime@261`、`createGameApiHandler@262`、`invoke@263` 補助 `createRuntime@42`、`invoke@122` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 | `267 equal(album.handled, true)`、`275 equal(unknown.body, null)` ／ 267–269,274–275 | 1 合格 |
| `278:1` situation scene-image requests use the strict versioned source union | `createRuntime@279`、`sceneRequest@280`、`validateSceneImageRequest@287` 補助 `createRuntime@42`、`sceneRequest@81` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 291 | `288 deepEqual(validated.sceneSource, raw.source)`、`304 rejects(validateSceneImageRequest(candidate,runtime.model), 正規表現)` ／ 288–289,304 | 1 合格 |
| `311:1` generator defense rejects an unknown situation composition before NovelAI and storage | `createRuntime@312`、`sceneRequest@313`、`validateSceneImageRequest@320` 補助 `createRuntime@42`、`sceneRequest@81` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 | `337 rejects(generator.generate(request,{fingerprint,promptReplayKey,requestIdentifier}), 正規表現)`、`343 equal(commits, 0)` ／ 337,342–343 | 1 合格 |
| `346:1` generation keeps validation, replay keys, arguments, removal order, and completed replay | `createRuntime@347`、`cache.prune@370`、`createGameApiHandler@397` 補助 `createRuntime@42`、`sceneRequest@81` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 | `401 equal(first.handled, true)`、`421 deepEqual(removals, [書式(value.requestId)])` ／ 401–415,419–421 | 1 合格 |
| `424:1` generation rejection order and raw-body conflict remain at the real entry | `createRuntime@425`、`createGameApiHandler@427`、`connectedRuntime@427` 補助 `createRuntime@42`、`connectedRuntime@140` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 条件・反復 498 | `431 rejects(invoke(handler,文字列), error.status=405/error.code=scene_image_method/error.details=null)`、`509 equal(calls.length, 1)` ／ 431,435,439,444,452,461,465,467,470,504,509 | 1 合格 |
| `512:1` generation preserves image-specific failure classification and outer error conversion | `createRuntime@513`、`runtime.model.requestReplay.clear@522`、`createGameApiHandler@523` 補助 `createRuntime@42`、`connectedRuntime@140` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 条件・反復 521 | `526 rejects(invoke(handler,文字列), 関数)`、`565 rejects(invoke(httpHandler,文字列), 関数)` ／ 526,531–535,547,552–557,565 | 1 合格 |
| `573:1` generation and save failures retain prompt replay until a successful retry | `createRuntime@574`、`createRequestReplayCache@588`、`cache.prune@600` 補助 `createRuntime@42`、`sceneRequest@81` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 条件・反復 587,620 | `630 rejects(invoke(handler,文字列), 関数)`、`643 equal(cache.size, 1)` ／ 630,635–636,639–643 | 1 合格 |
| `647:1` a local save retry reuses generated bytes and enforces pending-result bounds | `createRuntime@648`、`savedEntries.push@657`、`createSceneImageGenerator@666` 補助 `createRuntime@42`、`sceneRequest@81` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 条件・反復 658 | `671 rejects(invoke(handler,文字列), error.status=500/error.code=scene_image_save_failed)`、`741 equal(boundedGenerator.pendingGeneratedCount, 0)` ／ 671,675–676,679–686,691–692,696,700–701,710,729,733,735,739,741 | 1 合格 |
| `744:1` saving a normalized scene prompt retries the same validated metadata and bytes | `createRuntime@745`、`validateSceneImageMetadata@751`、`createSceneImageGenerator@759` 補助 `createRuntime@42`、`sceneRequest@81` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 754 | `751 equal(validateSceneImageMetadata(entry.id,entry.metadata).source, entry.metadata)`、`773 rejects(invoke(handler,文字列), error.status=500/error.code=scene_image_save_failed)`、`791 equal(attempts[1].metadata.createdAt, attempts[0].metadata.createdAt)` ／ 751,773,775–780,782–791 | 1 合格 |
| `794:1` pending generated results enforce the total byte bound independently of the entry bound | `createRuntime@795`、`createSceneImageGenerator@807`、`createGameApiHandler@812` 補助 `createRuntime@42`、`sceneRequest@81` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 条件・反復 802 | `817 rejects(invoke(handler,文字列), error.code=scene_image_save_failed)`、`836 equal(generator.pendingGeneratedCount, 1)` ／ 817,821,824,829,831,835–836 | 1 合格 |
| `839:1` runtime shutdown clears pending generated results without generating again on retry | `createRuntime@840`、`writeFile@844`、`sceneRequest@845` 補助 `createRuntime@42`、`sceneRequest@81` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 | `853 rejects(generator.generate(validatedRequest,retryOptions), error.code=scene_image_save_failed)`、`864 rejects(generator.generate(validatedRequest,retryOptions), error.code=scene_image_result_unknown)` ／ 853,857,860,864 | 1 合格 |
| `870:1` a disconnected subscriber does not discard a generated result during save | `createRuntime@871`、`saveStarted@879`、`createSceneImageGenerator@884` 補助 `createRuntime@42`、`sceneRequest@81` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 | `901 equal(generator.pendingGeneratedCount, 1)`、`905 equal(generator.pendingGeneratedCount, 0)` ／ 901,905 | 1 合格 |
| `908:1` saved image replay survives cache eviction while an old server epoch cannot regenerate | `createRuntime@909`、`sceneRequest@910`、`createGameApiHandler@911` 補助 `createRuntime@42`、`sceneRequest@81` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 | `913 equal(first.statusCode, 200)`、`925 rejects(invoke(createGameApiHandler(restarted),文字列), error.status=409/error.code=scene_image_result_unknown)`、`929 equal(restarted.model.requestReplay.size, 0)` ／ 913–914,918–920,923,925,929 | 1 合格 |
| `932:1` request retention survives a generation epoch boundary until each request expires | `createRuntime@933`、`beforeSend@952`、`pendingCommits.push@960` 補助 `createRuntime@42`、`sceneRequest@81` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 条件・反復 961 | `978 rejects(invoke(pendingHandler,文字列), error.code=scene_image_save_failed)`、`1040 equal(savedCommits.length, 1)` ／ 978,982,984–985,994–996,1000–1004,1030–1032,1036,1040 | 1 合格 |
| `1043:1` favorite and permanent-delete routes validate, await, and preserve store errors | `createRuntime@1044`、`createGameApiHandler@1064`、`invoke@1066` 補助 `createRuntime@42`、`invoke@122` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 条件・反復 1074,1113 | `1065 rejects(invoke(handler,書式(imageId)), error.status=405/error.code=scene_image_favorite_method)`、`1119 rejects(request, error.status=409/error.code=fixed_store/error.details.fixed=true)` ／ 1065,1069,1075,1087,1089–1090,1092,1100–1102,1119 | 1 合格 |
| `1125:1` generation shares work, separates subscriber cancellation, retries failure, and bounds capacity | `createRuntime@1126`、`createGameApiHandler@1132`、`connectedRuntime@1132` 補助 `createRuntime@42`、`connectedRuntime@140` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 条件・反復 1169,1209 | `1150 rejects(left, error.name=AbortError)`、`1233 rejects(invoke(capacityHandler,文字列), error.status=503/error.code=request_queue_full)` ／ 1150–1154,1156–1158,1193–1194,1197–1199,1215,1219–1220,1233 | 1 合格 |

#### browser-grok-settings.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-grok-settings.test.js)。直接import `../src/domain/usage.js`、`../test-support/isolated-resources.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `chat-request.js`、`grok-settings.js`、`real-time-settings.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `199:1` usage UI identifies the dedicated ending category | `createFixture@200`、`usagePayload@202`、`fixture.grokSettingsController.refreshUsage@205` 補助 `createFixture@114`、`usagePayload@106` 接点 VM | `201 equal(url, 文字列)`、`206 match(fixture.elements.grokUsageCategories.textContent, 正規表現)` ／ 201,206 ／ 委譲 test/browser-grok-settings.test.js:175 | 1 合格 |
| `209:1` actual usage snapshots render recovery, errors and unknown codes in Japanese | `createCleanupScope@210`、`writeFile@215`、`createUsageStore@216` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createFixture@114` 接点 ファイルI/O・VM 条件・反復 229 | `220 match(fixture.elements.grokUsageStatus.textContent, 正規表現)`、`233 doesNotMatch(fixture.elements.grokUsageStatus.textContent, 正規表現)` ／ 220–221,225–228,232–233 ／ 委譲 test/browser-grok-settings.test.js:175 | 1 合格 |
| `237:1` actual app status refresh returns a result and leaves unrelated browser state intact | `createFixture@239`、`statusPayload@244`、`fixture.refreshConnectionStatus@253` 補助 `createFixture@114`、`statusPayload@75` 接点 VM 条件・反復 240–241 | `240 fail(書式(url))`、`283 deepEqual({worldlineTurns,importantMemory,input}, preserved)` ／ 240,253–254,260–264,274–275,281–283 ／ 委譲 test/browser-grok-settings.test.js:175 | 1 合格 |
| `293:1` only the newest status GET applies connection, image settings and UI changes | `statusPayload@296`、`createFixture@305`、`fixture.refreshConnectionStatus@309` 補助 `statusPayload@75`、`createFixture@114` 接点 VM 条件・反復 301,306 | `310 equal(fixture.refreshConnectionStatus(), true)`、`328 deepEqual(fixture.events, [文字列,文字列,文字列,…])` ／ 310,312–313,316–317,323,325–328 ／ 委譲 test/browser-grok-settings.test.js:175 | 1 合格 |
| `331:1` model save success and result recovery respect independent GET ownership | `createFixture@336`、`catalogPayload@337`、`statusPayload@344` 補助 `createFixture@114`、`catalogPayload@93` 接点 VM 条件・反復 332,337–339,351,362 | `342 equal(url, 文字列)`、`380 equal(fixture.apiCalls.filter(関数).length, 1)` ／ 342,347,354–356,364,369,371,374,376–380 ／ 委譲 test/browser-grok-settings.test.js:30,175 | 1 合格 |
| `384:1` actual app wiring synchronizes status before a delayed catalog and blocks model POSTs | `createFixture@388`、`statusPayload@389`、`catalogPayload@392` 補助 `createFixture@114`、`statusPayload@75` 接点 VM 条件・反復 389–391,394,399 | `400 fail(書式(url))`、`441 equal(fixture.events.includes(文字列), true)` ／ 400,404,411,415–416,419,426–427,430–431,440–441 ／ 委譲 test/browser-grok-settings.test.js:30,175 | 1 合格 |
| `444:1` unknown model-change results reconcile the confirmed model without a second POST | `createFixture@477`、`statusPayload@478`、`catalogPayload@479` 補助 `createFixture@114`、`statusPayload@75` 接点 VM 条件・反復 445,478–480,482,486,489 | `490 fail(書式(scenario.name,url))`、`505 equal(fixture.state.busy, false)` ／ 490,496–505 ／ 委譲 test/browser-grok-settings.test.js:175 | 1 合格 |
| `509:1` a failed model-result resynchronization leaves the request unconfirmed and recovers on settings reopen | `createFixture@512`、`statusPayload@515`、`catalogPayload@517` 補助 `createFixture@114`、`statusPayload@75` 接点 VM 条件・反復 513–514,517–518,524 | `525 fail(書式(url))`、`548 equal(fixture.apiCalls.filter(関数).length, 1)` ／ 525,531–535,545–548 ／ 委譲 test/browser-grok-settings.test.js:30,175 | 1 合格 |
| `610:1` real time lost responses reconcile actual status, checkpoint and next request | `realTimeFixture@613`、`statusPayload@614`、`fixture.refreshConnectionStatus@620` 補助 `realTimeFixture@552`、`statusPayload@75` 接点 VM・ファイルI/O 条件・反復 611,614,617 | `615 equal(url, 文字列)`、`628 equal(fixture.requestFlag(), requested)` ／ 615,621,624–628 ／ 委譲 test/browser-grok-settings.test.js:572 | 1 合格 |
| `632:1` real time unknown status stays unconfirmed, recovers and ignores an older status result | `realTimeFixture@634`、`statusPayload@638`、`fixture.refreshConnectionStatus@640` 補助 `realTimeFixture@552`、`statusPayload@75` 接点 VM・ファイルI/O 条件・反復 635–637 | `648 equal(fixture.elements.realTimeSettingState.textContent, 文字列)`、`674 equal(fixture.requestFlag(), true)` ／ 648–649,652–654,657,661–662,665–666,670–671,674 ／ 委譲 test/browser-grok-settings.test.js:572 | 1 合格 |
| `677:1` real time recovery uses an in-progress newer GET after its own readback was overtaken | `statusPayload@682`、`realTimeFixture@684`、`fixture.refreshConnectionStatus@689` 補助 `statusPayload@75`、`realTimeFixture@552` 接点 VM・ファイルI/O 条件・反復 685 | `696 equal(fixture.elements.realTimeSettingSelect.disabled, true)`、`703 equal(fixture.calls.filter(関数).length, 1)` ／ 696,698,700–703 ／ 委譲 test/browser-grok-settings.test.js:30,572 | 1 合格 |
| `707:1` real time mismatched and malformed save outcomes never claim a successful change | `realTimeFixture@710`、`statusPayload@711`、`fixture.refreshConnectionStatus@718` 補助 `realTimeFixture@552`、`statusPayload@75` 接点 VM・ファイルI/O 条件・反復 708,711,713–714 | `721 equal(fixture.elements.realTimeSettingSelect.disabled, true)`、`729 doesNotMatch(fixture.elements.realTimeSettingStatus.textContent, 正規表現)` ／ 721–722,724–729 ／ 委譲 test/browser-grok-settings.test.js:572 | 1 合格 |
| `734:1` real time gateway errors reconcile committed setting and explicit 400 stays rejected | `realTimeFixture@737`、`statusPayload@740`、`fixture.refreshConnectionStatus@749` 補助 `realTimeFixture@552`、`statusPayload@75` 接点 VM・ファイルI/O 条件・反復 735,738–739,744,758 | `742 equal(url, 文字列)`、`758 match(fixture.elements.realTimeSettingStatus.textContent, 正規表現)` ／ 742–743,750,753–758 ／ 委譲 test/browser-grok-settings.test.js:572 | 1 合格 |
| `762:1` a protected runtime setting is shown as a rejection without status reconciliation | `createFixture@765`、`statusPayload@766`、`catalogPayload@767` 補助 `createFixture@114`、`statusPayload@75` 接点 VM・ファイルI/O 条件・反復 766–767,780 | `768 equal(url, 文字列)`、`792 deepEqual(time.calls.map(関数), [文字列,文字列])` ／ 768,774–777,783,789–792 ／ 委譲 test/browser-grok-settings.test.js:175,572 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `waitFor@25` | `30 fail(message)` | 30 |
| `createFixture@114` | `175 ok(wiringStart>=0&&wiringEnd>wiringStart, 文字列)` | 175 |
| `realTimeFixture@552` | `572 ok(wiringStart>=0&&wiringEnd>wiringStart)` | 572 |

#### browser-image-deletion.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-image-deletion.test.js)。直接import `../test-support/app-dialog-fixture.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `75:3` shared pending deletions follow another tab's [result] without resurrecting it | `fixture@87`、`fixture@88`、`a.scene.getUnconfirmedDeletionIds@89` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 74 条件・反復 80,82–83,91 | `89 deepEqual(plain(a.scene.getUnconfirmedDeletionIds()), [x,z])`、`92 rejects(a.scene.deleteImageOnServer(x), result=protected)`、`102 deepEqual(calls, [x,y])` ／ 89–90,92,95–98,101–102 | 3 合格 6614cb655527, 13e38b27f3c1, 4c910acb6939 |
| `107:3` unsaved additions and removals survive storage [failure] failure and merge after recovery | `.set@112`、`fixture@121`、`f.scene.getUnconfirmedDeletionIds@122` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 106 条件・反復 111–112,116,118 | `122 deepEqual(plain(f.scene.getUnconfirmedDeletionIds()), [x,z])`、`125 rejects(f.scene.deleteImageOnServer(y))`、`134 deepEqual(pendingIds(f), [z,other])` ／ 122,125–126,128–130,132,134 | 2 合格 75fff923754a, 52cb93b1f510 |
| `138:1` invalid shared storage is not overwritten and missing storage is an empty snapshot | `fixture@141`、`f.scene.deleteImageOnServer@142`、`f.scene.getUnconfirmedDeletionIds@144` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 139 | `142 rejects(f.scene.deleteImageOnServer(id))`、`152 deepEqual(plain(f.scene.getUnconfirmedDeletionIds()), [])` ／ 142–144,146,150,152 | 1 合格 |
| `155:1` real image deletion client rejects incomplete acknowledgments and persists same-ID retry | `fixture@162`、`f.scene.deleteImageOnServer@163`、`f.scene.getUnconfirmedDeletionIds@164` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 156 | `163 rejects(f.scene.deleteImageOnServer(id), 正規表現)`、`171 deepEqual(calls, [[書式(id),DELETE],[書式(id),DELETE]])` ／ 163–164,168,170–171 | 1 合格 |
| `175:1` game image delete clears only confirmed pre-start rejections from persistent retries | `fixture@183`、`f.sceneElements.deleteButton.fire@193`、`f.scene.getUnconfirmedDeletionIds@197` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 176 | `195 deepEqual(f.state.items.map(関数), [id])`、`205 equal(reloaded.elements.pendingItems.children.length, 0)` ／ 195–200,204–205 | 1 合格 |
| `209:1` album registered retry event connects real image client and awaits completion | `fixture@213`、`f.album.open@217`、`button.fire@219` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 214,220 | `222 deepEqual(f.deleted, [])`、`226 match(f.elements.status.textContent, 正規表現)` ／ 222–223,225–226 | 1 合格 |
| `229:1` album detail event preserves confirmed deletion when the replacement refresh fails | `fixture@233`、`requestedCharacterIds.push@236`、`f.album.open@250` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 234,237–238 | `253 deepEqual(f.deleted, [id])`、`255 match(f.elements.status.textContent, 正規表現)` ／ 253–255 | 1 合格 |
| `258:1` album detail shares one scroll owner for stored requests and source text and clears both | `fixture@279`、`f.album.open@281`、`f.elements.grid.children.?.children.?.fire@282` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `283 equal(f.elements.sourceScene.textContent, assistantText)`、`312 equal(f.elements.sourceScene.textContent, 文字列)` ／ 283–286,289–291,293,297–299,302–304,306–308,311–312 | 1 合格 |
| `315:1` album detail distinguishes ending source text without exposing other source fields | `fixture@326`、`f.album.open@328`、`f.elements.grid.children.?.children.?.fire@329` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `331 equal(f.elements.sourceSceneHeading.textContent, 文字列)`、`333 equal(f.elements.userImageRequest.textContent, item.userImageRequest)` ／ 331–333 | 1 合格 |
| `336:1` album detail labels situation source and exposes only the established description | `fixture@347`、`f.album.open@348`、`f.elements.grid.children.?.children.?.fire@349` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `350 equal(f.elements.sourceSceneHeading.textContent, 文字列)`、`353 doesNotMatch(f.elements.sourceScene.textContent, 正規表現)` ／ 350–353 | 1 合格 |
| `356:1` album retries once for a removed character filter and ignores a stale requery | `fixture@385`、`requestedCharacterIds.push@388`、`f.album.open@404` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 386,389,396,408 | `410 equal(f.elements.filter.value, characterA.id)`、`424 doesNotMatch(f.elements.status.textContent, 正規表現)` ／ 410–411,420–424 | 1 合格 |
| `428:3` bulk deletion reports actual [mode] results and refresh does not delete again | `fixture@433`、`f.album.open@448`、`f.elements.selectionMode.fire@449` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 427 条件・反復 434,436–438,441,450,457,465 | `452 deepEqual(calls, selected)`、`471 equal(….children[0].classList.contains(文字列), true)` ／ 452–453,455–456,458–459,461–463,466,468,470–471 | 4 合格 ca2a919c3ccc, 3e5bedf3e89a, fd1d74808fe3, 36cbbd7d1f4b |
| `476:3` album multiple-delete events distinguish [failedCount] failures from list refresh failure | `fixture@479`、`f.album.open@488`、`f.elements.selectionMode.fire@489` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 475 条件・反復 480,482,485,496 | `493 equal(calls, 2)`、`496 match(f.elements.status.textContent, 正規表現)` ／ 493–496 | 3 合格 c7fc7783b87f, 0629cce4cdaf, a912432105e8 |
| `501:3` game image delete event preserves [playStyle] adjacent-history ownership and waits | `fixture@506`、`f.sceneElements.deleteButton.fire@516` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 500 条件・反復 517 | `519 equal(f.state.items.length, 4)`、`525 equal(f.state.busy, false)` ／ 519–520,522–525 | 2 合格 ba52c3c5c126, 83bef8e5c679 |
| `529:1` confirmed bulk deletion stays successful when history rendering fails | `fixture@530`、`f.album.open@533`、`f.elements.selectionMode.fire@534` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `537 match(f.elements.status.textContent, 正規表現)`、`538 deepEqual(plain(f.scene.getUnconfirmedDeletionIds()), [])` ／ 537–538 | 1 合格 |
| `541:1` failed game deletion retains the selected image and same-ID retry | `fixture@542`、`f.sceneElements.deleteButton.fire@545`、`f.scene.getUnconfirmedDeletionIds@549` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `546 equal(f.state.items[0].id, id)`、`549 deepEqual(plain(f.scene.getUnconfirmedDeletionIds()), [id])` ／ 546–549 | 1 合格 |
| `552:1` game image deletion waits for the common answer and cancels without DELETE | `fixture@555`、`f.sceneElements.deleteButton.fire@560`、`f.dialogs.elements.?.fire@564` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 553 | `561 equal(f.dialogs.elements.dialog.open, true)`、`567 equal(f.state.items.length, accepted?分岐)` ／ 561–563,566–567 | 1 合格 |
| `571:1` pending deletion page buttons reach later entries independently of image filters | `fixture@573`、`offsets.push@575`、`f.album.open@582` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `585 equal(….children[0].children[0].textContent, id.replace(正規表現,文字列))`、`589 deepEqual(offsets, [0,20,0])` ／ 585,588–589 | 1 合格 |
| `603:1` album replaces at most 20 cards and moves by one or two pages without intermediate GETs | `fixture@606`、`offsets.push@609`、`f.album.open@615` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `610 equal(query.get(文字列), 文字列)`、`630 equal(f.elements.pageForwardTwo.disabled, true)` ／ 610,616–618,620–622,624,626–630 | 1 合格 |
| `633:1` album page controls distinguish all fixed boundary counts | `fixture@636`、`f.album.open@642` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 634 | `643 equal(f.elements.grid.children.length, Math.min(20,count))`、`648 equal(f.elements.pageForwardTwo.disabled, count<=40)` ／ 643–648 | 1 合格 |
| `652:1` album keeps ID selections across pages and bulk deletion uses the full selection map | `fixture@655`、`deletedIds.push@658`、`f.album.open@668` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 656,660 | `676 equal(f.elements.selectionCount.textContent, 文字列)`、`686 match(f.elements.status.textContent, 正規表現)` ／ 676,678,680,683–686 | 1 合格 |
| `689:1` album detail crosses page boundaries and restores the originating list scroll | `fixture@695`、`offsets.push@697`、`f.album.open@702` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `705 equal(f.elements.position.textContent, 文字列)`、`716 deepEqual(offsets, [0,20,0])` ／ 705,707–709,711–713,715–716 | 1 合格 |
| `719:1` album keeps the established page during failed navigation and retries the exact request | `fixture@723`、`offsets.push@725`、`f.album.open@734` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 726 | `737 equal(f.elements.pageRange.textContent, 文字列)`、`744 equal(….elements.retry.classList.contains(文字列), true)` ／ 737–740,742–744 | 1 合格 |
| `747:1` stale page success and finally cannot alter a closed and reopened album | `fixture@752`、`f.album.open@762`、`f.elements.pageNext.fire@763` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 754 | `769 equal(offsetZeroCalls, 2)`、`773 doesNotMatch(f.elements.status.textContent, 正規表現)` ／ 769–773 | 1 合格 |
| `776:1` confirmed bulk deletion keeps mutation ownership across close and reopen | `fixture@782`、`deleteCalls.push@785`、`f.album.open@796` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 783,789 | `803 equal(f.elements.dialog.open, true)`、`811 match(f.elements.status.textContent, 正規表現)` ／ 803–805,808–811 | 1 合格 |
| `814:1` detail favorite success exposes refresh failure and GET-only retry in the visible view | `fixture@821`、`offsets.push@831`、`f.album.open@839` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 822,827,832 | `842 equal(….elements.detailView.classList.contains(文字列), false)`、`861 equal(….children[0].children[1][文字列], true)` ／ 842–846,848–852,854–861 | 1 合格 |
| `864:1` post-mutation stale detail keeps retry and blocks adjacent mutations until refresh | `fixture@871`、`f.album.open@888`、`f.elements.grid.children.?.children.?.fire@889` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 872,877,881 | `891 equal(f.elements.detailImage.src, first.imageUrl)`、`915 equal(deleteCalls, 0)` ／ 891–895,900–904,907–909,911–915 | 1 合格 |
| `918:1` successful last-image deletion with failed refresh reports unknown count and range | `fixture@923`、`f.album.open@936`、`f.elements.grid.children.?.children.?.fire@937` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 924,929 | `939 equal(….elements.detailView.classList.contains(文字列), true)`、`948 equal(f.elements.pageRange.textContent, 文字列)` ／ 939–944,946–948 | 1 合格 |
| `951:1` removed character fallback commits all-characters only after success and clears selection | `fixture@962`、`requests.push@966`、`f.album.open@973` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 967,969 | `978 deepEqual(requests.slice(-2), [[characterA.id,20],[文字列,0]])`、`983 equal(….children[0].children[0].src, bItem.thumbnailUrl)` ／ 978–983 | 1 合格 |
| `986:1` failed removed-character fallback preserves the established filter page and selection | `fixture@994`、`requests.push@998`、`f.album.open@1005` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 999,1001 | `1011 deepEqual(requests.slice(-2), [[characterA.id,20],[文字列,0]])`、`1017 equal(….elements.retry.classList.contains(文字列), false)` ／ 1011–1017 | 1 合格 |
| `1020:1` pending deletion offset commits only after success and retry fixes the failed page | `fixture@1024`、`deletionOffsets.push@1028`、`f.album.open@1040` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1029 | `1046 equal(f.elements.pendingPrevious.disabled, true)`、`1056 equal(….children[0].children[0].textContent, albumItem(820).id)` ／ 1046–1050,1052,1054–1056 | 1 合格 |
| `1059:1` detail refresh follows its image ID across resorting and deletes that same image | `fixture@1065`、`deletedIds.push@1072`、`f.album.open@1079` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1066,1070 | `1082 equal(f.elements.detailImage.src, b.imageUrl)`、`1087 deepEqual(deletedIds, [b.id])` ／ 1082–1085,1087 | 1 合格 |
| `1090:1` last-page delete and favorite removal correct once to the final valid page | `fixture@1096`、`offsets.push@1106`、`f.album.open@1111` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1091,1097,1101,1110 | `1115 deepEqual(offsets, [0,40,40,…])`、`1117 equal(f.elements.count.textContent, 文字列)` ／ 1115–1117 | 1 合格 |
| `1121:1` moving totals stop after one offset correction and preserve the established page | `fixture@1124`、`offsets.push@1126`、`f.album.open@1131` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 1127–1128 | `1133 deepEqual(offsets, [0,40,20])`、`1136 equal(….elements.retry.classList.contains(文字列), false)` ／ 1133–1136 | 1 合格 |
| `1140:3` [entry] deletion rechecks approval after its helper settles before taking ownership | `fixture@1143`、`f.album.close@1143`、`requests.push@1145` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 1139 条件・反復 1150,1153 | `1160 equal(f.elements.dialog.open, false)`、`1163 deepEqual(plain(f.scene.getUnconfirmedDeletionIds()), [])` ／ 1160–1163 | 3 合格 4daf136a418f, c2e7d21fda1c, c7e4ee3a97a8 |
| `1169:5` [entry] deletion [outcome] preserves its target and sends no DELETE | `fixture@1173`、`requests.push@1174`、`f.sceneElements.deleteButton.fire@1180` 補助 `fixture@30`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 1167–1168 条件・反復 1178,1183,1186,1195–1197,1203–1204 | `1192 equal(f.dialogs.elements.dialog.open, true)`、`1206 equal(….elements.selectionBar.classList.contains(文字列), false)` ／ 1192–1193,1200–1203,1205–1206 | 8 合格 22fec1e20918, b8c94b240f31, cc6a981870bf, 36ec42d4f892, 85152f1b3020, e38b33dbadc7, 1f1132467abb, 4189cb8b9d69 |

#### browser-prompt-diagnostics.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-prompt-diagnostics.test.js)。直接import `../test-support/app-dialog-fixture.js`。本文と配信物に共通するファイル名 `prompt-diagnostics.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `56:1` actual app diagnostics submit waits, cancellation preserves replay, and explicit retry uses identical bytes | `h.controller.open@58`、`h.e.form.fire@60`、`h.posts@65` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `62 equal(h.dialogs.elements.dialog.open, true)`、`87 deepEqual(h.state, before)` ／ 62–65,67,69,72–73,75–77,80,83–87 ／ 委譲 test/browser-prompt-diagnostics.test.js:18,46 | 1 合格 |
| `91:3` reopening a pending diagnostic preserves the selected sources and [result] outcome | `h.controller.open@94`、`h.e.sources.fire@97`、`h.e.form.fire@99` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 90 条件・反復 104,116,123 | `97 equal(situation.checked, false)`、`138 equal(h.ids(), 1)` ／ 97–98,101–102,106–112,120–122,124–126,128–129,131–132,135,138 ／ 委譲 test/browser-prompt-diagnostics.test.js:18,46 | 2 合格 0b704bfa2a83, fc07ccce0c7d |
| `143:1` situation character selection exposes diagnostics without changing its execution contract | `h.controller.open@147`、`h.e.form.fire@150`、`h.dialogs.elements.confirm.fire@152` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `147 equal(h.controller.open(), true)`、`155 equal(h.ids(), 1)` ／ 147–149,154–155 ／ 委譲 test/browser-prompt-diagnostics.test.js:18,46 | 1 合格 |
| `159:3` diagnostic approval expires on [change] without preparing or sending a request | `h.controller.open@160`、`h.e.form.fire@161`、`h.controller.close@163` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 158 条件・反復 163–164,169–171 | `176 equal(h.posts().length, 0)`、`177 equal(h.e.runButton.disabled, false)` ／ 176–177 ／ 委譲 test/browser-prompt-diagnostics.test.js:18,46 | 5 合格 870c76eb74ef, 0f6d23d9f421, 67797d490186, af564ed67b64, 264aaee5b862 |
| `181:1` old catalog completion cannot replace a reopened diagnostic screen or authorize it | `h.controller.open@186`、`h.controller.close@186`、`h.e.form.fire@188` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `189 equal(h.e.connection.textContent, 文字列)`、`190 equal(h.posts().length, 0)` ／ 189–190 ／ 委譲 test/browser-prompt-diagnostics.test.js:18,46 | 1 合格 |
| `193:1` diagnostic display failure leaves pending replay intact and allows a new explicit confirmation | `h.controller.open@194`、`h.e.form.fire@195`、`h.dialogs.elements.confirm.fire@196` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `200 equal(h.posts().length, 1)`、`205 equal(h.ids(), 1)` ／ 200–201,205 ／ 委譲 test/browser-prompt-diagnostics.test.js:18,46 | 1 合格 |
| `208:1` closing and reopening after POST retains the in-flight exclusion and its eventual result | `h.controller.open@211`、`h.e.form.fire@212`、`h.dialogs.elements.confirm.dispatch@213` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `214 equal(h.posts().length, 1)`、`224 equal(….e.resultSection.classList.contains(文字列), false)` ／ 214,216–217,219,222–224 ／ 委譲 test/browser-prompt-diagnostics.test.js:18,46 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `confirm@18` | `18 fail(文字列)` | 18 |
| `alert@18` | `18 fail(文字列)` | 18 |
| `harness@15` | `46 ok(start>=0&&end>start)` | 46 |

#### browser-scene-images.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-scene-images.test.js)。本文と配信物に共通するファイル名 `scene-images.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `37:1` browser scene-image selection keeps chat participants and isolates story blocks | `loadSceneImageBrowserModule@38` 補助 `loadSceneImageBrowserModule@11` 接点 ファイルI/O・VM | `57 deepEqual(module.selectVisibleSceneImages(items,{playStyle,storyStatus,characterId}).map(関数), [文字列,文字列,文字列,…])`、`65 deepEqual(module.selectVisibleSceneImages(items,{playStyle,storyStatus,characterId,…}).map(関数), [文字列,文字列])` ／ 57,65 | 1 合格 |
| `76:1` situation mode generates only from the latest displayed established description | `loadSceneImageBrowserModule@77`、`module.createController@106`、`requestBodies.push@125` 補助 `loadSceneImageBrowserModule@11` 接点 ファイルI/O・VM 条件・反復 121 | `136 equal(typeofactionButton.onclick, function)`、`152 equal(elements.requestDialog.open, false)` ／ 136–137,139,143–144,150–152 | 1 合格 |
| `155:1` situation image action rejects editing, participant mismatch, failure, and missing displayed DOM | `loadSceneImageBrowserModule@156`、`module.createController@179` 補助 `loadSceneImageBrowserModule@11` 接点 ファイルI/O・VM 条件・反復 190 | `186 fail(文字列)`、`200 equal(actionButton.disabled, true)` ／ 186,199–200 | 1 合格 |
| `204:1` situation image lineage separates identical turns and discards a stale completion | `loadSceneImageBrowserModule@205`、`module.createController@227`、`actionButton.onclick@256` 補助 `loadSceneImageBrowserModule@11` 接点 ファイルI/O・VM 条件・反復 237,243–244 | `259 equal(generationCalls, 1)`、`290 equal(state.items.length, 1)` ／ 259,267–268,273–274,279–280,284,288–290 | 1 合格 |
| `293:1` situation display generation blocks a stale status response before image POST | `loadSceneImageBrowserModule@294`、`module.createController@316`、`firstAction.onclick@336` 補助 `loadSceneImageBrowserModule@11` 接点 ファイルI/O・VM 条件・反復 326 | `339 equal(state.busy, true)`、`353 deepEqual(appBusy, [true])` ／ 339,348–353 | 1 合格 |
| `356:1` a stale situation POST cannot finish a newer A to B to A image request | `loadSceneImageBrowserModule@357`、`module.createController@383`、`postGates.push@398` 補助 `loadSceneImageBrowserModule@11` 接点 ファイルI/O・VM 条件・反復 393 | `414 equal(postGates.length, 1)`、`470 deepEqual(dirty, [true,true])` ／ 414,420,426–432,438–439,445,452,456–461,467–470 | 1 合格 |
| `502:1` scene-image display failure keeps history, selection, and dirty state | `loadSceneImageBrowserModule@503`、`module.createController@526`、`controller.restoreSaved@554` 補助 `loadSceneImageBrowserModule@11` 接点 ファイルI/O・VM | `556 equal(state.selectedImageId, sceneId)`、`563 deepEqual(calls, [文字列])` ／ 556–557,561–563 | 1 合格 |
| `568:1` browser distinguishes local save retry from external generation retry | `loadSceneImageBrowserModule@569`、`module.createController@605`、`requestBodies.push@630` 補助 `loadSceneImageBrowserModule@11` 接点 ファイルI/O・VM 条件・反復 624 | `650 equal(requestCount, 1)`、`708 notEqual(requestBodies[5].requestId, requestBodies[3].requestId)` ／ 650–652,657–662,668–670,676–681,687–692,698–702,707–708 | 1 合格 |
| `711:1` browser keeps a rejected image request editable and commits history only after success | `loadSceneImageBrowserModule@712`、`module.createController@732`、`actionButton.onclick@756` 補助 `loadSceneImageBrowserModule@11` 接点 ファイルI/O・VM 条件・反復 742 | `761 equal(bodies.length, 1)`、`781 deepEqual(dirty, [true])` ／ 761–767,770,775–781 | 1 合格 |
| `785:1` browser [fixedPresentation?分岐] ending image generation freezes its selected cast, supports save retry, and stays in the result view | `loadSceneImageBrowserModule@786`、`module.createController@829`、`generated.push@858` 補助 `loadSceneImageBrowserModule@11` 接点 ファイルI/O・VM 外側反復 784 条件・反復 818,837,839,843 | `863 equal(elements.requestKicker.textContent, 文字列)`、`924 equal(controller.hasPendingEnding(ending), false)` ／ 863–864,869–871,873,877–879,883–884,895–897,900,906–912,917–921,924 | 2 合格 55388a1905b3, a92f225e12a6 |

#### diagnostics.test.js

[基準版の試験](../../ゲーム本体/node-server/test/diagnostics.test.js)。直接import `../src/context/request-context.js`、`../src/domain/validation.js`、`../src/errors.js`、`../src/http/errors.js`、`../src/services/client-diagnostics.js`、`../src/services/diagnostics.js`、`../src/storage/atomic-file.js`。本文と配信物に共通するファイル名 `api-client.js`、`diagnostic-reporter.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `25:1` real HTTP JSON parsing sends only the fixed failure through the reporter and diagnostic writer | `createDiagnosticLog@27`、`reporterFixture@28`、`vm.runInNewContext@37` 補助 `reporterFixture@79`、`readRecords@338` 接点 VM・製品関数を直接呼出・ファイルI/O 条件・反復 39,49,61,70 | `44 equal(requestJson(文字列).payload.example, true)`、`59 rejects(requestJson(文字列), 関数)`、`74 rejects(requestJson(文字列), 関数)` ／ 44,46–48,51–57,59–60,62,64,67–68,73–74 | 1 合格 |
| `112:1` real reporter samples finite play styles and never infers them from mode | `reporterFixture@114`、`fixture.emit@115`、`reporterFixture@127` 補助 `reporterFixture@79` 接点 VM 条件・反復 113 | `117 equal(report.context.playStyle, [文字列,文字列,文字列].includes(playStyle)?分岐)`、`129 equal(….sent[0].report.context.playStyle, 文字列)` ／ 117–125,129 | 1 合格 |
| `132:1` sensitive reports use fixed data through the real reporter, validator and writer | `createDiagnosticLog@134`、`reporterFixture@135`、`send@138` 補助 `reporterFixture@79`、`readRecords@338` 接点 製品関数を直接呼出・ファイルI/O・VM 条件・反復 137–138,142,149,161 | `141 equal(fixture.sent.length, 4)`、`158 throws(関数)`、`168 doesNotMatch(JSON.stringify(records), 正規表現)` ／ 141,143–148,158,164,166–168 | 1 合格 |
| `171:1` malformed diagnostic codes are validation errors for legacy and sensitive sources | `reporterFixture@172`、`fixture.emit@173`、`fixture.window.CharacterChatModules.diagnostics.reportMemorySensitiveRejection@174` 補助 `reporterFixture@79` 接点 製品関数を直接呼出・VM 条件・反復 175,177 | `176 doesNotThrow(関数)`、`179 throws(関数, DataValidationError)` ／ 176,179 | 1 合格 |
| `184:1` sensitive and generic diagnostics share limits while retaining distinct fingerprints | `createDiagnosticLog@186`、`reporterFixture@187`、`fixture.emit@188` 補助 `reporterFixture@79`、`readRecords@338` 接点 製品関数を直接呼出・ファイルI/O・VM 条件・反復 190,194,198 | `193 equal(fixture.sent.length, 5)`、`200 equal(readRecords(root).records.length, 5)` ／ 193,195–196,199–200 | 1 合格 |
| `203:1` reporter takes one context per attempt and uses that value in the duplicate key | `reporterFixture@206`、`fixture.emit@207`、`fixture.sent.map@209` 補助 `reporterFixture@79` 接点 VM 条件・反復 207 | `208 equal(reads, 4)`、`209 deepEqual(fixture.sent.map(関数), [文字列,文字列])` ／ 208–209 | 1 合格 |
| `212:1` reporter separates styles but shares rate and time windows across all of them | `reporterFixture@214`、`fixture.emit@217`、`fixture.sent.map@219` 補助 `reporterFixture@79` 接点 VM 条件・反復 215,223 | `219 deepEqual(fixture.sent.map(関数), [文字列,文字列,文字列,…])`、`233 equal(fixture.sent.length, 21)` ／ 219,222,227,230,233 | 1 合格 |
| `236:1` reporter events, bounded multibyte body, and diagnostic failures remain nonrecursive | `reporterFixture@237`、`fixture.emit@238`、`fixture.listeners.get(error)@242` 補助 `reporterFixture@79` 接点 VM | `239 equal(fixture.sent[0].report.stack, 文字列)`、`251 equal(broken.sent.length, 0)` ／ 239–241,246,248,250–251 | 1 合格 |
| `254:1` real reporter JSON crosses admission and writer suppression into four saved styles | `createDiagnosticLog@256`、`reporterFixture@258`、`fixture.emit@261` 補助 `reporterFixture@79`、`readRecords@338` 接点 製品関数を直接呼出・ファイルI/O・VM 条件・反復 259,264 | `263 equal(fixture.sent.length, 4)`、`277 ok(records.every(関数))` ／ 263,266–267,271,274,276–277 | 1 合格 |
| `280:1` writer splits only finite client styles and preserves server and info suppression rules | `createDiagnosticLog@282`、`diagnostics.write@285`、`readRecords@288` 補助 `readRecords@338` 接点 ファイルI/O 条件・反復 284,290 | `286 equal(result.status, index<4?分岐)`、`296 deepEqual(diagnostics.getHealth(), {checked,available})` ／ 286,288–289,292–293,295–296 | 1 合格 |
| `299:1` client recording keeps a shared thirty-per-minute limit and expires duplicates | `context.mock.method@302`、`createDiagnosticLog@304`、`reporterFixture@306` 補助 `reporterFixture@79`、`readRecords@338` 接点 製品関数を直接呼出・ファイルI/O・VM 条件・反復 303,313 | `309 equal(recordClientDiagnostic(original,diagnostics).status, written)`、`322 equal(readRecords(root).records.length, 31)` ／ 309–310,312,315,318–319,321–322 | 1 合格 |
| `351:1` atomic I/O metadata rejects unknown fields, unsafe values and accessor reads | `createDiagnosticLog@353`、`invalid.entries@367`、`getAtomicWriteFailureMetadata@369` 補助 `readRecords@338` 接点 ファイルI/O 条件・反復 367,380–381,389,392 | `369 equal(getAtomicWriteFailureMetadata(error), null)`、`398 doesNotMatch(JSON.stringify(records), 正規表現)` ／ 369–370,375,377–379,385–386,390,392–394,396–398 | 1 合格 |
| `401:1` a real atomic replacement failure reaches bounded diagnostic causes without private I/O data | `createDiagnosticLog@403`、`writeFile@405`、`writeFileAtomically@419` 補助 `readRecords@338` 接点 ファイルI/O 条件・反復 410,412 | `419 rejects(writeFileAtomically({targetPath,bytes}), 関数)`、`438 doesNotMatch(JSON.stringify(records), 正規表現)` ／ 419,424–427,430–431,433–438 | 1 合格 |
| `441:1` diagnostic logs rotate and retain only sanitized bounded cause data | `createDiagnosticLog@443`、`runWithRequestContext@450`、`diagnostics.write@458` 補助 `readRecords@338` 接点 ファイルI/O 条件・反復 457 | `465 equal(result.status, written)`、`520 deepEqual(diagnostics.getHealth(), {checked,available})` ／ 465,498,502,504–511,513–520 | 1 合格 |
| `523:1` server diagnostics keep V8 frames after the full exception header of each cause | `createDiagnosticLog@525`、`diagnostics.write@533`、`diagnostics.write@537` 補助 `readRecords@338` 接点 ファイルI/O 条件・反復 542 | `539 doesNotMatch(JSON.stringify(records), 正規表現)`、`548 equal(records[1].exception.code, 文字列)` ／ 539,541,543–545,547–548 | 1 合格 |
| `551:1` duplicate suppression is distinct from a storage failure | `createDiagnosticLog@553`、`diagnostics.write@561`、`diagnostics.write@562` 補助 `readRecords@338` 接点 ファイルI/O | `561 equal(diagnostics.write(event).status, written)`、`565 deepEqual(diagnostics.getHealth(), {checked,available})` ／ 561–562,564–565 | 1 合格 |
| `568:1` a failed write updates health and can recover without a probe artifact | `writeFile@571`、`createDiagnosticLog@572`、`diagnostics.write@580` 補助 `readRecords@338` 接点 ファイルI/O | `581 deepEqual(failed, {status,persisted})`、`590 equal(readRecords(blockedRoot).records.length, 1)` ／ 581–583,588–590 | 1 合格 |
| `593:1` concurrent writes retain their own request contexts | `createDiagnosticLog@595`、`runWithRequestContext@598`、`diagnostics.write@603` 補助 `readRecords@338` 接点 ファイルI/O 条件・反復 616 | `612 equal(results.every(関数), true)`、`619 equal(record.http.route, 文字列)` ／ 612,615,618–619 | 1 合格 |
| `623:1` client diagnostic admission is duplicate and rate bounded | `createDiagnosticLog@625` 接点 ファイルI/O 条件・反復 628 | `626 equal(diagnostics.allowClient(文字列), true)`、`631 equal(diagnostics.allowClient(文字列), false)` ／ 626–627,629,631 | 1 合格 |

#### grok-client-integration.test.js

[基準版の試験](../../ゲーム本体/node-server/test/grok-client-integration.test.js)。直接import `../src/api/game-api.js`、`../src/bootstrap/cli.js`、`../src/context/request-context.js`、`../src/domain/usage.js`、`../src/errors.js`、`../src/http/server.js`、`../src/services/diagnostics.js`、`../src/services/external-api-gate.js`、`../src/services/grok-client.js`、`../src/services/grok-model-catalog.js`、`../src/services/request-replay-cache.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `36:1` usage read distinguishes missing, BOM, unsupported version and IO failures | `createCleanupScope@37`、`createReadOnlyUsageState@42`、`writeFile@44` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O | `43 equal(missing.persistenceError, 文字列)`、`54 equal(createReadOnlyUsageState(root).persistenceError, usage_store_read_failed)` ／ 43,46,48,52–54 | 1 合格 |
| `57:1` usage recovery preserves corrupt bytes and serializes retry and prompt reuse | `createCleanupScope@58`、`writeFile@64`、`createReadOnlyUsageState@65` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O 条件・反復 70–71 | `66 equal(getUsageSnapshot(initialState).persistence.message, corrupt_store_pending_archive)`、`95 equal(restarted.persistence.message, 文字列)` ／ 66–67,75–76,79,81–83,87,89–91,93–95 | 1 合格 |
| `98:1` usage recovery refuses changed or unreadable originals | `createCleanupScope@99`、`writeFile@110`、`createReadOnlyUsageState@111` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O 条件・反復 103,109,115–116,119,124,128,149 | `123 deepEqual(getUsageSnapshot(store.state).persistence, {available,message})`、`149 deepEqual(readFile(path.join(directory,archives[0])), original)` ／ 123–124,126,134–138,141,144–146,148–149 | 1 合格 |
| `153:1` usage retries re-establish a missing or modified archive before committing | `createCleanupScope@154`、`writeFile@160`、`createUsageStore@162` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O 条件・反復 158,163,166 | `171 equal(archives.length, change===文字列?分岐)`、`173 equal(getUsageSnapshot(….state).cumulative.scenePromptReuse.reused, 2)` ／ 171–173 | 1 合格 |
| `339:1` client request identifiers cannot inject arbitrary diagnostic values | `runWithRequestContext@346`、`runWithRequestIdentifier@348`、`getRequestContext@349` | `347 equal(runWithRequestIdentifier(文字列,関数), 文字列)`、`352 equal(runWithRequestIdentifier(文字列,関数), 文字列)` ／ 347,352 | 1 合格 |
| `360:1` request replay shares in-flight work, reuses success, rejects changed content, and retries failures | `createRequestReplayCache@362`、`createRequestFingerprint@368`、`createRequestFingerprint@393` | `382 equal(calls, 1)`、`390 rejects(cache.execute({key,fingerprint,operation,…}), error.status=409/error.code=chat_request_reused)`、`424 equal(cache.size, 0)` ／ 382–384,387–388,390,403,419–420,424 | 1 合格 |
| `427:1` request replay bounds pending keys and cancels only when every subscriber leaves | `createRequestReplayCache@428`、`createRequestFingerprint@436`、`createRequestFingerprint@442` | `440 rejects(bounded.execute({key,fingerprint,operation}), error.status=503/error.code=request_queue_full)`、`488 equal(replay.size, 0)` ／ 440,446,479,481–482,484,486–488 | 1 合格 |
| `493:1` an in-flight external operation completes and becomes replayable after its client leaves | `createExternalApiGate@494`、`createRequestReplayCache@495`、`gate.run@505` | `520 rejects(initial, {code})`、`529 deepEqual(retried, {value,replayed,shared})` ／ 520,528–529 | 1 合格 |
| `536:1` the external gate rejects excess waiters before an API attempt | `createCleanupScope@537`、`startMockXai@538`、`createIsolatedServices@539` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@187` 接点 ファイルI/O | `559 rejects(client.chatCompletion({category,model,body}), error.code=grok_busy/error.attempted=false)`、`568 rejects(waiting, error.attempted=false)` ／ 559,565–566,568 | 1 合格 |
| `574:1` Grok requests share stable conversation ids, serialize externally, and record exact usage | `createCleanupScope@575`、`startMockXai@576`、`createIsolatedServices@577` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@187` 接点 ファイルI/O | `601 equal(mock.state.maximumActive, 1)`、`620 equal(persisted.recentRequests.length, 4)` ／ 601–602,604–608,611–618,620 | 1 合格 |
| `623:1` a replayed Grok request performs and charges one external request | `createCleanupScope@624`、`startMockXai@625`、`createIsolatedServices@626` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@187` 接点 ファイルI/O | `647 equal(first.replayed, false)`、`662 rejects(cache.execute({key,fingerprint,operation}), error.code=grok_service)`、`678 equal(retryUsage.failureCount, 1)` ／ 647–652,662,673–674,676–678 | 1 合格 |
| `681:1` Grok failures are classified without retaining remote bodies, API keys, or request content | `createCleanupScope@682`、`startMockXai@683`、`createIsolatedServices@684` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@187` 接点 ファイルI/O 条件・反復 700 | `702 rejects(runWithRequestContext(Object.freeze({id,method,path,…}),関数), 関数)`、`771 match(log, 正規表現)` ／ 702,715–717,722,731,743–744,766–771 | 1 合格 |
| `774:1` model catalog calls are shared, cached, bounded by the external gate, and safely fall back | `createCleanupScope@775`、`startMockXai@776`、`createIsolatedServices@777` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@187` 接点 ファイルI/O | `794 deepEqual(first, second)`、`823 equal(mock.state.modelRequests, 4)` ／ 794–798,800,803–804,815–816,821,823 | 1 合格 |
| `826:1` public model APIs use the cached mock xAI catalog while static files remain responsive | `createCleanupScope@827`、`startMockXai@828`、`bootstrapOwnedRuntime@842` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@187` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 条件・反復 873 | `878 equal(staticResponse.status, 200)`、`913 equal(JSON.parse(readFile(…(…,…),文字列)).grokModel, selected.id)` ／ 878–880,890–892,900,908,913 | 1 合格 |
| `918:1` closing the Grok client aborts active and queued work without leaking the concurrency slot | `createCleanupScope@919`、`startMockXai@920`、`createIsolatedServices@921` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockXai@187` 接点 ファイルI/O | `937 equal(results.every(関数), true)`、`943 equal(getUsageSnapshot(….state).session.totals.requestCount, 1)` ／ 937,940–943 | 1 合格 |
| `962:1` Grok client enforces byte bounds, cancels readers and keeps error details private | `createCleanupScope@963`、`createIsolatedServices@964`、`errorPrefix.write@972` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedServices@303` 接点 ファイルI/O | `977 equal(options.redirect, error)`、`983 rejects(invoke(), error.code=grok_invalid_response)`、`998 doesNotMatch(log, 正規表現)` ／ 977,981–989,992–994,996,998 | 1 合格 |
| `1001:1` Grok client rejects real HTTP redirects without sending to the target | `createCleanupScope@1002`、`http.createServer@1004`、`request.resume@1005` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createIsolatedServices@303` 接点 ファイルI/O 条件・反復 1006 | `1012 rejects(services.client.chatCompletion({category,model,body}), error.code=grok_unavailable)`、`1017 equal(services.gate.pendingCount, 0)` ／ 1012,1014,1016–1017 | 1 合格 |

#### grok-response-validation.test.js

[基準版の試験](../../ゲーム本体/node-server/test/grok-response-validation.test.js)。直接import `../src/api/game-api.js`、`../src/domain/chat.js`、`../src/domain/grok-response.js`、`../src/domain/medium-memory-api.js`、`../src/domain/story.js`、`../src/services/grok-client.js`、`../src/services/grok-gameplay.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `26:1` Grok response failures are classified by type rather than message text | 登録引数 26–47 | `27 equal(getGrokFailureCode(new GrokResponseValidationError), grok_empty_response)`、`43 equal(getGrokFailureCode(new Error), grok_unavailable)` ／ 27,31,35,39,43 | 1 合格 |
| `49:1` empty and malformed Grok contents carry stable response codes | `requireGrokResponseText@51`、`minimalChatRequest@56`、`createGrokGameplayService@73` 補助 `minimalChatRequest@16` 接点 製品関数を直接呼出 | `50 throws(関数, error.code=grok_empty_response)`、`78 rejects(service.promptDiagnostic([{id,type,label,…}]), error.code=grok_empty_response)` ／ 50,55,62,67,78 | 1 合格 |
| `85:1` Grok response validation accepts its three public classifications | 登録引数 85–94 | `86 doesNotThrow(関数)`、`90 throws(関数, TypeError)` ／ 86,90 | 1 合格 |
| `97:1` medium summary parser requires all three actual types and every list item to be text | `readFileSync@98` 接点 ファイルI/O・製品関数を直接呼出 条件・反復 100,105 | `107 throws(関数, error.code=grok_invalid_response)`、`112 deepEqual(parseMediumMemoryContent(JSON.stringify({summary,ongoingTopics,unresolvedItems}),rules), {summary,ongoingTopics,unresolvedItems})` ／ 107,112 | 1 合格 |

#### local-image-processor.test.js

[基準版の試験](../../ゲーム本体/node-server/test/local-image-processor.test.js)。直接import `../src/services/local-image-processor.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `35:1` reference normalization preserves the three target shapes and black padding | `fixtureDirectory@36`、`createSolidImage@37`、`createSolidImage@40` 補助 `fixtureDirectory@14`、`createSolidImage@22` 接点 ファイルI/O | `54 deepEqual(….metadata().then(関数), {format,width,height,…})`、`72 deepEqual(….metadata().then(関数), {format,width,height,…})` ／ 54,60–61,63,69–70,72 | 1 合格 |
| `80:1` thumbnail conversion creates a centered 240px JPEG | `fixtureDirectory@81`、`createSolidImage@82`、`.createThumbnail@85` 補助 `fixtureDirectory@14`、`createSolidImage@22` 接点 ファイルI/O | `88 deepEqual({format,width,height,…}, {format,width,height,…})`、`95 equal(bytes.at(-1), 217)` ／ 88,92–95 | 1 合格 |
| `98:1` image processor rejects invalid inputs without starting an external helper | `createLocalImageProcessor@99`、`processor.normalizeReferences@101`、`processor.normalizeReferences@102` | `101 rejects(processor.normalizeReferences([]), 正規表現)`、`105 rejects(processor.createThumbnail(path.join(gameRoot,文字列)), 正規表現)` ／ 101–105 | 1 合格 |

#### scene-image-api-integration.test.js

[基準版の試験](../../ゲーム本体/node-server/test/scene-image-api-integration.test.js)。直接import `../scripts/inspect-scene-image-storage.js`、`../src/api/game-api.js`、`../src/bootstrap/cli.js`、`../src/domain/save-validation.js`、`../src/domain/scene-image-request.js`、`../src/domain/scene-images.js`、`../src/domain/settings.js`、`../src/http/server.js`、`../src/services/external-api-gate.js`、`../src/services/novelai-client.js`、`../src/services/scene-image-generator.js`、`../src/services/scene-image-prompt.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`。本文と配信物に共通するファイル名 `scene-images.js`。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `172:1` image download routes use the shared streaming response | `readFile@174`、`readFile@175` 接点 ファイルI/O | `177 match(readOnlySource, 正規表現)`、`179 match(responseSource, 正規表現)` ／ 177–179 | 1 合格 |
| `182:1` scene prompt parsing and NovelAI request construction preserve the current contract | `createNovelAiRequestBody@218` 接点 製品関数を直接呼出 | `188 deepEqual(one, {compositionMode,prompt,characterPrompts})`、`228 equal(getCompositionPromptParts(config,文字列).negativePrompt.endsWith(文字列), true)` ／ 188,199–200,224–228 | 1 合格 |
| `231:1` scene prompt parsing makes accepted one and two person text storable before generation |  接点 製品関数を直接呼出 条件・反復 241,248,276–277,290,298 | `243 equal(result.prompt, expected.prompt)`、`257 throws(関数, {code})`、`308 throws(関数, {code})` ／ 243–246,257,259,261,263–266,280,295,299,301,304,306,308 | 1 合格 |
| `312:1` scene prompt policy matches independent expectations while cache keys and NovelAI bodies stay fixed | `createCleanupScope@313`、`writeFile@322`、`createHash@323` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O 条件・反復 383–385,436–437 | `433 deepEqual(observedLegacy, expectedLegacy)`、`465 deepEqual(observedNovelAi, expectedNovelAi)` ／ 433,465 | 1 合格 |
| `468:1` Grok scene requests share cast, male appearance and input priorities across all sources | `createCleanupScope@469`、`writeFile@474`、`createSceneImagePromptService@509` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O 条件・反復 489–492,558,566,573,594 | `520 equal(service.generate(sceneRequest).compositionMode, compositionMode)`、`601 doesNotMatch(quotedText, 正規表現)` ／ 520–521,523–558,560–562,567–569,572,574–575,577–584,590–593,595–599,601 | 1 合格 |
| `609:1` situation prompt service accepts all three compositions and rejects malformed replies | `createCleanupScope@610`、`isolatedRuntime@611`、`runtime.model.characterRegistry.byId.keys@612` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`isolatedRuntime@58` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 613,625,630 | `628 equal(service.generate(request).compositionMode, compositionMode)`、`636 rejects(service.generate(request), {code})` ／ 628,636 | 1 合格 |
| `641:1` scene-image Grok reasoning effort accepts only configured supported values | `readFile@642`、`validateSceneImageConfiguration@649`、`validateSceneImageConfiguration@655` 接点 ファイルI/O・製品関数を直接呼出 条件・反復 646,651,653 | `649 equal(validateSceneImageConfiguration(candidate), candidate)`、`655 throws(関数, {code})` ／ 649,655 | 1 合格 |
| `661:1` scene-image requests accept 64 character ids and reject 65 character ids | `createCleanupScope@662`、`isolatedRuntime@663`、`registry.byId.set@675` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`isolatedRuntime@58` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 676 | `682 equal(accepted.characterId, boundaryId)`、`685 rejects(validateSceneImageRequest({…,characterId,participantCharacterIds,…},runtime.model), 正規表現)` ／ 682,685 | 1 合格 |
| `699:1` scene-image request rejects only the additional text left unstoreable after existing compression | `createCleanupScope@700`、`isolatedRuntime@701`、`scenePayload@702` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`isolatedRuntime@58` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 703,712 | `710 equal(accepted.userImageRequest, expected)`、`713 rejects(validateSceneImageRequest({…,userImageRequest},runtime.model), {code})` ／ 710,713 | 1 合格 |
| `718:1` scene-image story blocks are validated, persisted, and excluded from prompt caching | `createCleanupScope@719`、`startRuntimeServer@720`、`scenePayload@724` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startRuntimeServer@98` 接点 HTTP呼出・待受・ファイルI/O・製品関数を直接呼出・実ランタイム生成 条件・反復 766,782 | `744 equal(first.status, 200)`、`832 equal(oneCharacterBlock.storyBlock.blockId, 文字列)` ／ 744–749,754–756,779–780,790–791,798–800,815,832 | 1 合格 |
| `835:1` mock scene-image API supports staged replay, prompt reuse, album, thumbnail, and permanent deletion | `createCleanupScope@836`、`startRuntimeServer@837`、`scenePayload@842` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startRuntimeServer@98` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 868,881 | `847 equal(first.status, 200)`、`1156 rejects(readFile(metadataPath), {code})`、`1187 equal(usage.body.session.totals.requestCount, 0)` ／ 847–851,855–857,862–865,883–885,889–891,897–900,909–910,916–919,929–930,938,943–944,950–953,958–959,973,978–981,987,992,997,1000–1006,1016,1020,1024–1026,1028,1032,1040–1042,1046,1056–1057,1063–1064,1075,1079,1087–1091,1101–1103,1110–1113,1123–1124,1130–1135,1147–1148,1153–1157,1167–1169,1178–1180,1185–1187 | 1 合格 |
| `1190:1` situation scene images persist v5 source, album projection, and isolated cache identity | `createCleanupScope@1191`、`startRuntimeServer@1192`、`scenePayload@1196` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startRuntimeServer@98` 接点 HTTP呼出・待受・ファイルI/O・製品関数を直接呼出・実ランタイム生成 条件・反復 1227 | `1212 equal(first.status, 200)`、`1237 throws(関数)`、`1270 equal(item.userImageRequest, situation.userImageRequest)` ／ 1212–1215,1220–1223,1225–1226,1237,1244–1245,1250–1251,1260–1261,1265,1269–1270 | 1 合格 |
| `1329:1` remote image failures cannot save or trigger a second generation | `createCleanupScope@1330`、`startMockExternalApis@1331`、`startRuntimeServer@1332` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockExternalApis@1279` 接点 ローカル模擬サービス・HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 1341 | `1340 ok(idat>0)`、`1370 equal(…(…,…).body.items.length, 1)` ／ 1340,1345–1349,1351–1352,1357,1359,1361–1362,1366–1367,1369–1370 | 1 合格 |
| `1373:1` local mock Grok and NovelAI receive the complete image contracts without external traffic | `createCleanupScope@1374`、`startMockExternalApis@1375`、`startRuntimeServer@1376` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockExternalApis@1279` 接点 ローカル模擬サービス・HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 | `1394 equal(generated.status, 200)`、`1429 equal(….model.usageState.sessionCategories.scene_prompt.requestCount, 1)` ／ 1394,1396–1400,1403–1404,1406–1413,1416–1422,1428–1429 | 1 合格 |
| `1432:1` situation compositions traverse real HTTP, NovelAI, v5 storage and v27 references | `createCleanupScope@1433`、`startMockExternalApis@1434`、`isolatedRuntime@1435` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockExternalApis@1279` 接点 ローカル模擬サービス・製品関数を直接呼出・HTTP呼出・待受・ファイルI/O・実ランタイム生成 条件・反復 1445,1449,1459–1461,1471,1473,1531,1561 | `1474 equal(generated.status, 500)`、`1565 equal(readFile(record.filename,文字列), record.originalText)` ／ 1474–1477,1479–1481,1483–1485,1489–1497,1501–1508,1510–1514,1516–1519,1523–1524,1530,1533–1534,1536,1556,1558–1560,1563–1565 | 1 合格 |
| `1569:1` local image APIs send only storable prompt and request text, then replay the same values | `createCleanupScope@1570`、`startMockExternalApis@1571`、`startRuntimeServer@1572` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startMockExternalApis@1279` 接点 ローカル模擬サービス・HTTP呼出・待受・ファイルI/O・製品関数を直接呼出・実ランタイム生成 条件・反復 1679,1758,1760,1763,1838 | `1589 equal(first.status, 200)`、`1851 equal(readdir(….join(absoluteRoot,文字列)).length, before.files)` ／ 1589,1592–1594,1596–1599,1602–1605,1609–1613,1628,1631,1635–1639,1641–1643,1647–1649,1651–1654,1658–1661,1665–1668,1670–1671,1685–1686,1688–1689,1691–1694,1696,1698–1701,1756,1767,1772–1776,1779–1782,1786,1788–1790,1799–1801,1803,1806–1809,1813,1815,1824–1828,1844–1851 | 1 合格 |
| `1855:1` corrupt album metadata is skipped without touching valid generated files | `createCleanupScope@1856`、`isolatedRuntime@1857`、`writeFile@1862` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`isolatedRuntime@58` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 | `1865 equal(album.total, 0)`、`1866 equal(stat(…(…,…)).isFile(), true)` ／ 1865–1866 | 1 合格 |
| `1869:1` album metadata scanning keeps every item across bounded batches | `createCleanupScope@1870`、`isolatedRuntime@1871`、`writeFile@1882` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`isolatedRuntime@58` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 1879 | `1878 equal(ALBUM_METADATA_BATCH_SIZE, 8)`、`1902 equal(secondPage.hasMore, false)` ／ 1878,1898–1902 | 1 合格 |
| `1905:1` scene image metadata write failure removes the unpaired PNG | `createCleanupScope@1906`、`createSceneImageRepository@1912`、`repository.commit@1917` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O 条件・反復 1914 | `1917 rejects(repository.commit({id,imageBytes,metadata}), 正規表現)`、`1932 rejects(readFile(path.join(root,書式(sceneId))), {code})` ／ 1917,1931–1932 | 1 合格 |
| `1962:1` image repository faults preserve paired files, favorite recovery and transactional deletion | `createCleanupScope@1963`、`createSceneImageRepository@1971`、`repository.commit@1977` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O 条件・反復 1966,1973,1975,1991,2015 | `1977 rejects(repository.commit(scene), 関数)`、`2058 deepEqual(codes, [文字列,文字列])` ／ 1977,1980,1984–1988,1992,1997,2000–2003,2005,2021,2028–2032,2035,2039,2043–2045,2048–2049,2054–2058 | 1 合格 |
| `2061:1` pending favorites protect files after reopening and allow later repair | `createCleanupScope@2062`、`createSceneImageRepository@2070`、`repository.commit@2074` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O 条件・反復 2066,2071,2076,2082,2086,2088,2100 | `2080 equal(repository.setFavorite(scene.id,true).changed, true)`、`2088 rejects(reopened.deletePermanently(scene.id), {status,code})`、`2113 equal(reopened.deletePermanently(scene.id).permanentlyDeleted, true)` ／ 2080–2083,2086,2088,2090–2091,2093–2095,2105,2107,2110,2112–2113 | 1 合格 |
| `2116:1` HTTP blocks favorite mutations and deletion when backup may be stale | `createCleanupScope@2117`、`startRuntimeServer@2118`、`createSceneImageRepository@2123` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`startRuntimeServer@98` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 2124,2128,2136 | `2133 ok(injected>0)`、`2146 deepEqual(imageFiles(root), before)` ／ 2133,2136,2138,2140–2141,2143,2145–2146 | 1 合格 |
| `2149:1` pending marker failures retain safe state | `createCleanupScope@2150`、`createSceneImageRepository@2156`、`repository.commit@2159` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O 条件・反復 2153,2157,2160 | `2161 rejects(repository.setFavorite(scene.id,true), {status})`、`2169 ok(readFile(path.join(root,書式(….id))))` ／ 2161–2162,2164,2166,2168–2169 | 1 合格 |
| `2173:1` marker inspection errors and failed updates do not clear pending protection | `createCleanupScope@2174`、`createSceneImageRepository@2179`、`repository.commit@2182` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O 条件・反復 2180,2191,2197 | `2185 rejects(repository.setFavorite(scene.id,false), {status})`、`2200 rejects(reopened.deletePermanently(scene.id), {status,code})` ／ 2185,2187–2188,2199–2200 | 1 合格 |
| `2204:1` initial favorite interruption preserves recoverable empty state without weakening pending protection | `createCleanupScope@2205`、`.commit@2210`、`createSceneImageRepository@2210` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 子プロセス・ファイルI/O 条件・反復 2208,2211,2222,2237,2246 | `2218 equal(child.error, undefined)`、`2224 rejects(repository.setFavorite(scene.id,true), {status})`、`2250 equal(reopened.album().favoriteStateAvailable, false)` ／ 2218,2224–2225,2227,2230–2233,2242,2244,2246,2248–2250 | 1 合格 |
| `2253:1` image thumbnails regenerate and fall back, incomplete pairs stay untouched | `createCleanupScope@2254`、`createSceneImageRepository@2262`、`repository.commit@2266` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O 条件・反復 2263,2280,2282–2283 | `2269 deepEqual(repository.getThumbnail(scene.id), {path,contentType})`、`2288 deepEqual(imageFiles(root), before)` ／ 2269–2270,2272,2275,2278–2279,2287–2288 | 1 合格 |
| `2291:1` album mutations wait for a pending scene commit and preserve favorite ownership across images | `createCleanupScope@2292`、`createSceneImageRepository@2300`、`repository.commit@2307` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O 条件・反復 2302,2312 | `2318 equal(favoriteSettled, false)`、`2329 deepEqual(….items.map(関数).toSorted(), [scene.id,other.id])` ／ 2318–2319,2321–2324,2326–2327,2329 | 1 合格 |
| `2332:1` favorite backup recovery keeps a stale restore behind later favorite mutation | `createCleanupScope@2333`、`createSceneImageRepository@2350`、`firstRecoveryEntered.resolve@2355` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O 条件・反復 2352–2353,2357,2371,2387,2395–2396 | `2423 equal(recovered.favoriteStateAvailable, true)`、`2433 rejects(repository.deletePermanently(other.id), {status,code})`、`2438 deepEqual(readFile(path.join(root,書式(….id))), other.imageBytes)` ／ 2423–2425,2429–2433,2437–2438 | 1 合格 |
| `2452:1` image removal failure is non-success and retains a retry record | `createCleanupScope@2453`、`createSceneImageRepository@2457`、`repository.commit@2459` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O 条件・反復 2462,2468 | `2469 rejects(repository.deletePermanently(scene.id), {code})`、`2473 deepEqual(readFile(path.join(root,書式(….id))), scene.imageBytes)` ／ 2469–2473 | 1 合格 |
| `2477:1` real HTTP deletion survives runtime restart and a lost acknowledgment | `createCleanupScope@2478`、`isolatedRuntime@2479`、`initial.runtime.model.sceneImages.commit@2484` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`isolatedRuntime@58` 接点 ファイルI/O・実ランタイム生成・HTTP呼出・待受・製品関数を直接呼出 条件・反復 2488–2489,2497,2500,2510–2511,2514–2515,2521,2535 | `2517 equal(response.status, 500)`、`2519 rejects(readFile(path.join(root,書式(scene.id))), {code})`、`2540 deepEqual(readFile(path.join(root,書式(….id))), otherBefore)` ／ 2517–2520,2523–2524,2532–2534,2537,2540 | 1 合格 |
| `2546:1` P1 image validation and prompt keep fixed source and references after unused asset additions | `createCleanupScope@2547`、`isolatedRuntime@2548`、`scenePayload@2550` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`isolatedRuntime@58` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 | `2559 deepEqual(again, original)`、`2561 equal(createScenePromptCacheKey(again,model.sceneImageConfig.grokPromptModel), createScenePromptCacheKey(original,model.sceneImageConfig.grokPromptModel))` ／ 2559–2561 | 1 合格 |
| `2565:1` NovelAI client uses its image-based success response byte limit | `mockPng.toString@2573`、`createExternalApiGate@2576`、`createNovelAiClient@2577` | `2571 ok(limit<8*1048576)`、`2587 rejects(client.generate(input), {code})`、`2588 equal(gate.pendingCount, 0)` ／ 2571–2572,2579,2586–2588 | 1 合格 |

#### scene-image-deletion.test.js

[基準版の試験](../../ゲーム本体/node-server/test/scene-image-deletion.test.js)。直接import `../scripts/inspect-scene-image-storage.js`。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `36:1` image deletion verifies real files and is idempotent | `fixture@37`、`repository.deletePermanently@38`、`repository.deletePermanently@43` 補助 `fixture@14` 接点 ファイルI/O | `38 deepEqual(repository.deletePermanently(id), {id,deleted,permanentlyDeleted,…})`、`45 rejects(repository.deletePermanently(文字列))` ／ 38,42–43,45 ／ 委譲 test/scene-image-deletion.test.js:29 | 1 合格 |
| `48:1` deletion completes every combination of absent managed files | `fixture@50`、`repository.deletePermanently@55` 補助 `fixture@14` 接点 ファイルI/O 条件・反復 49,52–53 | `55 equal(repository.deletePermanently(id).permanentlyDeleted, true)` ／ 55 ／ 委譲 test/scene-image-deletion.test.js:29 | 1 合格 |
| `66:3` image deletion failure [phase]/[kind] is non-success and retryable after restart | `fixture@67`、`repository.deletePermanently@72`、`createSceneImageRepository@73` 補助 `fixture@14` 接点 ファイルI/O 外側反復 60 条件・反復 69,74 | `72 rejects(repository.deletePermanently(id), {code,status})`、`82 equal(restarted.deletePermanently(id).permanentlyDeleted, true)` ／ 72,75,77–78,80,82 ／ 委譲 test/scene-image-deletion.test.js:29 | 13 合格 c1b2154cc74b, 2a025b6518c8, 643d4ebc43d9, 834e946bfc7c, 3a26ccffeada, fd3593f5f784, bf92d4a09929, d97676334778, e7a18e505f46, 9292857f0110, d7ed540f6d9d, e75d59897dc2, b03ee8fed826 |
| `87:1` successful remove without removal and stat permission errors cannot become success | `fixture@88`、`t.mock.method@90`、`repository.deletePermanently@93` 補助 `fixture@14` 接点 ファイルI/O 条件・反復 93,97,101 | `93 rejects(repository.deletePermanently(id), {code})`、`103 equal(repository.deletePermanently(id).deleted, true)` ／ 93,101,103 ／ 委譲 test/scene-image-deletion.test.js:29 | 1 合格 |
| `107:1` unowned remnants and malformed records remain untouched | `fixture@108`、`writeFile@110`、`repository.deletePermanently@111` 補助 `fixture@14` 接点 ファイルI/O | `111 rejects(repository.deletePermanently(id), {code})`、`119 equal(JSON.parse(readFile(record)).path, 文字列)` ／ 111–112,117–119 | 1 合格 |
| `122:1` pending deletion pages ignore album filters and inspection reports without modifying | `fixture@123`、`writeFile@127`、`readFile@134` 補助 `fixture@14` 接点 ファイルI/O 条件・反復 127 | `130 equal(first.items.length, 0)`、`142 rejects(repository.album({deletionOffset}))` ／ 130–133,136–138,140–142 | 1 合格 |
| `145:1` thumbnail generation and two deletes serialize without recreating the thumbnail | `fixture@150`、`repository.deletePermanently@159`、`repository.deletePermanently@160` 補助 `fixture@14` 接点 ファイルI/O 条件・反復 157 | `163 equal(deletionSettled, false)`、`170 equal(thumbnailCalls, 1)` ／ 163–164,166–170 ／ 委譲 test/scene-image-deletion.test.js:29 | 1 合格 |
| `174:1` junction targets are rejected and outside contents survive | `fixture@175`、`writeFile@180`、`repository.deletePermanently@183` 補助 `fixture@14` 接点 ファイルI/O 条件・反復 182 | `183 rejects(repository.deletePermanently(id), {code})`、`185 equal(readFile(path.join(root,書式(id)),文字列), 文字列)` ／ 183–185 | 1 合格 |
| `189:1` deletion assertions detect false success and omitted completion verification | `fixture@190`、`spawn@195`、`readFile@208` 補助 `fixture@14` 接点 子プロセス・ファイルI/O 条件・反復 203 | `212 notEqual(mutated, source)`、`218 match(result.output, 正規表現)` ／ 212,214,217–218 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `missing@28` | `29 rejects(readFile(file), {code})` | 29 |

#### scene-image-storage-inspector.test.js

[基準版の試験](../../ゲーム本体/node-server/test/scene-image-storage-inspector.test.js)。直接import `../scripts/inspect-scene-image-storage.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `54:1` scene-image storage inspection reports damage without changing files | `writeFile@65`、`writeFile@66`、`writeFile@67` 接点 ファイルI/O | `80 deepEqual(result.issues, [{code,path},{code,path},{code,path},…])`、`89 equal(readFile(path.join(root,書式(validEnding)),文字列), endingMetadata(validEnding))` ／ 80,87–89 | 1 合格 |

### 人物・背景・素材と管理取引

書込み前の確認と確定済みの配置を別々に見る。隔離した正本・公開先・予備の内容、古い参照の拒否、表示側の選択順に意味がある。 登録・展開元 293 箇所、実行イベント 385 件。

#### background-management-transaction.test.js

[基準版の試験](../../ゲーム本体/node-server/test/background-management-transaction.test.js)。直接import `../src/bootstrap/character-operation-guard.js`、`../test-support/background-management-fixture.js`。子プロセスを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `29:1` confirmation rejects same-length config and image edits and backup creation, then permits one apply | `backgroundFixture@32`、`f.read@39`、`f.read@40` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`validationFixture@test-support/project-validation-fixture.js:50` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 71 | `45 equal(f.update(view,文字列).status, conflict)`、`87 equal(validations, 1)` ／ 45–47,51,55–56,61,64–66,68,73–75,82–87 ／ 委譲 test-support/background-management-fixture.js:68,107,128 / test/background-management-transaction.test.js:25 | 1 合格 |
| `90:1` failed preparation, publish and validation restore every file; failed restoration keeps a recoverable journal | `backgroundFixture@94`、`f.read@110`、`f.read@111` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`validationFixture@test-support/project-validation-fixture.js:50` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 98,101,105,112 | `121 equal(f.update(view,文字列).status, restored)`、`125 rejects(f.read(journalFile), {code})`、`144 match(assertPersonGuard(f.root).stdout, 正規表現)` ／ 121–125,132–133,136–140,142–144 ／ 委譲 test-support/background-management-fixture.js:68,107 / test/background-management-transaction.test.js:25 | 1 合格 |
| `147:1` untracked retirement moves exact bytes out of public and cleanup failure keeps a committed marker | `backgroundFixture@150`、`f.read@162`、`f.open@163` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`validationFixture@test-support/project-validation-fixture.js:50` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 157 | `165 ok(confirmation.token, JSON.stringify(confirmation))`、`171 rejects(f.read(f.imageFile(unusedBackground)), {code})`、`182 deepEqual(f.read(retired), bytes)` ／ 165,168–172,175,177–178,180–182 ／ 委譲 test-support/background-management-fixture.js:68,107,128 | 1 合格 |
| `216:1` the shared guard stops an interrupted separate process and another physical root remains available | `backgroundFixture@217`、`backgroundFixture@218`、`f.read@219` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`interruptApply@185` 接点 ファイルI/O・HTTP呼出・待受・子プロセス | `221 rejects(acquireCharacterOperationGuard(f.root), {code})`、`237 deepEqual(f.read(image), original)` ／ 221,226–228,233–234,236–237 ／ 委譲 test-support/background-management-fixture.js:68,107 / test/background-management-transaction.test.js:208 | 1 合格 |
| `246:3` 文字列+phase+文字列 | `backgroundFixture@247`、`f.read@248`、`f.read@250` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`interruptApply@185` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 外側反復 242 条件・反復 253 | `256 deepEqual(JSON.parse(afterConfig), expected)`、`262 rejects(f.read(journalFile), {code})`、`274 deepEqual(readdir(path.join(parent,residue[0])), [])` ／ 256–257,259–260,262,265–266,268,271,273–274 ／ 委譲 test-support/background-management-fixture.js:68,107,128 / test/background-management-transaction.test.js:208 | 2 合格 855fe1a57f39, 89f0d3c68b8f |
| `278:1` a linked or ambiguous transaction directory cannot be used, recovered, or passed by either guard | `backgroundFixture@279`、`f.request@283` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`validationFixture@test-support/project-validation-fixture.js:50` 接点 ファイルI/O・HTTP呼出・待受・子プロセス | `283 equal(….json().journal, unknown)`、`284 rejects(acquireCharacterOperationGuard(f.root), {code})`、`286 equal(f.call(文字列).status, 文字列)` ／ 283–286 ／ 委譲 test-support/background-management-fixture.js:68,107 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `replaceImage@20` | `25 ok(confirmation.token, JSON.stringify(confirmation))` | 25 |
| `interruptApply@185` | `208 equal(ready, phase)` | 208 |

#### background-management.test.js

[基準版の試験](../../ゲーム本体/node-server/test/background-management.test.js)。直接import `../src/background-management/catalog.js`、`../src/bootstrap/cli.js`、`../src/domain/adventure-settings.js`、`../src/domain/chat-customization-settings.js`、`../src/storage/save-repository.js`、`../test-support/background-management-fixture.js`、`../test-support/isolated-resources.js`。本文と配信物に共通するファイル名 `adventure-settings.js`、`chat-customization-settings.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `73:1` a loopback draft adds a set and backgrounds, replaces files and tracks, and preserves revision history | `backgroundFixture@74`、`f.open@75`、`f.upload@76` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`bootstrapOwnedRuntime@test-support/isolated-resources.js:77` 接点 実ランタイム生成・製品関数を直接呼出・ファイルI/O・HTTP呼出・待受・子プロセス | `92 equal(registered.status, 200)`、`130 equal(….gameModel.gameConfig.audio.backgroundTracks[文字列], view.form.rows[文字列].track)` ／ 92–93,95–96,100–101,103–104,107,109,111–123,129–130 ／ 委譲 test-support/background-management-fixture.js:68,107 | 1 合格 |
| `133:1` HTTP authenticates routes, validates IDs, rejects oversized and malformed images, and expires old revisions | `backgroundFixture@134`、`f.request@135`、`f.request@143` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`validationFixture@test-support/project-validation-fixture.js:50` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 150 | `135 equal(f.request(文字列,{auth}).status, 200)`、`177 equal(missing.json().code, background_draft_not_found)` ／ 135,142–144,148–149,152–153,155,157,174,176–177 ／ 委譲 test-support/background-management-fixture.js:68,107 / test/background-management.test.js:63 | 1 合格 |
| `180:1` release distinguishes primary and backup references, and preserves disabled-only saves, originals, and shared assets | `backgroundFixture@181`、`f.read@184`、`f.read@185` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`startSetting@31` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 190,196,258,265 | `202 equal(result.token, null)`、`239 rejects(applyRelease(confirmation), 関数)`、`290 deepEqual(candidate.backgroundCatalog.entries.find(関数), {id,registeredRevision,retiredRevision})` ／ 202–203,205–206,226–228,233,235,239–242,247–250,267,285–287,289–290 ／ 委譲 test-support/background-management-fixture.js:68,107 | 1 合格 |
| `295:1` a damaged backup is preserved while track-only and same-ID image-only applies pass the real validator | `backgroundFixture@296`、`loadBackgroundModel@297`、`startSetting@300` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`startSetting@31` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 305,333 | `314 equal(….changes[0].track.before.id, f.config.audio.backgroundTracks[background])`、`346 deepEqual(f.read(image), f.png)` ／ 314–318,324–325,328–331,334,336,341–342,344–346 ／ 委譲 test-support/background-management-fixture.js:68,107,128 | 1 合格 |
| `349:1` a tracked image cannot be removed but can be explicitly replaced at the same path | `backgroundFixture@350`、`f.open@354`、`f.open@359` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`validationFixture@test-support/project-validation-fixture.js:50` 接点 ファイルI/O・HTTP呼出・待受・子プロセス | `356 equal(result.token, null)`、`374 equal(unchanged.token, null)` ／ 356–357,363,365,367–368,373–374 ／ 委譲 test-support/background-management-fixture.js:68,107 | 1 合格 |
| `377:1` release protects the fixed ending pool and the equivalent unpresented historical first request | `backgroundFixture@378`、`loadBackgroundModel@379`、`createSaveRepository@381` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`chatSave@17` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 420 | `430 equal(confirmation.token, null)`、`433 deepEqual(f.read(file), bytes)` ／ 430–431,433 ／ 委譲 test-support/background-management-fixture.js:68,107 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `animatePng@39` | `63 equal(png.toString(文字列,offset+4), 文字列)` | 63 |

#### browser-asset-restrictions.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-asset-restrictions.test.js)。直接import `../test-support/app-dialog-fixture.js`、`../test-support/character-runtime-fixture.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `adventure-settings-configuration.js`、`asset-restriction-flow.js`、`asset-restrictions.js`、`character-settings.js`、`chat-customization-draft.js`、`collapsible-sections.js`、`customization-start-visual-editor.js`、`dialog-focus.js`、`state-lifecycle.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `201:1` customization fallback keeps valid backgrounds and prefers the original set | `loadModule@202` 補助 `loadModule@167`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・模擬ダイアログ環境・ファイルI/O | `212 equal(resolve(文字列,[]), 文字列)`、`217 equal(resolve(文字列,[文字列,文字列,文字列,…]), 文字列)` ／ 212–217 | 1 合格 |
| `220:1` baseline set order and initial locations drive customization fallback | `createBaselineBackgroundConfiguration@221`、`loadModule@222`、`config.backgroundSets.map@223` 補助 `createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16`、`loadModule@167` 接点 ファイルI/O・VM・模擬ダイアログ環境 | `223 deepEqual(config.backgroundSets.map(関数), [文字列,文字列,文字列,…])`、`231 equal(asset.resolveBackgroundForCustomization(onlyIsekai,文字列), isekai.backgroundIds[0])` ／ 223,228–229,231 | 1 合格 |
| `234:1` customization follows added and retired background choices | `loadModule@235`、`createBaselineBackgroundConfiguration@236`、`config.backgroundSets.find@237` 補助 `loadModule@167`、`createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16` 接点 VM・ファイルI/O・模擬ダイアログ環境 条件・反復 238 | `247 equal(sets.at(-1).id, annex)`、`256 equal(asset.resolveBackgroundForCustomization(onlyAnnex,retired.backgroundIds[0]), first)` ／ 247–248,250–251,253–254,256 | 1 合格 |
| `259:1` actual app asset entry preserves the start background until the visual editor explicitly repairs it | `loadModule@261`、`vm.runInNewContext@262`、`createConfig@263` 補助 `loadModule@167`、`createConfig@413` 接点 VM・模擬ダイアログ環境・ファイルI/O 条件・反復 260 | `305 ok(summaryStart>=0&&summaryEnd>summaryStart&&controllerStart>=0&&controllerEnd>controllerStart)`、`351 equal(runtimeSnapshot(), runtimeBefore)` ／ 305,330–333,343–344,347,349–351 | 1 合格 |
| `446:1` asset character labels follow runtime, start, and saved-edit names without changing registration | `createConfig@447`、`vm.runInNewContext@464`、`createElements@475` 補助 `createConfig@413`、`createElements@382` 接点 VM・模擬ダイアログ環境・ファイルI/O 条件・反復 487 | `469 ok(baseStart>=0&&baseEnd>baseStart&&lookupStart>=0&&lookupEnd>lookupStart)`、`503 match(wiring, 正規表現)` ／ 469,494–497,503 | 1 合格 |
| `506:1` app registers one asset flow and delegates only runtime restrictions | 登録引数 506–531 | `507 match(indexSource, 正規表現)`、`530 doesNotMatch(appSource, 正規表現)` ／ 507–508,513–515,519–520,528–530 | 1 合格 |
| `694:1` actual app asset confirmation holds its operation, cancels without mutation and preserves a replacement owner | `createActualAssetFixture@696`、`createConfig@696`、`app.apply@698` 補助 `createActualAssetFixture@533`、`createConfig@413` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 695,703,708,711,715 | `700 equal(app.dialogs.elements.dialog.open, true)`、`715 equal(app.stateOperationCoordinator.isCurrent(replacement), true)` ／ 700–701,706,710,712–713,715 ／ 委譲 test/browser-asset-restrictions.test.js:598 | 1 合格 |
| `719:1` asset screens render and expand only their own groups | `loadModule@720`、`createConfig@720`、`createElements@720` 補助 `loadModule@167`、`createConfig@413` 接点 VM・模擬ダイアログ環境・ファイルI/O | `725 equal(elements.backgroundSection.hidden, false)`、`742 ok(….portraitList.querySelectorAll(文字列).every(関数))` ／ 725–728,730,732,734–737,739,742 | 1 合格 |
| `745:1` asset checks keep focus on the same logical item after redraw | `loadModule@746`、`createConfig@748`、`createElements@749` 補助 `loadModule@167`、`createConfig@413` 接点 VM・模擬ダイアログ環境・ファイルI/O | `761 ok(input, selector)`、`827 ok(get(elements.portraitList,outfit.replace(文字列,文字列)))` ／ 761,773–778,788,799,805–807,812–813,823,826–827 | 1 合格 |
| `830:1` asset editor discard cancellation keeps its checkbox draft and rejects an earlier display's approval | `loadModule@831`、`createElements@831`、`createConfig@831` 補助 `loadModule@167`、`createElements@382` 接点 VM・模擬ダイアログ環境・ファイルI/O | `839 equal(module.dialogs.elements.dialog.open, true)`、`843 equal(applied, 0)` ／ 839–840,843 | 1 合格 |
| `846:1` common outfit controls update every registered character without changing other outfits | `loadModule@847`、`createConfig@848`、`createElements@849` 補助 `loadModule@167`、`createConfig@413` 接点 VM・模擬ダイアログ環境・ファイルI/O | `875 equal(common().length, 2)`、`962 equal([…].filter(関数).every(関数), true)` ／ 875–877,892,896–897,904,911,915–916,925,931–932,937,962 | 1 合格 |
| `971:1` separate screens apply only their own restrictions and preserve cancellation and failures | `loadModule@972`、`createConfig@972`、`createActualAssetFixture@973` 補助 `loadModule@167`、`createConfig@413` 接点 VM・模擬ダイアログ環境・ファイルI/O 条件・反復 1007 | `984 equal(JSON.stringify([live.state.assetRestrictions,live.state.location,live.sessions(),…]), before)`、`1011 equal(elements.dialog.open, true)` ／ 984–985,987–988,990–995,1001–1005,1010–1011 ／ 委譲 test/browser-asset-restrictions.test.js:598 | 1 合格 |
| `1014:1` changing available backgrounds while current location remains valid refreshes choices without image work | `createConfig@1015`、`createActualAssetFixture@1016`、`.normalize@1016` 補助 `createConfig@413`、`createActualAssetFixture@533` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1017 equal(live.apply({disabledBackgroundIds,disabledPortraits},文字列), true)`、`1020 equal(live.calls.some(関数), false)` ／ 1017–1020 ／ 委譲 test/browser-asset-restrictions.test.js:598 | 1 合格 |
| `1023:1` secondary portrait failure removes only the participant while preserving background | `createConfig@1024`、`createActualAssetFixture@1025`、`.normalize@1025` 補助 `createConfig@413`、`createActualAssetFixture@533` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1042 equal(live.apply(restrictions,文字列), true)`、`1050 equal(live.calls.includes(文字列), true)` ／ 1042–1050 ／ 委譲 test/browser-asset-restrictions.test.js:598 | 1 合格 |
| `1053:1` the real asset controller serializes a pending apply and keeps its draft open | `loadModule@1054`、`createConfig@1055`、`createActualAssetFixture@1056` 補助 `loadModule@167`、`createConfig@413` 接点 VM・模擬ダイアログ環境・ファイルI/O | `1085 equal(applyCalls, 1)`、`1121 ok(laterOperation, 文字列)` ／ 1085–1093,1106–1108,1113,1118–1119,1121 ／ 委譲 test/browser-asset-restrictions.test.js:598 | 1 合格 |
| `1126:1` asset reflection repairs real setup [withEnding?分岐] and rolls it back on primary image failures | `loadModule@1127`、`createConfig@1128`、`createActualAssetFixture@1129` 補助 `loadModule@167`、`createConfig@413` 接点 VM・模擬ダイアログ環境・ファイルI/O 外側反復 1125 条件・反復 1158,1182 | `1193 deepEqual(before(), original)`、`1243 deepEqual(finalizationCalls(live.calls), [文字列,文字列,文字列])` ／ 1193–1196,1203–1204,1206–1209,1215–1216,1218–1220,1226–1228,1240–1243 ／ 委譲 test/browser-asset-restrictions.test.js:598 | 2 合格 ba13916f68b6, e3936785da64 |
| `1248:1` playing keeps a non-null adventure snapshot while reflecting available assets | `createConfig@1249`、`createActualAssetFixture@1250`、`.normalize@1250` 補助 `createConfig@413`、`createActualAssetFixture@533` 接点 模擬ダイアログ環境・VM・ファイルI/O | `1259 equal(live.state.story.status, playing)`、`1266 deepEqual(finalizationCalls(live.calls), [文字列,文字列,文字列])` ／ 1259–1262,1264–1266 ／ 委譲 test/browser-asset-restrictions.test.js:598 | 1 合格 |
| `1270:1` the public flow rejects invalid assets and a second operation without changing state | `createConfig@1271`、`.normalize@1272`、`loadModule@1272` 補助 `createConfig@413`、`loadModule@167` 接点 VM・模擬ダイアログ環境・ファイルI/O | `1275 equal(live.apply({disabledBackgroundIds,disabledPortraits}), false)`、`1302 equal(live.state.busy, false)` ／ 1275,1279,1287–1289,1296,1298–1299,1301–1302 ／ 委譲 test/browser-asset-restrictions.test.js:598 | 1 合格 |
| `1305:1` a stale visual completion leaves the successor operation and its state alone | `createConfig@1306`、`.normalize@1307`、`loadModule@1307` 補助 `createConfig@413`、`loadModule@167` 接点 VM・模擬ダイアログ環境・ファイルI/O | `1315 ok(staleOperation)`、`1331 equal(live.state.dirty, false)` ／ 1315–1316,1318,1324–1331 ／ 委譲 test/browser-asset-restrictions.test.js:598 | 1 合格 |
| `1335:1` saved non-default restrictions allow reset and preserve state after apply failure | `loadModule@1336`、`createConfig@1337`、`createElements@1338` 補助 `loadModule@167`、`createConfig@413` 接点 VM・模擬ダイアログ環境・ファイルI/O | `1356 equal(elements.applyButton.disabled, true)`、`1377 equal(elements.changeIndicator.hidden, false)` ／ 1356–1357,1360–1361,1367–1368,1370–1371,1374–1377 | 1 合格 |
| `1380:1` asset editor renders each character's actual outfit subset without filling missing expressions | `loadModule@1381`、`createConfig@1381`、`createElements@1381` 補助 `loadModule@167`、`createConfig@413` 接点 VM・模擬ダイアログ環境・ファイルI/O | `1389 equal(elements.portraitList.querySelectorAll(文字列).length, 3)`、`1393 equal(JSON.stringify(config), original)` ／ 1389,1392–1393 | 1 合格 |
| `1396:1` common optional outfit toggles affect owners only and cancellation preserves the original restrictions | `loadModule@1397`、`createConfig@1397`、`createElements@1397` 補助 `loadModule@167`、`createConfig@413` 接点 VM・模擬ダイアログ環境・ファイルI/O | `1407 ok(toggle)`、`1423 equal(JSON.stringify(initial), original)` ／ 1407,1411–1414,1421–1423 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `createActualAssetFixture@533` | `598 ok(appStart>=0&&appEnd>appStart)` | 598 |

#### browser-background-management.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-background-management.test.js)。直接import `../src/bootstrap/character-operation-guard.js`、`../test-support/app-dialog-fixture.js`、`../test-support/background-management-fixture.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `87:1` reopening a full management session retries the saved draft and preserves its revision and incoming image | `backgroundFixture@88`、`f.open@89`、`f.upload@90` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`validationFixture@test-support/project-validation-fixture.js:50` 接点 ファイルI/O・HTTP呼出・待受・VM・子プロセス 条件・反復 115,123,127,147,172 | `132 equal(elements.workspace.hidden, true)`、`187 equal(ready.history.filter(関数).length, 0)` ／ 132–137,139–143,150–152,158–164,166,182–184,186–187 ／ 委譲 test-support/background-management-fixture.js:68,107 / test/browser-background-management.test.js:21,79 | 1 合格 |
| `190:1` only a confirmed missing draft opens a new one, with state and authentication checked first | `backgroundFixture@191`、`f.open@192`、`storage.set@206` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`validationFixture@test-support/project-validation-fixture.js:50` 接点 ファイルI/O・HTTP呼出・待受・VM・子プロセス 条件・反復 230 | `203 deepEqual(routes(unauthenticated.history), [文字列])`、`260 equal(created.elements.refresh.hidden, true)` ／ 203–205,211–215,220–224,231,238–243,249–252,256–260 ／ 委譲 test-support/background-management-fixture.js:68,107 / test/browser-background-management.test.js:21,79 | 1 合格 |
| `263:1` a loaded draft can close after a failed restoration while the recovery files remain intact | `backgroundFixture@266`、`f.read@278`、`f.read@279` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`validationFixture@test-support/project-validation-fixture.js:50` 接点 ファイルI/O・HTTP呼出・待受・VM・子プロセス 条件・反復 273,297 | `287 equal(preview.status, 200)`、`355 deepEqual(f.read(f.imageFile(文字列)), replacement)` ／ 287,289,295,299–300,302,307,309,315–322,328–329,333,335,339,341,343–345,348,350–355 ／ 委譲 test-support/background-management-fixture.js:68,107 / test/browser-background-management.test.js:21,79 | 1 合格 |
| `358:1` the management screen drives real HTTP editing, owned media playback, cancellation, and one confirmed apply | `originalEdit.fire@361`、`elements.dialog.fire@362`、`elements.?.fire@364` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`validationFixture@test-support/project-validation-fixture.js:50` 接点 VM・HTTP呼出・待受・ファイルI/O・子プロセス | `363 equal(document.activeElement, originalEdit)`、`447 ok(history.some(関数))` ／ 363,379,383,386–387,391–392,405–406,411,415,432–433,438,441–442,444–447 ／ 委譲 test/browser-background-management.test.js:21,79 / test-support/background-management-fixture.js:68,107 | 1 合格 |
| `450:1` correcting a rejected bulk add reuses its rows; cancel preserves the last accepted draft | `click@454`、`input.fire@458`、`click@459` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`validationFixture@test-support/project-validation-fixture.js:50` 接点 VM・HTTP呼出・待受・ファイルI/O・子プロセス | `461 equal(elements.dialog.open, true)`、`491 deepEqual(neverApplied, [])` ／ 461,470–471,479–480,482,484,488–489,491 ／ 委譲 test/browser-background-management.test.js:21,79 / test-support/background-management-fixture.js:68,107 | 1 合格 |
| `494:1` confirmation compares the published candidate's tracks, set settings, and assigned image previews | `click@496`、`upload.fire@500`、`targets.index.fire@504` 補助 `backgroundFixture@test-support/background-management-fixture.js:23`、`validationFixture@test-support/project-validation-fixture.js:50` 接点 VM・HTTP呼出・待受・ファイルI/O・子プロセス 条件・反復 502,545,564 | `509 ok(assets(文字列).includes(文字列))`、`564 deepEqual(f.read(f.imageFile(id)), preview)` ／ 509–511,518,538–542,551,553,560–564 ／ 委譲 test/browser-background-management.test.js:21,79 / test-support/background-management-fixture.js:68,107 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `until@15` | `21 fail(文字列)` | 21 |
| `click@77` | `79 ok(item, text)` | 79 |

#### browser-character-visuals.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-character-visuals.test.js)。本文と配信物に共通するファイル名 `character-visuals.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `54:1` portrait breathing respects the master and each person's enabled flag and individual values |  条件・反復 57–58 | `60 deepEqual(Object.fromEntries(….entries(….variables).filter(関数)), {…,…,…,…})` ／ 60 ／ 委譲 test/browser-character-visuals.test.js:39–40,42,44–45,48,50 | 1 合格 |
| `70:1` one image removes breathing state on disable and replaces every value when switching people | `target.style.setProperty@72` | `81 equal(target.properties.get(文字列), keep)` ／ 81 ／ 委譲 test/browser-character-visuals.test.js:39–40,42,44–45,48,50 | 1 合格 |
| `84:1` omitted portrait inputs retain display defaults and strict boolean switch behavior |  条件・反復 89,92,95 | `88 equal(result.variables[文字列], 文字列)`、`102 equal(empty.variables[文字列], 文字列)` ／ 88,99–102 ／ 委譲 test/browser-character-visuals.test.js:39–40,42,44–45,48,50 | 1 合格 |
| `105:1` display clamps numeric values and defaults nonfinite inputs independently of configuration validation |  条件・反復 109 | `39 equal(display.breathingEnabled, enabled)`、`50 deepEqual({settings,person}, inputsBefore)` ／ 委譲 test/browser-character-visuals.test.js:39–40,42,44–45,48,50 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `assertDisplay@36` | `39 equal(display.breathingEnabled, enabled)`、`50 deepEqual({settings,person}, inputsBefore)` | 39–40,42,44–45,48,50 |

#### browser-customization-action-state.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-customization-action-state.test.js)。直接import `../test-support/app-dialog-fixture.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `asset-restrictions.js`、`character-relationships.js`、`character-settings.js`、`collapsible-sections.js`、`dialog-focus.js`、`player-profile.js`、`world-events.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `312:1` player profile rejects direct hidden open and submit while the situation context is locked | `loadModules@313`、`createPlayerProfileElements@315`、`modules.playerProfile.createController@317` 補助 `loadModules@155`、`createPlayerProfileElements@216` 接点 VM・模擬ダイアログ環境・ファイルI/O | `321 equal(elements.dialog.open, false)`、`334 equal(applied[0].profile.name, 文字列)` ／ 321,325,329,333–334 | 1 合格 |
| `412:3` [name] waits for the real dialog, retains input on cancel, and invalidates approval after reopen | `loadModules@413`、`modules.name.createController@414`、`controller.open@415` 補助 `loadModules@155`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・模擬ダイアログ環境・ファイルI/O 外側反復 407 | `419 equal(modules.dialogs.elements.dialog.open, true)`、`426 equal(applied.length, 0)` ／ 419–420,422,426 | 3 合格 ee9cefd41520, 82b4b42e29ea, f8a227f1ec85 |
| `430:1` player profile and character relationship action state follows real draft events | `loadModules@431`、`createPlayerProfileElements@432`、`modules.playerProfile.createController@434` 補助 `loadModules@155`、`createPlayerProfileElements@216` 接点 VM・模擬ダイアログ環境・ファイルI/O | `438 equal(profileElements.applyButton.disabled, true)`、`465 equal(relationshipApplied.length, 0)` ／ 438–439,442–443,446,448,456,459–460,463,465 | 1 合格 |
| `468:1` world event submit and edit normalize manual text before committing | `loadModules@469`、`modules.worldEvents.createController@480`、`controller.render@487` 補助 `loadModules@155`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・模擬ダイアログ環境・ファイルI/O 条件・反復 488 | `492 equal(events.length, 1)`、`535 equal(mutations, 2)` ／ 492–494,499–501,505–507,515–517,521–523,527–529,533–535 | 1 合格 |
| `538:1` character settings action state keeps reset character-scoped | `loadModules@539`、`createCharacterElements@540`、`modules.characterSettings.createController@542` 補助 `loadModules@155`、`createCharacterElements@256` 接点 VM・模擬ダイアログ環境・ファイルI/O | `546 equal(elements.applyButton.disabled, true)`、`559 equal(applied.length, 0)` ／ 546–548,551–553,555–557,559 | 1 合格 |
| `562:1` character settings keep the target visible while batch controls only display and personality | `loadModules@563`、`createCharacterElements@564`、`modules.characterSettings.createController@565` 補助 `loadModules@155`、`createCharacterElements@256` 接点 VM・模擬ダイアログ環境・ファイルI/O | `569 equal(elements.targetBody.hidden, false)`、`598 equal(elements.targetBody.hidden, false)` ／ 569–573,576–579,581–583,585–587,589–591,596–598 | 1 合格 |
| `601:1` important player and relationship paths keep edits across selection and batch changes | `loadModules@602`、`createPlayerProfileElements@607`、`modules.playerProfile.createController@609` 補助 `loadModules@155`、`createPlayerProfileElements@216` 接点 VM・模擬ダイアログ環境・ファイルI/O 条件・反復 669 | `617 equal(profileElements.relationshipInput.value, 文字列)`、`680 equal(relationshipApplied.length, 0)` ／ 617,620,626,635,637,664,668,678,680 | 1 合格 |
| `683:1` saved custom character values remain distinct from package defaults | `loadModules@684`、`createCharacterElements@685`、`modules.characterSettings.createController@702` 補助 `loadModules@155`、`createCharacterElements@256` 接点 VM・模擬ダイアログ環境・ファイルI/O | `709 equal(elements.applyButton.disabled, true)`、`731 equal(applied.length, 0)` ／ 709–710,713,722,724–725,728–729,731 | 1 合格 |
| `734:1` effective character projection keeps package fields and all inputs unchanged | `loadModules@735`、`characterSettings.projectEffectiveCharacter@749`、`characterSettings.projectEffectiveCharacter@763` 補助 `loadModules@155`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 VM・模擬ダイアログ環境・ファイルI/O | `751 deepEqual({name,age,selectionDescription,…}, {name,age,selectionDescription,…})`、`771 equal(customization.displayName, 文字列)` ／ 751,759–762,766,769–771 | 1 合格 |
| `774:1` invalid character input stays actionable and reaches existing validation | `loadModules@775`、`createCharacterElements@776`、`modules.characterSettings.createController@778` 補助 `loadModules@155`、`createCharacterElements@256` 接点 VM・模擬ダイアログ環境・ファイルI/O | `784 equal(elements.applyButton.disabled, false)`、`788 match(elements.status.textContent, 正規表現)` ／ 784,786–788 | 1 合格 |
| `791:1` character multiline fields normalize only after every character validates | `loadModules@792`、`createCharacterElements@793`、`modules.characterSettings.createController@800` 補助 `loadModules@155`、`createCharacterElements@256` 接点 VM・模擬ダイアログ環境・ファイルI/O 条件・反復 807,824,850 | `816 equal(applied.length, 0)`、`853 equal(applied[0].bob.initialMessage, 文字列)` ／ 816–820,823,825,835–838,841,847–849,851,853 | 1 合格 |
| `856:1` character multiline limits use UTF-16 after normalization and permit empty optional sections | `loadModules@857`、`createCharacterElements@858`、`modules.characterSettings.createController@870` 補助 `loadModules@155`、`createCharacterElements@256` 接点 VM・模擬ダイアログ環境・ファイルI/O 条件・反復 891–892,900–901 | `877 equal(applied.length, 0)`、`901 equal(applied[0].alice.sections[key], 文字列)` ／ 877–878,884–885,889–890,897–899,901 | 1 合格 |
| `905:1` action-state implementation is explicitly wired for all four screens | `readFile@907`、`readFile@908`、`readFile@909` 接点 ファイルI/O 条件・反復 915,922 | `919 match(index, new RegExp)`、`927 doesNotMatch(css, 正規表現)` ／ 919,921,923–924,926–927 | 1 合格 |
| `931:1` actual app personality edit and selected reset retain both independent profile fields | `readFile@932`、`loadModules@936`、`createCharacterElements@937` 補助 `loadModules@155`、`createCharacterElements@256` 接点 ファイルI/O・VM・模擬ダイアログ環境 条件・反復 954 | `976 equal(state.characterCustomizations.alice.sections.basicSettings, 文字列)`、`980 deepEqual(state.characterProfiles, before)` ／ 976–977,979–980 | 1 合格 |

#### browser-customization-start-visual-editor.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-customization-start-visual-editor.test.js)。直接import `../test-support/app-dialog-fixture.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `asset-restrictions.js`、`character-profiles.js`、`chat-customization-draft.js`、`chat-customization-settings.js`、`customization-start-visual-editor.js`、`item-registrations.js`、`synopsis.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `205:1` initial visual editor isolates changes, preserves characters, and applies both fields atomically | `visualEditorFixture@206`、`app.api.open@209`、`app.api.apply@224` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM | `210 equal(JSON.stringify(app.getDraft()), JSON.stringify(beforeOpen))`、`230 equal(app.getParentOpenCount(), 1)` ／ 210–212,216–217,219,221–222,225–230 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `233:1` applying one edit commits both characters and background together | `visualEditorFixture@234`、`app.api.open@237`、`app.api.apply@245` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM | `243 deepEqual(clone(app.getDraft()), before)`、`254 equal(app.getParentOpenCount(), 1)` ／ 243–244,251–254 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `257:1` an unavailable changed portrait rejects the entire visual edit | `visualEditorFixture@258`、`app.api.open@259`、`.assetRestrictions.disabledPortraits.push@262` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM | `268 equal(app.elements.applyCustomizationStartVisualButton.disabled, true)`、`278 equal(app.elements.customizationStartExpressionSelect.value, smile)` ／ 268–269,271–278 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `281:1` initial visual editor confirms only dirty cancellation and blocks newly unavailable changes | `visualEditorFixture@282`、`app.api.open@283`、`app.api.open@296` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM | `288 equal(app.elements.customizationStartVisualDialog.open, true)`、`303 equal(app.getSetCount(), 0)` ／ 288–290,293–294,300–301,303 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `306:1` initial visual editor cancellation waits and preserves a newer editor after reopening | `visualEditorFixture@307`、`app.api.open@307`、`setImmediate@309` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM | `310 equal(app.elements.customizationStartVisualDialog.open, true)`、`317 deepEqual(clone(app.getDraft()), unchanged)` ／ 310–311,313,316–317 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `322:1` registration and construction are inert; handlers bind once and prevent native submit and cancel | `.runInNewContext@324`、`window.CharacterChatModules.customizationStartVisualEditor.createController@326`、`visualEditorFixture@330` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM 条件・反復 343 | `329 equal(reads, 0)`、`343 equal([SpreadElement][0].size, 1)` ／ 329,336,342–343 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `346:1` stale confirmations cannot close a changed editor and old finally cannot clear the new confirmation | `visualEditorFixture@349`、`app.api.open@350`、`app.setLocked@357` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM 条件・反復 347,354–358 | `353 equal(pending.length, 1)`、`378 equal(app.getNotifyCount(), 0)` ／ 353,360,363,367,370,375–378 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `382:1` failed confirmation keeps the edited input and selected character alone does not create changes | `visualEditorFixture@384`、`app.api.open@385`、`app.api.open@390` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM | `387 equal(app.elements.applyCustomizationStartVisualButton.disabled, true)`、`396 equal(app.getSetCount(), 0)` ／ 387,389,393–396 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `400:1` draft display names and outfit change use the new outfit first allowed expression | `visualEditorFixture@401`、`app.api.open@404`、`app.api.apply@409` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM | `405 equal(….elements.customizationStartVisualCharacterSelect.children[0].textContent, 文字列)`、`410 deepEqual(app.getDraft().characterVisuals.aa, {outfit,expression})` ／ 405,408,410 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `413:1` late confirmation rejection does not cancel a newer pending confirmation | `visualEditorFixture@415`、`app.api.open@416`、`app.api.open@418` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM | `421 equal(pending.length, 2)`、`423 equal(app.getParentOpenCount(), 1)` ／ 421,423 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `427:1` cancel, close and Escape keep input when confirmation is cancelled and restore parent focus on acceptance | `visualEditorFixture@430`、`app.api.open@431`、`app.elements.entry.fire@435` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM 条件・反復 428,445 | `437 equal(app.elements.customizationStartBackgroundSelect.value, park)`、`445 equal(prevented, true)` ／ 437–439,442–445 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `450:1` reverting input disables apply and selecting another person during confirmation keeps it valid | `visualEditorFixture@452`、`app.api.open@454`、`pending.?.options.isValid@461` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM | `457 equal(app.elements.applyCustomizationStartVisualButton.disabled, true)`、`467 equal(Object.hasOwn(app.getDraft().characterVisuals,文字列), false)` ／ 457,461,463–464,467 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `470:1` initial visual choices follow each outfit's registered subset and cancel preserves the draft | `visualEditorFixture@471`、`app.api.open@474` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM | `475 deepEqual(….elements.customizationStartExpressionSelect.children.map(関数), [文字列,文字列])`、`481 deepEqual(clone(app.getDraft()), initial)` ／ 475,477,479,481 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `484:1` initial optional outfit choices stay with owners and applying or cancelling preserves unrelated state | `visualEditorFixture@485`、`app.api.open@489`、`app.api.open@497` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM | `490 deepEqual(….elements.customizationStartOutfitSelect.children.map(関数), [文字列,文字列])`、`500 deepEqual(clone(app.getDraft().assetRestrictions), initial.assetRestrictions)` ／ 490,492,494,496,498–500 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `503:1` copy updates all independent editor values only, and apply commits background and visuals once | `visualEditorFixture@504`、`app.api.open@508`、`app.api.apply@522` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM | `512 deepEqual(clone(app.getDraft()), before)`、`529 equal(app.getNotifyCount(), 1)` ／ 512–515,517–518,521,527–529 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `532:1` copy checks every person before changing any value and explains each kind of refusal | `visualEditorFixture@534`、`.assetRestrictions.disabledPortraits.push@543`、`app.api.open@545` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM 条件・反復 533,541–543 | `546 equal(app.elements.copyCustomizationStartVisualButton.disabled, true)`、`554 equal(app.getSetCount(), 0)` ／ 546–548,551–554 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `558:1` copy handles equal values, missing characters, invalid source, locks and closed editor without implicit repair | `visualEditorFixture@559`、`app.api.open@562`、`app.api.open@573` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM | `563 equal(app.elements.copyCustomizationStartVisualButton.disabled, true)`、`592 equal(app.elements.customizationStartOutfitSelect.value, lost)` ／ 563,565,567–568,571,575–578,580,585,589,592 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `595:1` copy invalidates pending discard confirmation and cancelled exits preserve copied values | `visualEditorFixture@598`、`app.api.open@599`、`app.elements.entry.fire@601` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM 条件・反復 596 | `603 equal(pending[0].options.isValid(), false)`、`614 deepEqual(app.getDraft().characterVisuals.bb, {outfit,expression})` ／ 603,605,609–610,613–614 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `618:1` copy rechecks restrictions on click and restoring the baseline removes visual dirtiness | `visualEditorFixture@619`、`app.api.open@623`、`.assetRestrictions.disabledPortraits.push@625` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM | `624 equal(app.elements.copyCustomizationStartVisualButton.disabled, false)`、`636 deepEqual(clone(app.getDraft()), before)` ／ 624,627,629,634–636 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |
| `640:1` missing visuals lead through the real parent repair button before copy is available | `visualEditorFixture@641`、`app.installParentRepair@644`、`app.api.open@647` 補助 `visualEditorFixture@80`、`loadModules@60` 接点 模擬ダイアログ環境・ファイルI/O・VM | `645 equal(app.elements.repairChatCustomizationCharactersButton.hidden, false)`、`667 equal(….getDraft().characterVisuals.bb.expression, smile)` ／ 645,649,651–652,654,656–657,661,664–665,667 ／ 委譲 test/browser-customization-start-visual-editor.test.js:191 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `installParentRepair@178` | `191 ok(start>=0&&end>start)` | 191 |

#### browser-item-registrations.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-item-registrations.test.js)。直接import `../test-support/app-dialog-fixture.js`、`../test-support/script-function-source.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `62:3` real app [target] editor commits only its owner, preserves ID and keeps the fixed snapshot | `fixture@63`、`f.controller.open@64`、`f.input@66` 補助 `fixture@13`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 61 条件・反復 75 | `65 equal(f.elements.applyItemRegistrationsButton.disabled, true)`、`82 deepEqual(….state.story.configurationSnapshot.configuration.itemRegistrations, [item()])` ／ 65,67,69–70,72,76–77,79–82 | 4 合格 bde148c927c3, 8096e56b1378, f8ae421212ef, 8221fd275e6e |
| `87:1` invalid input stays in the draft; add/delete and discard confirmation preserve the original until apply | `fixture@88`、`f.controller.open@88`、`f.input@89` 補助 `fixture@13`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `90 deepEqual(f.state, before)`、`106 deepEqual(f.state, before)` ／ 90–91,93–94,96–97,99,102,104–106 | 1 合格 |
| `110:3` stale [change] invalidates pending confirmation without deleting or applying | `fixture@111`、`f.controller.open@111`、`f.input@111` 補助 `fixture@13`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 109 条件・反復 113–116 | `119 equal(pending, false)`、`122 equal(f.invalidations(), 0)` ／ 119–122 | 4 合格 51383a87fe21, d79108f84dce, 5ec78979f02f, e559e6ec6c85 |

#### browser-visual-context.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-visual-context.test.js)。直接import `../src/domain/memory.js`、`../src/domain/story.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `character-visuals.js`、`chat-flow.js`、`checkpoint-restore.js`、`state-lifecycle.js`、`visual-context.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `188:1` reference expiry is field scoped, permanent across reversals, and independent of old response ownership | `module.createController@190`、`module.createCommitGuard@191`、`anchor.commit@193` 接点 VM・ファイルI/O | `192 equal(anchor.capture().backgroundReference.status, unverified_restore)`、`203 equal(module.requestContext(checkpoint,[{id}]).previousTurnId, 文字列)` ／ 192,195,197–203 | 1 合格 |
| `222:1` real commit guard is connected to chat flow retry, cancellation and delayed image completion | `transactionRun@223`、`retry.flow.sendCurrentMessage@223`、`retry.flow.performChatRequest@224` 補助 `transactionRun@205` 接点 VM・ファイルI/O | `225 equal(retry.count, 1)`、`233 equal(cancel.state.failedRequest, null)` ／ 225,228,231,233 | 1 合格 |
| `236:38` T01 real guard discards delayed HTTP [rejected?分岐] without touching later state | `transactionRun@237`、`run.flow.sendCurrentMessage@238`、`setImmediate@238` 補助 `transactionRun@205` 接点 VM・ファイルI/O 外側反復 236 条件・反復 240 | `243 equal(run.count, 0)`、`246 equal(run.messages.some(関数), false)` ／ 243–246 | 2 合格 bb75de278b58, 29d6be33fa76 |
| `248:1` transaction retains old response and state until all images exist; image retry is zero additional requests | `transactionRun@249`、`run.flow.sendCurrentMessage@249`、`run.allowImages@252` 補助 `transactionRun@205` 接点 VM・ファイルI/O | `250 equal(run.visible, old)`、`253 equal(run.state.failedRequest, null)` ／ 250–251,253 | 1 合格 |
| `255:1` image cancellation discards cached response without committing or resending | `transactionRun@256`、`run.flow.sendCurrentMessage@256`、`run.flow.discardFailedRequest@257` 補助 `transactionRun@205` 接点 VM・ファイルI/O | `257 equal(pending.validatedResponse, null)`、`257 equal(run.requests.length, 1)` ／ 257 | 1 合格 |
| `259:1` failure after first visual mutation rolls back the complete turn and can retry images | `transactionRun@260`、`run.flow.sendCurrentMessage@260`、`run.allowCommit@262` 補助 `transactionRun@205` 接点 VM・ファイルI/O | `261 equal(run.visible, old)`、`262 equal(run.count, 1)` ／ 261–262 | 1 合格 |
| `264:1` uncertain rollback blocks retry and cancellation | `transactionRun@265`、`run.flow.sendCurrentMessage@265`、`run.flow.discardFailedRequest@266` 補助 `transactionRun@205` 接点 VM・ファイルI/O | `266 equal(pending.recoveryBlocked, true)`、`267 equal(run.state.failedRequest, pending)` ／ 266–267 | 1 合格 |
| `269:1` summary, audio and status errors after commit never create a chat resend | `transactionRun@270`、`run.flow.sendCurrentMessage@271` 補助 `transactionRun@205` 接点 VM・ファイルI/O | `271 equal(run.count, 1)`、`271 equal(run.state.worldlineTurns.length, 1)` ／ 271 | 1 合格 |
| `273:1` late image completion cannot commit after context invalidation | `transactionRun@274`、`run.flow.sendCurrentMessage@274`、`setImmediate@275` 補助 `transactionRun@205` 接点 VM・ファイルI/O | `276 equal(run.visible, old)`、`277 equal(run.state.busy, true)` ／ 276–277 | 1 合格 |
| `279:1` actual app wiring uses strict whole-batch preparation, synchronous commit and checkpoint rollback | `fs.readFileSync@284` 接点 ファイルI/O | `282 ok(start>=0&&end>start)`、`284 ok(html.indexOf(文字列)<html.indexOf(文字列))` ／ 282–284 | 1 合格 |
| `287:1` late image rejection cannot replace a later failed request or release its busy state | `transactionRun@288`、`run.flow.sendCurrentMessage@288`、`setImmediate@289` 補助 `transactionRun@205` 接点 VM・ファイルI/O | `292 equal(run.state.failedRequest, later)`、`293 equal(run.visible, old)` ／ 292–293 | 1 合格 |
| `296:1` cached response expires if context changes between failed image loading and retry | `transactionRun@297`、`run.flow.sendCurrentMessage@297`、`run.invalidate@298` 補助 `transactionRun@205` 接点 VM・ファイルI/O | `299 equal(pending.validatedResponse, null)`、`300 equal(run.visible, old)` ／ 299–300 | 1 合格 |
| `406:3` actual app P05 keeps every confirmed value when [failure] fails; retry commits once without transport | `run.observed@407`、`run.flow.sendCurrentMessage@408`、`run.observed@409` 接点 VM・ファイルI/O 外側反復 405 | `410 deepEqual(after, before)`、`418 equal(run.references.capture().turnId, run.state.worldlineTurns[0].id)` ／ 410–412,414–418 | 3 合格 69bb92fb8613, d0b18dfc46c7, 44a2a9b67c88 |
| `422:1` actual app P05 rolls back the first and second visual, histories, memory and selectors after a synchronous exception | `run.observed@423`、`run.flow.sendCurrentMessage@424`、`run.observed@425` 接点 VM・ファイルI/O | `425 deepEqual(run.observed(), before)`、`428 deepEqual(run.state.characterSessions.hero.memory, [committed])` ／ 425,427–428 | 1 合格 |
| `431:1` actual app P06 invalidation during image loading protects a later operation, even after anchor restore | `run.flow.sendCurrentMessage@433`、`setImmediate@433`、`run.references.capture@434` 接点 VM・ファイルI/O | `437 equal(run.state.location, 文字列)`、`438 deepEqual(run.state.characterSessions.hero.memory, [])` ／ 437–438 | 1 合格 |
| `441:1` actual app P07 redo keeps post-response manual appearance, preserves checkpoint and replaces only after image recovery | `run.flow.sendCurrentMessage@443`、`run.flow.sendCurrentMessage@444`、`run.references.manual@448` 接点 VM・ファイルI/O | `450 equal(checkpoint.characterSessions.hero.outfit, casual)`、`464 deepEqual(JSON.parse(JSON.stringify(turn.checkpoint)), original)` ／ 450–451,453,459,461–464 | 1 合格 |
| `467:1` actual redo wrapper overlays manual background, outfits and expressions only in normal conversation/scene | `vm.runInNewContext@470`、`fs.readFileSync@470`、`modules.visualContext.createController@479` 接点 VM・ファイルI/O 条件・反復 469,474,495,497 | `499 deepEqual(actual, expected)`、`506 equal(noManual.characterSessions.hero.expression, normal)` ／ 499–502,506 | 1 合格 |

#### character-definition.test.js

[基準版の試験](../../ゲーム本体/node-server/test/character-definition.test.js)。直接import `../src/api/game-api.js`、`../src/bootstrap/cli.js`、`../src/bootstrap/text.js`、`../src/domain/characters.js`、`../src/domain/scene-images.js`、`../src/domain/worldline-turns.js`、`../src/http/server.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`、`../test-support/run-character-powershell-acceptance.js`。本文と配信物に共通するファイル名 `scene-images.js`。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `44:1` portrait outfit catalog validates base contracts, normalized vocabulary and future optional ids through the CLI | `readFile@45`、`validatePortraitOutfitCatalog@46`、`validatePortraitOutfitCatalog@54` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O・製品関数を直接呼出 条件・反復 76,78,81,85 | `47 deepEqual(Object.keys(catalog.outfits), [文字列,文字列,文字列,…])`、`78 throws(関数)`、`93 rejects(execFileAsync(process.execPath,[path.join(gameRoot,文字列),input]), JSON.parse(error.stdout).ok=false)` ／ 47,50–51,54,78,82,84–85,90,93 | 1 合格 |
| `170:1` every installed character reflects its package into runtime definitions, registry and public catalog | `createCleanupScope@171`、`auditRuntime@174`、`createGameApiHandler@176` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`auditRuntime@162` 接点 HTTP呼出・待受・ファイルI/O・実ランタイム生成・製品関数を直接呼出 | `179 equal(response.status, 200)`、`181 deepEqual(catalog.characters, ….model.characterRegistry.entries.map(関数))` ／ 179,181 ／ 委譲 test/character-definition.test.js:102–103,111–113,115,119–121,126,130,132–135,138,140–141,147–149,151–152,157–158 | 1 合格 |
| `187:1` package audit accepts fictional legal edits and detects cross-character personality or demo assignment | `createCleanupScope@188`、`createCharacterRuntimeFixture@191`、`auditRuntime@196` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 | `203 rejects(assertPackageReflection(runtime), 正規表現)`、`209 rejects(assertPackageReflection(mismatchedDemo), 正規表現)` ／ 203,207,209 ／ 委譲 test/character-definition.test.js:102–103,111–113,115,119–121,126,130,132–135,138,140–141,147–149,151–152,157–158 | 1 合格 |
| `212:1` character id validator uses the domain boundary contract | `writeFile@221`、`writeFile@228` 接点 ファイルI/O 条件・反復 218,225 | `219 equal(CHARACTER_ID_PATTERN.test(characterId), true)`、`229 rejects(execFileAsync(process.execPath,[script,input]), JSON.parse(error.stdout).message=character_id_invalid)` ／ 219,223,226,229 | 1 合格 |
| `253:1` character definition accepts the documented boundary values | `validateCharacterDefinition@254` 接点 製品関数を直接呼出 | `254 doesNotThrow(関数)` ／ 254 | 1 合格 |
| `262:1` blackjack face crops are optional and must fit the owned normal image | `validateCharacterDefinition@265`、`validateCharacterDefinition@266`、`validateCharacterDefinition@273` 接点 製品関数を直接呼出 条件・反復 267 | `265 doesNotThrow(関数)`、`273 throws(関数)` ／ 265–266,273 | 1 合格 |
| `276:1` character names allow ASCII, visible symbols, and full-width at signs | `validateCharacterDefinition@279`、`validateCharacterCustomization@283` 接点 製品関数を直接呼出 | `278 equal(validateCharacterDefinition(character({name}),rules).name, displayName)`、`282 deepEqual(validateCharacterCustomization({displayName},rules), {displayName})` ／ 278,282 | 1 合格 |
| `288:1` selection descriptions normalize line breaks and enforce the 1 to 80 character contract | `normalizeCharacterSelectionDescription@290`、`normalizeCharacterSelectionDescription@294`、`validateCharacterCustomization@298` 接点 製品関数を直接呼出 条件・反復 303 | `289 equal(normalizeCharacterSelectionDescription(文字列,rules), 文字列)`、`312 throws(関数)`、`313 throws(関数)` ／ 289,293,297,312–313 | 1 合格 |
| `319:1` character identifiers use the shared 2 to 64 character contract | `validateCharacterDefinition@323`、`validateCharacterDefinition@326`、`validateCharacterDefinition@327` 接点 製品関数を直接呼出 | `321 equal(CHARACTER_ID_PATTERN.test(boundaryId), true)`、`326 throws(関数)`、`327 throws(関数)` ／ 321–322,326–327 | 1 合格 |
| `332:1` 64 character ids remain valid in history and scene-image metadata | `validateWorldlineTurns@365`、`validateSceneImageMetadata@376` 接点 製品関数を直接呼出 | `364 equal(validateWorldlineTurns([turn],model)[0].primaryCharacterId, characterId)`、`375 equal(validateSceneImageMetadata(sceneId,metadata).participants[0].characterId, characterId)` ／ 364,375 | 1 合格 |
| `381:1` character definition rejects an underage or non-integer age | `validateCharacterDefinition@382`、`validateCharacterDefinition@383` 接点 製品関数を直接呼出 | `382 throws(関数)`、`383 throws(関数)` ／ 382–383 | 1 合格 |
| `386:1` character customization accepts only integer ages at least 20 | `validateCharacterCustomization@387`、`validateCharacterCustomization@388`、`validateCharacterCustomization@389` 接点 製品関数を直接呼出 | `387 deepEqual(validateCharacterCustomization({age},rules), {age})`、`389 throws(関数)`、`391 throws(関数)` ／ 387–391 | 1 合格 |
| `394:1` character customization enforces the shared display-name rules | `validateCharacterCustomization@396`、`validateCharacterCustomization@399`、`validateCharacterCustomization@402` 接点 製品関数を直接呼出 条件・反復 411 | `395 deepEqual(validateCharacterCustomization({displayName},rules), {displayName})`、`399 throws(関数)`、`419 throws(関数)` ／ 395,399,402,405,408,418–419 | 1 合格 |
| `425:1` effective character age uses the sparse customization | `validateCharacterDefinition@427`、`getEffectiveCharacterDefinition@444`、`getEffectiveCharacterDefinition@445` 接点 製品関数を直接呼出 | `444 equal(getEffectiveCharacterDefinition(registry,entry.id).age, 20)`、`450 equal(getEffectiveCharacterDefinition(registry,entry.id).selectionDescription, 文字列)` ／ 444–446,450 | 1 合格 |
| `458:1` character definition rejects overlong names and initial messages | `validateCharacterDefinition@459`、`validateCharacterDefinition@462`、`validateCharacterDefinition@465` 接点 製品関数を直接呼出 | `459 throws(関数)`、`468 throws(関数)` ／ 459,462,465,468 | 1 合格 |
| `473:1` selection descriptions stay out of the character prompt | `validateCharacterDefinition@475`、`renderCharacterPrompt@493` 接点 製品関数を直接呼出 | `496 equal(prompt.includes(文字列), false)` ／ 496 | 1 合格 |
| `499:1` package reflection accepts normal-only outfits and detects an optional source image omitted from runtime | `createCleanupScope@500`、`createCharacterRuntimeFixture@503`、`readFile@505` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 507–509,519 | `521 rejects(assertPackageReflection(runtime), 正規表現)` ／ 521 ／ 委譲 test/character-definition.test.js:102–103,111–113,115,119–121,126,130,132–135,138,140–141,147–149,151–152,157–158 | 1 合格 |
| `526:1` package audit accepts Windows filename casing accepted by the real manager Check | `createCleanupScope@527`、`createCharacterRuntimeFixture@530`、`readFile@540` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出・子プロセス 条件・反復 531,552 | `555 equal(accepted.code, 0)`、`562 rejects(assertPackageReflection(runtime), {code})`、`566 rejects(assertPackageReflection(runtime), {code})` ／ 555,557,561–562,566 ／ 委譲 test/character-definition.test.js:102–103,111–113,115,119–121,126,130,132–135,138,140–141,147–149,151–152,157–158 | 1 合格 |
| `569:1` mixed optional outfits and a future catalog entry reach startup while source-only outfits and invalid catalogs are rejected | `createCleanupScope@570`、`createCharacterRuntimeFixture@573`、`readFile@578` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 588 | `583 deepEqual(….model.gameModel.characters.map(関数), [6,4])`、`587 rejects(assertPackageReflection(runtime), 正規表現)`、`598 rejects(auditRuntime(scope,root), error.code=required_file_unreadable)` ／ 583,587,595,598 ／ 委譲 test/character-definition.test.js:102–103,111–113,115,119–121,126,130,132–135,138,140–141,147–149,151–152,157–158 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `assertPackageReflection@98` | `102 deepEqual(model.characterRegistry.entries.map(関数), definitions.map(関数))`、`158 ok(thumbnail.width>0&&thumbnail.height>0&&Math.max(thumbnail.width,thumbnail.height)<=600, id)` | 102–103,111–113,115,119–121,126,130,132–135,138,140–141,147–149,151–152,157–158 |

#### character-lifecycle.test.js

[基準版の試験](../../ゲーム本体/node-server/test/character-lifecycle.test.js)。直接import `../test-support/character-powershell-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/run-character-lifecycle.js`、`../test-support/run-character-powershell-acceptance.js`。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `22:1` shared fixture cleanup validates every registered path before deleting any | `writeFile@29`、`createCleanupScope@33`、`cleanupFixture@35` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O 条件・反復 31,38,45 | `47 rejects(cleanup, 正規表現)`、`66 equal(readFile(control,文字列), protected)` ／ 47,49,57,65–66 | 1 合格 |
| `69:1` lifecycle module imports without starting work and rejects incomplete CLI arguments | 登録引数 69–77 | `73 equal(imported.stdout.trim(), 文字列)`、`75 rejects(execute(process.execPath,[modulePath]), 関数)` ／ 73–75 | 1 合格 |
| `79:1` owned PowerShell receives a private environment and its own cleanup token | `createCleanupScope@82`、`writeFile@85`、`runOwnedPowerShell@91` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`runOwnedPowerShell@test-support/run-character-powershell-acceptance.js:26` 接点 ファイルI/O・子プロセス | `92 equal(result.code, 0)`、`100 deepEqual({…}, parentBefore)` ／ 92–100 | 1 合格 |
| `103:1` a failed group waits for its running peer before publishing the report | `writeFile@117`、`runCharacterLifecycle@127` 補助 `runCharacterLifecycle@test-support/run-character-lifecycle.js:164`、`ownedInputRoot@test-support/character-powershell-fixture.js:15` 接点 ファイルI/O 条件・反復 120,122,124,137 | `129 rejects(access(path.join(logs,文字列)), {code})`、`140 rejects(access(job.ownershipPath), {code})` ／ 129,133–136,138–140 ／ 委譲 test-support/run-character-lifecycle.js:66,126–131,133,165,167–171,177,180,186–187,195 | 1 合格 |
| `144:1` strict cleanup rejects an extra acknowledgement even when the real token appears | `createCleanupScope@147`、`writeFile@150`、`runOwnedPowerShell@152` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`runOwnedPowerShell@test-support/run-character-powershell-acceptance.js:26` 接点 ファイルI/O・子プロセス | `153 equal(result.exited, true)`、`156 rejects(callbacks[0](), 正規表現)` ／ 153–156 | 1 合格 |
| `163:1` an already occupied child run is never acquired or removed | `writeFile@171`、`writeFile@177`、`runCharacterLifecycle@182` 補助 `runCharacterLifecycle@test-support/run-character-lifecycle.js:164`、`ownedInputRoot@test-support/character-powershell-fixture.js:15` 接点 ファイルI/O 条件・反復 172 | `183 equal(report.success, false)`、`186 equal(readFile(path.join(occupied,文字列),文字列), 文字列)` ／ 183–186 ／ 委譲 test-support/run-character-lifecycle.js:66,126–131,133,165,167–171,177,180,186–187,195 | 1 合格 |
| `189:1` a failure while another group prepares prevents its later start | `secondReady.resolve@198`、`writeFile@205`、`runCharacterLifecycle@210` 補助 `runCharacterLifecycle@test-support/run-character-lifecycle.js:164`、`ownedInputRoot@test-support/character-powershell-fixture.js:15` 接点 ファイルI/O 条件・反復 198,214 | `222 deepEqual(starts, [文字列])`、`225 match(report.jobs[1].error, 正規表現)` ／ 222–225 ／ 委譲 test-support/run-character-lifecycle.js:66,126–131,133,165,167–171,177,180,186–187,195 | 1 合格 |
| `235:3` lifecycle ownership at launch intent handles [name] and preserves cleanup boundaries | `createCleanupScope@244`、`t.mock.method@250`、`readFile@251` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`runCharacterLifecycle@test-support/run-character-lifecycle.js:164` 接点 ファイルI/O 外側反復 229 条件・反復 251,253,272,286,300,306,313 | `294 equal(launchReplacements, attempts)`、`300 rejects(access(dir), {code})`、`313 rejects(access(dir), {code})` ／ 294–305,307,309,312–313 ／ 委譲 test-support/run-character-lifecycle.js:66,126–131,133,165,167–171,177,180,186–187,195 | 4 合格 866352aa7564, 51b13e0e8fb9, 13bd75a9cf1d, 5370a34c7529 |
| `322:3` parallel lifecycle jobs [scenario] | `createCleanupScope@327`、`writeFile@352`、`writeFile@359` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`runCharacterLifecycle@test-support/run-character-lifecycle.js:164` 接点 ファイルI/O 外側反復 319 条件・反復 337,355–356,358,369,380–381,387 | `375 equal(report.success, false)`、`380 rejects(access(directory), {code})`、`394 equal(readFile(path.join(first.runRoot,文字列),文字列), retain)` ／ 375–380,382–387,389–394 ／ 委譲 test-support/run-character-lifecycle.js:66,126–131,133,165,167–171,177,180,186–187,195 | 2 合格 0b6e59a05990, 60cff705f6a6 |
| `401:1` a linked run root is refused without following or removing its target | `writeFile@406`、`runCharacterLifecycle@410`、`writeFile@415` 補助 `runCharacterLifecycle@test-support/run-character-lifecycle.js:164`、`ownedInputRoot@test-support/character-powershell-fixture.js:15` 接点 ファイルI/O | `421 equal(report.jobs[0].started, false)`、`423 equal(readFile(path.join(target,文字列),文字列), protected)` ／ 421–423 ／ 委譲 test-support/run-character-lifecycle.js:66,126–131,133,165,167–171,177,180,186–187,195 | 1 合格 |

#### character-management-batch.test.js

[基準版の試験](../../ゲーム本体/node-server/test/character-management-batch.test.js)。直接import `../scripts/inspect-character-settings-impact.js`、`../src/bootstrap/character-operation-guard.js`、`../src/bootstrap/cli.js`、`../src/bootstrap/config-loader.js`、`../src/bootstrap/paths.js`、`../src/character-management/main.js`、`../src/character-management/session.js`、`../src/domain/adventure-settings.js`、`../src/domain/characters.js`、`../src/domain/chat-customization-settings.js`、`../src/domain/settings.js`、`../src/main.js`、`../test-support/character-optional-expressions-fixture.js`、`../test-support/character-powershell-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `adventure-settings.js`、`chat-customization-settings.js`。VMで配信スクリプトまたは抜き出した関数を評価。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `33:1` a rejected cleanup scope leaves no character manager fixture directory | 登録引数 33–69 | 子の登録先・拒否・清掃後ENOENTを42–59行で判定。65行のexecFileが非0を親へ返す | 1 合格 |
| `273:1` management completion accepts work beyond 300 polls and completion during the old final delay |  条件・反復 274 | 下位ケースの成否を集約 274 | 1 合格 |
| `274:53` String(completedAt) |  接点 ファイルI/O・VM 外側反復 274 | `277 equal(job, clock.terminal)`、`283 deepEqual(clock.deadlines, [90000])` ／ 277–283 ／ 委譲 test/character-management-batch.test.js:249,257–258,260 | 2 合格 3ebb904517b0, 93af428f574e |
| `287:1` management completion returns every terminal job immediately with its original result |  条件・反復 288 | 下位ケースの成否を集約 288 | 1 合格 |
| `288:78` status |  接点 ファイルI/O・VM 外側反復 288 | `290 equal(clock.finish(文字列), clock.terminal)`、`294 deepEqual(clock.deadlines, [90000])` ／ 290–294 ／ 委譲 test/character-management-batch.test.js:249,257–258,260 | 4 合格 b4267ce93cbb, 5d28a90f4498, eb00bf0aba49, aaa8d3c8d74a |
| `298:1` management completion expires once for stalled work and repeating phases |  条件・反復 299 | 下位ケースの成否を集約 299 | 1 合格 |
| `299:51` String(repeatPhases) |  接点 ファイルI/O・VM 外側反復 299 | `301 rejects(clock.finish(文字列), 関数)`、`306 equal(….context.state.register.job.status, running)` ／ 301–306 ／ 委譲 test/character-management-batch.test.js:249,257–258,260 | 2 合格 fcbcf165908d, b5bea41b6c62 |
| `310:1` management completion preserves request defaults and propagates HTTP and JSON errors | `requests.push@319`、`batchRequest@327`、`requests.at@337` 接点 ファイルI/O・VM 条件・反復 331,340 | `318 equal(milliseconds, 90000)`、`335 rejects(finish(文字列), {name})`、`343 equal(options.headers.Origin, management.origin)` ／ 318,320,323–325,328–330,335–338,341–343 | 1 合格 |
| `347:1` management completion aborts stalled HTTP headers and response bodies |  条件・反復 348,357,367,403 | 下位ケースの成否を集約 348 | 1 合格 |
| `348:51` stopAt | `createServer@351`、`response.writeHead@358`、`response.write@359` 接点 HTTP呼出・待受・ファイルI/O・VM 外側反復 348 条件・反復 357,367,403 | `353 equal(request.url, 文字列)`、`391 rejects(Promise.race([finish(文字列),monitored]), 関数)`、`408 equal(sockets.size, 0)` ／ 353–355,376–377,382,391–393,396–399,407–408 | 2 合格 378f37b1fb33, 230d8358dc8e |
| `412:1` browser form preserves multi-line responses and publishes explicit response edits in order | `fixture@413`、`f.installed@415`、`writeFile@421` 補助 `fixture@71`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・VM・子プロセス 条件・反復 421,440 | `440 deepEqual(read(file), expected)`、`450 equal(added.focused, true)` ／ 440,450 ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182 | 1 合格 |
| `458:1` browser import sends explicit mixed operations and protects a removed portrait used by a save | `fixture@459`、`f.post@471`、`renderImports@480` 補助 `fixture@71`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・VM・子プロセス | `483 equal(select.selectedOptions.length, 3)`、`555 rejects(readFile(path.join(f.publicAssets(id),文字列)), {code})`、`556 equal(…(…).characters.at(-1).id, 文字列)` ／ 483–484,486–488,507–508,519,521–522,524–530,537–538,540,543,547,551,554–556 ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182 | 1 合格 |
| `559:1` portrait filenames match both expression IDs and labels while duplicate and unknown names stay available |  接点 ファイルI/O・VM | `564 deepEqual(assigned, [[文字列,files[0]],[文字列,files[1]]])`、`566 deepEqual(structuredClone(portraitAssignments(files,expressions)), [[文字列,files[0]]])` ／ 564–566 | 1 合格 |
| `569:1` leaving a management result refreshes choices and retains the other list's draft | `render@596`、`render@597`、`renderBatchResult@605` 接点 ファイルI/O・VM 条件・反復 571,599 | `586 equal(context.batchCatalog, choices)`、`609 equal(renders, 1)` ／ 586–589,593,596–597,600,606,609 | 1 合格 |
| `671:1` prepared portrait rename validates, applies and restores changes through management HTTP | `fixture@675`、`readFile@684`、`readdir@687` 補助 `fixture@71`、`managementRequest@659` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 676,678,687,693,697,711,753,755,779,785,805,830 | `709 deepEqual(readdir(…(…)).sort(), [文字列,文字列,文字列,…].sort())`、`835 rejects(readFile(secondRaw), {code})`、`856 equal(f.post(文字列,{operation,source}).code, portrait_rename_recovery)` ／ 709–712,716,720–721,727,729,735,738,744–745,750,760,765–766,770,774,778,780,782–789,794–795,803,809–812,814–816,834–838,840–843,850–851,854–856 ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182,667 | 1 合格 |
| `859:1` three full portrait sets reach one formal transaction and a 64-slot partial confirmation | `fixture@860`、`inputs.entries@876`、`input.pngs.set@884` 補助 `fixture@71`、`managementRequest@659` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 876,879–880,889,896–898,901,906,914,928 | `863 equal(rows, 10)`、`929 deepEqual(readFile(path.join(….installed(….id),文字列)), bytes)` ／ 863–867,869,893–894,899,901,908–911,922,925–926,929 ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182,667。一括64枠の内容は候補1 | 1 合格 |
| `950:1` date portrait preview sorts candidates, supports keyboard controls and preserves the editor on cancel | `posts.push@962`、`openPortraitEditor@969`、`form.oninput@973` 補助 `openPortraitEditor@941` 接点 ファイルI/O・VM 条件・反復 962–964,999,1006 | `965 match(route, 正規表現)`、`1031 equal(b.objectUrls.size, 0)` ／ 965,986–992,995–997,1002–1004,1009–1010,1013–1018,1026–1027,1029,1031 ／ 委譲 test/character-management-batch.test.js:946 | 1 合格 |
| `1057:1` an outfit change during a rejected single upload leaves the picker and date upload on the same outfit | `fixture@1058`、`f.post@1060`、`dateUploadBrowser@1067` 補助 `fixture@71`、`dateUploadBrowser@1047` 接点 ファイルI/O・HTTP呼出・待受・VM・子プロセス 条件・反復 1069,1079 | `1071 equal(response.status, sent.length===1?分岐)`、`1115 deepEqual(protectedSignature(f.root), before)` ／ 1071,1080–1081,1086,1089–1090,1096,1101–1102,1106–1107,1109,1113,1115 ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182,946,1050,1052 | 1 合格 |
| `1118:1` six date-assigned portraits follow the real upload, Apply and demo asset paths | `fixture@1119`、`f.post@1122`、`f.installed@1125` 補助 `fixture@71`、`dateUploadBrowser@1047` 接点 ファイルI/O・HTTP呼出・待受・VM・子プロセス 条件・反復 1135,1146,1169–1170,1173,1182,1184,1186 | `1141 equal(uploads.length, 0)`、`1189 deepEqual(Buffer.from(response.arrayBuffer()), ordered[index].png)` ／ 1141,1147–1148,1150,1153–1155,1157–1158,1160–1161,1166,1168,1170,1172–1173,1188–1189 ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182,946,1050,1052 | 1 合格 |
| `1197:1` date portrait uploads stop on PNG rejection, lost response and a competing revision | `fixture@1198` 補助 `fixture@71`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 1201,1210,1216,1221–1222,1231,1242 | `124 equal(response.status, 200)`、`182 deepEqual(repeated.job, outcome)` ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182 | 1 合格 |
| `1202:11` mode | `f.post@1204`、`dateUploadBrowser@1207`、`f.batchRequest@1209` 補助 `dateUploadBrowser@1047` 接点 ファイルI/O・VM 外側反復 1201 条件・反復 1210,1216,1221–1222,1231,1242 | `1211 equal(response.status, 200)`、`1256 deepEqual(protectedSignature(f.root), before)` ／ 1211,1217,1221–1222,1235,1237–1241,1247,1250,1253–1256 ／ 委譲 test/character-management-batch.test.js:1050,1052 | 3 合格 fd793986cd6d, 5429c33c7cfa, fa9e1d22205a |
| `1261:1` browser waits for confirmation and retries an unacknowledged apply with the same token on explicit action | `postBodies.push@1277`、`.onclick@1282`、`start.onclick@1284` 接点 ファイルI/O・VM 条件・反復 1274–1277 | `1278 equal(String(route), 文字列)`、`1360 equal(b.store.has(文字列), false)` ／ 1278,1285–1286,1289–1291,1299–1300,1303–1304,1310–1313,1323–1326,1332,1334–1336,1348–1349,1351,1353–1355,1357–1360 | 1 合格 |
| `1363:1` a lost unregister request recovers when its confirmation changes on the same management server | `fixture@1364`、`f.post@1367` 補助 `fixture@71`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 1369,1381,1383,1389–1392,1412,1421 | `124 equal(response.status, 200)`、`182 deepEqual(repeated.job, outcome)` ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182 | 1 合格 |
| `1370:11` changed | `f.post@1372`、`f.post@1373`、`f.batchRequest@1397` 接点 ファイルI/O・VM 外側反復 1369 条件・反復 1381,1383,1389–1392,1412,1421 | `1385 deepEqual(JSON.parse(options.body), {…,confirmRemoved})`、`1444 deepEqual(protectedSignature(f.root), before)` ／ 1385,1395,1407–1410,1418,1427–1431,1433–1434,1437,1441–1444 | 2 合格 2b214ddf3326, e23bd0883746 |
| `1449:1` a late accepted unregister remains available by token after a new confirmation hides its result | `fixture@1450`、`f.post@1454`、`f.post@1455` 補助 `fixture@71`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・VM・子プロセス 条件・反復 1466–1467,1469,1471,1474,1488,1524 | `1471 equal(response.status, 409)`、`1525 deepEqual(….trim().split(正規表現), [文字列,文字列])` ／ 1471,1479,1484,1492,1495–1497,1503–1509,1511–1513,1516–1517,1520,1522–1525 ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182 | 1 合格 |
| `1529:1` a follow-up token lookup cannot reopen a closed management screen | `b.store.set@1545`、`.onclick@1546`、`b.timers.delete@1548` 接点 ファイルI/O・VM 条件・反復 1537–1538,1541–1542 | `1539 equal(route, lookup)`、`1561 equal(methods.filter(関数).length, 1)` ／ 1539,1551,1557–1561 | 1 合格 |
| `1564:1` an unknown batch offers the current running job without offering to retry the old token | `b.store.set@1578`、`.onclick@1579`、`b.timers.delete@1585` 接点 ファイルI/O・VM 条件・反復 1573,1575 | `1574 equal(String(route), lookup)`、`1594 equal(routes.some(関数), false)` ／ 1574,1580–1581,1583,1590–1594 | 1 合格 |
| `1597:1` reloading an accepted management job skips choices and a delayed poll cannot reopen the closed screen | `b.store.set@1610`、`.onclick@1611`、`b.timers.delete@1617` 接点 ファイルI/O・VM 条件・反復 1605 | `1606 match(String(route), 正規表現)`、`1629 equal(routes.length, 3)` ／ 1606,1612–1615,1623,1626–1629 | 1 合格 |
| `1632:1` management combines an imported Add, a portrait delta and replacement of the default in one transaction | `fixture@1633`、`readFile@1636`、`readFile@1637` 補助 `fixture@71`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 1648,1659,1696 | `1650 deepEqual(result.register.confirmation.finalOrder, [partial,other,文字列,…])`、`1699 rejects(readFile(path.join(f.installed(defaultId),文字列)), {code})`、`1700 equal(JSON.parse(readFile(…(…,…),文字列)).id, defaultId)` ／ 1650–1652,1661–1664,1666,1668–1670,1673–1676,1679–1684,1690–1691,1693–1695,1697,1699–1700 ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182 | 1 合格 |
| `1703:1` a form draft keeps its PNGs, rejects a changed import, and can confirm again | `fixture@1704`、`f.post@1706`、`f.upload@1710` 補助 `fixture@71`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 1709–1710 | `1716 match(invalidName.message, 正規表現)`、`1731 deepEqual(readFile(path.join(….publicAssets(文字列),文字列)), png)` ／ 1716–1717,1724–1726,1730–1731 ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182 | 1 合格 |
| `1734:1` an installed form draft cannot overwrite a later legacy update of the same person | `fixture@1735`、`f.installed@1739`、`readFile@1740` 補助 `fixture@71`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・子プロセス | `1745 equal(result.code, 0)`、`1778 equal(….characters.find(関数).name, 文字列)` ／ 1745–1746,1754–1755,1766–1768,1776–1778 ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182 | 1 合格 |
| `1781:1` multiple unregister protects the final roster and preserves extra public files across reinstall | `fixture@1782`、`writeFile@1785`、`f.publicAssets@1785` 補助 `fixture@71`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 1804 | `1788 match(f.post(文字列,{}).message, 正規表現)`、`1834 rejects(readFile(path.join(f.publicAssets(first),extra)), {code})`、`1839 deepEqual(JSON.parse(readFile(oldDemo,文字列)), JSON.parse(readFile(….join(…(…),文字列),文字列)))` ／ 1788–1789,1792–1794,1801,1805,1809,1814–1816,1821–1823,1829–1830,1833–1835,1837–1839 ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182 | 1 合格 |
| `1842:1` legacy registration checks the PNG signature through the existing image decoder | `fixture@1843`、`readFile@1846`、`writeFile@1849` 補助 `fixture@71`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・子プロセス | `1851 notEqual(check.code, 0)`、`1855 equal(f.runLegacy(id,文字列).code, 0)` ／ 1851–1853,1855 ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182 | 1 合格 |
| `1858:1` a failed final check restores every unregister target and both shared files | `fixture@1859`、`f.post@1863`、`f.post@1864` 補助 `fixture@71`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 1867,1881 | `1869 equal(pending.status, running)`、`1881 rejects(lstat(f.retired(id)), {code})`、`1882 equal(readdir(….root).some(関数), false)` ／ 1869–1871,1874–1879,1881–1882 ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182 | 1 合格 |
| `1887:1` settings comparison uses existing availability, reports recovery sources and leaves both catalogs unchanged | `fixture@1888`、`createProjectPaths@1889`、`readStartupConfiguration@1890` 補助 `fixture@71`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 製品関数を直接呼出・ファイルI/O・HTTP呼出・待受・VM・子プロセス | `1911 equal(result.ok, true)`、`1943 equal(confirmationItems({…,settings}).blocked.length, 1)` ／ 1911,1913–1916,1926,1928–1930,1932–1937,1940–1943 ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182 | 1 合格 |
| `1946:1` an unchanged portrait job ends after rechecking and skips both standard checks | `fixture@1947`、`f.post@1950`、`f.upload@1951` 補助 `fixture@71`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・子プロセス | `1955 equal(job.status, unchanged)`、`1959 rejects(readFile(path.join(f.root,文字列)), {code})` ／ 1955–1959 ／ 委譲 test/character-management-batch.test.js:124,135,146,157,160,163,176–177,180,182 | 1 合格 |
| `1962:1` management output delivers fixed phases as complete stdout lines and keeps diagnostics separate | `createManagementOutputReader@1965`、`reader.write@1966`、`reader.write@1968` | `1967 deepEqual(phases, [])`、`1978 doesNotMatch(diagnostics, 正規表現)` ／ 1967,1969,1971,1975–1978 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `get@121` | `124 equal(response.status, 200)` | 124 |
| `post@128` | `135 equal(response.status, expected)` | 135 |
| `upload@139` | `146 equal(response.status, 200)` | 146 |
| `waitForCheck@149` | `157 ok(reached.isFile(), 文字列+name)`、`163 fail(文字列+name)` | 157,160,163 |
| `apply@174` | `176 equal(confirmation.save.ok, true)`、`182 deepEqual(repeated.job, outcome)` | 176–177,180,182 |
| `timeout@247` | `249 deepEqual(deadlines, [90000])` | 249 |
| `get@256` | `257 equal(route, 文字列)`、`260 ok(requests.length<1000, 文字列)` | 257–258,260 |
| `managementRequest@659` | `667 equal(response.status, expected)` | 667 |
| `openPortraitEditor@941` | `946 ok(input, b.get(文字列).textContent)` | 946 |
| `dateUploadBrowser@1047` | `1050 match(route, 正規表現)`、`1052 equal(options.method, undefined)` | 1050,1052 |

#### character-management.test.js

[基準版の試験](../../ゲーム本体/node-server/test/character-management.test.js)。直接import `../src/bootstrap/character-operation-guard.js`、`../src/character-management/main.js`、`../src/main.js`、`../test-support/character-optional-expressions-fixture.js`、`../test-support/character-powershell-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `casino-portrait.js`。VMで配信スクリプトまたは抜き出した関数を評価。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `66:1` management keeps a draft while the game owns the guard and publishes only the confirmed portrait once | `fixture@67`、`readFile@69`、`readFile@70` 補助 `fixture@19`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 72 | `73 equal(f.request(文字列).status, 200)`、`112 equal(JSON.parse(readFile(….config,文字列)).version, version+1)` ／ 73–75,84,86–87,91–93,100–105,107,109,111–112 ／ 委譲 test/character-management.test.js:51,61 | 1 合格 |
| `115:1` stale tabs cannot modify a newer draft and an Apply retry remains bound to its original transaction | `fixture@116`、`f.post@119`、`f.post@120` 補助 `fixture@19`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 137 | `120 equal(f.post(文字列,{id}).code, draft_changed)`、`156 deepEqual(protectedSignature(f.root), before)` ／ 120,124,129,133–134,146–148,150–151,155–156 ／ 委譲 test/character-management.test.js:51,61 | 1 合格 |
| `159:1` an identical normal PNG preserves the crop and version while another changed slot can be applied | `fixture@160`、`readFile@163`、`readFile@164` 補助 `fixture@19`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・子プロセス | `173 equal(imported.draft.slots[0].unchanged, true)`、`195 match(f.post(文字列,{}).message, 正規表現)` ／ 173,176–177,179–180,183–184,186,188–191,194–195 ／ 委譲 test/character-management.test.js:51,61 | 1 合格 |
| `198:1` management catalog accepts UTF-8 JSON with or without a BOM and rejects invalid settings | `fixture@199`、`f.request@200`、`readFile@203` 補助 `fixture@19`、`readPowerShellPersonalitySnapshot@test-support/character-powershell-fixture.js:205` 接点 ファイルI/O・HTTP呼出・待受・製品関数を直接呼出・子プロセス 条件・反復 202,211 | `201 equal(catalog.characters[0].id, f.id)`、`214 deepEqual(readPowerShellPersonalitySnapshot(f.root), snapshot)` ／ 201,205,207,214 ／ 委譲 test/character-management.test.js:51,61 | 1 合格 |
| `218:1` dragging the management crop submits integer coordinates and samples the same pixels as the game renderer | `readFile@219`、`readFile@220`、`submitted.push@240` 接点 ファイルI/O・VM 条件・反復 272 | `259 deepEqual(submitted[0], {action,crop})`、`280 equal(submitted[1].crop.size, 75)` ／ 259,269,271,273–274,280 | 1 合格 |
| `283:1` management refuses stale confirmation and rolls back a failed completion check | `fixture@284`、`f.post@285`、`f.post@286` 補助 `fixture@19`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・子プロセス | `292 equal(stale.job.status, failed)`、`303 equal(f.post(文字列).draft, undefined)` ／ 292–293,300–303 ／ 委譲 test/character-management.test.js:51,61 | 1 合格 |
| `306:1` partial portrait rollback failure blocks both the game and subsequent Apply | `fixture@307`、`writeFile@309`、`f.post@310` 補助 `fixture@19`、`runPowerShellFixtureMain@test-support/character-powershell-fixture.js:168` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 314,321 | `318 equal(result.job.status, failed)`、`326 rejects(runPowerShellFixtureMain(f.root,[文字列,文字列,文字列,…]), {code})`、`332 equal(stdout.trim(), 文字列)` ／ 318–319,324–326,332 ／ 委譲 test/character-management.test.js:51,61 | 1 合格 |
| `335:1` normal portrait updates its existing face and thumbnail, and optional outfits require normal first | `fixture@336`、`readFile@338`、`readFile@339` 補助 `fixture@19`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 374 | `355 equal(state.draft.confirmation.thumbnail, true)`、`375 deepEqual(readFile(path.join(f.root,文字列)), f.png)` ／ 355–356,359,362,368–373,375 ／ 委譲 test/character-management.test.js:51,61 | 1 合格 |
| `379:1` a one-PNG update runs both checks once, preserves unedited files, and serves the new PNG after restart | `fixture@380`、`writeFile@383`、`partial.post@387` 補助 `fixture@19`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 条件・反復 382,404,406 | `391 equal(….finish().job.status, applied)`、`411 deepEqual(Buffer.from(published.arrayBuffer()), partial.png)` ／ 391–392,394–395,410–411 ／ 委譲 test/character-management.test.js:51,61 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `post@46` | `51 equal(response.status, status)` | 51 |
| `finish@55` | `61 fail(文字列)` | 61 |

#### character-optional-expressions-runtime.test.js

[基準版の試験](../../ゲーム本体/node-server/test/character-optional-expressions-runtime.test.js)。直接import `../src/api/game-api.js`、`../src/bootstrap/cli.js`、`../src/domain/adventure-settings.js`、`../src/domain/assets.js`、`../src/domain/chat-customization-settings.js`、`../src/domain/scene-image-request.js`、`../src/http/server.js`、`../test-support/browser-situation-fixture.js`、`../test-support/character-manager-test-worker.js`、`../test-support/character-optional-expressions-fixture.js`、`../test-support/character-powershell-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`、`../test-support/run-character-powershell-acceptance.js`、`../test-support/scenario-concurrency.js`、`../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `adventure-settings.js`、`chat-customization-settings.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `90:1` mixed batch reaches bootstrap, HTTP images and a two-person v27 save | `createCleanupScope@91`、`managerFixture@92`、`fixture.characters.map@93` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受・VM・子プロセス 条件・反復 112,155,160 | `99 equal(initialResponse.status, 200)`、`181 deepEqual(readFile(unrelatedSave), unrelatedBytes)` ／ 99,102,133–134,136–139,145–146,150,152,154,157,159,162–163,167,173–174,176,178,180–181 | 展開先 672 の c80b2bdc8b42、合格 |
| `184:1` real Check/Apply discovers 4, mixed and 32 images; rejects invalid inputs and preserves cancellation | `createCleanupScope@185`、`managerFixture@186`、`fixture.characters.map@187` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・子プロセス 条件・反復 201,207,217–221,228,235,241–242 | `203 equal(check.code, 0)`、`249 deepEqual([selectedThumb.width,selectedThumb.height], [6,10])` ／ 203–205,223–225,232–234,237,240,243,247,249 | 展開先 672 の 228653bd08d2、合格 |
| `252:1` manager output reaches real bootstrap, app choices, demo HTTP, image references, v27 saves and additive Update | `createCleanupScope@253`、`managerFixture@254`、`fixture.characters.map@255` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・VM・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受・子プロセス 条件・反復 267–268,293,296,301–302,309,318,327,362,373,376,387 | `257 equal(run(ids[0],文字列).code, 0)`、`386 deepEqual(protectedSignature(root), before)` ／ 257,259,263,265–266,270–271,285–286,288,290–291,298–301,307–309,311,313,315–317,323–324,330,332,334,342–343,346–349,355–358,368–372,382–386 | 展開先 672 の 2f2e48f90adf、合格 |
| `408:1` registered subsets constrain every real Grok HTTP schema and reject or normalize unregistered responses | `createCleanupScope@409`、`managerFixture@410`、`fixture.characters.map@411` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出・HTTP呼出・待受・子プロセス 条件・反復 420,426,431,436,448,450,455,462,467–468,475–476,479,482 | `415 equal(applied.code, 0)`、`486 equal(schemas.length, 10)` ／ 415,422,461,465–469,472–477,480–482,486 | 展開先 672 の ea90b43706f6、合格 |
| `489:1` same-ID update protects unused character availability in primary and backup | `createCleanupScope@490`、`managerFixture@491`、`fixture.characters.map@492` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出・HTTP呼出・待受・VM・子プロセス 条件・反復 511,522 | `494 equal(run(second,文字列).code, 0)`、`539 deepEqual(loaded.body.save.assetRestrictions.disabledPortraits, safeSave.assetRestrictions.disabledPortraits)` ／ 494,497,501–504,516–518,530–531,535,538–539 | 展開先 672 の 1cc3cb25c08e、合格 |
| `542:1` story snapshot restrictions do not block a loadable same-ID update | `createCleanupScope@543`、`managerFixture@544`、`fixture.characters.map@545` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出・HTTP呼出・待受・VM・子プロセス 条件・反復 559 | `547 equal(run(second,文字列).code, 0)`、`591 deepEqual(after.body.save.assetRestrictions, before.body.save.assetRestrictions)` ／ 547,550,576,578–580,585–586,589–591 | 展開先 672 の cc6be8f7562f、合格 |
| `594:1` public assets contain only verified portraits and generated thumbnail | `createCleanupScope@595`、`managerFixture@596`、`writeFile@599` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出・HTTP呼出・待受・子プロセス 条件・反復 599,604,613 | `602 equal(applied.code, 0)`、`607 rejects(readFile(path.join(root,文字列)), {code})`、`618 ok(….metadata().width>0)` ／ 602,605–608,610,614–615,618 | 展開先 672 の 91e3add0cd17、合格 |
| `621:1` Check and Apply reject invalid demo arrays before changes | `createCleanupScope@622`、`managerFixture@623`、`fixture.characters.map@625` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・子プロセス 条件・反復 638,641,648,653,664 | `630 equal(result.pid, worker.pid)`、`667 equal(requestIds.size, 26)` ／ 630–631,643–645,655–657,662–663,665,667 | 展開先 672 の f222a1e66f6c、合格 |
| `671:1` character management scenarios |  条件・反復 672 | 下位ケースの成否を集約 672 | 1 合格 |
| `672:33` SpreadElement |  外側反復 672 | 同じファイルのscenarioに登録された本体を実行 | 8 合格 c80b2bdc8b42, 228653bd08d2, 2f2e48f90adf, ea90b43706f6, 1cc3cb25c08e, cc6be8f7562f, 91e3add0cd17, f222a1e66f6c |

#### character-optional-expressions.test.js

[基準版の試験](../../ゲーム本体/node-server/test/character-optional-expressions.test.js)。直接import `../test-support/character-manager-test-worker.js`、`../test-support/character-optional-expressions-fixture.js`、`../test-support/character-powershell-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`、`../test-support/run-character-powershell-acceptance.js`、`../test-support/scenario-concurrency.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `19:1` canonical disabled package is re-registered or restored through the real single-item entry |  条件・反復 20,44,65,77,88,90 | 下位ケースの成否を集約 21 | 展開先 866 の b1e043b7614f、合格 |
| `21:11` scenario | `createCleanupScope@22`、`managerFixture@23`、`writeJson@32` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・子プロセス 外側反復 20 条件・反復 44,65,77,88,90 | `63 deepEqual(lines, scenario===文字列?分岐)`、`68 rejects(readFile(path.join(source,文字列)), {code})`、`108 deepEqual(protectedSignature(root), before)` ／ 63,66–68,70–74,76,78–82,98–100,102,104–105,107–108 | 4 合格 aee408847d35, 1134bae33afb, 8339c142bbaa, 4d55af4c0c53 |
| `151:1` Apply accepts its own installed canonical input without replacing it | `createCleanupScope@152`、`managerFixture@153`、`writeFile@158` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・子プロセス | `163 equal(result.code, 0)`、`164 deepEqual(treeSignature(installed), before)` ／ 163–164 | 展開先 866 の 092f735646e2、合格 |
| `167:1` Apply rejects inputs containing either shared configuration without changing them |  条件・反復 168,175 | 下位ケースの成否を集約 169 | 展開先 866 の 24446a99dfd3、合格 |
| `169:11` relative | `createCleanupScope@170`、`managerFixture@171`、`writeFile@176` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・子プロセス 外側反復 168 条件・反復 175 | `186 notEqual(result.code, 0)`、`191 rejects(readFile(path.join(root,文字列)), {code})` ／ 186–191 | 2 合格 a8a9251b029d, b79606fb3afe |
| `216:1` batch update validates all outputs once and rolls every character back on failure | `createCleanupScope@217`、`managerFixture@218`、`fixture.characters.map@219` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・子プロセス 条件・反復 222 | `243 notEqual(failed.code, 0)`、`257 deepEqual(lines, [ids.join(文字列),文字列,ids.join(文字列),…])` ／ 243–245,247,252,254–255,257 | 展開先 866 の 2e59ac79040b、合格 |
| `260:1` ten normal-only updates finish before each one-time final check | `createCleanupScope@261`、`managerFixture@262`、`fixture.characters.map@263` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・子プロセス 条件・反復 266,271 | `286 equal(applied.code, 0)`、`288 deepEqual(lines, [文字列,文字列])` ／ 286,288 | 展開先 866 の 6b3277050672、合格 |
| `291:1` batch failures restore earlier characters and report a retained recovery directory | `createCleanupScope@292`、`managerFixture@293`、`fixture.characters.map@294` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・子プロセス 条件・反復 297,320,331 | `326 notEqual(result.code, 0)`、`358 deepEqual(treeSignature(backup), originalAssets)` ／ 326–329,337–340,345–348,350,353–354,356–358 ／ 委譲 test/character-optional-expressions.test.js:134–135,137,147 | 展開先 866 の def08a5cee26、合格 |
| `361:1` rollback continues to an earlier person after a middle-person failure |  条件・反復 362,369,402 | 下位ケースの成否を集約 363 | 展開先 866 の b11b93260272、合格 |
| `363:11` scenario | `createCleanupScope@364`、`managerFixture@365`、`fixture.characters.map@366` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・子プロセス 外側反復 362 条件・反復 369,402 | `382 notDeepEqual(readFile(path.join(target,文字列)), readFile(path.join(root,文字列)))`、`404 rejects(readdir(backup), {code})`、`413 deepEqual(after, withoutFailedAssets(before))` ／ 382,396,398–400,403–404,406–407,409,413 ／ 委譲 test/character-optional-expressions.test.js:134–135,137,147 | 2 合格 7e5608ab6100, ffa63583dfa6 |
| `418:1` missing backup is reported and cleanup failure after commit keeps the new state |  条件・反復 419,426,434,448 | 下位ケースの成否を集約 420 | 展開先 866 の 0d97af560755、合格 |
| `420:11` scenario | `createCleanupScope@421`、`managerFixture@422`、`fixture.characters.map@423` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・子プロセス 外側反復 419 条件・反復 426,434,448 | `447 equal(retained.length, 1)`、`457 equal(json(….join(root,文字列)).version, JSON.parse(beforeConfig).version+1)` ／ 447,449–453,455–457 | 2 合格 833589b6b6bb, a308b2a5c17e |
| `463:1` batch Check and cancellation reject invalid later inputs without altering protected state | `createCleanupScope@464`、`managerFixture@465`、`fixture.characters.map@466` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・子プロセス 条件・反復 485 | `483 notEqual(empty.code, 0)`、`512 deepEqual(protectedSignature(root), before)` ／ 483–484,489–491,493–495,502–505,510–512 | 展開先 866 の 02e0191f3001、合格 |
| `515:1` Apply holds an instance mutex while Check remains available | `createCleanupScope@516`、`managerFixture@517`、`managerFixture@518` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・子プロセス 条件・反復 532,534,536 | `540 notEqual(rejected.code, 0)`、`551 match(result.stdout+result.stderr, 正規表現)` ／ 540–541,543,545,550–551 | 展開先 866 の 39cc8f60ae1f、合格 |
| `555:1` two replacements of the same original are rejected before confirmation | `createCleanupScope@556`、`managerFixture@557`、`fixture.characters.map@558` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・子プロセス 条件・反復 561 | `578 notEqual(result.code, 0)`、`581 deepEqual(protectedSignature(root), before)` ／ 578–581 | 展開先 866 の 1e0f906c49db、合格 |
| `584:1` real manager registers optional outfits with Add, Update and Replace, refusing invalid folders and rolling back failed output checks | `createCleanupScope@585`、`managerFixture@586`、`fixture.characters.map@587` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`managerFixture@test-support/character-optional-expressions-fixture.js:46` 接点 ファイルI/O・子プロセス 条件・反復 588,592,599–602,604,611–612,626,662,673 | `606 notEqual(rejected.code, 0)`、`675 deepEqual(readFile(path.join(root,文字列)), readFile(path.join(root,文字列)))` ／ 606–608,621–623,625,628–629,631–633,636–639,641–642,644,646,650,653–654,659–660,669,672,674–675 | 展開先 866 の 552d12f510a8、合格 |
| `698:1` character manager worker isolates runspaces, process state and output | `createCleanupScope@700`、`workerProbeFixture@701`、`readFile@726` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`workerProbeFixture@686` 接点 ファイルI/O・子プロセス 条件・反復 743,748 | `726 rejects(readFile(sentinel), {code})`、`752 deepEqual(readdir(operationTemp), [])` ／ 726,729–730,733–741,744–745,747,750–752 | 1 合格 |
| `756:1` character manager worker refuses linked roots and runners | `createCleanupScope@757`、`workerProbeFixture@758`、`readFile@778` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`workerProbeFixture@686` 接点 ファイルI/O・子プロセス 条件・反復 766,769 | `767 rejects(startCharacterManagerTestWorker(guard,{root,characterIds}), reason)`、`778 equal(readFile(sentinel,文字列), 文字列)` ／ 767,769,778 | 1 合格 |
| `781:1` character manager worker retains input on protocol failure, early exit or deadline |  条件・反復 783,834,837,843,846 | 下位ケースの成否を集約 807 | 1 合格 |
| `807:11` name | `createCleanupScope@810`、`workerProbeFixture@811`、`readFile@836` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`workerProbeFixture@686` 接点 ファイルI/O・子プロセス 外側反復 783 条件・反復 834,837,843,846 | `824 rejects(finish(), 関数)`、`859 rejects(worker.run(workerProbeId,文字列), 関数)` ／ 824,828–829,831–833,835–836,838,840,842,844,848–849,855,859 | 10 合格 a4c219da1de7, f91d0de5bce5, f94bdac26f0f, abc7a72c1cab, ca2c5ebd1b73, 2c402e3641e5, f27309cc2856, 6c463559a676, 4134b5c37930, 5cabec17b075 |
| `865:1` character management scenarios |  条件・反復 866 | 下位ケースの成否を集約 866 | 1 合格 |
| `866:33` SpreadElement |  外側反復 866 | 同じファイルのscenarioに登録された本体を実行 | 12 合格 b1e043b7614f, 092f735646e2, 24446a99dfd3, 2e59ac79040b, 6b3277050672, def08a5cee26, b11b93260272, 0d97af560755, 02e0191f3001, 39cc8f60ae1f, 1e0f906c49db, 552d12f510a8 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `assertNormalPortraitFixture@132` | `134 ok(definition, id)`、`147 deepEqual(actual.sort(), [SpreadElement].sort())` | 134–135,137,147 |

#### character-powershell-acceptance.test.js

[基準版の試験](../../ゲーム本体/node-server/test/character-powershell-acceptance.test.js)。直接import `../test-support/character-powershell-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/run-character-powershell-acceptance.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `94:1` common gate, two slots through cleanup, completion order and report identity | `output@107`、`setImmediate@108`、`readFile@121` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`runCharacterPowerShellAcceptance@test-support/run-character-powershell-acceptance.js:134` 接点 ファイルI/O 条件・反復 97–98,119,124 | `102 equal(events.filter(関数).length, 0)`、`120 rejects(access(root), {code})`、`127 equal(….stdout.match(正規表現)??[].length, 1)` ／ 102,105,109,112,117–118,120,122,124–127 ／ 委譲 test/character-powershell-acceptance.test.js:47,53,55–60,66,80,91 / test-support/run-character-powershell-acceptance.js:101–104,106,108–111,113–119,127–129,136,183,185 | 1 合格 |
| `131:1` common failures and missing output prevent generation |  条件・反復 137,145 | 下位ケースの成否を集約 137,144 | 1 合格 |
| `137:60` common rejection [index] | `output@141` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`runCharacterPowerShellAcceptance@test-support/run-character-powershell-acceptance.js:134` 接点 ファイルI/O 外側反復 137 | `139 rejects(promise)`、`141 doesNotMatch(output().stdout, 正規表現)` ／ 139–141 ／ 委譲 test/character-powershell-acceptance.test.js:47,53,55–60,66,80 / test-support/run-character-powershell-acceptance.js:101–104,106,108–111,113–119,127–129,136,183,185 | 9 合格 1ba1bb52efbc, a20fe2789513, 906c90a03626, 32c4620e702c, e3e50fb5183f, 1be4672bfc10, 30bed0aa1a1f, 978cf49b741b, 1d57cc2e0669 |
| `144:9` common cleanup failure |  補助 `createCleanupScope@test-support/isolated-resources.js:40`、`runCharacterPowerShellAcceptance@test-support/run-character-powershell-acceptance.js:134` 接点 ファイルI/O 条件・反復 145 | `146 rejects(promise, 正規表現)`、`147 deepEqual(events, [文字列])` ／ 146–147 ／ 委譲 test/character-powershell-acceptance.test.js:47,53,55–60,66,80 / test-support/run-character-powershell-acceptance.js:101–104,106,108–111,113–119,127–129,136,183,185 | 1 合格 |
| `152:1` partial failure waits for active job and stops further generation |  条件・反復 161,163 | 下位ケースの成否を集約 161 | 1 合格 |
| `161:60` partial rejection [index] | `output@167`、`output@174` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`runCharacterPowerShellAcceptance@test-support/run-character-powershell-acceptance.js:134` 接点 ファイルI/O 外側反復 161 条件・反復 163 | `168 equal(settled, false)`、`172 rejects(promise)`、`174 doesNotMatch(output().stdout, 正規表現)` ／ 168–169,172–174 ／ 委譲 test/character-powershell-acceptance.test.js:47,53,55–60,66,80,91 / test-support/run-character-powershell-acceptance.js:101–104,106,108–111,113–119,127–129,136,183,185 | 11 合格 646aca10c94a, 38b61055f43d, d2870ca53352, 81f819a727fb, 64390471861d, 4050f82a1a01, 917395a54afe, 9106cbfbfb33, c81d494cbf7c, fc917c56851b, 1c5cd7bafd97 |
| `179:1` failure while another input is generating prevents its PS start and cleans it | `output@185` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`runCharacterPowerShellAcceptance@test-support/run-character-powershell-acceptance.js:134` 接点 ファイルI/O 条件・反復 181 | `187 rejects(promise)`、`190 rejects(access(root), {code})` ／ 187–188,190 ／ 委譲 test/character-powershell-acceptance.test.js:47,53,55–60,66,80,91 / test-support/run-character-powershell-acceptance.js:101–104,106,108–111,113–119,127–129,136,183,185 | 1 合格 |
| `194:1` generation and child start exceptions stop and await the other job |  条件・反復 195,198–199 | 下位ケースの成否を集約 195 | 1 合格 |
| `195:53` type | `output@204`、`setImmediate@206` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`runCharacterPowerShellAcceptance@test-support/run-character-powershell-acceptance.js:134` 接点 ファイルI/O 外側反復 195 条件・反復 198–199 | `207 equal(settled, false)`、`210 rejects(promise)` ／ 207–208,210 ／ 委譲 test/character-powershell-acceptance.test.js:47,53,55–60,66,80,91 / test-support/run-character-powershell-acceptance.js:101–104,106,108–111,113–119,127–129,136,183,185 | 2 合格 e661f4c935e8, cced28c6dc3f |
| `215:1` four acquired populations still stop a prepared launch and await active children on failure | `output@229`、`output@240` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`runCharacterPowerShellAcceptance@test-support/run-character-powershell-acceptance.js:134` 接点 ファイルI/O 条件・反復 219,221–222 | `235 equal(settled, false)`、`237 rejects(promise)`、`240 doesNotMatch(output().stdout, 正規表現)` ／ 235,237–240 ／ 委譲 test/character-powershell-acceptance.test.js:47,53,55–60,66,80,91 / test-support/run-character-powershell-acceptance.js:101–104,106,108–111,113–119,127–129,136,183,185 | 1 合格 |
| `244:1` unconfirmed cleanup retains only that job; nonzero confirmed job is removed |  条件・反復 245,248,250,259 | 下位ケースの成否を集約 245 | 1 合格 |
| `245:70` failure | `output@253`、`output@261` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`runCharacterPowerShellAcceptance@test-support/run-character-powershell-acceptance.js:134` 接点 ファイルI/O 外側反復 245 条件・反復 248,250,259 | `254 ok(!events.includes(文字列))`、`256 rejects(promise)`、`261 doesNotMatch(output().stdout, 正規表現)` ／ 254,256,258–259,261 ／ 委譲 test/character-powershell-acceptance.test.js:47,53,55–60,66,80,91 / test-support/run-character-powershell-acceptance.js:101–104,106,108–111,113–119,127–129,136,183,185 | 3 合格 c78a686d7cf5, a294469efce3, 611496f412ca |
| `267:1` common cleanup gate delays all population generation |  補助 `createCleanupScope@test-support/isolated-resources.js:40`、`runCharacterPowerShellAcceptance@test-support/run-character-powershell-acceptance.js:134` 接点 ファイルI/O 条件・反復 269 | `272 deepEqual(events, [文字列])` ／ 272 ／ 委譲 test/character-powershell-acceptance.test.js:47,53,55–60,66,80 / test-support/run-character-powershell-acceptance.js:101–104,106,108–111,113–119,127–129,136,183,185 | 1 合格 |
| `278:1` diagnostic write failure preserves original failure and waits for the other job | `output@283`、`output@286`、`setImmediate@288` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`runCharacterPowerShellAcceptance@test-support/run-character-powershell-acceptance.js:134` 接点 ファイルI/O 条件・反復 280 | `289 equal(settled, false)`、`292 rejects(promise, 関数)`、`299 rejects(access(path.join(logRoot,文字列)), {code})` ／ 289–290,292–296,299 ／ 委譲 test/character-powershell-acceptance.test.js:47,53,55–60,66,80,91 / test-support/run-character-powershell-acceptance.js:101–104,106,108–111,113–119,127–129,136,183,185 | 1 合格 |
| `303:1` invalid dependency overrides reject before real fallback or fixture creation | `runCharacterPowerShellAcceptance@305` 補助 `runCharacterPowerShellAcceptance@test-support/run-character-powershell-acceptance.js:134`、`ownedInputRoot@test-support/character-powershell-fixture.js:15` 接点 ファイルI/O 条件・反復 304 | `305 rejects(runCharacterPowerShellAcceptance(overrides))` ／ 305 ／ 委譲 test-support/run-character-powershell-acceptance.js:101–104,106,108–111,113–119,127–129,136,183,185 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `createFixture@43` | `47 deepEqual(options, {count,prefix,masterEnabled})` | 47 |
| `runPowerShell@51` | `53 ok(count===null&#124;&#124;Number.isInteger(count))`、`66 ok(result, 文字列)` | 53,55–60,66 |
| `control@28` | `80 match(path.basename(logRoot), 正規表現)` | 80 |
| `until@86` | `91 fail(文字列)` | 91 |

#### character-powershell-fixture-cleanup.test.js

[基準版の試験](../../ゲーム本体/node-server/test/character-powershell-fixture-cleanup.test.js)。直接import `../test-support/character-powershell-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/run-character-powershell-acceptance.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `28:1` short-lived PowerShell children drain both output streams before waiting | `writeFile@40`、`writeFile@51`、`writeScript@54` 補助 `writeScript@20`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・子プロセス 条件・反復 50 | `100 equal(result.code, 0)`、`101 match(result.stdout, 正規表現)` ／ 100–101 | 1 合格 |
| `105:1` lifecycle bridge refuses missing support and invalid reports without deleting shared input |  条件・反復 106,118–119,126,128,197,206,214–216,219,222–223 | 下位ケースの成否を集約 110 | 1 合格 |
| `110:11` kind | `writeFile@123`、`readFile@127`、`writeFile@171` 補助 `writeScript@20`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・子プロセス 外側反復 106 条件・反復 118–119,126,128,197,206,214–216,219,222–223 | `132 deepEqual(Object.values(expected).map(関数), [1,5,1,…])`、`212 rejects(access(path.join(synthetic,文字列)), {code})`、`225 match(result.stdout, 正規表現)` ／ 132,195,198–201,204–205,210–212,214–215,217,220,222–225 | 11 合格 e281c8e77b89, 3b745da95802, 39b685755cb5, 388f4b7bf760, b862ce98ec11, 224cc2b86c5c, 0e60dfeb38ab, 5de69579d594, 2752385282ef, abd7513fdc10, 24e3a7a6d9b9 |
| `232:1` two real lifecycle child processes use independent temporary and storage paths | `writeFile@259`、`writeFile@260`、`writeFile@261` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`runOwnedPowerShell@test-support/run-character-powershell-acceptance.js:26` 接点 ファイルI/O・子プロセス 条件・反復 259,278 | `282 equal(result.code, 0)`、`290 rejects(access(path.join(runs,id)), {code})`、`295 deepEqual({…}, parentEnvironment)` ／ 282,284–285,287–290,292–295 | 1 合格 |
| `298:1` parent retains input on before/after stop and real cleanup failure, then recovers owned processes |  条件・反復 299,322,328,341–342,347,362–363 | 下位ケースの成否を集約 300 | 1 合格 |
| `300:11` kind | `createPowerShellCharacterFixture@303`、`writeScript@304`、`readFile@327` 補助 `createPowerShellCharacterFixture@test-support/character-powershell-fixture.js:25`、`writeScript@20` 接点 ファイルI/O・HTTP呼出・待受・子プロセス 外側反復 299 条件・反復 322,328,341–342,347,362–363 | `325 ok(performance.now()-started<30000, 文字列)`、`331 rejects(access(saved.RunRoot), {code})`、`384 rejects(access(root), {code})` ／ 325–326,329,331,333,335–338,344,346,348–349,351–352,354–355,380,382,384 | 4 合格 317b32c14369, b06493481529, e694872c7c73, 611496f412ca |

#### character-powershell-fixture.test.js

[基準版の試験](../../ゲーム本体/node-server/test/character-powershell-fixture.test.js)。直接import `../test-support/character-powershell-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/run-character-powershell-acceptance.js`。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `32:1` real saved-key launcher bootstraps only a physical synthetic game and repairs its default catalogs | `createLauncherBootstrapFixture@35`、`readdir@42`、`readFile@43` 補助 `createLauncherBootstrapFixture@test-support/character-powershell-fixture.js:82`、`writeScript@24` 接点 ファイルI/O・製品関数を直接呼出・子プロセス 条件・反復 37,42,45,50,53–54,80–83,90 | `36 equal(fixture.stores.length, 8)`、`109 deepEqual(readdir(path.join(launcherRoot,文字列)), [])` ／ 36–37,41,43,46,78–80,84,107–109 | 1 合格 |
| `112:1` launcher copy rejects existing destinations and never follows a destination junction | `writeFile@117`、`createLauncherBootstrapFixture@121`、`writeFile@124` 補助 `createLauncherBootstrapFixture@test-support/character-powershell-fixture.js:82`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・製品関数を直接呼出 条件・反復 132 | `121 rejects(createLauncherBootstrapFixture(collision,{beforeCopy}), 正規表現)`、`138 equal(readFile(sentinel,文字列), outside)` ／ 121,123,127,130,137–138 | 1 合格 |
| `141:1` launcher copy stops acquiring work on failure and waits for started files | `runLauncherCopyQueue@149`、`setImmediate@164`、`setImmediate@170` 補助 `runLauncherCopyQueue@test-support/character-powershell-fixture.js:61` 条件・反復 151,161 | `162 deepEqual(started, [1,2,3,…])`、`183 equal(result.error, failure)` ／ 162,165–167,171–172,179–180,182–183 | 1 合格 |
| `186:1` source-contract initialization leaves old, fresh and retained unrelated runs intact | `otherRuns.entries@192`、`writeFile@195`、`writeFile@196` 補助 `writeScript@24`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・子プロセス 条件・反復 190,192,196,218 | `216 equal(result.code, 0)`、`219 equal(readFile(path.join(shared,otherRuns[2]),文字列), 文字列)` ／ 216–219 | 1 合格 |
| `222:1` launcher generation refuses existing and linked roots before writing outside ownership | `writeFile@225`、`createLauncherBootstrapFixture@226`、`createLauncherBootstrapFixture@229` 補助 `createLauncherBootstrapFixture@test-support/character-powershell-fixture.js:82`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・製品関数を直接呼出 | `226 rejects(createLauncherBootstrapFixture(root), 正規表現)`、`231 rejects(access(path.join(root,文字列)), {code})` ／ 226,229–231 | 1 合格 |
| `234:1` PowerShell support imports without generating input or running acceptance | `readdir@236`、`readdir@240`、`ownedInputRoot@241` 補助 `ownedInputRoot@test-support/character-powershell-fixture.js:15`、`runOwnedPowerShell@test-support/run-character-powershell-acceptance.js:26` 接点 ファイルI/O・子プロセス | `238 equal(result.stdout, 文字列)`、`241 throws(関数, 正規表現)`、`251 match(security.stdout, 正規表現)` ／ 238–241,243–244,247–249,251 | 1 合格 |
| `254:1` one audit person runs real PS scene prefix with a separate three-person main and cleanup | `createPowerShellCharacterFixture@256`、`readdir@265`、`readFile@266` 補助 `createPowerShellCharacterFixture@test-support/character-powershell-fixture.js:25`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・子プロセス 条件・反復 265 | `259 equal(result.code, 0)`、`267 equal(JSON.parse(source).characters.length, 1)` ／ 259–263,265,267 | 1 合格 |
| `270:1` real PS identity rejects another input context before updates and owns all eight stores | `createPowerShellCharacterFixture@274`、`actualFixture.config.characters.map@275`、`readFile@281` 補助 `createPowerShellCharacterFixture@test-support/character-powershell-fixture.js:25`、`writeScript@24` 接点 ファイルI/O・子プロセス | `276 equal(new Set.size, 3)`、`317 match(result.stdout, 正規表現)` ／ 276–279,315–317 | 1 合格 |
| `320:1` bridge rejects corrupt ages, duplicate IDs, absent defaults and wrong profile membership | `createPowerShellCharacterFixture@324`、`readFile@326`、`writeFile@330` 補助 `createPowerShellCharacterFixture@test-support/character-powershell-fixture.js:25`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O 条件・反復 322,327–329,331 | `337 rejects(execute(process.execPath,[path.join(gameRoot,文字列),文字列,input,…]), 関数)` ／ 337 | 1 合格 |
| `341:1` generation and startup failures retain failure status while real PS finally stops and cleans | `createPowerShellCharacterFixture@343`、`writeScript@345` 補助 `createPowerShellCharacterFixture@test-support/character-powershell-fixture.js:25`、`writeScript@24` 接点 ファイルI/O・子プロセス 条件・反復 344 | `367 equal(result.code, 1)`、`370 match(result.stdout, 正規表現)` ／ 367–370 | 1 合格 |
| `375:1` character server guard distinguishes stopped, listening and unavailable without import side effects | `readFile@378`、`writeFile@379`、`writeFile@380` 補助 `writeScript@24`、`createCleanupScope@test-support/isolated-resources.js:40` 接点 ファイルI/O・子プロセス | `412 equal(result.code, 0)`、`413 match(result.stdout, 正規表現)` ／ 412–413 | 1 合格 |

#### character-profiles.test.js

[基準版の試験](../../ゲーム本体/node-server/test/character-profiles.test.js)。直接import `../src/domain/character-profiles.js`、`../src/domain/characters.js`。本文と配信物に共通するファイル名 `character-profiles.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `16:1` browser and server normalize the same profile values and sparse dictionaries | `browser.normalizeProfile@19`、`validateCharacterProfile@19`、`browser.normalizeProfiles@22` 接点 製品関数を直接呼出 条件・反復 17,24 | `19 deepEqual(plain(browser.normalizeProfile(profile,rules)), plain(validateCharacterProfile(profile,rules)))`、`26 throws(関数)`、`31 deepEqual(plain(validateCharacterProfiles({cc},rules)), {cc})` ／ 19,22–23,26–27,29–31 | 1 合格 |
| `35:1` empty fields have no profile heading or field key in quoted output | `renderCharacterProfile@36`、`renderCharacterProfile@37`、`renderCharacterProfile@40` | `36 equal(renderCharacterProfile(文字列,{}), 文字列)`、`42 doesNotMatch(experience, 正規表現)` ／ 36,38–39,41–42 | 1 合格 |
| `45:1` personality schema 2 accepts six fields and rejects the previous schema and history section | `validateCharacterPersonality@47`、`validateCharacterPersonality@48`、`validateCharacterPersonality@49` 接点 製品関数を直接呼出 | `47 equal(Object.keys(validateCharacterPersonality({schemaVersion,sections},personalityRules).sections).length, 6)`、`48 throws(関数)`、`49 throws(関数)` ／ 47–49 | 1 合格 |

#### character-runtime-fixture.test.js

[基準版の試験](../../ゲーム本体/node-server/test/character-runtime-fixture.test.js)。直接import `../src/api/game-api.js`、`../src/bootstrap/cli.js`、`../src/domain/assets.js`、`../src/domain/characters.js`、`../src/domain/chat-prompt.js`、`../src/domain/chat-validation.js`、`../src/domain/settings.js`、`../src/domain/visual-transitions.js`、`../src/http/server.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `57:1` generated rosters and normalized catalogs pass the real PowerShell visual contract while invalid inputs fail | `createCleanupScope@58`、`createCharacterRuntimeFixture@63`、`readFile@77` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 ファイルI/O・製品関数を直接呼出 条件・反復 61,73,80,87,92,103,146,151–152 | `88 deepEqual(validatePortraitOutfitCatalog(catalog), sourceCatalog)`、`100 throws(関数, undefined)`、`153 match(result.message, 正規表現)` ／ 88–89,100,145,148–151,153 ／ 委譲 test/character-runtime-fixture.test.js:53 | 1 合格 |
| `159:1` every generated image passes the real image inspector and invalid geometry or transparency is detected | `createCleanupScope@160`、`createCharacterRuntimeFixture@162`、`readFile@163` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 ファイルI/O 条件・反復 179,230,239–241 | `173 deepEqual(….files.filter(関数).sort(), [SpreadElement].sort())`、`241 ok(result.info.AspectRatio<1)` ／ 173,228–229,232–241 ／ 委譲 test/character-runtime-fixture.test.js:53 | 1 合格 |
| `286:3` fictional [count]-character input reaches bootstrap, prompts, HTTP chat and v27 save readback | `createCleanupScope@287`、`createCharacterRuntimeFixture@294`、`createFixtureCharacters@295` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 HTTP呼出・待受・製品関数を直接呼出・ファイルI/O・実ランタイム生成 外側反復 285 条件・反復 302,308,318,326,333 | `295 deepEqual(fixture.characters, createFixtureCharacters({count,characters}))`、`364 equal(rejected.json().code, chat_participants_invalid)` ／ 295,299–301,303–304,306–309,315,317,319–320,323–324,332–333,335,337–338,344,346,348,350,352,354–357,363–364 | 4 合格 050843172f91, bf085fbc7ee8, e863efce62d2, d1b5a38f045b |
| `368:1` real bootstrap rejects invalid age, personality schema and unknown profile membership | `createCleanupScope@375`、`createCharacterRuntimeFixture@377`、`readFile@381` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 ファイルI/O・実ランタイム生成・製品関数を直接呼出 条件・反復 369,385 | `386 rejects(runtime(scope,root), {code})` ／ 386 | 1 合格 |
| `390:1` fixture import performs no input generation or service startup | `readdir@391`、`readdir@396` 接点 ファイルI/O | `393 equal(result.stdout, imported)`、`396 deepEqual(….filter(関数).sort(), before.filter(関数))` ／ 393–394,396 | 1 合格 |
| `401:3` actual after cleanup preserves failure and removes owned input after [phase] failure | `createCleanupScope@402` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`verifyFixtureDirectory@test-support/isolated-resources.js:18` 接点 ファイルI/O 外側反復 400 | `424 rejects(execFileAsync(process.execPath,[文字列,文字列,code]), phase=generation/phase=bootstrap/phase=listen)`、`429 rejects(stat(root), {code})` ／ 424–426,429 | 4 合格 1779931defda, c52b3a31878f, b2c1d171476a, af1ff1343087 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `runPowerShellContract@40` | `53 equal(result.stderr, 文字列)` | 53 |

#### item-registrations.test.js

[基準版の試験](../../ゲーム本体/node-server/test/item-registrations.test.js)。直接import `../src/domain/item-registrations.js`、`../src/domain/validation.js`。本文と配信物に共通するファイル名 `item-registrations.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `15:1` browser and Node agree on item normalization, UTF-16 boundaries, identity and priority | `normalizeItems@20`、`validateItemRegistrations@20`、`validateItemRegistrations@23` 接点 製品関数を直接呼出 条件・反復 16 | `20 deepEqual(plain(normalizeItems(value,rules)), plain(validateItemRegistrations(value,rules)))`、`29 equal(before[0].name, 文字列)` ／ 20–21,23,28–29 | 1 合格 |
| `55:1` Node reports a data validation error with the rejection reason for each invalid item input | `validateItemRegistrations@58` 接点 製品関数を直接呼出 条件・反復 56–57 | `58 throws(関数, 関数)`、`61 equal(error.message, message)` ／ 58–61 | 1 合格 |
| `68:1` the browser reports an Error with the form rejection reason for each invalid item input | `normalizeItems@71` 条件・反復 69–70 | `71 throws(関数, {name,message})` ／ 71 | 1 合格 |

#### placeholder-portraits.test.js

[基準版の試験](../../ゲーム本体/node-server/test/placeholder-portraits.test.js)。直接import `../scripts/create-placeholder-portraits.js`。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `36:1` T-01: 32 real copies match each corresponding input and leave surrounding files alone | `fixture@37`、`create@38`、`fs.readdir@39` 補助 `fixture@13`、`create@34` 接点 ファイルI/O 条件・反復 41,44 | `38 equal(create(root), output)`、`49 equal(fs.readFile(path.join(input,文字列),文字列), keep)` ／ 38–40,43,45,47,49 | 1 合格 |
| `52:1` T-02: fixed generation identifiers match required outfits while allowing optional outfits | `fs.readFile@53`、`fs.readFile@54` 接点 ファイルI/O 条件・反復 62,69 | `57 deepEqual(OUTFITS, requiredOutfits)`、`80 throws(関数, assert.AssertionError)`、`86 throws(関数, assert.AssertionError)` ／ 57–59,63,65–66,76–77,80,83,86 | 1 合格 |
| `89:1` T-03: missing, unreadable, wrong, truncated and damaged PNGs fail before output | `fixture@91`、`fs.readFile@97`、`fs.writeFile@99` 補助 `fixture@13`、`create@34` 接点 ファイルI/O 条件・反復 90,94–96,99–101,105 | `103 rejects(create(root,io), 正規表現)`、`106 equal(fs.readFile(path.join(input,文字列),文字列), keep)` ／ 103,105–106 ／ 委譲 test/placeholder-portraits.test.js:31 | 1 合格 |
| `110:1` T-04: existing outputs and junctions are refused without touching their contents | `fixture@112`、`fs.writeFile@115`、`fs.writeFile@117` 補助 `fixture@13`、`create@34` 接点 ファイルI/O 条件・反復 111,116–120,126–129 | `124 rejects(create(root))`、`128 equal(fs.readFile(output,文字列), keep)` ／ 124–128 ／ 委譲 test/placeholder-portraits.test.js:31 | 1 合格 |
| `133:1` T-04: a second run preserves the first output | `fixture@134`、`create@135`、`fs.readFile@136` 補助 `fixture@13`、`create@34` 接点 ファイルI/O | `137 rejects(create(root), 正規表現)`、`138 deepEqual(fs.readFile(path.join(output,文字列)), first)` ／ 137–138 | 1 合格 |
| `141:1` T-05: a partial write failure cleans owned entries; failed cleanup reports the actual output | `fixture@143`、`fs.open@147`、`handle.close@149` 補助 `fixture@13`、`create@34` 接点 ファイルI/O 条件・反復 142,148,152,156,159 | `154 rejects(create(root,io), 関数)`、`159 ok(….lstat(output).isDirectory())` ／ 154–156,159 ／ 委譲 test/placeholder-portraits.test.js:31 | 1 合格 |
| `164:1` T-05: cleanup leaves an unexpected file in place and reports the output | `fixture@165`、`fs.writeFile@170`、`fs.open@173` 補助 `fixture@13`、`create@34` 接点 ファイルI/O 条件・反復 169 | `175 rejects(create(root,io), 関数)`、`176 equal(fs.readFile(foreign,文字列), keep)` ／ 175–176 | 1 合格 |
| `179:1` T-05: simultaneous attempts have one owner and the loser cannot erase its output | `fixture@180`、`Promise.allSettled@181`、`create@181` 補助 `fixture@13`、`create@34` 接点 ファイルI/O 条件・反復 184 | `182 equal(results.filter(関数).length, 1)`、`184 equal(fs.readdir(….join(output,文字列)).length, 8)` ／ 182–184 | 1 合格 |
| `187:1` T-06: importing does not execute; unsupported Node and missing dependency create nothing | `fixture@188`、`spawnSync@190`、`run@195` 補助 `fixture@13` 接点 子プロセス・ファイルI/O | `191 equal(imported.status, 0)`、`198 match(messages.pop(), 正規表現)` ／ 191–192,195–198 ／ 委譲 test/placeholder-portraits.test.js:31 | 1 合格 |
| `202:1` T-06: real BAT works from another directory and reports a missing Node | `fixture@203`、`spawnSync@213`、`invoke@214` 補助 `fixture@13` 接点 子プロセス・ファイルI/O | `215 equal(missing.status, 1)`、`225 deepEqual(fs.readFile(path.join(output,文字列)), first)` ／ 215–216,219–220,223–225 ／ 委譲 test/placeholder-portraits.test.js:31 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `absent@30` | `31 rejects(fs.lstat(target), {code})` | 31 |

#### visual-outcome.test.js

[基準版の試験](../../ゲーム本体/node-server/test/visual-outcome.test.js)。直接import `../src/bootstrap/cli.js`、`../src/domain/assets.js`、`../src/domain/chat-response.js`、`../src/domain/chat-validation.js`、`../src/domain/chat.js`、`../src/domain/grok-response.js`、`../src/domain/memory.js`、`../src/domain/story.js`、`../src/domain/visual-outcome.js`、`../src/services/grok-gameplay.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `135:1` candidate contract: state derivation, unavailable assets, complete rejection, and single-call prompt | `createModel@136`、`request@136`、`chatResponse.createChatResponseFormat@138` 補助 `createModel@34`、`request@125` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 148,162 | `139 deepEqual(schema.required, [文字列,文字列,文字列])`、`169 throws(関数, {code})`、`179 deepEqual(value, before)` ／ 139,145–147,164,169,171,174,176–179 | 1 合格 |
| `161:14` id |  外側反復 148 | `161 throws(関数, {code})` ／ 161 | 14 合格 54d8690df63a, 24ca54e9b282, 61b64d81d1bf, c523e6117bf5, a8c4ced48a36, 600acfa0a667, fe4a4098d7ac, 98d421c1c79c, 7cd08b6dc40a, 489b279ca434, acbbb7c745a5, 1d21af509149, 8884c3d5e5fc, 91b9d94fca1b |
| `181:1` candidate context: only the supplied actual previous compatible turn authorizes a reference | `createModel@182`、`rawRequest@182`、`validateChatRequest@189` 補助 `createModel@34`、`rawRequest@67` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 192,200 | `191 equal(chatResponse.parseChatContent(content(value,x),value).background, park)`、`194 throws(関数, {code})`、`200 equal(…(…,…).json_schema.schema.properties.visualOutcome, undefined)` ／ 191,194,198,200 | 1 合格 |
| `202:1` candidate service validates outcomes before exposing a public reply and never adds an extra generation | `createModel@203`、`request@203`、`createGrokGameplayService@206` 補助 `createModel@34`、`request@125` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `205 ok(….response_format.json_schema.schema.properties.visualOutcome)`、`209 rejects(service.chat(value), {code})`、`209 equal(calls, 2)` ／ 205,207,209 | 1 合格 |
| `265:1` complete character schemas match the parser with outfit-specific and individually disabled expressions | `createModel@266`、`request@266`、`value.assetAvailability.characterPortraits.forEach@269` 補助 `createModel@34`、`request@125` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 274,278,281–285,289,298,308 | `290 equal(error.code, grok_invalid_response)`、`298 throws(関数, {code})`、`315 throws(関数, {code})` ／ 290–291,297–298,301,314–315 ／ 委譲 test/visual-outcome.test.js:215,243–244,246–249,251–252,255,258–259 | 1 合格 |
| `318:1` field-specific reference permission controls both generated schema and actual response parser | `createModel@319`、`request@319`、`chatResponse.createChatResponseFormat@322` 補助 `createModel@34`、`request@125` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 320,323,325,328 | `327 equal(matchesActionSchema(actionSchema,action), which!==disabled&#124;&#124;status===文字列)`、`328 throws(関数, {code})`、`331 doesNotThrow(関数)` ／ 327–329,331 ／ 委譲 test/visual-outcome.test.js:215 | 1 合格 |
| `336:1` generation combinations agree with the receiver across results, restrictions and references | `createModel@337`、`request@339`、`value.assetAvailability.backgroundIds.filter@343` 補助 `createModel@34`、`request@125` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 338,342,347,356–359,362–363 | `352 equal(matchesActionSchema(outer,uncoupled), true)`、`364 equal(matchesActionSchema(schema,action), accepted)` ／ 352–354,361,363–364 ／ 委譲 test/visual-outcome.test.js:215,243–244,246–249,251–252,255,258–259 | 1 合格 |
| `370:1` disabled targets are absent for every result; unavailable uses null and keeps current state | `createModel@371`、`request@371`、`value.assetAvailability.backgroundIds.filter@372` 補助 `createModel@34`、`request@125` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O 条件・反復 392 | `376 equal(matchesActionSchema(bg,outcomeAction(文字列,文字列)), false)`、`392 ok(v.length>0)` ／ 376–383,385–386,389–392 ／ 委譲 test/visual-outcome.test.js:215 | 1 合格 |
| `396:1` real service sends coupled schema, rejects forbidden reply atomically, accepts unavailable without another generation | `createModel@397`、`rawRequest@397`、`raw.assetAvailability.backgroundIds.filter@397` 補助 `createModel@34`、`rawRequest@67` 接点 製品関数を直接呼出・実ランタイム生成・ファイルI/O | `399 equal(matchesActionSchema(action,outcomeAction(文字列,文字列)), false)`、`400 rejects(service.chat(value), {code})`、`401 deepEqual(value, before)` ／ 399–401 ／ 委譲 test/visual-outcome.test.js:215 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `matchesActionSchema@214` | `215 ok([文字列,文字列,文字列,…].includes(key), key)` | 215 |
| `checkCompleteAction@241` | `243 ok(branches.length>0)`、`259 equal(matchesActionSchema({…,anyOf},invalid), false)` | 243–244,246–249,251–252,255,258–259 |

#### visual-transitions.test.js

[基準版の試験](../../ゲーム本体/node-server/test/visual-transitions.test.js)。直接import `../src/domain/settings.js`、`../src/domain/visual-transitions.js`、`../test-support/character-runtime-fixture.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `79:1` isekai names and aliases resolve only when their specific background is allowed | `gameConfig.backgroundSets.find@80`、`request@81` 補助 `request@40` 条件・反復 89–90 | `82 ok(added.every(関数))`、`96 deepEqual(disabled.background.allowedBackgroundIds, [文字列])` ／ 82,93–96 | 1 合格 |
| `101:1` hakoniwa names respect availability and do not confuse existing bathroom or torture room | `gameConfig.backgroundSets.find@102` 補助 `request@40` 条件・反復 103 | `107 equal(enabled.background.requestedBackgroundId, id)`、`111 equal(plan({message}).background.requestedBackgroundId, bathroom)` ／ 107–108,110–111 | 1 合格 |
| `114:1` baseline specific destinations take precedence over general names |  補助 `request@40` 条件・反復 115 | `126 equal(plan(requestOptions).background.requestedBackgroundId, id)`、`127 deepEqual(plan({…,disabledBackgroundIds}).background.allowedBackgroundIds, [文字列])` ／ 126–127 | 1 合格 |
| `132:1` visual transitions follow registered labels and aliases after catalog changes | `createBaselineBackgroundConfiguration@133`、`fixture.backgroundCatalog.entries.find@137`、`set.backgroundIds.filter@142` 補助 `createBaselineBackgroundConfiguration@test-support/character-runtime-fixture.js:16`、`fixtureModel@30` 接点 製品関数を直接呼出・ファイルI/O 条件・反復 136,142,153,164 | `157 equal(enabled.requestedBackgroundId, added)`、`170 deepEqual(result.allowedBackgroundIds, [文字列])` ／ 157–158,161–162,168–170 | 1 合格 |
| `174:1` configuration derives ids and labels while validating only additional aliases | 登録引数 174–187 | `175 equal(catalog.version, 1)`、`186 equal(Object.isFrozen(catalog.outfitTerms), true)` ／ 175–176,179–186 | 1 合格 |
| `189:1` configuration rejects unsupported versions, unknown ids, normalized duplicates, and collisions | `validateVisualTransitionConfiguration@209` 接点 製品関数を直接呼出 条件・反復 205 | `208 throws(関数, error.code=invalid_configuration)` ／ 208 | 1 合格 |
| `215:1` one-person outfit requests distinguish registered, unavailable, unknown, and detail-only text |  補助 `request@40` 条件・反復 234 | `216 deepEqual(plan({message}).characters[0], {characterId,currentOutfitId,requestedOutfitId,…})`、`241 deepEqual(plan({message}).characters[0].allowedOutfitIds, [文字列])` ／ 216,224,228,232,241 | 1 合格 |
| `245:1` dancer requests require an available portrait and retired names are unregistered | `request@246`、`createVisualTransitionPlan@248` 補助 `request@40` 条件・反復 251,258 | `249 equal(getDecision().reason, unavailable)`、`262 equal(decision.requestedOutfitId, null)` ／ 249,254–256,261–262 | 1 合格 |
| `266:1` questions, quotations, negation, hypotheticals, future plans, and transit do not transition |  補助 `request@40` 条件・反復 267 | `278 deepEqual(result.characters[0].allowedOutfitIds, [文字列])`、`285 deepEqual(plan({message}).background.allowedBackgroundIds, [文字列,文字列])` ／ 278–279,281,285 | 1 合格 |
| `291:1` direct visual request forms reject trailing state, completion, and question suffixes |  補助 `request@40` 条件・反復 293,307,320,332 | `299 deepEqual(plan({message}).characters[0], {characterId,currentOutfitId,requestedOutfitId,…})`、`336 equal(result.reason, available_request)` ／ 299,311,328–330,334–336 | 1 合格 |
| `340:1` two-person outfit targeting is explicit, independent, and conservative |  補助 `request@40` | `343 deepEqual(result.characters.map(関数), [[文字列],[文字列]])`、`384 deepEqual(result.characters.map(関数), [[文字列],[文字列,文字列]])` ／ 343,346,351,359–362,368–369,375–377,384 | 1 合格 |
| `389:1` background requests are finite, availability-aware, and independent from outfits |  補助 `request@40` | `390 deepEqual(plan({message}).background.allowedBackgroundIds, [文字列,文字列])`、`408 deepEqual(plan({message,location}).background.allowedBackgroundIds, [文字列])` ／ 390,392–393,397,406–408 | 1 合格 |
| `414:1` adventurer outfit requests use portrait availability even with only modern backgrounds | `gameConfig.backgroundSets.find@416`、`request@417`、`createVisualTransitionPlan@424` 補助 `request@40` | `425 deepEqual(enabled.characters[0].allowedOutfitIds, [文字列,outfit])`、`433 deepEqual(disabled.background.allowedBackgroundIds, [文字列])` ／ 425–427,431–433 | 1 合格 |
| `436:1` casino destinations respect names, aliases and availability |  補助 `request@40` 条件・反復 438 | `439 deepEqual(plan({message}).background.allowedBackgroundIds, [文字列,id])`、`443 equal(plan({message}).background.reason, unregistered)` ／ 439–440,442–443 | 1 合格 |
| `446:1` declarative background destinations accept sentence endings without widening intent |  補助 `request@40` 条件・反復 448–451,466–468,476,481,490 | `454 equal(result.requestedBackgroundId, id)`、`496 deepEqual(mixed.background.allowedBackgroundIds, [文字列,文字列])` ／ 454–457,461–463,471–473,478–479,487,492,495–496 | 1 合格 |
| `499:1` reported background declarations do not authorize registered or coordinated destinations |  補助 `request@40` 条件・反復 500–503 | `505 deepEqual(plan({message}).background, {currentBackgroundId,requestedBackgroundId,allowedBackgroundIds,…})` ／ 505 | 1 合格 |
| `518:1` reported background declarations do not count unregistered destinations |  補助 `request@40` 条件・反復 519–521 | `523 deepEqual(plan({message}).background, {currentBackgroundId,requestedBackgroundId,allowedBackgroundIds,…})` ／ 523 | 1 合格 |
| `535:1` reported background mixtures preserve separate real requests and ordinary comma clauses |  補助 `request@40` 条件・反復 536–539,541,550 | `543 equal(result.authority, specific)`、`556 equal(plan({message}).background.reason, unregistered)` ／ 543–546,552,554,556 | 1 合格 |
| `562:1` background authority classifies adoption, delegation, continuation, and blocked destinations |  補助 `request@40` 条件・反復 565,571,583,592,602,616 | `567 equal(background.authority, specific)`、`631 deepEqual(mixed.characters[0].allowedOutfitIds, [文字列,文字列])` ／ 567–569,578–581,588–590,599–600,612–614,621–623,626–628,630–631 | 1 合格 |
| `634:1` background R1 classification matrix keeps open destinations and concrete conflicts distinct | `request@678`、`request@704` 補助 `request@40` 条件・反復 642,648–650,661–665,677,679,740,751 | `759 deepEqual({authority,reason,requestedBackgroundId,…}, {authority,reason,requestedBackgroundId,…})` ／ 759 | 1 合格 |
| `773:1` fixed undressing requests resolve to naked while conflicting requests stay current |  補助 `request@40` 条件・反復 774 | `777 deepEqual(plan({message}).characters[0].allowedOutfitIds, [文字列,文字列])`、`790 deepEqual(backgroundConflict.background.allowedBackgroundIds, [文字列])` ／ 777,781–782,785–786,789–790 | 1 合格 |
| `793:1` reply monitoring reports only high-confidence structured-state contradictions |  補助 `request@40` 条件・反復 822 | `804 deepEqual(detectVisualReplyMismatches(mixedResponse.reply,mixedResponse).map(関数), [文字列])`、`857 deepEqual(detectVisualReplyMismatches(文字列,{reply,characterStates,background}), [])` ／ 804,816,834,842,857 | 1 合格 |
| `873:1` delegated and continuation diagnostics observe only explicit selected-place contradictions |  補助 `request@40` 条件・反復 875 | `880 deepEqual(detectVisualReplyMismatches(文字列,{…,background}).map(関数), [文字列])`、`889 deepEqual(detectVisualReplyMismatches(文字列,{…,background}), [])` ／ 880,883,886,889 | 1 合格 |
| `895:1` unavailable concrete background still reports an explicit arrival contradiction |  補助 `request@40` 条件・反復 907 | `897 equal(transition.background.authority, locked)`、`908 deepEqual(detectVisualReplyMismatches(reply,response), [])` ／ 897–899,904,908 | 1 合格 |
| `913:1` optional outfit vocabulary includes unused ids while requests stay within each participant's portraits | `createFixtureCharacters@914`、`validateGameConfiguration@915`、`validateVisualTransitionConfiguration@916` 補助 `createFixtureCharacters@test-support/character-runtime-fixture.js:48`、`request@40` 接点 製品関数を直接呼出 条件・反復 922 | `920 deepEqual(accepted.characters.map(関数), [[文字列,文字列],[文字列]])`、`929 throws(関数)` ／ 920–921,924,927–929 | 1 合格 |

### 画面操作・音声・配信

イベント、フォーカス、応答ヘッダーと配信内容には機械的に判定できる契約がある。実端末の配置・読みやすさ・可聴性は実機担当。 登録・展開元 77 箇所、実行イベント 107 件。

#### browser-app-dialogs.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-app-dialogs.test.js)。直接import `../test-support/app-dialog-fixture.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `11:1` distributed public sources contain no native dialog access, fallback, override or legacy audio recovery | `readdirSync@13`、`readFileSync@16` 接点 ファイルI/O 条件・反復 15 | `14 ok(files.includes(文字列))`、`19 doesNotMatch(source, 正規表現)` ／ 14,17–19 | 1 合格 |
| `33:3` [kind] preserves inner padding and edges and dismisses only outside | `fixture@34`、`f.elements.dialog.fire@42`、`f.elements.dialog.fire@46` 補助 `fixture@22`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 32 条件・反復 38 | `43 equal(f.elements.dialog.open, true)`、`50 equal(f.trigger.dataset.selected, 文字列)` ／ 43–44,47,49–50 | 2 合格 dd308192d0d3, 877314c654bd |
| `55:3` common dialog waits, then [dismissal] cancels once and keeps its parent | `fixture@56`、`f.appDialogs.confirm@57`、`f.elements.confirm.classList.contains@62` 補助 `fixture@22`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 54 条件・反復 65–66,73 | `60 equal(resolved, 0)`、`74 equal(Chain??0, 0)` ／ 60–62,68,70–74 | 4 合格 a7ce3d44226c, a59a1f485c0a, 271d61b32d10, 37f73c0e6e50 |
| `78:1` confirmed result is single, overlapping confirmations are busy, and stale clicks do not approve the next request | `fixture@79`、`f.appDialogs.confirm@80`、`f.elements.confirm.listeners.get@81` 補助 `fixture@22`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `82 deepEqual(plain(….appDialogs.confirm({…,title})), {outcome})`、`91 equal(next.outcome, cancelled)` ／ 82–83,85,89–91 | 1 合格 |
| `94:1` FIFO notices cannot be overtaken and aborted queued notices always resolve | `fixture@95`、`f.appDialogs.confirm@96`、`f.appDialogs.confirm@101` 補助 `fixture@22`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `100 equal(invalid.outcome, invalidated)`、`107 equal(third.outcome, acknowledged)` ／ 100–107 | 1 合格 |
| `110:1` abort, changed validity and parent termination invalidate without confirmation | `fixture@112`、`f.appDialogs.confirm@113`、`f.parent.close@115` 補助 `fixture@22`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 111,114–116 | `117 equal(task.outcome, invalidated)`、`119 equal(Chain??0, 0)` ／ 117–119 | 1 合格 |
| `123:1` failed display rejects safely and frees the service for the next request | `fixture@124`、`f.appDialogs.confirm@125`、`f.appDialogs.confirm@127` 補助 `fixture@22`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `125 rejects(f.appDialogs.confirm(options), 正規表現)`、`128 equal(next.outcome, cancelled)` ／ 125,128 | 1 合格 |
| `131:1` parent reopen aborts its old lifetime and delayed closes do not dismiss the new request | `fixture@132`、`f.appDialogs.confirm@133`、`f.parent.close@134` 補助 `fixture@22`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `135 equal(old.outcome, invalidated)`、`138 equal(next.outcome, confirmed)` ／ 135,137–138 | 1 合格 |
| `141:1` preview errors use text and old image events cannot change a reopened dialog | `fixture@142`、`f.appDialogs.confirm@143`、`img.fire@147` 補助 `fixture@22`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `147 equal(img.hidden, true)`、`153 equal(….children[0].children[1].textContent, 文字列)` ／ 147–148,152–153 | 1 合格 |
| `157:1` removed origins resolve to a visible parent heading, while a closed parent is never reopened | `fixture@158`、`f.appDialogs.confirm@159`、`f.elements.cancel.fire@162` 補助 `fixture@22`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `163 equal(f.document.activeElement, f.heading)`、`166 equal(f.parent.open, false)` ／ 163,165–166 | 1 合格 |
| `170:3` native parent focus after [dismissal] returns to its heading without changing parent state | `fixture@171`、`f.elements.dialog.close.bind@173`、`nativeClose@174` 補助 `fixture@22`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 169 条件・反復 177–179 | `181 equal(task.outcome, cancelled)`、`185 equal(f.trigger.dataset.selected, kept)` ／ 181,183–185 | 5 合格 07de510c4cc6, 369b7203e997, d4bb44bc969a, c96af85e8da3, 1b68f156239f |
| `189:1` native parent restoration accepts deleted or disabled origins but never steals later focus | `fixture@191`、`f.elements.dialog.close.bind@193`、`nativeClose@195` 補助 `fixture@22`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 190,196,200–202,204,208–209 | `206 equal(task.outcome, [文字列,文字列].includes(reason)?分岐)`、`210 equal(f.document.activeElement, f.heading)` ／ 206,208–210 | 1 合格 |
| `214:1` requesting dialogs while an operation is owned never acquires or releases business ownership | `fixture@215`、`f.context.window.CharacterChatModules.appDialogs.createController@218`、`common.confirm@221` 補助 `fixture@22`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `219 fail(文字列)`、`225 equal(releases, 0)` ／ 219,223–225 | 1 合格 |
| `228:1` actual app assembly injects the same real dialog service into all three consumers | `fixture@229`、`readFileSync@230`、`vm.runInNewContext@238` 補助 `fixture@22`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 ファイルI/O・VM・模擬ダイアログ環境 条件・反復 237,262 | `281 ok(start>=0&&end>start&&saveEnd>saveStart)`、`308 deepEqual(requests.map(関数), [[文字列,文字列,GET],[文字列,文字列,GET]])` ／ 281,283–294,296–297,299,301–302,307–308 | 1 合格 |

#### browser-audio.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-audio.test.js)。直接import `../test-support/app-dialog-fixture.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `136:1` blackjack sounds respect audio and visibility without modifying BGM | `audioModule.createController@137`、`audio.setGameplayActive@141`、`audio.setBackground@141` 条件・反復 145 | `140 equal(tones.length, 0)`、`156 deepEqual({currentTime,playCalls,pauseCalls,…}, before)` ／ 140,146–148,151–152,154–156 | 1 合格 |
| `159:1` roulette effects honor audio state without changing BGM | `audioModule.createController@160`、`audio.setGameplayActive@163`、`audio.setBackground@163` 条件・反復 167 | `162 equal(tones.length, 0)`、`174 deepEqual({currentTime,playCalls,pauseCalls,…}, before)` ／ 162,168,171,173–174 | 1 合格 |
| `177:1` real common confirmations and notifications keep playing, OFF and home audio unchanged | `audioModule.createController@180`、`audio.setGameplayActive@181`、`audio.setBackground@181` 補助 `installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 179,182–183,200 | `191 deepEqual(snapshot(), before)`、`200 ok(audio.players.every(関数))` ／ 191–193,195,197–200。別window。実画面での音声干渉は保留 | 1 合格 |
| `205:1` AudioContext construction failure disables audio without rejecting | `audioModule.createController@213`、`controller.sendSound@223` | `218 equal(controller.toggle(), false)`、`228 equal(controller.enabled, true)` ／ 218–220,222–224,227–228 | 1 合格 |
| `231:1` background and visibility resume failures stay inside the audio controller | `audioModule.createController@234`、`controller.setGameplayActive@238`、`controller.setBackground@239` | `240 equal(controller.toggle(), true)`、`266 deepEqual(visibilityNotices, [文字列])` ／ 240,247–248,257,262,265–266 | 1 合格 |
| `269:1` home keeps audio setting without BGM and gameplay entry starts one track | `audioModule.createController@270`、`controller.setBackground@272`、`controller.setGameplayActive@279` | `273 equal(controller.gameplayActive, false)`、`287 equal(controller.players.every(関数), true)` ／ 273–277,281–283,285–287 | 1 合格 |
| `290:1` background changes stop the old player before starting only the latest track | `audioModule.createController@291`、`controller.setGameplayActive@293`、`controller.setBackground@294` | `299 equal(controller.activeTrackId, 文字列)`、`303 equal(controller.players[controller.activePlayerIndex].src, 文字列)` ／ 299–303 | 1 合格 |
| `306:1` stale play completion cannot revive an older background | `audioModule.createController@307`、`controller.setGameplayActive@309`、`controller.setBackground@310` | `320 equal(controller.activeTrackId, 文字列)`、`324 equal(nextPlayer.src, 文字列)` ／ 320–324 | 1 合格 |
| `327:1` stale same-track failure does not stop the latest successful resume | `audioModule.createController@328`、`controller.setGameplayActive@330`、`controller.setBackground@331` | `345 equal(secondResume, true)`、`355 equal(reusedPlayer.playCalls, 3)` ／ 345,348,350–355 | 1 合格 |
| `358:1` audio recovery reports false for home, disabled, and failed playback | `audioModule.createController@359`、`controller.setBackground@361`、`controller.setGameplayActive@364` | `362 equal(controller.resumeAfterUserInteraction(), false)`、`373 equal(controller.resumeAfterUserInteraction(), false)` ／ 362–363,369,371,373 | 1 合格 |
| `376:1` BGM failure stops every player, turns setting off once, and can retry with OFF-to-ON | `audioModule.createController@378`、`controller.setGameplayActive@382`、`controller.setBackground@383` | `389 equal(controller.enabled, false)`、`396 equal(controller.activeTrackId, 文字列)` ／ 389–392,394–396 | 1 合格 |
| `399:1` visibility recovery resumes the same track without resetting its position | `audioModule.createController@400`、`controller.setGameplayActive@402`、`controller.setBackground@403` | `409 equal(player.paused, true)`、`414 equal(controller.enabled, true)` ／ 409,413–414 | 1 合格 |
| `418:1` visibility interruption preserves a track when a pending resume is rejected | `audioModule.createController@419`、`controller.setGameplayActive@421`、`controller.setBackground@422` | `432 equal(player.paused, true)`、`450 equal(controller.players.filter(関数).length, 1)` ／ 432–433,437,439–441,446–450 | 1 合格 |
| `454:1` hidden pages queue only the latest background and resume it once | `audioModule.createController@456`、`controller.setGameplayActive@458`、`controller.setBackground@459` | `460 equal(controller.toggle(), true)`、`493 equal(controller.players.filter(関数).length, 1)` ／ 460,475,479–482,487,491–493 | 1 合格 |
| `498:1` user interaction recovery resumes the same track and skips home or hidden playback | `audioModule.createController@500`、`controller.setGameplayActive@502`、`controller.setBackground@503` | `504 equal(controller.toggle(), true)`、`523 equal(controller.resumeAfterUserInteraction(), false)` ／ 504,511–513,517–519,523 | 1 合格 |
| `526:1` interrupted AudioContext resumes before user interaction and visibility recovery | `audioModule.createController@528`、`controller.setGameplayActive@530`、`controller.setBackground@531` | `532 equal(controller.toggle(), true)`、`554 equal(controller.enabled, true)` ／ 532,538–541,545,551–554 | 1 合格 |
| `559:1` a resolved AudioContext resume that stays interrupted enters the audio fallback | `audioModule.createController@562`、`controller.setGameplayActive@566`、`controller.setBackground@567` | `568 equal(controller.toggle(), true)`、`581 deepEqual(notices, [文字列])` ／ 568,576,578–581 | 1 合格 |
| `585:1` the app presents an audio fallback and synchronizes the sound button | `readFile@586` 接点 ファイルI/O | `587 match(source, 正規表現)`、`604 match(source, 正規表現)` ／ 587,591,595,599–604 | 1 合格 |
| `608:1` high-low correct cue is distinct and obeys mute, visibility and BGM | `audioModule.createController@609`、`audio.setGameplayActive@610`、`audio.setBackground@610` | `610 equal(tones.length, 0)`、`613 deepEqual({currentTime,playCalls,pauseCalls,…}, before)` ／ 610,612–613 | 1 合格 |

#### browser-collapsible-settings.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-collapsible-settings.test.js)。本文と配信物に共通するファイル名 `collapsible-sections.js`、`dialog-focus.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `68:1` collapsible section synchronizes arrow, hidden state, and Japanese ARIA label | `loadModule@69`、`module.createController@72`、`button.click@86` 補助 `loadModule@47` 接点 VM | `78 equal(button.type, button)`、`104 equal(content.hidden, true)` ／ 78–84,87–92,95–97,101–104 | 1 合格 |
| `107:1` initial dialog focus targets the non-tabbed heading without scrolling | `loadDialogFocusModule@108` 補助 `loadDialogFocusModule@55` 接点 VM | `112 ok([文字列,文字列].includes(selector))`、`120 equal(Chain, true)` ／ 112,119–120 | 1 合格 |
| `123:1` batch collapsible control expands mixed sections and synchronizes its label | `loadModule@124`、`module.createController@131`、`module.createController@137` 補助 `loadModule@47` 接点 VM | `149 equal(batchButton.textContent, 文字列)`、`161 equal(batchButton.textContent, 文字列)` ／ 149–150,152,154–157,159–161 | 1 合格 |

#### browser-dialog-focus.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-dialog-focus.test.js)。本文と配信物に共通するファイル名 `dialog-focus.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `116:1` every registered dialog opens on its non-tabbed heading without scrolling | `createHarness@117`、`createDialog@119`、`module.open@126` 補助 `createHarness@78` 接点 VM 条件・反復 122 | `126 equal(module.open(dialog), true)`、`131 equal(document.activeElement, trigger)` ／ 126–128,131 | 1 合格 |
| `135:1` Tab and Shift+Tab enable scoped field outlines until the next pointer selection | `createHarness@136`、`createDialog@137`、`module.open@139` 補助 `createHarness@78` 接点 VM 条件・反復 145 | `140 equal(document.activeElement, heading)`、`152 equal(isTabFocus(), false)` ／ 140–141,144,147,149,152 | 1 合格 |
| `156:1` pointer restoration suppresses only its temporary focus ring and keyboard restoration keeps it | `createHarness@157`、`createDialog@158`、`document.dispatchEvent@162` 補助 `createHarness@78` 接点 VM | `167 equal(document.activeElement, pointerTrigger)`、`199 equal(keyboardTrigger.classList.contains(文字列), false)` ／ 167–168,171,177,179,186–187,189,199 | 1 合格 |
| `202:1` closed, disabled, and hidden origins never receive stale focus | `createHarness@203`、`createDialog@204`、`module.open@208` 補助 `createHarness@78` 接点 VM | `212 equal(document.activeElement, heading)`、`221 equal(document.activeElement, second.heading)` ／ 212,221 | 1 合格 |
| `224:1` a later open dialog prevents an older close from stealing focus | `createHarness@225`、`createDialog@226`、`createDialog@227` 補助 `createHarness@78` 接点 VM | `235 equal(document.activeElement, second.heading)` ／ 235 | 1 合格 |
| `238:1` nested dialog return keeps the parent origin separate from its child focus | `createHarness@239`、`createDialog@240`、`createDialog@241` 補助 `createHarness@78` 接点 VM | `255 equal(document.activeElement, parentTrigger)`、`259 equal(document.activeElement, homeTrigger)` ／ 255,259 | 1 合格 |
| `262:1` focus-target reopening preserves and explicit options replace a return resolver | `createHarness@263`、`createDialog@264`、`module.open@274` 補助 `createHarness@78` 接点 VM | `279 equal(document.activeElement, homeTrigger)`、`288 equal(document.activeElement, replacementTrigger)` ／ 279,288 | 1 合格 |
| `291:1` dialog elements used as targets fall back to their non-tabbed heading | `createHarness@292`、`createDialog@293`、`createDialog@294` 補助 `createHarness@78` 接点 VM | `300 equal(document.activeElement, parent.heading)`、`304 equal(document.activeElement, document.body)` ／ 300,304 | 1 合格 |
| `307:1` iPhone-like parent transition returns to the heading and preserves its outer origin | `createHarness@308`、`createDialog@309`、`createDialog@310` 補助 `createHarness@78` 接点 VM | `325 equal(document.activeElement, parent.heading)`、`330 equal(document.activeElement, homeTrigger)` ／ 325–326,330 | 1 合格 |
| `333:1` hidden ancestors are rejected while an explicit visible menu origin is restored | `createHarness@334`、`createDialog@339`、`module.open@340` 補助 `createHarness@78` 接点 VM | `343 equal(document.activeElement, dialog.heading)`、`350 equal(document.activeElement, moreButton)` ／ 343,350 | 1 合格 |
| `353:1` reopening a dialog replaces its normal return origin | `createHarness@354`、`createDialog@355`、`module.open@362` 補助 `createHarness@78` 接点 VM | `368 equal(document.activeElement, menuButton)`、`374 equal(document.activeElement, homeButton)` ／ 368,374 | 1 合格 |

#### browser-settings-confirmations.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-settings-confirmations.test.js)。直接import `../test-support/app-dialog-fixture.js`、`../test-support/script-function-source.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `120:1` real draft routing opens deletion and rejects replaced owners | `fixture@122`、`app.setDraft@125`、`app.setSavedEdit@125` 補助 `fixture@19`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 121 | `128 equal(app.dialogs.elements.dialog.open, true)`、`155 equal(app.calls.requests.length, 0)` ／ 128,130,134–135,138,141,144,151–155 ／ 委譲 test/browser-settings-confirmations.test.js:39 | 1 合格 |
| `159:1` real draft handles isolate people and both memory tracks | `fixture@161`、`app.setDraft@166`、`app.setSavedEdit@166` 補助 `fixture@19`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 160,168 | `170 equal(app.dialogs.elements.dialog.open, true)`、`176 equal(app.calls.requests.length, 0)` ／ 170,172–176 ／ 委譲 test/browser-settings-confirmations.test.js:39 | 1 合格 |
| `180:1` real draft deletion expires when the target or editing context changes | `fixture@184`、`app.setDraft@189`、`app.setSavedEdit@189` 補助 `fixture@19`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 181,193–201 | `192 equal(app.dialogs.elements.dialog.open, true)`、`204 equal(app.calls.requests.length, 0)` ／ 192,203–204 ／ 委譲 test/browser-settings-confirmations.test.js:39 | 1 合格 |
| `208:1` actual app wiring reports each manual rejection while preserving all three editing contexts | `fixture@211`、`app.setDraft@213`、`app.setSavedEdit@213` 補助 `fixture@19`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 209–210,213,218 | `220 equal(text.value, password)`、`227 ok(app.elements[kind===文字列?分岐].textContent)` ／ 220–222,224–227 ／ 委譲 test/browser-settings-confirmations.test.js:39 | 1 合格 |
| `232:1` diagnostic callback failure or absence leaves the original manual rejection intact | `fixture@235`、`app.open@235`、`input.fire@239` 補助 `fixture@19`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 条件・反復 233–234,236,241 | `243 equal(input.value, password)`、`245 equal(app.reports.length, 0)` ／ 243–245 ／ 委譲 test/browser-settings-confirmations.test.js:39 | 1 合格 |
| `258:3` actual app [kind] deletion waits, cancels, then preserves newer Y and drafts when X is approved | `fixture@259`、`app.open@259`、`first.remove.fire@261` 補助 `fixture@19`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 257 条件・反復 271 | `263 equal(app.dialogs.elements.dialog.open, true)`、`281 equal(app.reports.length, 0)` ／ 263–264,266,278–281 ／ 委譲 test/browser-settings-confirmations.test.js:39 | 2 合格 facd612f3b25, cd84c9873cef |
| `285:5` actual app [kind] deletion rejects [change] while confirmation is unresolved | `fixture@286`、`app.open@286`、`.remove.fire@287` 補助 `fixture@19`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 257,284 条件・反復 288–291,295–297 | `299 equal(app.calls.invalidate, 0)`、`299 equal(app.calls.requests.length, 0)` ／ 299 ／ 委譲 test/browser-settings-confirmations.test.js:39 | 14 合格 5c07d3060848, 06e888266fb1, f2fd6ca4add4, f519ae288e7c, 2a5cacedf870, 1b1251556f3a, 61cb2bec690f, 97eda733b909, 3841d9e2ce41, 3115b2467749, 347063bc886c, b0c49161e77f, 09fb3d09e5e5, 1269a3133d94 |
| `303:3` actual app [kind] five input errors retain editable text and committed state | `fixture@306`、`app.open@306`、`item.text.fire@308` 補助 `fixture@19`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 257 条件・反復 305 | `309 equal(item.text.value, text)`、`313 notEqual(app.dialogs.document.activeElement, item.text)` ／ 309–313 ／ 委譲 test/browser-settings-confirmations.test.js:39 | 2 合格 b66664f10387, 78c5f76e34ca |
| `318:1` actual app shared-kind and parent-close confirmations retain all three drafts on cancel | `fixture@319`、`app.open@319`、`.text.fire@320` 補助 `fixture@19`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `328 equal(….controllers.medium.getSelection().kind, world)`、`344 equal(app.controllers.medium.hasUnsavedChanges(), false)` ／ 328,330–331,333,335–337,339–341,343–344 ／ 委譲 test/browser-settings-confirmations.test.js:39 | 1 合格 |
| `347:1` actual app important person selection stays at A until approved and track cancellation retains its draft | `fixture@348`、`app.open@348`、`text.fire@348` 補助 `fixture@19`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `351 equal(app.elements.importantMemoryCharacterSelect.value, 文字列)`、`357 equal(app.controllers.important.hasUnsavedChanges(), false)` ／ 351–352,354,357 ／ 委譲 test/browser-settings-confirmations.test.js:39 | 1 合格 |
| `368:1` actual app resummary makes zero requests before approval, rejects changed entry and confirms a double click once | `fixture@369`、`app.open@369`、`button.fire@370` 補助 `fixture@19`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `370 equal(app.calls.requests.length, 0)`、`377 equal(….state.mediumMemory.entries[0].summary, 文字列)` ／ 370–371,373,375–377 ／ 委譲 test/browser-settings-confirmations.test.js:39 | 1 合格 |
| `380:1` resummary rechecks the entry after the dialog helper resolves and immediately before its paid boundary | `fixture@381`、`app.open@381`、`button.fire@382` 補助 `fixture@19`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `387 equal(app.calls.requests.length, 0)`、`388 equal(….state.mediumMemory.entries[0].summary, 文字列)` ／ 387–388 ／ 委譲 test/browser-settings-confirmations.test.js:39 | 1 合格 |
| `391:1` actual app failed A deletion removes only A source turns while B and later conversation survive | `fixture@392`、`app.open@392`、`m.createEmptyState@393` 補助 `fixture@19`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `398 equal(app.calls.invalidate, 0)`、`405 equal(app.calls.conversation, 1)` ／ 398,403–405 ／ 委譲 test/browser-settings-confirmations.test.js:39 | 1 合格 |
| `409:3` actual app failed batch [change] while unresolved leaves all source turns unchanged | `fixture@410`、`app.open@410`、`m.createEmptyState@411` 補助 `fixture@19`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O 外側反復 408 条件・反復 418–419 | `417 equal(app.calls.invalidate, 0)`、`423 equal(app.calls.dirty, 0)` ／ 417,422–423 ／ 委譲 test/browser-settings-confirmations.test.js:39 | 3 合格 a527570090d3, 710c3faa0278, 74592561d325 |
| `427:1` actual app medium person and track cancellation preserves selection and draft until approved | `fixture@428`、`app.open@428`、`text.fire@430` 補助 `fixture@19`、`installAppDialogs@test-support/app-dialog-fixture.js:90` 接点 模擬ダイアログ環境・VM・ファイルI/O | `433 equal(app.elements.mediumMemoryCharacterSelect.value, 文字列)`、`441 equal(app.controllers.medium.hasUnsavedChanges(), false)` ／ 433,435,437,439,441 ／ 委譲 test/browser-settings-confirmations.test.js:39 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `fixture@19` | `39 ok(start>=0&&end>start)` | 39 |

#### browser-viewport.test.js

[基準版の試験](../../ゲーム本体/node-server/test/browser-viewport.test.js)。直接import `../test-support/script-function-source.js`。本文と配信物に共通するファイル名 `viewport.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `37:5` recovery preserves [target] focus acquired after [focusAfter]ms |  接点 VM 外側反復 35–36 条件・反復 42–44 | `40 equal(h.message.blurs, 1)`、`53 equal(h.game.dataset.keyboardOpen, target===文字列?分岐)` ／ 40–41,49–53 | 6 合格 691b4ecb749b, ef85fa9dc625, 066746bf8c06, e8460e7e4ec8, b7d0f3a4dc37, 0552202e3a34 |
| `59:1` unfocused recovery scrolls and ordinary recovery never releases editable focus |  接点 VM 条件・反復 61 | `62 equal(h.scrolls, 4)`、`65 equal(h.scrolls, 4)` ／ 62–63,65 | 1 合格 |

#### http.test.js

[基準版の試験](../../ゲーム本体/node-server/test/http.test.js)。直接import `../src/api/client-diagnostics.js`、`../src/bootstrap/cli.js`、`../src/bootstrap/runtime.js`、`../src/http/body.js`、`../src/http/response.js`、`../src/http/server.js`、`../test-support/isolated-resources.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `189:1` static files, HEAD, errors, and common security headers are served | `request@191`、`request@197`、`readFile@209` 補助 `request@90` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 | `192 equal(root.status, 200)`、`247 deepEqual(JSON.parse(unknownApi.body), {message})` ／ 192–194,202–205,211–214,216–219,222–223,230–231,240,246–247 ／ 委譲 test/http.test.js:179–186 | 1 合格 |
| `250:1` unexpected HTTP 500 errors are recorded without changing the public response | `request@262` 補助 `request@90` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 | `263 equal(result.status, 500)`、`276 match(records[0].stack, 正規表現)` ／ 263–264,269–276 | 1 合格 |
| `279:1` API handlers receive an abort signal when the response client disconnects | `http.request@297` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 | `312 equal(signal.aborted, false)`、`315 equal(signal.aborted, true)` ／ 312,314–315 | 1 合格 |
| `318:1` Host, Origin, OPTIONS, and Tailscale Serve identity match the current policy | `request@321`、`request@329`、`request@335` 補助 `request@90` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 | `320 equal(httpRuntime.host, 文字列)`、`414 equal(mismatchedTailscale.status, 403)` ／ 320,325–326,333,341–342,351,359–360,369–370,379,391,402,414 ／ 委譲 test/http.test.js:179–186 | 1 合格 |
| `417:1` LAN mode binds all IPv4 interfaces without accepting Tailscale hosts | `request@422`、`request@427` 補助 `request@90` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 | `421 equal(httpRuntime.host, 文字列)`、`434 equal(tailscaleHost.status, 403)` ／ 421,426,434 | 1 合格 |
| `437:1` route-specific body limits and malformed HTTP bodies fail before API work | `createClientDiagnosticsApiHandler(runtime)@444`、`createClientDiagnosticsApiHandler@444`、`saveLengths.push@447` 補助 `request@90`、`rawRequest@153` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 条件・反復 442,446,451,480,492,502,512 | `466 equal(echo.status, 200)`、`555 equal(JSON.parse(chunked.body).code, request_transfer_encoding_unsupported)` ／ 466–467,471,481–482,491,495–496,498–500,504–505,507–508,510,526–527,539–540,554–555 ／ 委譲 test/http.test.js:179–186 | 1 合格 |
| `561:1` audio files support bounded Range and HEAD responses | `request@569`、`request@581`、`request@591` 補助 `request@90` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 | `566 ok(track)`、`597 match(invalidRange.headers[文字列], 正規表現)` ／ 566,574–578,587–589,596–597 ／ 委譲 test/http.test.js:179–186 | 1 合格 |
| `600:1` a delayed API request does not block static files or another request context | `sendJson@614`、`sendJson@618`、`request@624` 補助 `request@90` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 条件・反復 610,617 | `636 equal(concurrent[0].status, 200)`、`644 notEqual(delayedContext.idBefore, statusContext)` ／ 636–637,643–644 | 1 合格 |
| `647:1` idle headers and stalled request bodies are bounded | `sendJson@650`、`rawRequest@661`、`rawRequest@667` 補助 `rawRequest@153` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 条件・反復 649 | `662 equal(idleHeaders.status, 408)`、`695 equal(JSON.parse(overflowingHeaders.body).code, request_headers_too_large)` ／ 662–663,676–677,684–685,694–695 ／ 委譲 test/http.test.js:179–186 | 1 合格 |
| `702:1` shutdown is bounded even when a client leaves an idle connection | `net.createConnection@707`、`httpRuntime.close@714` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 | `715 ok(Date.now()-startedAt<1000)`、`716 equal(httpRuntime.server.listening, false)` ／ 715–716 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `assertSecurityHeaders@178` | `179 match(headers[文字列], 正規表現)`、`186 equal(headers[文字列], undefined)` | 179–186 |

#### read-only-api.test.js

[基準版の試験](../../ゲーム本体/node-server/test/read-only-api.test.js)。直接import `../src/api/read-only.js`、`../src/bootstrap/cli.js`、`../src/bootstrap/runtime.js`、`../src/domain/characters.js`、`../src/domain/save.js`、`../src/domain/settings.js`、`../src/http/server.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `296:1` real bootstrap and read-only usage API expose recovery without modifying a GET | `request@298`、`readdir@300`、`runtime.model.usageStore.recordScenePromptReuse@301` 補助 `request@32`、`minimumSave@64` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 | `299 deepEqual(before.persistence, {available,message})`、`307 equal(readFile(path.join(absoluteRoot,archive),文字列), 文字列)` ／ 299–300,303–305,307 ／ 委譲 test/read-only-api.test.js:181,215–217,244–245,259,271,278 | 1 合格 |
| `310:1` stage 4 read-only catalogs and status expose current validated data | `request@312`、`request@333`、`validateGameConfiguration@357` 補助 `request@32`、`minimumSave@64` 接点 製品関数を直接呼出・HTTP呼出・待受・ファイルI/O・実ランタイム生成 条件・反復 349,376 | `313 equal(status.status, 200)`、`409 deepEqual(models, {enabled,currentModel,models,…})` ／ 313–314,334,336–338,342,346–347,378,386–388,391–397,400–402,405–406,409 ／ 委譲 test/read-only-api.test.js:60,181,215–217,244–245,259,271,278 | 1 合格 |
| `418:1` stage 4 save and album endpoints are read-only and bounded | `request@420`、`request@426`、`request@430` 補助 `request@32`、`minimumSave@64` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 | `421 equal(saves.slots.length, 10)`、`454 equal(missingWrite.status, 403)` ／ 421–424,427–431,434–440,442–443,445–446,448–449,452,454 ／ 委譲 test/read-only-api.test.js:181,215–217,244–245,259,271,278 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `assertCatalogCharacterIds@59` | `60 deepEqual(catalog.characters.map(関数), registry.entries.map(関数))` | 60 |
| `startStage4Server@136` | `181 equal(normalized.characterId, runtime.model.characterRegistry.defaultCharacterId)`、`259 rejects(validateSaveState(duplicateReadySave,runtime.model), 正規表現)`、`278 equal(….mediumMemory.pendingStreams[0].turns.length, 6)` | 181,215–217,244–245,259,271,278 |

### 起動・検査選択・検査基盤

入口、実行対象の集合、異常終了、所有資源の回収を判定する。設定値、構文・型、接続文字列、実プロセスの結果は観測層が異なる。 登録・展開元 192 箇所、実行イベント 220 件。

#### affected-tests.test.js

[基準版の試験](../../ゲーム本体/node-server/test/affected-tests.test.js)。直接import `../scripts/run-affected-tests.js`、`../scripts/run-fast-tests.js`、`../scripts/test-impact-map.js`。本文と配信物に共通するファイル名 `api-client.js`、`app-dialogs.js`、`asset-restriction-flow.js`、`asset-restrictions.js`、`audio.js`、`blackjack-flow.js`、`blackjack.js`、`casino-portrait.js`、`character-mentions.js`、`character-profiles.js`、`character-relationships.js`、`character-sessions.js`、`character-settings.js`、`character-visuals.js`、`chat-customization-draft.js`、`chat-customization-settings.js`、`chat-flow.js`、`chat-request.js`、`chat-start-flow.js`、`checkpoint-restore.js`、`collapsible-sections.js`、`customization-start-visual-editor.js`、`dialog-focus.js`、`grok-settings.js`、`high-low-flow.js`、`high-low.js`、`home-screen.js`、`important-memories.js`、`important-memory-state.js`、`item-registrations.js`、`medium-memories.js`、`medium-memory-state.js`、`medium-memory-summary-flow.js`、`participant-change-flow.js`、`player-profile.js`、`prompt-diagnostics.js`、`roulette-flow.js`、`roulette.js`、`save-data.js`、`save-flow.js`、`save-thumbnail.js`、`scene-images.js`、`story-flow.js`、`story-mode.js`、`synopsis.js`、`viewport.js`、`visual-context.js`、`world-events.js`、`world-settings.js`、`worldline-reset-flow.js`。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `27:1` chat-flow selects the story encounter case without broadening other chat paths | `chatRequest.nodeTests.includes@34`、`savePlan.nodeTests.includes@47` | `33 equal(previousChatFlowTests.length, 26)`、`59 equal(unknown.characterLifecycleRequired, true)` ／ 33–34,37–42,47–52,55–59 | 1 合格 |
| `62:1` situation tests supplement the existing per-path selections |  条件・反復 70,77 | `72 equal(plan.fullFallback, null)`、`92 ok(catalog.fullFallback)` ／ 72–75,79–81,84–85,87–88,91–92 | 1 合格 |
| `95:1` situation and audio changes select focused checks without losing checks for other inputs |  条件・反復 104,114,132 | `106 equal(sibling.nodeTests.length, 20)`、`158 deepEqual(….find(関数).args.slice(5), [文字列,文字列])` ／ 106–109,111–112,120–124,126–127,129,141–146,148–149,153–156,158 | 1 合格 |
| `161:1` both management frontends and shared local HTTP select transaction and startup checks |  条件・反復 163 | `170 ok(plan.nodeTests.includes(文字列), filePath)`、`172 equal(plan.validation, true)` ／ 170–172 | 1 合格 |
| `176:1` each migrated settings path selects the actual app confirmation integration test |  条件・反復 178 | `184 ok(plan.nodeTests.includes(文字列), target)`、`185 equal(plan.classifications.some(関数), false)` ／ 184–185 | 1 合格 |
| `189:1` new character profile modules select their direct and integration tests without unclassified fallback |  条件・反復 191 | `196 equal(plan.fullFallback, null)`、`199 ok(plan.nodeTests.includes(integration), target)` ／ 196–199 | 1 合格 |
| `207:1` viewport, app and the direct test select viewport recovery coverage |  条件・反復 209 | `211 ok(plan.nodeTests.includes(文字列), target)`、`212 equal(plan.classifications.some(関数), false)` ／ 211–212 | 1 合格 |
| `216:1` portrait outfit catalog and character entry points select connected registration, chat, save and image regressions |  条件・反復 222,225,228 | `219 equal(catalog.fullFallback, null)`、`232 deepEqual(direct.nodeTests, [file])` ／ 219–221,223,226,231–232 | 1 合格 |
| `236:1` visual outcome and reference modules select direct and connected behavior without generic fallback |  条件・反復 238,253,255,261 | `249 deepEqual(plan.classifications[0].ruleIds, [rule])`、`268 deepEqual(plan.nodeTests, [SpreadElement].sort(関数))` ／ 249–253,258–259,266–268 | 1 合格 |
| `272:1` mixed reference modules and new direct tests have known impact and select their behavioral checks |  条件・反復 274,281 | `276 equal(plan.fullFallback, null)`、`284 deepEqual(plan.nodeTests, [書式(name)])` ／ 276–279,283–284 | 1 合格 |
| `288:1` item modules individually select direct and persistence tests without generic fallback |  条件・反復 290,300 | `297 equal(plan.fullFallback, null)`、`300 ok(plan.nodeTests.includes(filename), 書式(target,filename))` ／ 297–300 | 1 合格 |
| `304:1` direct visual, read-only and chat customization tests join existing selections |  条件・反復 322,333 | `314 equal(plan.fullFallback, null)`、`333 equal(unrelated.nodeTests.includes(direct), false)` ／ 314–316,318–319,325–328,330,333 | 1 合格 |
| `336:1` F3 diagnostic and story cancellation paths select their direct browser observations independently |  条件・反復 338 | `346 ok(plan.nodeTests.includes(required), 書式(target,required))`、`347 equal(plan.fullFallback, null)` ／ 346–347 | 1 合格 |
| `351:1` common app dialogs have an explicit full selection without the unclassified browser rule | 登録引数 351–363 | `354 deepEqual(classification.ruleIds, [文字列])`、`362 ok(plan.nodeTests.includes(文字列))` ／ 354,357–362 | 1 合格 |
| `365:1` impact selection is deterministic, non-mutating, and composes the maximum area | 登録引数 365–390 | `374 deepEqual(input, snapshot)`、`382 deepEqual(POWER_SHELL_AREAS, [文字列,文字列,文字列,…])` ／ 374–382 | 1 合格 |
| `392:1` representative impact table covers UI, assets, chat, story, save, scene, and Grok |  条件・反復 509,512,514 | `511 equal(plan.area, area)`、`552 equal(commonDialogPlan.validation, true)` ／ 511–512,519–520,523–524,526,528–531,544–545,550–552 | 1 合格 |
| `555:1` direct tests are selected, coordination documents are ignored, and unknown paths fall back fully | 登録引数 555–582 | `558 deepEqual(direct.nodeTests, [文字列])`、`581 equal(unknown.area, 文字列)` ／ 558–560,568–570,578–581 | 1 合格 |
| `584:1` internal documents add no app checks alone or beside product code |  条件・反復 596,605,618 | `597 deepEqual(classifyPath(filePath).ruleIds, [文字列])`、`623 deepEqual(mixedActions, productActions)` ／ 597,599–603,606,609–610,612–613,619,623 | 1 合格 |
| `626:1` character lifecycle requirement composes true, false, and unknown safely |  条件・反復 635,658,667,676 | `637 equal(classifyPath(filePath).characterLifecycleRequired, false)`、`679 equal(plan.characterLifecycleRequired, true)` ／ 637–639,659–660,668–669,672–675,678–679 | 1 合格 |
| `683:1` listed and executed area commands skip character lifecycle only when explicitly safe |  条件・反復 685,706,725 | `697 deepEqual(areaAction.args.slice(-4), [文字列,plan.area,文字列,…])`、`762 ok(!….at(-…).includes(文字列))` ／ 697,702–704,718–720,738–739,742,745–746,749–750,752–754,759–760,762 | 1 合格 |
| `765:1` CSS, HTML, and direct Node changes retain their exact test selections | `saveOnly.nodeTests.includes@800` 条件・反復 780 | `788 equal(plan.fullFallback, null)`、`817 equal(infrastructure.characterLifecycleRequired, true)` ／ 788–791,793,799–805,808–812,815–817 | 1 合格 |
| `820:1` user guides select validation while product documents retain their own rules |  条件・反復 822,845 | `826 deepEqual(classifyPath(guidePath).ruleIds, [文字列])`、`857 equal(unknown.area, 文字列)` ／ 826,828–833,835,846,848–850,853–857 | 1 合格 |
| `860:1` placeholder portrait paths select their tests while similar unknown paths and neighboring guides retain full fallback |  条件・反復 862,882 | `867 deepEqual(classification.ruleIds, [文字列])`、`896 deepEqual(plan.nodeTests, available)` ／ 867–869,871–876,888–889,891–896 | 1 合格 |
| `900:1` blackjack paths select their exact responsibility tests and unknown neighbors fall back |  条件・反復 903,916 | `910 deepEqual(classification.ruleIds, [rule])`、`924 equal(plan.area, 文字列)` ／ 910–914,921–924 | 1 合格 |
| `928:1` roulette and shared portrait paths select exact tests while unknown neighbors fall back |  条件・反復 931,943 | `938 deepEqual(classifyPath(target).ruleIds, [rule])`、`944 deepEqual(plan.nodeTests, available)` ／ 938–941,944 | 1 合格 |
| `948:1` save thumbnail selects the existing save impact rule |  条件・反復 956 | `951 deepEqual(classifyPath(filePath).ruleIds, [文字列])`、`958 ok(plan.nodeTests.includes(name), name)` ／ 951–955,958 | 1 合格 |
| `962:1` a new browser JavaScript path uses the complete fallback until it gets an explicit rule |  条件・反復 964,966 | `968 deepEqual(classifyPath(file).ruleIds, target===文字列?分岐)`、`977 deepEqual(classifyPath(文字列).ruleIds, [文字列])` ／ 968,970–974,977 | 1 合格 |
| `980:1` selection infrastructure always falls back to the complete plan |  条件・反復 982 | `990 deepEqual(classification.ruleIds, [文字列])`、`995 equal(plan.area, 文字列)` ／ 990,992–995 | 1 合格 |
| `999:1` complete fallback uses validation and one all-area invocation with a clean PowerShell environment |  条件・反復 1001,1015 | `1008 ok(plan.fullFallback, changedPath)`、`1018 deepEqual(commandForPlan(plan,[changedPath]), commandForPlan(plan,[changedPath]))` ／ 1008,1010–1011,1013–1014,1016,1018 | 1 合格 |
| `1022:1` affected PowerShell actions use Windows PowerShell defaults instead of a PS7 module path |  接点 子プロセス 条件・反復 1027,1031,1039–1040 | `1033 match(output, 正規表現)`、`1037 match(process.env.PSModulePath, 正規表現)` ／ 1033–1035,1037 | 1 合格 |
| `1044:1` all current tracked paths have an explicit rule and no browser file falls into the generic bucket |  接点 子プロセス | `1048 deepEqual(classifications.filter(関数), [])`、`1049 deepEqual(classifications.filter(関数), [])` ／ 1048–1049 | 1 合格 |
| `1052:1` NUL name-status parsing keeps Japanese, spaces, deletions, renames, and copies | 登録引数 1052–1067 | `1059 deepEqual(parsed, [{status,oldPath},{status,oldPath},{status,score,oldPath,…},…])`、`1066 deepEqual(parseUntrackedZ(Buffer.from(文字列,文字列)), [{status,oldPath}])` ／ 1059,1065–1066 | 1 合格 |
| `1069:1` Git collection distinguishes staged-only from worktree plus untracked changes | `writeFile@1075`、`writeFile@1076`、`writeFile@1078` 接点 ファイルI/O・子プロセス 条件・反復 1081,1086 | `1083 ok(tracked.includes(文字列))`、`1107 deepEqual(flattenChangePaths(collectGitChanges({staged,cwd})), [文字列])` ／ 1083–1086,1095–1096,1099–1100,1104,1107 | 1 合格 |
| `1110:1` invalid CLI arguments are rejected before Git or test execution | 登録引数 1110–1113 | `1111 rejects(関数, 正規表現)`、`1112 rejects(関数, 正規表現)` ／ 1111–1112 | 1 合格 |
| `1131:1` execution uses argument arrays in the documented order and chooses concurrency one or two | 登録引数 1131–1155 | `1138 deepEqual(events.map(関数), [文字列,文字列,文字列,…])`、`1154 equal(multiple.find(関数).args[1], 文字列)` ／ 1138,1145–1147,1154 | 1 合格 |
| `1157:1` execution stops after the first child failure and preserves its exit code |  条件・反復 1162 | `1159 rejects(関数, 正規表現)`、`1170 deepEqual(labels, [文字列,文字列])` ／ 1159,1170 | 1 合格 |
| `1173:1` selected Node child rejects skip and todo before later actions | `writeFile@1178`、`writeFile@1196`、`spawnSync@1198` 接点 ファイルI/O・子プロセス 条件・反復 1188,1203–1204 | `1199 equal(result.error, undefined)`、`1211 doesNotMatch(multiple.stdout, 正規表現)` ／ 1199–1204,1208–1211 | 1 合格 |
| `1214:1` list and execution share the same existing-file syntax actions | 登録引数 1214–1236 | `1220 doesNotMatch(displayed, 正規表現)`、`1233 rejects(関数, 正規表現)` ／ 1220–1221,1227,1233 | 1 合格 |
| `1238:1` read failures are not treated as deleted files, and Git failures are non-zero errors | 登録引数 1238–1244 | `1239 rejects(関数, 正規表現)`、`1243 throws(関数)` ／ 1239,1243 | 1 合格 |
| `1246:1` main supports staged/list injection without executing tests for list mode | 登録引数 1246–1268 | `1264 equal(executed, false)`、`1267 equal(executed, true)` ／ 1264–1265,1267 | 1 合格 |
| `1270:1` planned paths reuse impact rules without collecting Git changes or executing tests | 登録引数 1270–1326 | `1276 deepEqual(parsed, {staged,list,plannedPaths})`、`1320 rejects(関数, 正規表現)`、`1325 rejects(関数, 正規表現)` ／ 1276,1314–1318,1320–1321,1324–1325 | 1 合格 |
| `1328:1` path normalization rejects unsafe paths | 登録引数 1328–1334 | `1329 equal(classifyPath(文字列).ignored, true)`、`1332 throws(関数, 正規表現)`、`1333 throws(関数, 正規表現)` ／ 1329–1333 | 1 合格 |
| `1336:1` selection imports do not create or read project fixtures | `readFile@1337` 接点 ファイルI/O | `1338 match(source, 正規表現)`、`1339 doesNotMatch(source, 正規表現)` ／ 1338–1339 | 1 合格 |
| `1343:1` synopsis implementations and exact type infrastructure paths select the compiler check |  条件・反復 1345,1354,1365 | `1351 equal(plan.fullFallback, null)`、`1373 ok(plan.nodeTests.includes(文字列), target)` ／ 1351–1352,1360–1363,1371–1373 | 1 合格 |
| `1378:1` start visual editor selects direct and app tests while similar unknown paths fall back | 登録引数 1378–1388 | `1381 equal(known.fullFallback, null)`、`1387 equal(unknown.fullFallback, 文字列)` ／ 1381–1385,1387 | 1 合格 |
| `1391:1` high-low paths select exact tests and unknown neighbors fall back |  条件・反復 1394,1403 | `1400 deepEqual(classifyPath(target).ruleIds, [rule])`、`1404 deepEqual(plan.nodeTests, available)` ／ 1400–1401,1404 | 1 合格 |

#### bootstrap.test.js

[基準版の試験](../../ゲーム本体/node-server/test/bootstrap.test.js)。直接import `../src/bootstrap/character-operation-guard.js`、`../src/bootstrap/cli.js`、`../src/bootstrap/paths.js`、`../src/bootstrap/runtime.js`、`../src/bootstrap/text.js`、`../src/domain/assets.js`、`../src/domain/character-profiles.js`、`../src/domain/settings.js`、`../src/domain/worlds.js`、`../src/main.js`、`../test-support/character-powershell-fixture.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/project-validation-fixture.js`。本文と配信物に共通するファイル名 `character-profiles.js`、`world-settings.js`。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `34:1` catalog startup retries only unreadable files and does not recover any catalog before all are classified | `createCleanupScope@36`、`createCharacterRuntimeFixture@38`、`createProjectPaths@41` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 製品関数を直接呼出・ファイルI/O・実ランタイム生成 条件・反復 49,58,64,69,81 | `66 ok(calls>=2)`、`73 rejects(main({projectRoot,argumentsList,output,…}), {code,message})`、`93 deepEqual(capture(), before)` ／ 66,73,77–78,82,91,93 | 1 合格 |
| `96:1` background catalog preserves the original order and validates each registration and retirement | `readJsonFile@97`、`readJsonFile@98`、`validateGameConfiguration@99` 接点 製品関数を直接呼出 条件・反復 135 | `101 deepEqual(backgroundIdsAtRevision(current.backgroundCatalog,1), baseIds)`、`149 throws(関数, {code})` ／ 101–103,116,118–120,132–134,149 | 1 合格 |
| `153:1` PowerShell validates changed background counts, paths, audio mappings and media integrity | `validationFixture@155`、`readJsonFile@157`、`config.backgroundSets.find@160` 補助 `validationFixture@test-support/project-validation-fixture.js:50`、`fixtureAssetPath@test-support/project-validation-fixture.js:30` 接点 ファイルI/O・子プロセス 条件・反復 164 | `177 equal(good.code, 0)`、`189 ok(bad.report.errors.some(関数))` ／ 177,186–189 | 1 合格 |
| `192:1` character profile limits reach runtime validation and reject incomplete or invalid rules | `readJsonFile@193`、`validateGameConfiguration@195`、`validateCharacterProfile@200` 接点 製品関数を直接呼出 条件・反復 199,203,208–209 | `197 deepEqual(rules, {maxDescriptionCharacters,maxPastExperienceCharacters})`、`201 throws(関数)`、`212 throws(関数, {code})` ／ 197–198,200–201,206,212 | 1 合格 |
| `279:1` project paths remain inside the game folder | `createProjectPaths@290`、`paths.saveRoot.startsWith@292` 接点 製品関数を直接呼出 | `280 throws(関数, {code})`、`292 ok(paths.saveRoot.startsWith(書式(gameRoot,path.sep)))` ／ 280,284,291–292 | 1 合格 |
| `295:1` UTF-8 BOM is supported and invalid required files stop bootstrap | `writeFile@314`、`readJsonFile@315`、`writeFile@320` 接点 ファイルI/O 条件・反復 302 | `315 deepEqual(readJsonFile(target,文字列), {message})`、`321 rejects(readJsonFile(invalidTarget,文字列), {code})`、`324 rejects(readJsonFile(path.join(temporaryDirectory,文字列),文字列), {code})` ／ 315,321,324 | 1 合格 |
| `330:1` the actual project configuration bootstraps without exposing secrets | `writeFile@334`、`bootstrapRuntime@346`、`createConsoleStartupSummary@354` 補助 `closeServer@237` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成 | `356 ok(runtime.configuration.summary.characterCount>0)`、`374 equal(文字列indiagnosticData, false)` ／ 356–365,371–374 | 1 合格 |
| `377:1` the character customization display and selection-description limits are fixed runtime rules | `readJsonFile@378`、`validateGameConfiguration@382`、`validateGameConfiguration@386` 接点 製品関数を直接呼出 条件・反復 383,394 | `382 doesNotThrow(関数)`、`386 throws(関数, {code})`、`398 throws(関数, {code})` ／ 382,386,390,398 | 1 合格 |
| `404:1` server configuration validation covers fields required by the browser | `readJsonFile@405`、`invalidConfigurations.push@413`、`invalidConfigurations.push@417` 接点 製品関数を直接呼出 条件・反復 435 | `436 throws(関数, {code})`、`440 doesNotThrow(関数)` ／ 436,440 | 1 合格 |
| `443:1` the replay queue setting cannot exceed the bounded runtime capacity | `readJsonFile@444`、`validateGameConfiguration@451`、`validateGameConfiguration@455` 接点 製品関数を直接呼出 条件・反復 448 | `451 doesNotThrow(関数)`、`455 throws(関数, {code})` ／ 451,455 | 1 合格 |
| `460:1` the failed medium-memory batch limit is fixed to the save-safe value | `readJsonFile@461`、`validateGameConfiguration@469` 接点 製品関数を直接呼出 条件・反復 466 | `465 equal(source.rules.mediumMemory.maxFailedBatches, 100)`、`469 throws(関数, {code})` ／ 465,469 | 1 合格 |
| `475:1` browser sources and identifier gates use searchable current contracts | `readFile@476`、`readFile@492` 接点 ファイルI/O 条件・反復 487 | `484 deepEqual(invalidControls, [])`、`493 doesNotMatch(sourceText, 正規表現)` ／ 484–485,493 | 1 合格 |
| `497:1` demo bootstrap starts and exits without an HTTP listener | `runMain@500` 補助 `runMain@257`、`closeServer@237` 接点 ファイルI/O | `510 equal(result.exitCode, 0)`、`513 equal(result.stderr, 文字列)` ／ 510–513 | 1 合格 |
| `516:1` Grok bootstrap reads keys from the environment without printing them | `runMain@520` 補助 `runMain@257`、`closeServer@237` 接点 ファイルI/O | `537 equal(result.exitCode, 0)`、`539 equal(書式(result.stdout,result.stderr).includes(secret), false)` ／ 537–539 | 1 合格 |
| `542:1` Grok bootstrap fails safely when its key is missing | `runMain@545` 補助 `runMain@257`、`closeServer@237` 接点 ファイルI/O | `553 notEqual(result.exitCode, 0)`、`554 match(result.stderr, 正規表現)` ／ 553–554 | 1 合格 |
| `557:1` an occupied port produces a stable startup error | `closeServer@559`、`runMain@561` 補助 `closeServer@237`、`runMain@257` 接点 ファイルI/O | `570 notEqual(result.exitCode, 0)`、`571 match(result.stderr, 正規表現)` ／ 570–571 | 1 合格 |
| `574:1` a bootstrap-only start is rejected before reading configuration when the same root is owned |  補助 `closeServer@237` 接点 ファイルI/O 条件・反復 578 | `580 rejects(execFileAsync(process.execPath,[fixtureMainPath,文字列,root,…]), 関数)` ／ 580 | 1 合格 |

#### check-js-syntax.test.js

[基準版の試験](../../ゲーム本体/node-server/test/check-js-syntax.test.js)。直接import `../scripts/check-js-syntax.js`。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `63:1` the helper checks each JavaScript file in all three directories once, including junctions | `readFile@69`、`runHelper@70`、`readFile@74` 補助 `runHelper@24` 接点 ファイルI/O・子プロセス | `65 equal(files.length, 3)`、`75 deepEqual(after, before)` ／ 65–66,71–73,75 | 1 合格 |
| `78:1` multiple syntax errors retain path, line and deterministic order after every child exits | `invalidPaths.map@84`、`readFile@84`、`invalidPaths.map@86` 補助 `runHelper@24` 接点 ファイルI/O・子プロセス 条件・反復 85,92 | `89 equal(first.code, 1)`、`95 match(first.stderr.slice(index), 正規表現)` ／ 89–90,94–95 | 1 合格 |
| `103:1` only unambiguous physical ES modules use the batch, with CLI-equivalent diagnostics | `writeFile@128`、`writeFile@132`、`runHelper@170` 補助 `runHelper@24` 接点 ファイルI/O・子プロセス 条件・反復 125,173 | `142 deepEqual(relativeNames(files), expectedFiles)`、`186 equal(…(…).toString().trim(), 文字列)` ／ 142,148–149,160,163,166–168,171,175,185–186 | 1 合格 |
| `189:1` Node-rejected package metadata retains the file diagnostic even after a valid batch | `writeFile@195`、`writeFile@200`、`runHelper@205` 補助 `runHelper@24` 接点 ファイルI/O・子プロセス 条件・反復 192,199,204,220 | `197 deepEqual(files, [file])`、`220 equal(result.message, expected.message)` ／ 197,203–205,218–220 | 1 合格 |
| `224:1` an unreadable batch member is checked by the CLI for its original read diagnostic | `writeFile@229`、`writeFile@230`、`spawn@231` 接点 ファイルI/O・子プロセス 条件・反復 237 | `239 equal(ready.toString().trim(), locked)`、`250 deepEqual(checkModuleBatch([file],packagePath), [file])` ／ 239–241,243–245,248,250 | 1 合格 |
| `253:1` the module batch rejects incomplete, duplicate, failed and timed-out child results after close | `spawn@268`、`spawn@269` 接点 子プロセス 条件・反復 256,277 | `265 rejects(checkModuleBatch(files,path.join(nodeRoot,文字列)), error)`、`277 notEqual(closed.signal, null)` ／ 265,274–277 | 1 合格 |
| `281:1` missing or empty targets and a failed child cannot report success |  接点 ファイルI/O 条件・反復 293 | `284 notEqual(failedChild.code, 0)`、`296 rejects(collectJavaScriptFiles(emptyRoot), 正規表現)`、`297 rejects(collectJavaScriptFiles(path.join(fixtureRoot,文字列)))` ／ 284–285,289–290,296–297 | 1 合格 |
| `300:1` the worker pool keeps at most four child processes active and waits for all outcomes | `spawn@307` 接点 子プロセス | `318 equal(peak, 4)`、`323 deepEqual(outcomes.filter(関数).map(関数), [文字列])` ／ 318–323 | 1 合格 |

#### cli.test.js

[基準版の試験](../../ゲーム本体/node-server/test/cli.test.js)。直接import `../src/bootstrap/cli.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `6:1` command line defaults match the current Node.js runtime contract |  接点 製品関数を直接呼出 | `8 equal(options.port, 8788)`、`20 equal(options.diagnosticLogDirectory, 文字列)` ／ 8–20 | 1 合格 |
| `23:1` command line accepts the runtime and test switches |  接点 製品関数を直接呼出 | `53 equal(options.port, 18788)`、`63 equal(options.chatCustomizationSettingsFile, 文字列)` ／ 53–63 | 1 合格 |
| `66:1` command line rejects unknown, duplicate, missing, and out-of-range values |  接点 製品関数を直接呼出 | `67 throws(関数, {code})`、`79 throws(関数, {code})` ／ 67,70,73,76,79 | 1 合格 |

#### full-node-suite.test.js

[基準版の試験](../../ゲーム本体/node-server/test/full-node-suite.test.js)。直接import `../scripts/run-full-node-tests.js`、`../test-support/scenario-concurrency.js`。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `11:1` full suite orders every discovered file and rejects empty or duplicate inputs | 登録引数 11–43 | `19 deepEqual(orderFiles(input), [文字列,文字列,文字列,…])`、`41 throws(関数)`、`42 throws(関数)` ／ 19,33,40–42 | 1 合格 |
| `45:1` full suite requires successful completion of each file and a successful summary | `runSuite@62`、`runner@62`、`runSuite@64` 条件・反復 53–54,56,58,63 | `50 equal(options.concurrency, 4)`、`64 equal(runSuite({files,rootDirectory,createRun,…}).success, false)` ／ 50–51,62,64。個別件数の和は候補2 | 1 合格 |
| `69:1` isolated Node children report case identities, aggregated failures, and startup phases | `writeFile@73`、`writeFile@75`、`writeFile@81` 接点 ファイルI/O・子プロセス 条件・反復 72,170,174–176 | `126 equal(passed.code, 0)`、`188 match(path.basename(root), 正規表現)` ／ 126–131,133–136,140–145,148,150–154,157,159–161,163–167,169,172–176,179–182,184–186,188 | 1 合格 |
| `195:1` scenario concurrency follows real CLI children and the full-suite runner | `writeFile@220`、`writeFile@241`、`spawn@251` 接点 ファイルI/O・子プロセス 条件・反復 200,206–207,260–261,268,274–275 | `196 equal(scenarioConcurrency([]), 2)`、`201 throws(関数, TypeError)`、`277 equal(result.code, mode===文字列?分岐)` ／ 196–199,201,208,267,270–275,277 | 1 合格 |
| `287:1` real Node children preserve atomic write and busy open diagnostics in stderr and owned reports | `writeFile@296`、`writeFile@318`、`spawn@338` 接点 ファイルI/O・子プロセス 条件・反復 295,359 | `344 equal(result.code, 1)`、`380 match(path.basename(root), 正規表現)` ／ 344,348–354,360–366,369–378,380 | 1 合格 |
| `385:1` real Node children report background apply discrepancies only on the corresponding failures | `writeFile@400`、`writeFile@475`、`writeFile@482` 接点 ファイルI/O・子プロセス 条件・反復 399,512,519,529 | `495 equal(result.code, 1)`、`531 rejects(lstat(path.join(testRunsRoot,name)), {code})`、`536 match(path.basename(root), 正規表現)` ／ 495,498–502,504,511,513–516,518,520,523–526,528,530–531,533,535–536 | 1 合格 |
| `541:1` failure reports bound the real fail events and discard private names, paths and invalid metadata | `runSuite@548` 条件・反復 547,549 | `559 equal(report.success, false)`、`579 equal(Object.hasOwn(classifyFailure(deep),文字列), false)` ／ 559,561–562,566–571,573,576–577,579 | 1 合格 |
| `582:1` Windows PowerShell joins a real Node child only after both pipes and the report | `writeFile@590`、`writeFile@591`、`writeFile@594` 接点 ファイルI/O・子プロセス 条件・反復 589,647 | `641 equal(result.code, 0)`、`646 match(path.basename(root), 正規表現)` ／ 641–644,646 | 1 合格 |
| `652:1` unverified reports and failing Node children retain their owned run | `writeFile@660`、`writeFile@661`、`writeFile@693` 接点 ファイルI/O・子プロセス 条件・反復 656,694,704 | `702 equal(result.code, 0)`、`709 match(path.basename(root), 正規表現)` ／ 702–703,705,709 | 1 合格 |
| `715:1` real Node workers start the four priority files first with process isolation | `writeFile@722`、`writeFile@726`、`spawn@728` 接点 ファイルI/O・子プロセス 条件・反復 720–721,737,748 | `740 deepEqual(started.sort(), …(…).map(関数).sort())`、`752 match(path.basename(root), 正規表現)` ／ 740,742,745–746,752 | 1 合格 |
| `758:1` a finished Node parent with inherited pipes still open is unconfirmed and retained | `writeFile@765`、`writeFile@791`、`spawn@794` 接点 ファイルI/O・子プロセス 条件・反復 763,803 | `799 equal(result.code, 0)`、`802 match(path.basename(root), 正規表現)` ／ 799–800,802 | 1 合格 |
| `808:1` PowerShell rejects a linked run parent without touching the target | `writeFile@814`、`writeFile@824`、`spawn@826` 接点 ファイルI/O・子プロセス 条件・反復 813 | `830 equal(result.code, 0)`、`834 match(path.basename(root), 正規表現)` ／ 830–832,834 | 1 合格 |
| `840:1` the suite entry rejects an existing report without overwriting it | `writeFile@846`、`readFile@850` 接点 ファイルI/O 条件・反復 845 | `848 rejects(main([report,id],{discover}), 正規表現)`、`852 match(path.basename(root), 正規表現)` ／ 848–850,852 | 1 合格 |
| `858:1` suite import is inert and its CLI rejects filters before creating files | `spawnSync@863`、`readdir@866`、`spawnSync@867` 接点 ファイルI/O・子プロセス 条件・反復 861 | `864 equal(imported.status, 0)`、`871 match(path.basename(root), 正規表現)` ／ 864–866,868–869,871 | 1 合格 |
| `877:1` failure classification keeps codes and source lines without assertion values |  条件・反復 887 | `882 deepEqual(result, {category,codes,line})`、`893 equal(Object.hasOwn(classifyFailure({…,…}),文字列), false)` ／ 882–884,893 | 1 合格 |
| `898:1` real entry preserves unowned runs and cleans only after ownership or non-all | `createHash@902`、`writeFile@924`、`writeFile@926` 接点 ファイルI/O・子プロセス 条件・反復 904–905,912,918,927,933,943,952,954,956,960,965,967 | `937 notEqual(withStart, helper)`、`953 rejects(readFile(nodeStartMarker), {code})`、`976 match(path.basename(root), 正規表現)` ／ 937–938,949–959,962–964,966–968,970–972,976 | 1 合格 |
| `981:1` cleanup validates all context paths before removing any owned data | `writeFile@997`、`writeFile@998`、`writeFile@1001` 接点 ファイルI/O・子プロセス 条件・反復 993–994,1032–1033,1047,1051 | `1040 equal(exited, 0)`、`1052 match(path.basename(root), 正規表現)` ／ 1040–1045,1052 | 1 合格 |

#### interactive-startup.test.js

[基準版の試験](../../ゲーム本体/node-server/test/interactive-startup.test.js)。直接import `../src/bootstrap/interactive-startup.js`。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `9:1` listening summary separates LAN and Tailscale Serve startup | 登録引数 9–40 | `21 equal(lan.localUrl, 文字列)`、`34 deepEqual(tailscale.lines, [文字列,文字列,文字列,…])` ／ 21–22,34 | 1 合格 |
| `42:1` the Windows game page opener uses the fixed local URL without blocking | `openLocalGamePage@48`、`openLocalGamePage@61` | `55 equal(opened, true)`、`61 equal(openLocalGamePage(文字列,{platform,spawnProcess}), false)` ／ 55–59,61 | 1 合格 |

#### project-validation-runtime.test.js

[基準版の試験](../../ゲーム本体/node-server/test/project-validation-runtime.test.js)。直接import `../test-support/project-validation-fixture.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `49:1` syntax diagnostic matching restores display wraps and preserves targets, lines, and order |  条件・反復 55,60 | `54 doesNotThrow(関数)`、`73 throws(関数, {code})` ／ 54,58,73 ／ 委譲 test/project-validation-runtime.test.js:44 | 1 合格 |
| `78:1` a Node.js syntax violation retains the existing immediate PowerShell failure boundary | `runValidation@82`、`readFile@88`、`writeFile@94` 補助 `runValidation@13` 接点 ファイルI/O 条件・反復 81,89 | `83 equal(result.code, 1)`、`98 doesNotMatch(mixed.stdout+mixed.stderr, 正規表現)` ／ 83,85,92,96,98 ／ 委譲 test/project-validation-runtime.test.js:44 | 1 合格 |
| `107:1` a scripts directory syntax violation retains the immediate failure boundary | `runValidation@111` 補助 `runValidation@13` 接点 ファイルI/O 条件・反復 110 | `112 equal(result.code, 1)`、`114 doesNotMatch(result.stdout, 正規表現)` ／ 112,114 ／ 委譲 test/project-validation-runtime.test.js:44 | 1 合格 |
| `120:1` multiple Node syntax errors reach the PowerShell entry in path order | `runValidation@129` 補助 `runValidation@13` 接点 ファイルI/O 条件・反復 125,128,134 | `130 equal(result.code, 1)`、`132 doesNotMatch(result.stdout, 正規表現)` ／ 130,132 ／ 委譲 test/project-validation-runtime.test.js:44 | 1 合格 |
| `140:1` the real entry fails immediately when the syntax helper is missing | `readFile@142`、`runValidation@145` 補助 `runValidation@13` 接点 ファイルI/O 条件・反復 144 | `146 equal(result.code, 1)`、`148 doesNotMatch(result.stdout, 正規表現)` ／ 146–148 | 1 合格 |
| `154:1` validation rejects a missing, BOM-less or invalid character guard module | `readFile@156`、`runValidation@162` 補助 `runValidation@13` 接点 ファイルI/O 条件・反復 157–160 | `163 equal(result.code, 1)`、`164 match(result.stdout+result.stderr, 正規表現)` ／ 163–164 | 1 合格 |
| `172:1` validation requires the character id validator entry | `readFile@174`、`runValidation@177` 補助 `runValidation@13` 接点 ファイルI/O 条件・反復 176 | `178 equal(result.code, 1)`、`179 match(result.stdout, 正規表現)` ／ 178–179 | 1 合格 |
| `185:1` validation requires the relocated character tools and guides | `readFile@203`、`removed.set@205`、`runValidation@207` 補助 `runValidation@13` 接点 ファイルI/O 条件・反復 200–201,209,216 | `208 equal(result.code, 1)`、`213 ok(result.stdout.includes(diagnostic), diagnostic)` ／ 208,213 | 1 合格 |
| `220:1` validation checks the relative links in the character management guide | `readFile@222`、`runValidation@230` 補助 `runValidation@13` 接点 ファイルI/O 条件・反復 223 | `228 notEqual(broken, original.toString(文字列))`、`232 match(result.stdout, 正規表現)` ／ 228,231–232 | 1 合格 |
| `238:1` a composite fixture reaches each responsibility in the original diagnostic order | `mutable.set@247`、`readFile@247`、`fixtureAssetPath@250` 補助 `fixtureAssetPath@test-support/project-validation-fixture.js:30`、`runValidation@13` 接点 ファイルI/O 条件・反復 240,274,288,295 | `276 equal(result.code, 1)`、`290 ok(index>previousIndex, 書式(message,result.stdout,result.stderr))` ／ 276,290 ／ 委譲 test/project-validation-runtime.test.js:17,19–20 | 1 合格 |
| `299:1` the entry rejects a missing, non-BOM, or syntactically invalid split validation file before running checks | `readFile@302`、`runValidation@305`、`runValidation@310` 補助 `runValidation@13` 接点 ファイルI/O | `306 equal(result.code, 1)`、`320 match(result.stdout, 正規表現)` ／ 306–307,311–312,319–320 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `compareBaseline@14` | `17 equal(baseline.code, current.code)`、`20 equal(baseline.stderr, current.stderr)` | 17,19–20 |
| `assertSyntaxDiagnosticOrder@36` | `44 ok(match&&match.index>previousIndex, stderr)` | 44 |

#### project-validation.test.js

[基準版の試験](../../ゲーム本体/node-server/test/project-validation.test.js)。直接import `../test-support/project-validation-fixture.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `98:1` the real PowerShell entry validates a warning-free synthetic project from another working directory | `readdir@108`、`readFile@110`、`readFile@111` 補助 `runValidation@27` 接点 ファイルI/O 条件・反復 109 | `108 deepEqual(readdir(fixtureTests).sort(), expectedTests)`、`122 match(result.stdout, 正規表現)` ／ 108,110,115–116,118,120–122 ／ 委譲 test/project-validation.test.js:42,56,58–59 | 1 合格 |
| `126:1` CC BY audio credits accept PeriTune while preserving the OtoLogic requirement | `readFile@129`、`writeFile@135`、`fixture.runResponsibilities@137` 接点 ファイルI/O 条件・反復 136 | `133 ok(otoLogicTrack)`、`140 match(rejected.report.errors[0], 正規表現)` ／ 133,138–140 | 1 合格 |
| `146:1` omitted package selection IDs remain compatible with normalized runtime settings | `readFile@147`、`readFile@158`、`writeFile@162` 接点 ファイルI/O 条件・反復 163 | `165 equal(result.code, 0)`、`167 deepEqual(result.report.warnings, [])` ／ 165–167 | 1 合格 |
| `173:1` fixture asset path rejects non-owned path syntax without file operations | `fixtureAssetPath@176` 補助 `fixtureAssetPath@test-support/project-validation-fixture.js:30` 条件・反復 174 | `176 throws(関数, 正規表現)` ／ 176 | 1 合格 |
| `180:1` fixture preparation rejects escaping background and audio paths before writing assets | `fixtureAssetPath@186`、`fixtureAssetPath@187`、`writeFile@189` 補助 `fixtureAssetPath@test-support/project-validation-fixture.js:30`、`validationFixture@test-support/project-validation-fixture.js:50` 接点 ファイルI/O・子プロセス 条件・反復 191–193,198,200 | `186 equal(fixtureAssetPath(parent,文字列), fixtureAssetPath(parent,文字列))`、`201 rejects(subject.createFixture(2,config), 正規表現)`、`210 rejects(readdir(path.dirname(missing)), {code})` ／ 186,201–205,209–210 | 1 合格 |
| `218:1` valid one- and two-character fixtures report counts independently of the current population | `validationFixture@220`、`one.createFixture@222`、`one.runValidation@224` 補助 `validationFixture@test-support/project-validation-fixture.js:50`、`fixtureAssetPath@test-support/project-validation-fixture.js:30` 接点 ファイルI/O・子プロセス 条件・反復 221 | `223 equal(counts.characters, 1)`、`234 equal(fixtureExpectedCounts.characters, 2)` ／ 223,225,227–229,234 ／ 委譲 test/project-validation.test.js:42,47–50 | 1 合格 |
| `238:1` the argument-free entry remains connected to the BAT and both character management scripts | `readFile@239`、`readFile@240`、`readFile@241` 接点 ファイルI/O 条件・反復 245 | `243 match(entry.replace(正規表現,文字列), 正規表現)`、`246 match(source, 正規表現)` ／ 243–244,246 | 1 合格 |
| `250:1` warning-only storage and unreferenced assets remain unchanged and keep exit code zero | `runValidation@259` 補助 `runValidation@27` 接点 ファイルI/O 条件・反復 257 | `260 equal(result.code, 0)`、`266 deepEqual(after, before)` ／ 260–263,266 ／ 委譲 test/project-validation.test.js:56,58–59 | 1 合格 |
| `273:1` stylesheet validation keeps one real entry check and detects missing and empty CSS through its real responsibility | `readFile@276`、`readFile@277`、`runValidation@280` 補助 `runValidation@27` 接点 ファイルI/O 条件・反復 278 | `281 equal(result.code, 1)`、`297 deepEqual(snapshotFiles(fixtureRoot), before)` ／ 281–282,287–290,294–297 | 1 合格 |
| `304:1` the real validator rejects JPEG bytes in a background PNG path and accepts PNG bytes there | `readFile@305`、`readFile@307`、`runValidation@311` 補助 `runValidation@27` 接点 ファイルI/O 条件・反復 310 | `312 equal(result.code, 1)`、`320 doesNotMatch(valid.stdout, 正規表現)` ／ 312–314,319–320 | 1 合格 |
| `323:1` real project validation rejects an initial background outside its set | `readFile@325`、`runValidation@333` 補助 `runValidation@27` 接点 ファイルI/O 条件・反復 332 | `329 ok(outside)`、`335 match(result.stdout, 正規表現)` ／ 329,334–335 | 1 合格 |
| `341:1` invalid JSON is detected by the real entry without manufacturing expectations from its output | `readFile@343`、`runValidation@346` 補助 `runValidation@27` 接点 ファイルI/O 条件・反復 345 | `347 equal(result.code, 1)`、`349 match(result.stdout, 正規表現)` ／ 347–349 ／ 委譲 test/project-validation.test.js:56,58–59 | 1 合格 |
| `357:1` optional portraits accept a normal-only default and detect source-only, runtime-only and invalid subsets | `readFile@359`、`readFile@364`、`removed.set@374` 補助 `expectedCountsForFixture@test-support/project-validation-fixture.js:13` 接点 ファイルI/O 条件・反復 368–369,371–373,385–388,403,419 | `400 equal(mismatch.code, 1)`、`414 match(result.report.errors.join(文字列), diagnostic)` ／ 400–401,413–414 ／ 委譲 test/project-validation.test.js:47–50 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `assertReportedCounts@33` | `42 deepEqual(counts, [expected])` | 42 |
| `assertResponsibilityCounts@46` | `47 equal(result.code, 0)`、`50 equal(result.report[name], count)` | 47–50 |
| `compareBaseline@53` | `56 equal(baseline.code, current.code)`、`59 equal(baseline.stderr, current.stderr)` | 56,58–59 |

#### runtime-settings.test.js

[基準版の試験](../../ゲーム本体/node-server/test/runtime-settings.test.js)。直接import `../src/api/game-api.js`、`../src/bootstrap/cli.js`、`../src/bootstrap/runtime.js`、`../src/domain/settings.js`、`../src/http/server.js`、`../src/services/runtime-settings-store.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `26:1` unreadable runtime settings protect both HTTP updates until a restart | `createCleanupScope@28`、`createCharacterRuntimeFixture@30`、`readFile@35` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`createCharacterRuntimeFixture@test-support/character-runtime-fixture.js:101` 接点 ファイルI/O・製品関数を直接呼出・実ランタイム生成・HTTP呼出・待受 条件・反復 53,55,60,65,70,72,75,92 | `74 equal(before.realTime.enabled, false)`、`99 equal(JSON.parse(readFile(file,文字列)).realTimeEnabled, false)` ／ 74,80,82–83,85–87,93–95,97–99 | 1 合格 |
| `124:1` runtime setting snapshot keeps stored and startup-effective values separate |  条件・反復 164,167 | 下位ケースの成否を集約 165 | 1 合格 |
| `165:11` item.name | `createFixture@166`、`writeFile@168`、`readSnapshot@170` 補助 `createFixture@103`、`readSnapshot@115` 接点 ファイルI/O 外側反復 164 条件・反復 167 | `171 equal(snapshot.stored.grokModel, item.expectedStoredModel)`、`174 equal(snapshot.effective.realTimeEnabled, item.expectedRealTime)` ／ 171–174 | 4 合格 5b47310be574, 30e05f333871, 40aba9d3dd3a, 0aec26a30ade |
| `179:1` unrelated setting updates do not reapply or persist the startup environment model | `createFixture@180`、`writeFile@181`、`readSnapshot@186` 補助 `createFixture@103`、`readSnapshot@115` 接点 ファイルI/O | `194 equal(store.state.grokModel, 文字列)`、`218 equal(restarted.effective.grokModelSource, environment)` ／ 194–195,197,202–203,207,212–213,216–218 | 1 合格 |
| `222:1` committed settings do not reread the primary or lose the other setting | `createFixture@223`、`writeFile@224`、`readSnapshot@225` 補助 `createFixture@103`、`readSnapshot@115` 接点 ファイルI/O 条件・反復 230–231,234,241,251,258 | `242 deepEqual(store.setGrokModel(文字列), {model})`、`270 rejects(store.setRealTimeEnabled(false), 正規表現)`、`275 equal(store.state.realTimeEnabled, false)` ／ 242–246,248,259–260,262–264,266–267,270–272,275 | 1 合格 |

#### script-function-source.test.js

[基準版の試験](../../ゲーム本体/node-server/test/script-function-source.test.js)。直接import `../test-support/script-function-source.js`。VMで配信スクリプトまたは抜き出した関数を評価。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `8:1` script function extraction ignores literal/comment delimiters and handles default parameters | `vm.runInNewContext@25` 接点 VM 条件・反復 20 | `24 equal(extracted, declaration)`、`25 equal(vm.runInNewContext(書式(extracted),{}), 3)` ／ 24–25 | 1 合格 |
| `29:1` script extraction refuses missing, invalid, ambiguous and unsupported targets without executing input |  条件・反復 30,35,40 | `34 throws(関数, 正規表現)`、`49 equal(extractScriptFunctionSource(文字列,文字列), 文字列)` ／ 34,39,45–49 | 1 合格 |
| `52:1` template interpolation distinguishes named expressions from declarations in real blocks |  条件・反復 53,57,65 | 下位ケースの成否を集約 53 | 1 合格 |
| `53:46` prefix?分岐 | `vm.runInNewContext@56`、`vm.runInNewContext@68` 接点 VM 外側反復 53 条件・反復 57,65 | `56 equal(vm.runInNewContext(書式(expression)), undefined)`、`61 throws(関数, 正規表現)`、`68 equal(vm.runInNewContext(書式(extracted)), 3)` ／ 56,61,67–68 | 2 合格 75c75efe327a, 2d4a6334d2f2 |
| `73:1` real app extraction accepts harmless edits and keeps behavioral miswiring observable | `readFile@74`、`vm.runInNewContext@79` 接点 ファイルI/O・VM 条件・反復 87 | `80 equal(fn(), true)`、`88 throws(関数, {name})` ／ 80,82,85,88 | 1 合格 |

#### shutdown.test.js

[基準版の試験](../../ゲーム本体/node-server/test/shutdown.test.js)。直接import `../src/api/game-api.js`、`../src/bootstrap/character-operation-guard.js`、`../src/bootstrap/runtime.js`、`../src/bootstrap/shutdown.js`、`../src/http/server.js`、`../src/main.js`、`../src/services/request-replay-cache.js`、`../test-support/character-runtime-fixture.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `28:1` main holds the shared guard through a disconnected save and detached replay work | `createMainFixture@29`、`createSignalProcess@30`、`createDeferred@31` 補助 `createMainFixture@208`、`createSignalProcess@189` 接点 実ランタイム生成・HTTP呼出・待受・ファイルI/O 条件・反復 46,57,65–66,90,100,162 | `128 fail(文字列+JSON.stringify(response))`、`152 rejects(acquireCharacterOperationGuard(fixture.projectRoot), {code})`、`164 equal(readFile(replayFile,文字列), committed)` ／ 128,151–153,156,158,163–164 | 1 合格 |
| `333:1` shutdown request preserves the first reason until one reverse cleanup run | `createShutdownCoordinator@334`、`coordinator.request@343`、`coordinator.request@344` | `343 equal(coordinator.request(文字列), true)`、`365 throws(関数, {message})` ／ 343–350,357,360,365 | 1 合格 |
| `370:1` process signals request cleanup without consuming its registered tasks | `createShutdownCoordinator@371`、`createSignalProcess@372` 補助 `createSignalProcess@189` | `381 equal(coordinator.signal.aborted, true)`、`391 equal(processObject.listenerCount(文字列), 0)` ／ 381–385,388,390–391 | 1 合格 |
| `394:1` shutdown reports cleanup failures after attempting every task | `createShutdownCoordinator@395` | `405 rejects(coordinator.shutdown(文字列), AggregateError)`、`406 deepEqual(events, [文字列,文字列])` ／ 405–406 | 1 合格 |
| `409:1` main cleans a runtime returned after a stop request without starting HTTP | `createMainFixture@410`、`createSignalProcess@411`、`createObservation@412` 補助 `createMainFixture@208`、`createSignalProcess@189` 接点 実ランタイム生成・ファイルI/O 条件・反復 438 | `444 equal(startCalls, 0)`、`449 equal(processObject.listenerCount(文字列), 0)` ／ 444–449 | 1 合格 |
| `456:1` main closes an actual listener acquired before its start function returns | `createMainFixture@457`、`createSignalProcess@458`、`createObservation@459` 補助 `createMainFixture@208`、`createSignalProcess@189` 接点 実ランタイム生成・HTTP呼出・待受・ファイルI/O 条件・反復 486 | `488 equal(resources.server.server.listening, true)`、`496 deepEqual(observation.cleanupEvents, [文字列,文字列])` ／ 488,493–496 ／ 委譲 test/shutdown.test.js:327 | 1 合格 |
| `504:1` main waits for a pending startup diagnostic before closing owned resources | `createMainFixture@505`、`createSignalProcess@506`、`createObservation@507` 補助 `createMainFixture@208`、`createSignalProcess@189` 接点 実ランタイム生成・HTTP呼出・待受・ファイルI/O 条件・反復 538 | `540 equal(resources.server.server.listening, true)`、`557 equal(observation.diagnostics[1].runtimeData.shutdownReason, 文字列)` ／ 540,545–548,553,557 ／ 委譲 test/shutdown.test.js:327 | 1 合格 |
| `568:1` main keeps shutdown handlers through ready-state cleanup and releases the port | `createMainFixture@569`、`createSignalProcess@570`、`createObservation@571` 補助 `createMainFixture@208`、`createSignalProcess@189` 接点 実ランタイム生成・HTTP呼出・待受・ファイルI/O 条件・反復 578,609 | `611 equal(resources.server.server.listening, true)`、`612 rejects(acquireCharacterOperationGuard(fixture.projectRoot), {code})`、`631 equal(observation.diagnostics[1].runtimeData.shutdownReason, 文字列)` ／ 611–612,616–619,624–627,631 ／ 委譲 test/shutdown.test.js:327 | 1 合格 |
| `643:1` main rejects after a cleanup failure but still closes the listener and writes the stop diagnostic | `createMainFixture@644`、`createSignalProcess@645`、`createObservation@646` 補助 `createMainFixture@208`、`createSignalProcess@189` 接点 実ランタイム生成・HTTP呼出・待受・ファイルI/O 条件・反復 654,680 | `683 rejects(completion, AggregateError)`、`696 equal(observation.diagnostics[1].runtimeData.shutdownReason, 文字列)` ／ 683,685–687,692,696 ／ 委譲 test/shutdown.test.js:327 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `assertPortCanRebind@321` | `327 equal(rebound.server.listening, true)` | 327 |

#### source-contracts-mutations.test.js

[基準版の試験](../../ゲーム本体/node-server/test/source-contracts-mutations.test.js)。直接import `../test-support/source-contracts-fixture.js`。本文と配信物に共通するファイル名 `character-sessions.js`、`chat-flow.js`、`chat-start-flow.js`、`medium-memory-summary-flow.js`、`player-profile.js`、`save-data.js`、`save-flow.js`、`story-flow.js`、`story-mode.js`、`worldline-reset-flow.js`。VMで配信スクリプトまたは抜き出した関数を評価。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `26:1` static responsibility sections tolerate harmless chat connection rewrites | `createStaticRunner@27`、`runStatic@51` | `32 ok(match, 文字列)`、`52 equal(result.code, 0)` ／ 32,48,52 | 1 合格 |
| `55:1` static responsibility sections tolerate harmless load connection rewrites | `createStaticRunner@56`、`rewriteAppFunction@58`、`runStatic@77` 補助 `rewriteAppFunction@130` | `64 ok(match, 文字列)`、`78 equal(appResult.code, 0)` ／ 64,74,78 ／ 委譲 test/source-contracts-mutations.test.js:132,136,138 | 1 合格 |
| `81:1` static responsibility sections tolerate harmless save confirmation rewrites | `createStaticRunner@82`、`runStatic@103` | `87 ok(start>=0&&end>start)`、`104 equal(result.code, 0)` ／ 87,90,104 | 1 合格 |
| `107:1` static responsibility sections tolerate harmless delete and list rewrites | `createStaticRunner@108`、`runStatic@126` | `112 ok(start>=0&&end>start)`、`127 equal(result.code, 0)` ／ 112,118,127 | 1 合格 |
| `166:1` app checkpoint connection tests detect bypassed preparation and restoration | `runStateBehavior@174` 補助 `runStateBehavior@142` 接点 子プロセス 条件・反復 167 | `175 notEqual(result.code, 0)`、`176 match(result.output, 正規表現)` ／ 175–176 | 1 合格 |
| `181:1` six state groups tolerate equivalent local rewrites in behavior and real static sections | `createStaticRunner@182`、`rewriteAppFunction@184`、`rewriteAppFunction@188` 補助 `rewriteAppFunction@130`、`runStateBehavior@142` 接点 子プロセス 条件・反復 197,207 | `206 equal(staticResult.code, 0)`、`211 match(result.output, 正規表現)` ／ 206,210–211 ／ 委譲 test/source-contracts-mutations.test.js:132,136,138 | 1 合格 |
| `226:3` state behavior detects [label] without source spelling assertions | `rewriteAppFunction@228`、`runStateBehavior@229` 補助 `rewriteAppFunction@130`、`runStateBehavior@142` 接点 子プロセス 外側反復 225 | `230 notEqual(result.code, 0)`、`232 doesNotMatch(result.output, 正規表現)` ／ 230–232 ／ 委譲 test/source-contracts-mutations.test.js:132,136,138 | 7 合格 7602fdbc2d41, 69433cbe7aa0, 2d64c8cef336, 4e274b694000, 9a8c4ab1bc46, 070aecd3217a, 50ab89acaaa3 |
| `237:1` story connections tolerate local rewrites in behavior and real static sections | `createStaticRunner@238`、`rewriteAppFunction@251`、`rewriteAppFunction@253` 補助 `rewriteAppFunction@130`、`runStateBehavior@142` 接点 子プロセス 条件・反復 240,267 | `266 equal(result.code, 0)`、`270 match(behavior.output, 正規表現)` ／ 266,269–270 ／ 委譲 test/source-contracts-mutations.test.js:132,136,138 | 1 合格 |
| `288:3` story behavior detects [label] at its intended assertion | `rewriteAppFunction@292`、`runStateBehavior@297` 補助 `rewriteAppFunction@130`、`runStateBehavior@142` 接点 子プロセス 外側反復 287 | `290 ok(source.includes(search))`、`302 match(result.output, 正規表現)` ／ 290,298–302 ／ 委譲 test/source-contracts-mutations.test.js:132,136,138 | 10 合格 6184753fea83, 3c0086b17589, 97dce2ff1819, 52f0033632b3, 2080fae5a178, 03e3cc47404a, 2dc19c512bfc, 08f5fe23459d, 05ae4a01ee61, 7937aa4703fe |
| `307:1` assembled story send detects a disconnected scene public entry | `runStateBehavior@314` 補助 `runStateBehavior@142` 接点 子プロセス | `310 ok(source.includes(marker))`、`319 match(result.output, 正規表現)` ／ 310,317–319 | 1 合格 |
| `333:1` PowerShell requires the initial focus heading and closing tag of the target dialog | `createStaticRunner@334`、`runStatic@335`、`runStatic@349` 条件・反復 337 | `336 equal(normal.code, 0)`、`351 match(書式(result.stdout,result.stderr), 正規表現)` ／ 336,343,345,347,350–351 | 1 合格 |
| `356:3` [section] reports its representative source violation | `createStaticRunner@357`、`runStatic@358` 外側反復 355 | `359 notEqual(result.code, 0)`、`360 match(書式(result.stdout,result.stderr), new RegExp)` ／ 359–360 | 7 合格 1722fced6a8f, e040c46796ef, ec782d8da98f, 84ba3e543e21, fc96f3fcf0c3, 3924b27fe4c9, b5be6efc08f1 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `module/hook` | `21 equal(path.dirname(resolved), path.resolve(testRunsRoot))`、`22 match(path.basename(resolved), 正規表現)` | 21–22 |
| `rewriteAppFunction@130` | `132 ok(declaration, 書式(name))`、`138 notEqual(changed, match[0])` | 132,136,138 |

#### source-contracts.test.js

[基準版の試験](../../ゲーム本体/node-server/test/source-contracts.test.js)。直接import `../src/bootstrap/cli.js`、`../test-support/source-contracts-fixture.js`。本文と配信物に共通するファイル名 `adventure-settings.js`、`album.js`、`asset-restrictions.js`、`character-profiles.js`、`character-relationships.js`、`character-settings.js`、`important-memories.js`、`item-registrations.js`、`player-profile.js`、`prompt-diagnostics.js`、`save-data.js`、`scene-images.js`、`secret-profile.js`、`world-settings.js`。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `20:1` every dialog names its own unique meaningful heading | `readFile@21` 接点 ファイルI/O 条件・反復 28 | `23 equal(new Set.size, ids.length)`、`36 ok(…[…].replace(正規表現,文字列).trim(), 書式(id))` ／ 23,25–27,31–32,35–36 | 1 合格 |
| `40:1` PowerShell catalog defaults agree with Node CLI and explicit paths keep their parameter forwarding | `readFile@41`、`writePowerShell@43`、`writePowerShell@79` 補助 `writePowerShell@test-support/source-contracts-fixture.js:9` 接点 ファイルI/O・製品関数を直接呼出 条件・反復 100 | `81 equal(result.code, 0)`、`106 throws(関数, assert.AssertionError)` ／ 81,86–87,91,98–99,104,106 | 1 合格 |
| `110:1` only the planned editor fields gain a Tab outline, with compact ending inputs and no glow | `readFile@111` 接点 ファイルI/O | `115 ok(match, selector)`、`135 doesNotMatch(css.replace(tabRule[0],文字列), 正規表現)` ／ 115,118–120,122,124,126,132–135 | 1 合格 |
| `158:1` representative audio GET uses the default background track and restores progress on success and failure | `writePowerShell@160`、`runPowerShell@234` 補助 `writePowerShell@test-support/source-contracts-fixture.js:9` 接点 ファイルI/O | `235 equal(result.code, 0)` ／ 235 | 1 合格 |
| `238:1` configuration area accepts changing revisions and rosters while rejecting broken contracts | `writePowerShell@315`、`writeFile@379`、`runPowerShell@380` 補助 `writePowerShell@test-support/source-contracts-fixture.js:9` 接点 ファイルI/O 条件・反復 270–271,277,284,292,301,388,391 | `385 equal(result.code, 0)`、`393 ok(observed[index].message.includes(expected.message), 書式(expected.name,observed[index].message))` ／ 385,387,389–390,392–393 | 1 合格 |
| `399:1` configuration area accepts individual breathing settings and rejects invalid definitions even while disabled | `writePowerShell@465`、`writeFile@530`、`runPowerShell@531` 補助 `writePowerShell@test-support/source-contracts-fixture.js:9` 接点 ファイルI/O 条件・反復 416–417,419,427,431,440–441,447,458,541,545 | `538 equal(result.code, 0)`、`545 match(observed[index].message, 正規表現)` ／ 538,540,542–545 | 1 合格 |
| `551:1` stylesheet contract detects order, missing group, empty body and moved image URL | `createStaticRunner@552`、`runStatic@562` 条件・反復 561 | `563 notEqual(result.code, 0)`、`564 match(result.stdout+result.stderr, message)` ／ 563–564 | 1 合格 |
| `568:1` character-choice preview keeps the home image behind lazy transparent thumbnails | `readFile@569`、`readFile@570` 接点 ファイルI/O | `573 ok(start>=0&&end>start, 文字列)`、`586 match(cssSource, 正規表現)` ／ 573,575–578,582,586 | 1 合格 |
| `599:1` secret profile masters and character cards keep compact checkbox styling | `readFile@601`、`readFile@602`、`readFile@603` 接点 ファイルI/O | `605 match(indexContent, 正規表現)`、`625 equal(Chain, 文字列)` ／ 605,607–610,614,616–617,619–621,623–625 | 1 合格 |
| `628:1` adventure block cards share compact controls without retaining old block actions | `readFile@630`、`readFile@631`、`readFile@632` 接点 ファイルI/O 条件・反復 666 | `636 match(indexContent, 正規表現)`、`667 ok(oneColumnBreakpoints.every(関数), 書式(width))` ／ 636–640,644–645,647,649,651,653,655–656,659,665,667 | 1 合格 |
| `971:1` important memory dialog keeps the selected panel as the remaining-height scroll region | `readImportantMemorySources@972`、`readImportantMemorySources@986`、`readImportantMemorySources@999` 補助 `readImportantMemorySources@945`、`readPersistentActionSources@958` 接点 ファイルI/O | `973 doesNotThrow(関数)`、`1000 throws(関数, 正規表現)`、`1016 throws(関数, 正規表現)` ／ 973,987,1000,1016 ／ 委譲 test/source-contracts.test.js:680–682,687–692,696,701,709,722–724,730–731,735–736,739–744,747–750,753–754,756–758,760–762,764–766,779,784,788,792,794,808,822,830–831,834–835,840–841,847,854,863,884,900,905–906,913,918,920,922–923,925,928,930,932–935,939 | 1 合格 |
| `1028:1` persistent action dialogs keep footer actions visible without selector-order coupling | `readPersistentActionSources@1029`、`readPersistentActionSources@1047`、`readPersistentActionSources@1060` 補助 `readPersistentActionSources@958` 接点 ファイルI/O | `1030 doesNotThrow(関数)`、`1061 throws(関数, 正規表現)` ／ 1030,1048,1061 ／ 委譲 test/source-contracts.test.js:722–724,730–731,735–736,739–744,747–750,753–754,756–758,760–762,764–766,779,784,788,792,794,808,822,830–831,834–835,840–841,847,854,863,884,900,905–906,913,918,920,922–923,925,928,930,932–935,939 | 1 合格 |
| `1073:1` all dialogs use the shared non-tabbed initial focus contract | `readFile@1092`、`readFile@1099`、`readFile@1128` 接点 ファイルI/O 条件・反復 1093,1106,1127 | `1100 doesNotMatch(source, 正規表現)`、`1143 match(appSource, 正規表現)` ／ 1100,1110–1112,1129,1134,1136,1138–1143 | 1 合格 |
| `1277:1` split source contracts declare explicit order and retain Windows PowerShell BOM | `readFile@1278`、`readFile@1284` 接点 ファイルI/O 条件・反復 1280 | `1282 ok(index>previousIndex, 書式(fileName))`、`1287 match(entry, 正規表現)` ／ 1282,1285,1287 | 1 合格 |
| `1290:1` all real static responsibility sections accept current sources | `createStaticRunner@1291`、`runStatic@1292` | `1293 equal(result.code, 0)` ／ 1293 | 1 合格 |
| `1296:1` entry preflight rejects a missing split file | `createPreflightFixture@1297`、`readFile@1299`、`runPowerShell@1302` 補助 `createPreflightFixture@1147`、`writePowerShell@test-support/source-contracts-fixture.js:9` 接点 ファイルI/O 条件・反復 1301 | `1303 equal(result.code, 1)`、`1304 match(result.stdout, 正規表現)` ／ 1303–1304 | 1 合格 |
| `1310:1` entry preflight rejects invalid PowerShell syntax | `createPreflightFixture@1311`、`readFile@1313`、`writeFile@1314` 補助 `createPreflightFixture@1147`、`writePowerShell@test-support/source-contracts-fixture.js:9` 接点 ファイルI/O 条件・反復 1315 | `1317 equal(result.code, 1)`、`1318 match(result.stdout, 正規表現)` ／ 1317–1318 | 1 合格 |
| `1324:1` entry preflight rejects a split file without UTF-8 BOM | `createPreflightFixture@1325`、`readFile@1327`、`writeFile@1328` 補助 `createPreflightFixture@1147`、`writePowerShell@test-support/source-contracts-fixture.js:9` 接点 ファイルI/O 条件・反復 1329 | `1331 equal(result.code, 1)`、`1332 match(result.stdout, 正規表現)` ／ 1331–1332 | 1 合格 |
| `1338:1` validation registers every split file as required, syntax checked, and BOM checked | `readFile@1339`、`readFile@1340`、`runtime.split@1344` 接点 ファイルI/O 条件・反復 1341,1359 | `1343 ok(required.includes(relative), 書式(fileName))`、`1367 ok(required.includes(文字列))` ／ 1343–1344,1347–1349,1351–1352,1354–1355,1357–1358,1361–1362,1364–1365,1367 | 1 合格 |
| `1370:1` character lifecycle checks have one owner and leave light configuration state in place | `readFile@1371`、`readFile@1372`、`readFile@1373` 接点 ファイルI/O 条件・反復 1376,1383 | `1375 equal(lifecycle.replace(正規表現,文字列).trim(), 文字列)`、`1394 ok(!lifecycle.includes(文字列))` ／ 1375,1380–1381,1391,1393–1394 | 1 合格 |
| `1397:1` real test-game entry runs the full Node suite once and the requested prefix in order | `runAreaControl@1398`、`runAreaControl@1404`、`runAreaControl@1414` 補助 `runAreaControl@1239` 接点 ファイルI/O | `1399 equal(first.code, 0)`、`1423 equal(all.log.filter(関数).length, 1)` ／ 1399–1402,1405–1406,1411–1412,1415–1416,1423 | 1 合格 |
| `1426:1` all-mode progresses through areas while its owned Node child is held | `runAreaControl@1427` 補助 `runAreaControl@1239` 接点 ファイルI/O | `1428 equal(result.code, 0)`、`1429 deepEqual(result.log, [文字列,文字列,SpreadElement,…])` ／ 1428–1429 | 1 合格 |
| `1434:1` real test-game entry skips Node tests only for a non-all area | `runAreaControl@1435`、`runAreaControl@1445` 補助 `runAreaControl@1239` 接点 ファイルI/O | `1436 equal(skipped.code, 0)`、`1448 match(rejected.stdout, 正規表現)` ／ 1436–1437,1442–1443,1446–1448 | 1 合格 |
| `1451:1` character lifecycle skip runs every light area and rejects unsupported areas before setup | `runAreaControl@1453`、`runAreaControl@1463` 補助 `runAreaControl@1239` 接点 ファイルI/O 条件・反復 1452,1462 | `1454 equal(result.code, 0)`、`1466 match(result.stdout, 正規表現)` ／ 1454–1455,1459–1460,1464–1466 | 1 合格 |
| `1470:1` character lifecycle failure stops later areas and still cleans up once | `runAreaControl@1471` 補助 `runAreaControl@1239` 接点 ファイルI/O | `1472 equal(result.code, 1)`、`1478 doesNotMatch(result.stdout, 正規表現)` ／ 1472–1473,1477–1478 | 1 合格 |
| `1481:1` missing or invalid character lifecycle helper fails the runner and cleans up | `readFile@1483`、`runAreaControl@1486`、`writeFile@1494` 補助 `runAreaControl@1239` 接点 ファイルI/O 条件・反復 1484 | `1487 equal(missing.code, 1)`、`1501 doesNotMatch(invalid.stdout, 正規表現)` ／ 1487–1488,1492,1496–1497,1501 | 1 合格 |
| `1507:1` real test-game entry stops after failure and still performs finally cleanup | `runAreaControl@1508` 補助 `runAreaControl@1239` 接点 ファイルI/O | `1509 equal(result.code, 1)`、`1514 match(result.stdout, 正規表現)` ／ 1509–1510,1514 | 1 合格 |
| `1517:1` all-mode joins after start, branch, or server stop failures without masking them | `runAreaControl@1518`、`runAreaControl@1523`、`runAreaControl@1528` 補助 `runAreaControl@1239` 接点 ファイルI/O | `1519 equal(start.code, 1)`、`1539 match(stopped.stdout, 正規表現)` ／ 1519–1521,1524–1526,1529–1533,1536–1539 | 1 合格 |
| `1542:1` PowerShell support keeps the standard Node invocation | `readFile@1543` 接点 ファイルI/O | `1544 match(support, 正規表現)` ／ 1544 | 1 合格 |
| `1547:1` conversation fixtures own fictional input, a dynamic port, eight stores, and cleanup per test | `readFile@1554` 接点 ファイルI/O 条件・反復 1548 | `1555 match(source, 正規表現)`、`1566 doesNotMatch(source, 正規表現)` ／ 1555–1566 | 1 合格 |

登録本体の外の準備・補助・フックにも判定がある。失敗は呼出しまたはフックを経て親に返る。

| 定義名と開始行 | 観測例 | 判定行 |
|---|---|---|
| `assertImportantMemoryCssContract@672` | `680 ok(openDialogRule, 文字列)`、`709 match(indexContent, new RegExp)` | 680–682,687–692,696,701,709 |
| `assertPersistentActionCssContract@713` | `722 ok(openDialogRule, 文字列)`、`939 match(responsiveContent, 正規表現)` | 722–724,730–731,735–736,739–744,747–750,753–754,756–758,760–762,764–766,779,784,788,792,794,808,822,830–831,834–835,840–841,847,854,863,884,900,905–906,913,918,920,922–923,925,928,930,932–935,939 |
| `module/hook` | `1272 equal(path.dirname(resolved), path.resolve(testRunsRoot))`、`1273 match(path.basename(resolved), 正規表現)` | 1272–1273 |

#### test-suite-selection.test.js

[基準版の試験](../../ゲーム本体/node-server/test/test-suite-selection.test.js)。直接import `../scripts/run-fast-tests.js`。子プロセスを含む。ファイル読取りを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `20:1` test suite selection sorts files and makes fast and slow a complete non-overlapping split | 登録引数 20–41 | `29 deepEqual(selection.all, [文字列,文字列,文字列,…])`、`40 equal(new Set.size, selection.all.length)` ／ 29,37–40 | 1 合格 |
| `43:1` test suite selection rejects empty, duplicate, missing slow, and invalid input | 登録引数 43–58 | `44 throws(関数, 正規表現)`、`54 throws(関数, 正規表現)` ／ 44–46,50,54 | 1 合格 |
| `60:1` test suite discovery finds actual files without import side effects | 登録引数 60–66 | `62 ok(selection.fast.length>0)`、`65 ok(selection.fast.includes(文字列))` ／ 62–65 | 1 合格 |
| `68:1` Node-only multi-file runners keep the fixed concurrency at two | `readFile@70` 接点 ファイルI/O | `69 equal(testConcurrency, 2)`、`79 equal(manifest.scripts[文字列], 文字列)` ／ 69,74–79 | 1 合格 |
| `82:1` test suite discovery rejects an unreadable test directory | `writeFile@86` 接点 ファイルI/O 条件・反復 84 | `87 rejects(discoverTestFiles(path.join(temporaryRoot,文字列)), 正規表現)` ／ 87 | 1 合格 |
| `96:1` fast test runner rejects additional startup arguments before selecting tests | `spawnSync@97` 接点 子プロセス | `101 equal(result.status, 1)`、`103 doesNotMatch(result.stdout, 正規表現)` ／ 101–103 | 1 合格 |

#### test-support.test.js

[基準版の試験](../../ゲーム本体/node-server/test/test-support.test.js)。直接import `../src/bootstrap/cli.js`、`../test-support/isolated-resources.js`、`../test-support/local-http.js`。子プロセスを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `18:1` local HTTP preserves JSON, raw and empty requests and binary responses | `createCleanupScope@19`、`http.createServer@21`、`response.writeHead@25` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`requestLocal@test-support/local-http.js:17` 接点 ファイルI/O・HTTP呼出・待受 条件・反復 23,25,34 | `36 equal(response.headers.get(文字列), 文字列)`、`44 equal(empty.arrayBuffer().byteLength, 0)` ／ 36–37,39–41,43–44 | 1 合格 |
| `47:1` port reservation is released before the caller binds | `net.createServer@49`、`server.close@57` 条件・反復 50,57 | `55 equal(server.address().port, port)` ／ 55 | 1 合格 |
| `61:1` persistent arguments keep all eight stores isolated without choosing a runtime mode |  接点 製品関数を直接呼出 | `63 deepEqual(args, [文字列,文字列,文字列,…])`、`74 equal(parseCommandLine(args).demo, false)` ／ 63,73–74 | 1 合格 |
| `77:1` cleanup awaits reverse resource shutdown before removing owned directories | `createCleanupScope@79`、`fixtureRoot@80`、`setImmediate@87` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`fixtureRoot@16` 接点 ファイルI/O 条件・反復 83 | `92 deepEqual(calls, [文字列,文字列])`、`93 rejects(access(root), {code})` ／ 92–93 | 1 合格 |
| `96:1` cleanup propagates shutdown failure and preserves the directory | `createCleanupScope@97`、`fixtureRoot@98`、`createCleanupScope@102` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`fixtureRoot@16` 接点 ファイルI/O | `108 rejects(cleanup(), 関数)`、`112 throws(関数, 正規表現)` ／ 108–109,111–112 | 1 合格 |
| `116:3` actual test after hook cleans up after [phase] failure | `createCleanupScope@117`、`fixtureRoot@118`、`spawn@157` 補助 `createCleanupScope@test-support/isolated-resources.js:40`、`fixtureRoot@16` 接点 子プロセス・ファイルI/O 外側反復 115 | `166 notEqual(result.exitCode, 0)`、`170 rejects(access(root), {code})` ／ 166,168–170 | 4 合格 da7c07b255a1, 6d4964cb7929, 667b4d7c1d5b, ef9da89fb6bc |
| `174:1` support imports do not register tests or create fixtures | `spawn@180`、`readdir@192` 接点 ファイルI/O・子プロセス 条件・反復 176 | `190 equal(result.code, 0)`、`192 deepEqual(readdir(root), [])` ／ 190–192 | 1 合格 |

#### typecheck.test.js

[基準版の試験](../../ゲーム本体/node-server/test/typecheck.test.js)。本文と配信物に共通するファイル名 `synopsis.js`。子プロセスを含む。

| 登録行／入力・検出対象 | 操作・分岐行 | 主な実値と期待／判定行 | 展開・観測 |
|---|---|---|---|
| `9:1` synopsis typecheck checks the real Node and browser implementations and contract cases | `spawnSync@12`、`path.normalize@17` 接点 ファイルI/O・子プロセス 条件・反復 18 | `11 ok(existsSync(compiler), 文字列)`、`26 deepEqual(productFiles.sort(), […,…,…].map(関数).sort())` ／ 11,15–16,23,26 | 1 合格 |

## PowerShellの入口・判定・委譲

43本は検査入口・支援・検査される製品スクリプトを含む。行は失敗・警告の登録、明示的な終了、判定関数の呼出し等を抽出した位置。条件により一度も通らない行や、反復で何度も通る行がある。スクリプトごとの合格を分岐別の網羅率に換算しない。条件欄は近い順の親分岐行、式欄は対象の変数・メンバー・比較演算を抜粋したもの。値・期待メッセージ・例外処理は元の判定行にある。

### tools/check-review-candidate.ps1

[ソース](../../tools/check-review-candidate.ps1)。保守用の候補検査本体。候補集合、保護文書、作業ツリーとステージの不一致、文字コードを検出する。

呼び得るプロジェクト関数（同名は定義を併記）　`Add-CheckFailure → check-review-candidate.ps1@23` ／ `Get-ExpectedCandidatePaths → check-review-candidate.ps1@138` ／ `Get-ForbiddenReviewReason → check-review-candidate.ps1@93` ／ `Get-OutputLines → check-review-candidate.ps1@67` ／ `Get-PathKey → check-review-candidate.ps1@87` ／ `Invoke-GitReadOnly → check-review-candidate.ps1@29` ／ `Normalize-RepositoryPath → check-review-candidate.ps1@77` ／ `Test-ActivePowerShellFiles → check-review-candidate.ps1@204`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 26 | `Add-CheckFailure` `$script:Failures.Add` | .Add $script:Failures $Message |
| 51 | `Invoke-GitReadOnly` `throw` | 50 ／ .Start $process |
| 142 | `Get-ExpectedCandidatePaths` `Add-CheckFailure` | 141 ／ Test-Path $ProgressPath |
| 149 | `Get-ExpectedCandidatePaths` `Add-CheckFailure` | 148 ／ Add-CheckFailure .Message .Exception $_ |
| 163 | `Get-ExpectedCandidatePaths` `Add-CheckFailure` | 162 ／ Ilt $headingIndex |
| 177 | `Get-ExpectedCandidatePaths` `Add-CheckFailure` | 176 ／ Inotmatch $line |
| 189 | `Get-ExpectedCandidatePaths` `Add-CheckFailure` | 188 ／ .IsPathRooted $candidate |
| 195 | `Get-ExpectedCandidatePaths` `Add-CheckFailure` | 194 ／ Or .IsNullOrWhiteSpace $candidate Icontains Isplit |
| 230 | `Test-ActivePowerShellFiles` `Add-CheckFailure` | 229,211 ／ Test-Path $fullPath |
| 244 | `Test-ActivePowerShellFiles` `Add-CheckFailure` | 243,211 ／ Add-CheckFailure $normalized |
| 260 | `Test-ActivePowerShellFiles` `Add-CheckFailure` | 259,211 ／ Or Ine $loneLf $loneCr |
| 265 | `Test-ActivePowerShellFiles` `Add-CheckFailure` | 264,211 ／ And $containsJapanese $hasBom |
| 280 | `script` `throw` | 279 ／ And $RequireAllCoordinationClosed .IsNullOrWhiteSpace $FinalizationTreeId |
| 286 | `script` `throw` | 285 ／ Ine .ExitCode $rootResult |
| 291 | `script` `throw` | 290 ／ Ine .Count $rootLines |
| 303 | `script` `throw` | 302,301 ／ Ine .ExitCode $result |
| 313 | `script` `Add-CheckFailure` | 312,309 ／ Or $isCoordination $isProtected |
| 323 | `script` `Add-CheckFailure` | 322 ／ Ieq .Count $stagedPaths |
| 338 | `script` `Add-CheckFailure` | 337,335,326 ／ Ine $null $coordinationReason |
| 344 | `script` `throw` | 343,326 ／ Ine .ExitCode $treeResult |
| 348 | `script` `throw` | 347,326 ／ Ine .Count $treeLines |
| 352 | `script` `Add-CheckFailure` | 351,326 ／ .Equals $currentTreeId $FinalizationTreeId .OrdinalIgnoreCase |
| 359 | `script` `Add-CheckFailure` | 358,326 ／ Ieq .Count $expectedPaths |
| 367 | `script` `Add-CheckFailure` | 366,364 ／ .ContainsKey $expectedMap $key |
| 379 | `script` `Add-CheckFailure` | 378,374 ／ Ine $null $forbiddenReason |
| 385 | `script` `Add-CheckFailure` | 384,383 ／ .ContainsKey $stagedMap $key |
| 390 | `script` `Add-CheckFailure` | 389,388 ／ .ContainsKey $expectedMap $key |
| 400 | `script` `Add-CheckFailure` | 399,398 ／ .ContainsKey $unstagedMap $key |
| 408 | `script` `Add-CheckFailure` | 407 ／ Ine .ExitCode $diffCheckResult |
| 455 | `script` `exit` | $exitCode |

### tools/tests/check-review-candidate.tests.ps1

[ソース](../../tools/tests/check-review-candidate.tests.ps1)。別入口。専用の一時Gitで候補と実際のステージ、文字コード・改名・閉鎖状態を変え、子の終了コードと固有の拒否理由を確認する。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-Contains → check-review-candidate.tests.ps1@213` ／ `Assert-Equal → check-review-candidate.tests.ps1@201` ／ `Assert-FailedFor → check-review-candidate.tests.ps1@225` ／ `Ensure-ParentDirectory → check-review-candidate.tests.ps1@61` ／ `Invoke-Checker → check-review-candidate.tests.ps1@156` ／ `Invoke-TestCase → check-review-candidate.tests.ps1@236` ／ `Invoke-TestGit → check-review-candidate.tests.ps1@35` ／ `New-TestRepository → check-review-candidate.tests.ps1@115` ／ `Set-ReviewCandidates → check-review-candidate.tests.ps1@82` ／ `Test-IsSafeCleanupRoot → check-review-candidate.tests.ps1@16` ／ `Write-Utf8Text → check-review-candidate.tests.ps1@70`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 52 | `Invoke-TestGit` `throw` | 51 ／ And Ine $exitCode $AllowFailure |
| 187 | `Invoke-Checker` `throw` | 186 ／ .Start $process |
| 209 | `Assert-Equal` `throw` | 208 ／ Ine $Expected $Actual |
| 221 | `Assert-Contains` `throw` | 220 ／ Ilt .IndexOf $Text $Expected .Ordinal |
| 231 | `Assert-FailedFor` `Assert-Equal` | Assert-Equal .ExitCode $Result |
| 232 | `Assert-FailedFor` `Assert-Contains` | Assert-Contains .Output $Result |
| 233 | `Assert-FailedFor` `Assert-Contains` | Assert-Contains .Output $Result $ExpectedText |
| 247 | `Invoke-TestCase` `$script:FailedTests.Add` | 246 ／ .Add $script:FailedTests $Name .Message .Exception $_ |
| 256 | `script` `Invoke-TestCase` | valid candidate succeeds from a subdirectory and reports untracked files |
| 266 | `script` `Invoke-Checker` | Invoke-Checker $repository $nested |
| 270 | `script` `throw` | 269 ／ Ine .ExitCode $result |
| 272 | `script` `Assert-Contains` | Assert-Contains .Output $result |
| 273 | `script` `Assert-Contains` | Assert-Contains .Output $result |
| 274 | `script` `Assert-Equal` | Assert-Equal $before $after |
| 277 | `script` `Invoke-TestCase` | Japanese PowerShell without BOM fails |
| 283 | `script` `Assert-FailedFor` | Assert-FailedFor Invoke-Checker $repository |
| 283 | `script` `Invoke-Checker` | Invoke-Checker $repository |
| 286 | `script` `Invoke-TestCase` | LF-only PowerShell fails |
| 292 | `script` `Assert-FailedFor` | Assert-FailedFor Invoke-Checker $repository |
| 292 | `script` `Invoke-Checker` | Invoke-Checker $repository |
| 295 | `script` `Invoke-TestCase` | mixed PowerShell line endings fail |
| 301 | `script` `Assert-FailedFor` | Assert-FailedFor Invoke-Checker $repository |
| 301 | `script` `Invoke-Checker` | Invoke-Checker $repository |
| 304 | `script` `Invoke-TestCase` | invalid UTF-8 PowerShell fails |
| 312 | `script` `Assert-FailedFor` | Assert-FailedFor Invoke-Checker $repository |
| 312 | `script` `Invoke-Checker` | Invoke-Checker $repository |
| 315 | `script` `Invoke-TestCase` | recorded and staged paths must match exactly |
| 320 | `script` `Invoke-Checker` | Invoke-Checker $repository |
| 321 | `script` `Assert-FailedFor` | Assert-FailedFor $result |
| 322 | `script` `Assert-Contains` | Assert-Contains .Output $result |
| 325 | `script` `Invoke-TestCase` | duplicate recorded candidate fails |
| 331 | `script` `Assert-FailedFor` | Assert-FailedFor Invoke-Checker $repository |
| 331 | `script` `Invoke-Checker` | Invoke-Checker $repository |
| 334 | `script` `Invoke-TestCase` | staged and unstaged overlap fails |
| 341 | `script` `Assert-FailedFor` | Assert-FailedFor Invoke-Checker $repository |
| 341 | `script` `Invoke-Checker` | Invoke-Checker $repository |
| 344 | `script` `Invoke-TestCase` | cached diff whitespace error fails |
| 350 | `script` `Assert-FailedFor` | Assert-FailedFor Invoke-Checker $repository |
| 350 | `script` `Invoke-Checker` | Invoke-Checker $repository |
| 353 | `script` `Invoke-TestCase` | active coordination documents in staged candidate fail |
| 366 | `script` `Assert-FailedFor` | 354 ／ Assert-FailedFor Invoke-Checker $repository |
| 366 | `script` `Invoke-Checker` | 354 ／ Invoke-Checker $repository |
| 370 | `script` `Invoke-TestCase` | inactive coordination template can be reviewed |
| 376 | `script` `Invoke-Checker` | Invoke-Checker $repository |
| 378 | `script` `throw` | 377 ／ Ine .ExitCode $result |
| 380 | `script` `Assert-Contains` | Assert-Contains .Output $result |
| 383 | `script` `Invoke-TestCase` | consultation notes protect both active states and allow the closed template |
| 390 | `script` `Invoke-Checker` | 384 ／ Invoke-Checker $repository |
| 392 | `script` `Assert-Equal` | 391,384 ／ Assert-Equal .ExitCode $result .Output |
| 394 | `script` `Assert-FailedFor` | 391,384 ／ Assert-FailedFor $result |
| 399 | `script` `Invoke-TestCase` | full finalization checks consultation notes outside the candidate |
| 407 | `script` `Invoke-Checker` | 405 ／ Invoke-Checker $repository $treeId |
| 409 | `script` `Assert-Equal` | 408,405 ／ Assert-Equal .ExitCode $result .Output |
| 411 | `script` `Assert-FailedFor` | 408,405 ／ Assert-FailedFor $result |
| 416 | `script` `Invoke-TestCase` | finalization accepts an inactive progress template with the approved tree |
| 422 | `script` `Invoke-Checker` | Invoke-Checker $repository $treeId |
| 424 | `script` `throw` | 423 ／ Ine .ExitCode $result |
| 426 | `script` `Assert-Contains` | Assert-Contains .Output $result |
| 427 | `script` `Assert-Contains` | Assert-Contains .Output $result $treeId |
| 430 | `script` `Invoke-TestCase` | phase finalization allows an active large-work plan but full closure rejects it |
| 439 | `script` `Invoke-Checker` | Invoke-Checker $repository $treeId |
| 441 | `script` `throw` | 440 ／ Ine .ExitCode $phaseResult |
| 443 | `script` `Assert-FailedFor` | Assert-FailedFor Invoke-Checker $repository $treeId |
| 444 | `script` `Invoke-Checker` | Invoke-Checker $repository $treeId |
| 448 | `script` `Invoke-TestCase` | finalization rejects an active coordination document |
| 454 | `script` `Assert-FailedFor` | Assert-FailedFor Invoke-Checker $repository $treeId |
| 454 | `script` `Invoke-Checker` | Invoke-Checker $repository $treeId |
| 457 | `script` `Invoke-TestCase` | finalization rejects a candidate changed after approval |
| 466 | `script` `Assert-FailedFor` | Assert-FailedFor Invoke-Checker $repository $approvedTreeId |
| 466 | `script` `Invoke-Checker` | Invoke-Checker $repository $approvedTreeId |
| 469 | `script` `Invoke-TestCase` | coordination document without one valid state line fails |
| 475 | `script` `Assert-FailedFor` | Assert-FailedFor Invoke-Checker $repository |
| 475 | `script` `Invoke-Checker` | Invoke-Checker $repository |
| 478 | `script` `Invoke-TestCase` | renamed coordination source is protected |
| 484 | `script` `Assert-Contains` | Assert-Contains $status |
| 486 | `script` `Assert-FailedFor` | Assert-FailedFor Invoke-Checker $repository $source |
| 486 | `script` `Invoke-Checker` | Invoke-Checker $repository |
| 489 | `script` `Invoke-TestCase` | ordinary rename remains valid |
| 493 | `script` `Assert-Contains` | Assert-Contains $status |
| 495 | `script` `Invoke-Checker` | Invoke-Checker $repository |
| 496 | `script` `Assert-Equal` | Assert-Equal .ExitCode $result .Output |
| 499 | `script` `Invoke-TestCase` | deleted coordination document fails |
| 509 | `script` `Assert-FailedFor` | Assert-FailedFor Invoke-Checker $repository |
| 509 | `script` `Invoke-Checker` | Invoke-Checker $repository |
| 512 | `script` `Invoke-TestCase` | invalid UTF-8 coordination document fails |
| 520 | `script` `Assert-FailedFor` | Assert-FailedFor Invoke-Checker $repository |
| 520 | `script` `Invoke-Checker` | Invoke-Checker $repository |
| 523 | `script` `Invoke-TestCase` | empty stage fails |
| 526 | `script` `Assert-FailedFor` | Assert-FailedFor Invoke-Checker $repository |
| 526 | `script` `Invoke-Checker` | Invoke-Checker $repository |
| 529 | `script` `Invoke-TestCase` | cleanup guard accepts only the dedicated temporary root |
| 530 | `script` `Assert-Equal` | Assert-Equal $true Test-IsSafeCleanupRoot $script:TestRoot |
| 531 | `script` `Assert-Equal` | Assert-Equal $false Test-IsSafeCleanupRoot .ProviderPath Get-Location |
| 532 | `script` `Assert-Equal` | Assert-Equal $false Test-IsSafeCleanupRoot .GetTempPath |
| 537 | `script` `throw` | 536,535 ／ Test-IsSafeCleanupRoot $script:TestRoot |
| 548 | `script` `exit` | 544 ／ Ine .Count $script:FailedTests |
| 551 | `script` `exit` |  |

### ゲーム本体/api-key-store.psm1

[ソース](../../ゲーム本体/api-key-store.psm1)。検査が呼ぶ、または構成を検査する製品側。ここにある拒否・終了の行数は独立した自動試験の件数に含めない。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-EncryptedApiKeyValue → api-key-store.psm1@107` ／ `Get-CharacterChatApiKeys → api-key-store.psm1@184` ／ `Get-CharacterChatApiKeyStorePath → api-key-store.psm1@90` ／ `Get-CharacterChatApiKeyStoreRoot → api-key-store.psm1@64` ／ `Get-CharacterChatInstanceId → api-key-store.psm1@45` ／ `Get-NormalizedCharacterChatPath → api-key-store.psm1@8`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 18 | `Get-NormalizedCharacterChatPath` `throw` | 14 ／ Or .IsNullOrWhiteSpace $Path .IsPathRooted |
| 38 | `Get-NormalizedCharacterChatPath` `throw` | 37 ／ .new .Exception $_ |
| 75 | `Get-CharacterChatApiKeyStoreRoot` `throw` | 74,70 ／ .IsNullOrWhiteSpace $localApplicationData |
| 83 | `Get-CharacterChatApiKeyStoreRoot` `throw` | 82 ／ .IsPathRooted $StoreRoot |
| 118 | `Assert-EncryptedApiKeyValue` `throw` | 113 ／ Or IsNot $Value .IsNullOrWhiteSpace Igt .Length |
| 138 | `Save-CharacterChatApiKeys` `throw` | 137 ／ Or Ieq $null $XaiApiKey .Length |
| 197 | `Get-CharacterChatApiKeys` `throw` | 196 ／ Test-Path $storePath |
| 207 | `Get-CharacterChatApiKeys` `throw` | 206 ／ Or Ile .Length $fileInfo Igt |
| 214 | `Get-CharacterChatApiKeys` `throw` | 213 ／ Or Ieq $null $document IsNot |
| 222 | `Get-CharacterChatApiKeys` `throw` | 221,220 ／ Inotcontains $allowedProperties .Name $property |
| 232 | `Get-CharacterChatApiKeys` `throw` | 228 ／ Or Ieq $null $versionProperty Ine .Value $script:ApiKeyStoreVersion |
| 239 | `Get-CharacterChatApiKeys` `throw` | 238 ／ Ieq $null $xaiProperty |
| 243 | `Get-CharacterChatApiKeys` `Assert-EncryptedApiKeyValue` | Assert-EncryptedApiKeyValue .Value $xaiProperty |
| 248 | `Get-CharacterChatApiKeys` `throw` | 247 ／ Ieq .Length $xaiApiKey |
| 255 | `Get-CharacterChatApiKeys` `Assert-EncryptedApiKeyValue` | 254 ／ Assert-EncryptedApiKeyValue .Value $novelAiProperty |
| 260 | `Get-CharacterChatApiKeys` `throw` | 259,254 ／ Ieq .Length $novelAiApiKey |
| 273 | `Get-CharacterChatApiKeys` `throw` | 270 ／ .new .Exception $_ |

### ゲーム本体/character-manager.ps1

[ソース](../../ゲーム本体/character-manager.ps1)。検査が呼ぶ、または構成を検査する製品側。ここにある拒否・終了の行数は独立した自動試験の件数に含めない。

呼び得るプロジェクト関数（同名は定義を併記）　`Add-PortraitTransactionEntries → character-manager.ps1@1239` ／ `Add-RetirementEntries → character-manager.ps1@1453` ／ `Assert-CharacterServerStopped → character-server-guard.psm1@177` ／ `Assert-CharacterTransactionsSettled → character-server-guard.psm1@69` ／ `Assert-NoPathLinks → character-manager.ps1@236` ／ `Assert-NoPendingPortraitRename → character-manager.ps1@372` ／ `Assert-PackagePathsSafe → character-manager.ps1@295` ／ `Assert-PackageTreeNoLinks → character-manager.ps1@276` ／ `Assert-SaveCompatibilityResult → character-manager.ps1@1042` ／ `Ensure-TransactionDirectory → character-transaction.psm1@188` ／ `Enter-CharacterOperationGuard → character-server-guard.psm1@49` ／ `Get-ManagementConfirmation → character-manager.ps1@1475` ／ `Get-ManagementDigest → character-manager.ps1@1365` ／ `Get-ManagementRetirement → character-manager.ps1@1384` ／ `Get-ManagementTree → character-manager.ps1@1345` ／ `Get-ManagementTreeStamp → character-manager.ps1@1373` ／ `Get-NormalizedSelectionVisual → character-manager.ps1@359` ／ `Get-OldCleanupCandidates → character-manager.ps1@963` ／ `Get-PackagePaths → character-manager.ps1@215` ／ `Get-PhysicalDirectoryPath → character-server-guard.psm1@2` ／ `Get-PortraitChange → character-manager.ps1@1085` ／ `Get-PortraitFileHash → character-manager.ps1@1078` ／ `Get-SaveCompatibility → character-manager.ps1@999` ／ `Get-StringArray → character-manager.ps1@350` ／ `Get-TransactionPathStamp → character-transaction.psm1@42` ／ `Invoke-BatchApply → character-manager.ps1@1701` ／ `Invoke-ManagementBatch → character-manager.ps1@1561` ／ `Invoke-NodeCharacterContractValidation → character-manager.ps1@144,validation-support.ps1@199` ／ `Invoke-PortraitDraft → character-manager.ps1@1264` ／ `New-CharacterDefinition → character-manager.ps1@863` ／ `New-SaveCompatibilityChange → character-manager.ps1@988` ／ `New-SelectionThumbnail → character-manager.ps1@61` ／ `New-TransactionEntry → character-transaction.psm1@74` ／ `Publish-TransactionEntry → character-transaction.psm1@83` ／ `Read-Host → 06-grok-network.ps1@416` ／ `Read-JsonFile → character-manager.ps1@131,character-unregister.ps1@53,validation-support.ps1@39` ／ `Remove-CommittedCharacterTransaction → character-server-guard.psm1@150` ／ `Resolve-Operation → character-manager.ps1@911` ／ `Restore-TransactionEntry → character-transaction.psm1@133` ／ `Set-CharacterTransactionState → character-server-guard.psm1@132` ／ `Test-CharacterPackage → character-manager.ps1@406` ／ `Test-NumberRange → character-manager.ps1@332` ／ `Test-PathOverlap → character-manager.ps1@267` ／ `Test-TransactionFailure → character-manager.ps1@1072` ／ `Write-ManagementPhase → character-manager.ps1@1694` ／ `Write-Section → character-manager.ps1@124,character-unregister.ps1@46` ／ `Write-TransactionJson → character-transaction.psm1@183`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 68 | `New-SelectionThumbnail` `throw` | 67 ／ Test-Path $SourcePath |
| 134 | `Read-JsonFile` `throw` | 133 ／ Test-Path $Path |
| 140 | `Read-JsonFile` `throw` | 139 ／ $Label .Message .Exception $_ |
| 221 | `Get-PackagePaths` `throw` | 220 ／ Test-Path $DefaultPackageRoot |
| 223 | `Get-PackagePaths` `Assert-NoPathLinks` | Assert-NoPathLinks $DefaultPackageRoot |
| 230 | `Get-PackagePaths` `throw` | 229 ／ Ieq .Count $candidates |
| 242 | `Assert-NoPathLinks` `throw` | 240 ／ Or .Equals $full $workspace .OrdinalIgnoreCase .StartsWith Plus |
| 249 | `Assert-NoPathLinks` `throw` | 248,246 ／ Band .Attributes $item .ReparsePoint |
| 258 | `Assert-NoPathLinks` `throw` | 257,246 ／ .Equals $actual $current .OrdinalIgnoreCase |
| 263 | `Assert-NoPathLinks` `throw` | 263 ／ $current |
| 278 | `Assert-PackageTreeNoLinks` `Assert-NoPathLinks` | Assert-NoPathLinks $Path |
| 280 | `Assert-PackageTreeNoLinks` `throw` | 279 ／ Test-Path $Path |
| 288 | `Assert-PackageTreeNoLinks` `throw` | 287,286 ／ Band .Attributes $item .ReparsePoint |
| 299 | `Assert-PackagePathsSafe` `Assert-NoPathLinks` | 298 ／ Assert-NoPathLinks $sharedPath |
| 312 | `Assert-PackagePathsSafe` `Assert-NoPathLinks` | 311,302 ／ Assert-NoPathLinks $path |
| 315 | `Assert-PackagePathsSafe` `Assert-PackageTreeNoLinks` | 302 ／ Assert-PackageTreeNoLinks .PackagePath $inspection |
| 327 | `Assert-PackagePathsSafe` `throw` | 327,320,317 ／ $ownCanonical |
| 342 | `Test-NumberRange` `$Errors.Add` | 341 ／ .Add $Errors $Label |
| 346 | `Test-NumberRange` `$Errors.Add` | 345 ／ .Add $Errors $Label $Minimum $Maximum |
| 376 | `Assert-NoPendingPortraitRename` `Assert-NoPathLinks` | Assert-NoPathLinks $marker |
| 382 | `Assert-NoPendingPortraitRename` `Assert-NoPathLinks` | 379 ／ Assert-NoPathLinks $receipt |
| 389 | `Assert-NoPendingPortraitRename` `throw` | 387,379 ／ And Is .files $state Cin .outcome |
| 397 | `Assert-NoPendingPortraitRename` `Assert-NoPathLinks` | 395 ／ Assert-NoPathLinks $journal |
| 403 | `Assert-NoPendingPortraitRename` `throw` | $guidance |
| 409 | `Test-CharacterPackage` `Assert-NoPendingPortraitRename` | Assert-NoPendingPortraitRename $ResolvedPackagePath |
| 434 | `Test-CharacterPackage` `$errors.Add` | 430 ／ .Add $errors |
| 438 | `Test-CharacterPackage` `$errors.Add` | 437 ／ .Add $errors |
| 444 | `Test-CharacterPackage` `$errors.Add` | 443,437 ／ .Add $errors .Message .Exception $_ |
| 448 | `Test-CharacterPackage` `$errors.Add` | 447 ／ .Add $errors |
| 455 | `Test-CharacterPackage` `$errors.Add` | 454,447 ／ .Add $errors .Message .Exception $_ |
| 459 | `Test-CharacterPackage` `$errors.Add` | 458 ／ .Add $errors |
| 478 | `Test-CharacterPackage` `$errors.Add` | 477,464,458 ／ .Add $errors $field |
| 482 | `Test-CharacterPackage` `$errors.Add` | 481,458 ／ .Add $errors |
| 485 | `Test-CharacterPackage` `$errors.Add` | 484,458 ／ .Add $errors .Message .Exception $_ |
| 491 | `Test-CharacterPackage` `$errors.Add` | 490 ／ .Add $errors |
| 497 | `Test-CharacterPackage` `$errors.Add` | 493 ／ .Add $errors |
| 501 | `Test-CharacterPackage` `Invoke-NodeCharacterContractValidation` | Invoke-NodeCharacterContractValidation Read-JsonFile $PortraitOutfitsPath |
| 504 | `Test-CharacterPackage` `throw` | 504 ／ .Success $catalogResult |
| 513 | `Test-CharacterPackage` `$errors.Add` | 512,505 ／ .Add $errors |
| 517 | `Test-CharacterPackage` `$errors.Add` | 516,512,505 ／ .Add $errors |
| 525 | `Test-CharacterPackage` `$errors.Add` | 524,521,512,505 ／ .Add $errors $sectionName |
| 528 | `Test-CharacterPackage` `$errors.Add` | 524,521,512,505 ／ .Add $errors $sectionName |
| 536 | `Test-CharacterPackage` `$errors.Add` | 534,531,512,505 ／ .Add $errors $sectionName |
| 540 | `Test-CharacterPackage` `$errors.Add` | 539,512,505 ／ .Add $errors |
| 547 | `Test-CharacterPackage` `$errors.Add` | 546,545 ／ .Add $errors |
| 553 | `Test-CharacterPackage` `$errors.Add` | 552,549,545 ／ .Add $errors Plus $retiredProperty |
| 561 | `Test-CharacterPackage` `$errors.Add` | 560,545 ／ .Add $errors Plus |
| 574 | `Test-CharacterPackage` `$errors.Add` | 573,545 ／ .Add $errors |
| 579 | `Test-CharacterPackage` `$errors.Add` | 578,545 ／ .Add $errors |
| 584 | `Test-CharacterPackage` `$errors.Add` | 583,545 ／ .Add $errors |
| 586 | `Test-CharacterPackage` `$errors.Add` | 583,545 ／ .Add $errors |
| 593 | `Test-CharacterPackage` `$errors.Add` | 583,545 ／ .Add $errors Plus $maximumCharacterNameCharacters |
| 612 | `Test-CharacterPackage` `$errors.Add` | 608,545 ／ .Add $errors $minimumCharacterAge |
| 623 | `Test-CharacterPackage` `$errors.Add` | 620,616,545 ／ .Add $errors .Label $requiredText |
| 639 | `Test-CharacterPackage` `$errors.Add` | 632,545 ／ .Add $errors Plus $maximumSelectionDescriptionCharacters |
| 652 | `Test-CharacterPackage` `$errors.Add` | 647,545 ／ .Add $errors Plus $maximumInitialMessageCharacters |
| 664 | `Test-CharacterPackage` `$errors.Add` | 661,658,657,545 ／ .Add $errors Plus $retiredDisplayProperty |
| 673 | `Test-CharacterPackage` `$errors.Add` | 672,545 ／ .Add $errors |
| 683 | `Test-CharacterPackage` `$errors.Add` | 682,681,672,545 ／ .Add $errors |
| 703 | `Test-CharacterPackage` `$errors.Add` | 702,700 ／ .Add $errors |
| 707 | `Test-CharacterPackage` `$errors.Add` | 706,705,702,700 ／ .Add $errors Plus .Name $item |
| 717 | `Test-CharacterPackage` `$errors.Add` | 717,716,712 ／ .Add $errors $outfitId |
| 722 | `Test-CharacterPackage` `$errors.Add` | 721,712 ／ .Add $errors $outfitId |
| 729 | `Test-CharacterPackage` `$errors.Add` | 727,726,712 ／ .Add $errors Plus $outfitId .Name $item |
| 740 | `Test-CharacterPackage` `$errors.Add` | 739,738,733,712 ／ .Add $errors $outfitId $expressionId |
| 749 | `Test-CharacterPackage` `$errors.Add` | 745,733,712 ／ .Add $errors $outfitId $expressionId |
| 756 | `Test-CharacterPackage` `$errors.Add` | 755,733,712 ／ .Add $errors $outfitId $expressionId |
| 776 | `Test-CharacterPackage` `$warnings.Add` | 774,733,712 ／ .Add $warnings $message |
| 788 | `Test-CharacterPackage` `$errors.Add` | 787,733,712 ／ .Add $errors $outfitId $expressionId |
| 802 | `Test-CharacterPackage` `$warnings.Add` | 799,796 ／ .Add $warnings $message |
| 812 | `Test-CharacterPackage` `$errors.Add` | 811,809 ／ .Add $errors .OutfitId $selectionVisual |
| 816 | `Test-CharacterPackage` `$errors.Add` | 811,809 ／ .Add $errors .ExpressionId $selectionVisual |
| 832 | `Test-CharacterPackage` `Invoke-NodeCharacterContractValidation` | 820 ／ Invoke-NodeCharacterContractValidation $runtimeDefinition $personality .characterCustomization .rules $gameConfig $portraitOutfits |
| 838 | `Test-CharacterPackage` `$errors.Add` | 837,820 ／ .Add $errors Plus .Message $contractResult |
| 917 | `Resolve-Operation` `throw` | 916,915 ／ Or Ieq $Operation |
| 922 | `Resolve-Operation` `throw` | 921 ／ Ieq $Operation |
| 929 | `Resolve-Operation` `throw` | 928,927 ／ .IsNullOrWhiteSpace $ReplaceCharacterId |
| 933 | `Resolve-Operation` `throw` | 932,927 ／ Ieq .Count $registeredId |
| 941 | `Resolve-Operation` `throw` | 940 ／ $NonInteractive |
| 956 | `Resolve-Operation` `throw` | 955,951 ／ Ieq .Count $registeredId |
| 960 | `Resolve-Operation` `throw` |  |
| 1019 | `Get-SaveCompatibility` `throw` | 1018 ／ Test-Path $NodeSaveCompatibilityPath |
| 1031 | `Get-SaveCompatibility` `throw` | 1030 ／  |
| 1034 | `Get-SaveCompatibility` `throw` | 1033 ／ Or Ine $exitCode Ieq $null $result IsNot .ok .blocked |
| 1068 | `Assert-SaveCompatibilityResult` `throw` | 1044 ／ .ok $result |
| 1080 | `Get-PortraitFileHash` `Assert-NoPathLinks` | Assert-NoPathLinks $Path |
| 1088 | `Get-PortraitChange` `throw` | 1088 ／ Cnotmatch $id |
| 1091 | `Get-PortraitChange` `Assert-PackageTreeNoLinks` | Assert-PackageTreeNoLinks $package |
| 1092 | `Get-PortraitChange` `Assert-PackageTreeNoLinks` | Assert-PackageTreeNoLinks $public |
| 1094 | `Get-PortraitChange` `Assert-NoPathLinks` | 1094 ／ Assert-NoPathLinks $file |
| 1099 | `Get-PortraitChange` `throw` | 1099 ／ Or Ine .Count $matches Cne .id $manifest $id |
| 1110 | `Get-PortraitChange` `throw` | 1109,1108 ／ Or Cnotmatch $outfit Imatch |
| 1122 | `Get-PortraitChange` `throw` | 1120,1112,1108 ／ Or Cne $hash $publicHash Ine Ieq $null $reference And .Value $id |
| 1133 | `Get-PortraitChange` `throw` | 1133 ／ Or Ilt .Count .slots $request Igt |
| 1138 | `Get-PortraitChange` `throw` | 1137,1134 ／ Or Cnotcontains .Name .Properties .PSObject .outfits $catalog $outfit $expressions $expression |
| 1141 | `Get-PortraitChange` `throw` | 1141,1134 ／ .ContainsKey $overrides $key |
| 1144 | `Get-PortraitChange` `throw` | 1144,1134 ／ Or Ieq $hash Cne .sha256 $slot |
| 1145 | `Get-PortraitChange` `throw` | 1145,1134 ／ Igt .Length Get-Item $inputFile |
| 1149 | `Get-PortraitChange` `throw` | 1148,1134 ／ Or Ine .Guid .RawFormat $image .Png Igt Multiply .Width .Height .Max |
| 1168 | `Get-PortraitChange` `throw` | 1168,1165 ／ Or .Contains $normalOutfits $outfit .Add $faceSeen |
| 1171 | `Get-PortraitChange` `throw` | 1171,1165 ／ Ieq $null $old |
| 1183 | `Get-PortraitChange` `throw` | 1165 ／  |
| 1189 | `Get-PortraitChange` `throw` | 1187,1186 ／ And Ine $null .blackjackFaceCrops .portrait .display $current .Properties .PSObject $outfit .Contains |
| 1195 | `Get-PortraitChange` `throw` | 1195 ／ .Count .Errors $inspection |
| 1202 | `Get-PortraitChange` `throw` | 1201,1196 ／ Or Ine .imageWidth .Value $crop .Width $image .imageHeight .Height |
| 1214 | `Get-PortraitChange` `throw` | 1214,1212 ／ Or Ieq $thumbnailHash Igt .Length Get-Item $thumbnail |
| 1217 | `Get-PortraitChange` `throw` | 1217,1212 ／ Or Ine .Guid .RawFormat $image .Png Igt .Max .Width .Height |
| 1219 | `Get-PortraitChange` `throw` | 1219,1212 ／ Ilt .Count $corners Where-Object |
| 1221 | `Get-PortraitChange` `throw` | 1221,1212 ／ $regenerate |
| 1246 | `Add-PortraitTransactionEntries` `throw` | 1246,1242 ／ Cne Get-PortraitFileHash $stagedImage .ExpectedInputs $Portrait $key |
| 1266 | `Invoke-PortraitDraft` `throw` | 1265 ／ Or Cnotmatch $PortraitDraftId $NonInteractive $PackagePath $Operation $ReplaceCharacterId |
| 1270 | `Invoke-PortraitDraft` `Assert-NoPathLinks` | Assert-NoPathLinks $requestPath |
| 1277 | `Invoke-PortraitDraft` `throw` | 1277 ／ Cne .stamp $request .Stamp $portrait |
| 1279 | `Invoke-PortraitDraft` `Assert-CharacterServerStopped` | Assert-CharacterServerStopped |
| 1281 | `Invoke-PortraitDraft` `Assert-SaveCompatibilityResult` | Assert-SaveCompatibilityResult Get-SaveCompatibility $game New-SaveCompatibilityChange .Inspection $portrait .Definition |
| 1297 | `Invoke-PortraitDraft` `Assert-CharacterServerStopped` | Assert-CharacterServerStopped |
| 1300 | `Invoke-PortraitDraft` `Assert-NoPathLinks` | 1299 ／ Assert-NoPathLinks .Target $entry |
| 1304 | `Invoke-PortraitDraft` `throw` | 1304,1299 ／ And Ieq .Count $journal Test-TransactionFailure |
| 1305 | `Invoke-PortraitDraft` `throw` | 1305,1299 ／ And Ieq .Count $journal Test-TransactionFailure |
| 1308 | `Invoke-PortraitDraft` `throw` | 1308 ／ Ine $LASTEXITCODE |
| 1310 | `Invoke-PortraitDraft` `throw` | 1310 ／ Ine $LASTEXITCODE |
| 1318 | `Invoke-PortraitDraft` `throw` | 1318,1313 ／ And Ieq $i Test-TransactionFailure |
| 1320 | `Invoke-PortraitDraft` `$failures.Add` | 1320,1313 ／ .Add $failures .Target $journal $i |
| 1323 | `Invoke-PortraitDraft` `$failures.Add` | 1323,1313 ／ .Add $failures $created $i |
| 1327 | `Invoke-PortraitDraft` `throw` | 1325,1313 ／ .Count $failures |
| 1329 | `Invoke-PortraitDraft` `throw` | 1313 ／ $original |
| 1333 | `Invoke-PortraitDraft` `throw` | 1333,1331 ／ And $committed Test-TransactionFailure |
| 1337 | `Invoke-PortraitDraft` `throw` | 1337,1336,1331 ／ $committed |
| 1347 | `Get-ManagementTree` `Assert-NoPendingPortraitRename` | Assert-NoPendingPortraitRename $Path |
| 1348 | `Get-ManagementTree` `Assert-PackageTreeNoLinks` | Assert-PackageTreeNoLinks $Path |
| 1356 | `Get-ManagementTree` `throw` | 1354,1352 ／ Or Imatch .Name $entry .Contains $items $name |
| 1390 | `Get-ManagementRetirement` `throw` | 1388 ／ Or Ine .Count $definition $connection Cne .personalityFile $Id .demoFile |
| 1394 | `Get-ManagementRetirement` `Assert-NoPathLinks` | Assert-NoPathLinks $disabled |
| 1395 | `Get-ManagementRetirement` `throw` | 1395 ／ Test-Path $disabled |
| 1399 | `Get-ManagementRetirement` `throw` | 1399 ／ .Count .Errors $projected |
| 1403 | `Get-ManagementRetirement` `throw` | 1401 ／ Or Cne .id $expected $Id Get-ManagementDigest .outfits $definition |
| 1411 | `Get-ManagementRetirement` `throw` | 1410,1407,1406 ／ Cne $publicTree $key $packageTree |
| 1416 | `Get-ManagementRetirement` `throw` | 1415 ／ Or $publicTree $SelectionThumbnailFileName Ieq |
| 1421 | `Get-ManagementRetirement` `throw` | 1421,1418 ／ And $existing Cne $publicTree $key |
| 1426 | `Get-ManagementRetirement` `throw` | 1426,1418 ／ And $entry Ine |
| 1434 | `Get-ManagementRetirement` `Assert-NoPathLinks` | 1433 ／ Assert-NoPathLinks $file |
| 1435 | `Get-ManagementRetirement` `throw` | 1435,1433 ／ Test-Path $file |
| 1441 | `Get-ManagementRetirement` `throw` | 1440,1439 ／ Cne ConvertTo-Json $runtimeDemo $field .Demo $projected |
| 1444 | `Get-ManagementRetirement` `throw` | 1444 ／ Cne .characterId $installRecord $Id |
| 1459 | `Add-RetirementEntries` `throw` | 1458 ／ Cne Get-ManagementTreeStamp $staged .PackageStamp $Retirement |
| 1465 | `Add-RetirementEntries` `throw` | 1465,1461 ／ Cne Get-PortraitFileHash $target .PublicTree $Retirement $relative |
| 1467 | `Add-RetirementEntries` `throw` | 1467 ／ Test-Path .Disabled $Retirement |
| 1519 | `Get-ManagementConfirmation` `throw` | 1519,1517,1488,1481 ／ Or $name .StartsWith Imatch Iin |
| 1521 | `Get-ManagementConfirmation` `throw` | 1521,1517,1488,1481 ／ Cne Get-ManagementTreeStamp $original .stamp .Original $item |
| 1551 | `Get-ManagementConfirmation` `throw` | 1551 ／ IsNot .ok $impact |
| 1563 | `Invoke-ManagementBatch` `throw` | 1562 ／ Or Cnotmatch $BatchDraftId $NonInteractive $PackagePath $Operation $ReplaceCharacterId $PortraitDraftId |
| 1567 | `Invoke-ManagementBatch` `Assert-NoPathLinks` | Assert-NoPathLinks $requestPath |
| 1569 | `Invoke-ManagementBatch` `Assert-NoPathLinks` | 1569 ／ Assert-NoPathLinks $file |
| 1575 | `Invoke-ManagementBatch` `throw` | 1573 ／ Or Ilt .Count $rows And Ceq .kind $request Igt .characters $game |
| 1585 | `Invoke-ManagementBatch` `throw` | 1583,1581 ／ Or Cnotmatch $id Imatch .key $row .Add $rowIds $seen |
| 1589 | `Invoke-ManagementBatch` `throw` | 1589,1588,1581 ／ Cne .operation $row |
| 1593 | `Invoke-ManagementBatch` `throw` | 1593,1581 ／ Cne .kind $request |
| 1606 | `Invoke-ManagementBatch` `Assert-NoPathLinks` | 1581 ／ Assert-NoPathLinks $disabledPath |
| 1609 | `Invoke-ManagementBatch` `throw` | 1609,1581 ／ $registered |
| 1615 | `Invoke-ManagementBatch` `throw` | 1615,1581 ／ $registered |
| 1626 | `Invoke-ManagementBatch` `throw` | 1621,1616,1581 ／ Or $basis Cne Get-ManagementDigest $definition .definition $profile .profile Test-Path $packagePath Get-ManagementTreeStamp |
| 1633 | `Invoke-ManagementBatch` `throw` | 1631,1581 ／ Or $registered Cnotmatch $oldId Cnotcontains .id .characters $game .Add $seen |
| 1638 | `Invoke-ManagementBatch` `throw` | 1638,1581 ／ Or $registered Test-Path $disabledPath |
| 1640 | `Invoke-ManagementBatch` `throw` | 1640,1581 ／ Cne .disabledStamp $row $source |
| 1645 | `Invoke-ManagementBatch` `throw` | 1645,1581 ／ $registered |
| 1646 | `Invoke-ManagementBatch` `throw` | 1581 ／  |
| 1649 | `Invoke-ManagementBatch` `throw` | 1649,1648,1581 ／ And $disabledSource Test-Path $disabledPath |
| 1651 | `Invoke-ManagementBatch` `Assert-NoPathLinks` | 1650,1648,1581 ／ Assert-NoPathLinks $target |
| 1652 | `Invoke-ManagementBatch` `throw` | 1652,1650,1648,1581 ／ Ine Get-TransactionPathStamp $target |
| 1656 | `Invoke-ManagementBatch` `Assert-NoPathLinks` | 1654,1648,1581 ／ Assert-NoPathLinks $target |
| 1659 | `Invoke-ManagementBatch` `throw` | 1658,1654,1648,1581 ／ And Ine $stamp Or $disabledSource .StartsWith |
| 1667 | `Invoke-ManagementBatch` `throw` | 1667,1664,1581 ／ And $disabledSource Cne $sourceStamp $source |
| 1669 | `Invoke-ManagementBatch` `throw` | 1669,1664,1581 ／ .Count .Errors $inspection |
| 1671 | `Invoke-ManagementBatch` `throw` | 1670,1664,1581 ／ Or Cne .id .Manifest $inspection $id Get-ManagementTreeStamp $candidate $sourceStamp |
| 1688 | `Invoke-ManagementBatch` `throw` | 1687,1581 ／ .key $row $id .Message .Exception $_ |
| 1707 | `Invoke-BatchApply` `throw` | 1705 ／ And $ManagementRequest Or Cne .defaultCharacterId $game $profiles Join .id .characters |
| 1745 | `Invoke-BatchApply` `throw` | 1745 ／ .Count $characters |
| 1748 | `Invoke-BatchApply` `throw` | 1748,1746 ／ Cnotcontains .id $characters $newDefault |
| 1763 | `Invoke-BatchApply` `Assert-SaveCompatibilityResult` | 1757 ／ Assert-SaveCompatibilityResult $saveResult |
| 1764 | `Invoke-BatchApply` `throw` | 1764,1757 ／ .ok .settings $summary |
| 1765 | `Invoke-BatchApply` `throw` | 1765,1757 ／ Cne .stamp $ManagementRequest $summary |
| 1768 | `Invoke-BatchApply` `Assert-SaveCompatibilityResult` | 1757 ／ Assert-SaveCompatibilityResult $saveResult |
| 1775 | `Invoke-BatchApply` `Assert-CharacterServerStopped` | Assert-CharacterServerStopped |
| 1776 | `Invoke-BatchApply` `throw` | 1776 ／ And $NonInteractive Ine Read-Host |
| 1777 | `Invoke-BatchApply` `Assert-CharacterServerStopped` | Assert-CharacterServerStopped |
| 1804 | `Invoke-BatchApply` `throw` | 1803,1791 ／ And .SourceStamp $item Cne Get-ManagementTreeStamp .PackagePath $inspection |
| 1817 | `Invoke-BatchApply` `throw` | 1816,1814,1811,1808,1791 ／ Cne Get-PortraitFileHash Join-Path $outfitDirectory $expressionId .ImageHashes $item $slot |
| 1831 | `Invoke-BatchApply` `throw` | 1830,1827,1791 ／ And .SourceStamp $item Cne Get-ManagementTreeStamp $stagedPackage |
| 1871 | `Invoke-BatchApply` `throw` | 1871 ／ Test-TransactionFailure |
| 1872 | `Invoke-BatchApply` `Assert-CharacterServerStopped` | Assert-CharacterServerStopped |
| 1885 | `Invoke-BatchApply` `Assert-NoPathLinks` | 1884 ／ Assert-NoPathLinks .Target $entry |
| 1890 | `Invoke-BatchApply` `throw` | 1889,1884 ／ Test-TransactionFailure Isplit Ireplace .Label $entry |
| 1897 | `Invoke-BatchApply` `throw` | 1896,1893 ／ And Ieq .Label $entry Test-TransactionFailure |
| 1903 | `Invoke-BatchApply` `throw` | 1903 ／ Ine $LASTEXITCODE |
| 1906 | `Invoke-BatchApply` `throw` | 1906 ／ Ine $LASTEXITCODE |
| 1915 | `Invoke-BatchApply` `$errors.Add` | 1915,1910 ／ .Add $errors .Label $journal $i .Message .Exception $_ |
| 1922 | `Invoke-BatchApply` `$errors.Add` | 1922,1910 ／ .Add $errors $createdParents $i .Message .Exception $_ |
| 1927 | `Invoke-BatchApply` `throw` | 1924,1910 ／ Igt .Count $errors |
| 1930 | `Invoke-BatchApply` `throw` | 1910 ／ $original |
| 1934 | `Invoke-BatchApply` `throw` | 1934,1932 ／ And $committed Test-TransactionFailure |
| 1945 | `Invoke-BatchApply` `throw` | 1939,1938,1932 ／ $temporaryRoot .Message .Exception $_ |
| 1966 | `script` `Assert-NoPathLinks` | 1964 ／ Assert-NoPathLinks $GameRoot |
| 1968 | `script` `Assert-CharacterTransactionsSettled` | 1964 ／ Assert-CharacterTransactionsSettled $GameRoot |
| 1972 | `script` `exit` | 1970 ／ $BatchDraftId |
| 1976 | `script` `exit` | 1974 ／ $PortraitDraftId |
| 1984 | `script` `Assert-PackageTreeNoLinks` | 1983 ／ Assert-PackageTreeNoLinks $resolvedPackagePath |
| 1985 | `script` `throw` | 1985,1983 ／ .Add $seenPaths $resolvedPackagePath |
| 2005 | `script` `throw` | 2005 ／ $hasErrors |
| 2010 | `script` `Assert-PackagePathsSafe` | 2009 ／ Assert-PackagePathsSafe .ToArray $inspections |
| 2011 | `script` `Assert-NoPathLinks` | 2009 ／ Assert-NoPathLinks $GameConfigPath |
| 2012 | `script` `Assert-NoPathLinks` | 2009 ／ Assert-NoPathLinks $ProfileConfigPath |
| 2019 | `script` `throw` | 2019,2015,2009 ／ .Add $touched $id |
| 2021 | `script` `throw` | 2020,2015,2009 ／ And Ieq .Name $resolvedOperation .Add $touched .ReplaceId |
| 2030 | `script` `exit` |  |
| 2035 | `script` `exit` | 2031 ／  |

### ゲーム本体/character-server-guard.psm1

[ソース](../../ゲーム本体/character-server-guard.psm1)。検査が呼ぶ、または構成を検査する製品側。ここにある拒否・終了の行数は独立した自動試験の件数に含めない。 人物反映とゲーム起動で物理フォルダごとの排他を共有する。

呼び得るプロジェクト関数（同名は定義を併記）　`Get-CharacterServerListeners → character-server-guard.psm1@171` ／ `Get-PhysicalDirectoryPath → character-server-guard.psm1@2` ／ `Set-CharacterTransactionState → character-server-guard.psm1@132`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 65 | `Enter-CharacterOperationGuard` `throw` | 64 ／  |
| 85 | `Assert-CharacterTransactionsSettled` `throw` | 84,71 ／ $committed |
| 96 | `Assert-CharacterTransactionsSettled` `throw` | 95,89 ／ Or .PSIsContainer $entry Band .Attributes .ReparsePoint |
| 121 | `Assert-CharacterTransactionsSettled` `throw` | 115,114,107,101 ／ Or IsNot .relative $entry .ContainsKey $targets And Cne Inotmatch $imagePath Ieq |
| 129 | `Assert-CharacterTransactionsSettled` `throw` |  |
| 156 | `Remove-CommittedCharacterTransaction` `throw` | 155,153 ／ Band .Attributes $entry .ReparsePoint |
| 167 | `Remove-CommittedCharacterTransaction` `throw` | 163 ／  |
| 183 | `Assert-CharacterServerStopped` `throw` | 182 ／  |
| 186 | `Assert-CharacterServerStopped` `throw` | 185 ／ Igt .Count $listeners Where-Object Ieq .Port $_ $Port |

### ゲーム本体/character-transaction.psm1

[ソース](../../ゲーム本体/character-transaction.psm1)。検査が呼ぶ、または構成を検査する製品側。ここにある拒否・終了の行数は独立した自動試験の件数に含めない。

呼び得るプロジェクト関数（同名は定義を併記）　`Ensure-TransactionDirectory → character-transaction.psm1@188` ／ `Get-TransactionPathItem → character-transaction.psm1@22` ／ `Get-TransactionPathStamp → character-transaction.psm1@42` ／ `Move-CharacterTransactionPath → character-transaction.psm1@1` ／ `New-TransactionMove → character-transaction.psm1@56` ／ `Restore-TransactionMove → character-transaction.psm1@61`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 6 | `Move-CharacterTransactionPath` `throw` | 6 ／ Ieq .Stamp $Move |
| 7 | `Move-CharacterTransactionPath` `throw` | 7 ／ Get-TransactionPathItem $OriginalPath |
| 17 | `Move-CharacterTransactionPath` `throw` | 15 ／ Or $FailVerification Cne Get-TransactionPathStamp $OriginalPath .Stamp $Move Get-TransactionPathItem $BackupPath |
| 27 | `Get-TransactionPathItem` `throw` | 26 ／ .StartsWith $full Plus $root .OrdinalIgnoreCase |
| 36 | `Get-TransactionPathItem` `throw` | 34,30 ／ Or Band .Attributes $item .ReparsePoint And Ine $current $full .PSIsContainer |
| 67 | `Restore-TransactionMove` `throw` | 67 ／ And .Verified $Move Ieq $destinationStamp |
| 69 | `Restore-TransactionMove` `throw` | 68 ／ Or Ine $sourceStamp Cne $destinationStamp .Stamp $Move |
| 88 | `Publish-TransactionEntry` `throw` | 88,86 ／ And $target .PSIsContainer |
| 93 | `Publish-TransactionEntry` `throw` | 92,89,86 ／ $TestFailure $id |
| 111 | `Publish-TransactionEntry` `throw` | 108 ／ Or And Ine .BeforeFile $Entry .StartsWith .ExpectedTargetStamp Cne Get-TransactionPathItem .Backup |
| 114 | `Publish-TransactionEntry` `throw` | 114 ／ .StartsWith .AfterFile $Entry |
| 126 | `Publish-TransactionEntry` `throw` | 124 ／ Or Cne Get-TransactionPathStamp .Target $Entry .AfterFile .Backup .BeforeFile |
| 140 | `Restore-TransactionEntry` `throw` | 138,136,135 ／ Or And $TestFailure $id Imatch .Label $Entry |
| 146 | `Restore-TransactionEntry` `throw` | 145,144,135 ／ And Imatch .Label $Entry $TestFailure Isplit |
| 164 | `Restore-TransactionEntry` `throw` | 163 ／ Or And Ine $targetStamp Cne .AfterFile $Entry $backupStamp .BeforeFile |
| 179 | `Restore-TransactionEntry` `throw` | 178 ／ Cne Get-TransactionPathStamp .Target $Entry .BeforeFile |
| 191 | `Ensure-TransactionDirectory` `throw` | 191 ／ Test-Path $Path |
| 193 | `Ensure-TransactionDirectory` `throw` | 193 ／ $parent |

### ゲーム本体/character-unregister.ps1

[ソース](../../ゲーム本体/character-unregister.ps1)。検査が呼ぶ、または構成を検査する製品側。ここにある拒否・終了の行数は独立した自動試験の件数に含めない。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-CharacterIdContract → character-unregister.ps1@81` ／ `Assert-CharacterServerStopped → character-server-guard.psm1@177` ／ `Assert-CharacterTransactionsSettled → character-server-guard.psm1@69` ／ `Assert-SaveUnregisterCompatibility → character-unregister.ps1@214` ／ `Enter-CharacterOperationGuard → character-server-guard.psm1@49` ／ `Get-RegisteredCharacters → character-unregister.ps1@134` ／ `Move-CharacterTransactionPath → character-transaction.psm1@1` ／ `New-TransactionMove → character-transaction.psm1@56` ／ `Read-Host → 06-grok-network.ps1@416` ／ `Read-JsonFile → character-manager.ps1@131,character-unregister.ps1@53,validation-support.ps1@39` ／ `Remove-CommittedCharacterTransaction → character-server-guard.psm1@150` ／ `Resolve-CharacterId → character-unregister.ps1@144` ／ `Resolve-NewDefaultId → character-unregister.ps1@170` ／ `Resolve-SafeChildPath → character-unregister.ps1@117,validation-support.ps1@61` ／ `Restore-TransactionMove → character-transaction.psm1@61` ／ `Set-CharacterTransactionState → character-server-guard.psm1@132` ／ `Test-FailurePhase → character-unregister.ps1@76` ／ `Write-JsonAtomic → character-unregister.ps1@66` ／ `Write-Section → character-manager.ps1@124,character-unregister.ps1@46`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 56 | `Read-JsonFile` `throw` | 55 ／ Test-Path $Path |
| 62 | `Read-JsonFile` `throw` | 61 ／ $Label .Message .Exception $_ |
| 84 | `Assert-CharacterIdContract` `throw` | 83 ／ Test-Path $NodeCharacterIdPath |
| 88 | `Assert-CharacterIdContract` `throw` | 87 ／ Ieq $null $nodeCommand |
| 102 | `Assert-CharacterIdContract` `throw` | 101 ／  |
| 105 | `Assert-CharacterIdContract` `throw` | 104 ／ Or Ieq $null $result .ok |
| 108 | `Assert-CharacterIdContract` `throw` | 107 ／ Or Ine $exitCode .ok $result |
| 121 | `Resolve-SafeChildPath` `throw` | 119 ／ Or .IsNullOrWhiteSpace $RelativePath .IsPathRooted |
| 129 | `Resolve-SafeChildPath` `throw` | 125 ／ .StartsWith $pathFull $rootFull .OrdinalIgnoreCase |
| 149 | `Resolve-CharacterId` `throw` | 148,147 ／ Inotcontains $ids $CharacterId |
| 154 | `Resolve-CharacterId` `throw` | 153 ／ $NonInteractive |
| 165 | `Resolve-CharacterId` `throw` | 163 ／ Or .TryParse $choice $parsedChoice Ilt Igt .Count $Characters |
| 178 | `Resolve-NewDefaultId` `throw` | 177,176 ／ .IsNullOrWhiteSpace $NewDefaultCharacterId |
| 185 | `Resolve-NewDefaultId` `throw` | 184,183 ／ Inotcontains $remainingIds $NewDefaultCharacterId |
| 190 | `Resolve-NewDefaultId` `throw` | 189 ／ $NonInteractive |
| 209 | `Resolve-NewDefaultId` `throw` | 206 ／ Or .TryParse $choice $parsedChoice Ilt Igt .Count $RemainingCharacters |
| 217 | `Assert-SaveUnregisterCompatibility` `throw` | 216 ／ Test-Path $NodeSaveCompatibilityPath |
| 221 | `Assert-SaveUnregisterCompatibility` `throw` | 220 ／ Ieq $null $nodeCommand |
| 247 | `Assert-SaveUnregisterCompatibility` `throw` | 247 ／ Ine $exitCode |
| 249 | `Assert-SaveUnregisterCompatibility` `throw` | 248 ／  |
| 253 | `Assert-SaveUnregisterCompatibility` `throw` | 251 ／ Or Ieq $null $result IsNot .ok .blocked |
| 257 | `Assert-SaveUnregisterCompatibility` `throw` | 256 ／ Or .ok $result Ieq .Count .blocked |
| 275 | `Assert-SaveUnregisterCompatibility` `throw` | 269,268 ／ Or Ieq $null $item IsNot .file Inotmatch .reason Cnotcontains $knownReasons .references |
| 280 | `Assert-SaveUnregisterCompatibility` `throw` | 278,268 ／ Or .TryParse $Matches $slotNumber Igt $SaveSlotCount |
| 289 | `Assert-SaveUnregisterCompatibility` `throw` | Plus Join $messages |
| 303 | `script` `Assert-CharacterTransactionsSettled` | 301 ／ Assert-CharacterTransactionsSettled $GameRoot |
| 309 | `script` `throw` | 308 ／ Ilt $SaveSlotCount |
| 313 | `script` `throw` | 312 ／ Ile .Count $characters |
| 316 | `script` `Assert-CharacterIdContract` | Assert-CharacterIdContract $targetId |
| 322 | `script` `throw` | 321 ／ Ine .Count $targetProfiles |
| 326 | `script` `throw` | 324 ／ Ine .defaultCharacterId $profileConfig $gameConfig |
| 333 | `script` `Assert-SaveUnregisterCompatibility` | Assert-SaveUnregisterCompatibility $targetId .Count $remainingCharacters .rules $gameConfig |
| 357 | `script` `throw` | 356,349 ／ Test-Path $requiredPath |
| 361 | `script` `throw` | 360 ／ Test-Path $disabledPackagePath |
| 379 | `script` `exit` | 375 ／ Ieq $Mode |
| 381 | `script` `Assert-CharacterServerStopped` | Assert-CharacterServerStopped |
| 386 | `script` `throw` | 385,382 ／ Cne $confirmation |
| 390 | `script` `Assert-CharacterServerStopped` | Assert-CharacterServerStopped |
| 424 | `script` `throw` | 423 ／ Test-FailurePhase |
| 435 | `script` `throw` | 434 ／ Test-FailurePhase |
| 451 | `script` `throw` | 450,448 ／ And Ieq .Kind $entry Test-FailurePhase |
| 468 | `script` `throw` | 468 ／ Ine $LASTEXITCODE |
| 471 | `script` `throw` | 471 ／ Ine $LASTEXITCODE |
| 481 | `script` `throw` | 480,478,474 ／ Test-FailurePhase |
| 491 | `script` `throw` | 488,478,474 ／ Cne .ReadAllText $GameConfigPath $backupGameConfigPath |
| 502 | `script` `throw` | 501,499,474 ／ Test-FailurePhase |
| 512 | `script` `throw` | 509,499,474 ／ Cne .ReadAllText $ProfileConfigPath $backupProfileConfigPath |
| 524 | `script` `throw` | 524,474 ／ Test-FailurePhase .Kind $entry |
| 547 | `script` `throw` | 546,544,474 ／ Test-FailurePhase |
| 558 | `script` `throw` | 557,474 ／ $hasUnrestoredState |
| 564 | `script` `throw` | 474 ／ $originalFailure |
| 570 | `script` `throw` | 569,567 ／ Test-FailurePhase |
| 597 | `script` `exit` | 594 ／  |

### ゲーム本体/launch-node-grok.ps1

[ソース](../../ゲーム本体/launch-node-grok.ps1)。検査が呼ぶ、または構成を検査する製品側。ここにある拒否・終了の行数は独立した自動試験の件数に含めない。

呼び得るプロジェクト関数（同名は定義を併記）　`Get-CharacterChatApiKeys → api-key-store.psm1@184` ／ `Read-Host → 06-grok-network.ps1@416`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 60 | `script` `throw` | 59 ／ .IsNullOrWhiteSpace $plainXaiKey |

### ゲーム本体/launch-node.ps1

[ソース](../../ゲーム本体/launch-node.ps1)。検査が呼ぶ、または構成を検査する製品側。ここにある拒否・終了の行数は独立した自動試験の件数に含めない。

呼び得るプロジェクト関数（同名は定義を併記）　`Resolve-NodeExecutable → launch-node.ps1@24`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 44 | `Resolve-NodeExecutable` `throw` |  |
| 50 | `script` `throw` | 49 ／ Or Ine $LASTEXITCODE Inotmatch $nodeVersion |
| 55 | `script` `throw` | 54 ／ Test-Path $nodeServerRoot |
| 78 | `script` `throw` | 77 ／ Ine $sharpProbeExitCode |
| 86 | `script` `throw` | 85 ／ Test-Path $entryPoint |
| 114 | `script` `throw` | 113 ／ Ine $nodeExitCode |

### ゲーム本体/manage-api-keys.ps1

[ソース](../../ゲーム本体/manage-api-keys.ps1)。検査が呼ぶ、または構成を検査する製品側。ここにある拒否・終了の行数は独立した自動試験の件数に含めない。

呼び得るプロジェクト関数（同名は定義を併記）　`Get-CharacterChatApiKeyStatus → api-key-store.psm1@280` ／ `Read-Host → 06-grok-network.ps1@416` ／ `Remove-ApiKeysInteractively → manage-api-keys.ps1@95` ／ `Remove-CharacterChatApiKeys → api-key-store.psm1@329` ／ `Save-ApiKeysInteractively → manage-api-keys.ps1@60` ／ `Save-CharacterChatApiKeys → api-key-store.psm1@124` ／ `Show-ApiKeyStatus → manage-api-keys.ps1@37` ／ `Test-SecureInputPresent → manage-api-keys.ps1@10`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 68 | `Save-ApiKeysInteractively` `throw` | 67 ／ Test-SecureInputPresent $secureXaiKey |
| 133 | `script` `throw` | 120 ／ Ieq $selectedAction |
| 143 | `script` `exit` |  |
| 148 | `script` `exit` | 144 ／  |

### ゲーム本体/node-server/test-support/character-manager-test-worker.ps1

[ソース](../../ゲーム本体/node-server/test-support/character-manager-test-worker.ps1)。人物試験の子。隔離PowerShellプロセスで管理操作を実行し、プロトコルの失敗・状態を呼出元に返す。

呼び得るプロジェクト関数（同名は定義を併記）　`Invoke-WorkerRequest → character-manager-test-worker.ps1@24`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 20 | `script` `throw` | 20 ／ Ieq $null $LASTEXITCODE |
| 45 | `Invoke-WorkerRequest` `throw` | 43 ／ Or Ine .Count $result IsNot .BaseObject .PSObject .Error .Streams $pipeline |
| 79 | `script` `throw` | 75 ／ Or Ine .Count .Properties .PSObject $request IsNot .id Cnotmatch .characterId .mode |
| 85 | `script` `exit` |  |
| 88 | `script` `exit` | 86 ／  |

### ゲーム本体/test-game.ps1

[ソース](../../ゲーム本体/test-game.ps1)。領域選択、Nodeの開始・合流、サーバー停止・所有データの清掃を集約する。

呼び得るプロジェクト関数（同名は定義を併記）　`Acquire-TestRun → node-suite-support.ps1@16` ／ `Assert-OwnedTestPath → test-support.ps1@838` ／ `Initialize-TestRuntimeContexts → test-support.ps1@163` ／ `Invoke-NodeServerUnitTests → test-support.ps1@805` ／ `Join-FullNodeSuite → node-suite-support.ps1@55` ／ `Remove-TestData → test-support.ps1@1015` ／ `Start-FullNodeSuite → node-suite-support.ps1@29` ／ `Stop-AllTestServers → test-support.ps1@844`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 22 | `script` `exit` | 20 ／ And $SkipNodeUnitTests Ieq $Area |
| 27 | `script` `exit` | 25 ／ And $SkipCharacterLifecycleTests Inotin $Area |
| 82 | `script` `Assert-OwnedTestPath` | 81,80 ／ Assert-OwnedTestPath .GetFullPath $TestCharacterInputRoot |
| 128 | `script` `$failures.Add` | 127 ／ .Add $failures .Message .Exception $_ |
| 132 | `script` `$failures.Add` | 132 ／ .Add $failures .Message .Exception $_ |
| 134 | `script` `$failures.Add` | 134,133 ／ .Add $failures .Message .Exception $_ |
| 137 | `script` `$failures.Add` | 137,136 ／ .Add $failures .Message .Exception $_ |
| 138 | `script` `$failures.Add` | 136 ／ .Add $failures |
| 146 | `script` `exit` | 143 ／ Igt .Count $failures |
| 152 | `script` `exit` |  |

### ゲーム本体/tests/areas/01-source-contracts.ps1

[ソース](../../ゲーム本体/tests/areas/01-source-contracts.ps1)。test-gameの累積領域。隔離サーバー・共有する検査入力を通じて実HTTP、素材またはソース契約を判定する。 先頭検査領域の責務別スクリプトを、既存の評価順で同一スコープへ読み込む。

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 17 | `script` `throw` | 16,14 ／ Test-Path $path |
| 26 | `script` `throw` | 20,14 ／ Or Ilt .Length $bytes Ine |
| 36 | `script` `throw` | 35,14 ／ Igt .Count $parseErrors |

### ゲーム本体/tests/areas/02-scene-images.ps1

[ソース](../../ゲーム本体/tests/areas/02-scene-images.ps1)。test-gameの累積領域。隔離サーバー・共有する検査入力を通じて実HTTP、素材またはソース契約を判定する。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-Test → test-support.ps1@242` ／ `ConvertFrom-TestJson → test-support.ps1@351` ／ `Invoke-RawHttpTestRequest → test-support.ps1@564` ／ `Invoke-TestRequest → test-support.ps1@280` ／ `Start-FunctionalTestRuntime → test-support.ps1@177`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 5 | `script` `Assert-Test` | And Ieq .StatusCode $sceneCssResponse Imatch .Headers |
| 12 | `script` `Assert-Test` | And Imatch $sceneCssContent |
| 27 | `script` `Assert-Test` | And Ieq .StatusCode $albumCssResponse Imatch .Headers .Content |
| 45 | `script` `Assert-Test` | Imatch $sceneRequestEpoch |
| 77 | `script` `Assert-Test` | And Ieq .StatusCode $sceneResponse Imatch .id $sceneResult .imageUrl .IsNullOrWhiteSpace .prompt .compositionMode |
| 89 | `script` `Assert-Test` | And Ieq .StatusCode $sceneImageResponse .Headers Igt .Length $sceneImageBytes |
| 96 | `script` `Assert-Test` | And Test-Path $sceneMetadataPath Join-Path $SceneImageRoot .id $sceneResult |
| 105 | `script` `Assert-Test` | And Ieq .version $sceneMetadata .type .source .userText $sceneUserText .assistantText $sceneAssistantText Inotcontains |
| 129 | `script` `Assert-Test` | And Ieq .requestReplayed $replayedScene $true .id $sceneResult .Count Get-ChildItem $SceneImageRoot |
| 144 | `script` `Assert-Test` | Ieq .StatusCode $conflictingSceneResponse |
| 161 | `script` `Assert-Test` | And Ieq .StatusCode $legacyReuseResponse .Count Get-ChildItem $SceneImageRoot |
| 173 | `script` `Assert-Test` | And Ieq .StatusCode $freshSceneResponse Ine .id $freshSceneResult $sceneResult .Count Get-ChildItem $SceneImageRoot |
| 195 | `script` `Assert-Test` | And Ieq .StatusCode $thirdSceneResponse Ine .id $thirdSceneResult $sceneResult $freshSceneResult .mockPromptCalls .gameId |
| 215 | `script` `Assert-Test` | And Ieq .StatusCode $usageResponse .generated .scenePromptReuse .session $usageResult .reused .cumulative .requestCount |
| 252 | `script` `Assert-Test` | And Ieq .StatusCode $twoCharacterSceneResponse .Count .participantCharacterIds $twoCharacterSceneResult .version $twoCharacterMetadata .participants .visualSnapshot |
| 286 | `script` `Assert-Test` | And Ieq .StatusCode $invalidSceneResponse .code $invalidSceneResult |
| 303 | `script` `Assert-Test` | Ieq .StatusCode $freeDialogueSceneResponse |
| 319 | `script` `Assert-Test` | And Ieq .StatusCode $firstFailureResponse .code $firstFailureResult .Count Get-ChildItem $SceneImageRoot |
| 331 | `script` `Assert-Test` | Ieq .StatusCode $failureConflictResponse |
| 340 | `script` `Assert-Test` | And Ieq .StatusCode $failureUnknownResponse .code $failureUnknownResult |
| 354 | `script` `Assert-Test` | And Ieq .StatusCode $failureRetryResponse .requestReplayed $failureRetryResult $false .mockPromptCalls Plus $failurePromptCallsBefore .mockNovelAiCalls |
| 369 | `script` `Assert-Test` | And Ieq .requestReplayed $failureFinalReplay $true .id $failureRetryResult .mockPromptCalls .mockNovelAiCalls .Count Get-ChildItem |
| 420 | `script` `Assert-Test` | And Ieq .StatusCode $albumResponse .total $album .Count .items .hasMore $false .sort |
| 460 | `script` `Assert-Test` | And Ieq .Count .items $albumPage .hasMore $true $albumSecondPage Ine .id |
| 475 | `script` `Assert-Test` | And Ieq .sort $oldestAlbum .favoriteOnly $false Join .items ForEach-Object .id $_ |
| 489 | `script` `Assert-Test` | And Ieq .total $ayabeAlbum .Count .participants .items Where-Object .characterId $_ $FunctionalPrimaryId |
| 511 | `script` `Assert-Test` | And Ieq .StatusCode $invalidAlbumResponse $invalidAlbumSortResponse $invalidFavoriteFilterResponse |
| 525 | `script` `Assert-Test` | And Ieq .StatusCode $invalidFavoriteResponse .code $invalidFavoriteResult |
| 546 | `script` `Assert-Test` | And Ieq .StatusCode $favoriteResponse .id $favoriteResult $legacyAlbumId .favorite $true .changed .version |
| 567 | `script` `Assert-Test` | And Ieq .StatusCode $protectedDeleteResponse .code $protectedDeleteResult Test-Path Join-Path $SceneImageRoot $legacyAlbumId |
| 589 | `script` `Assert-Test` | And Ieq .favoriteStateAvailable $recoveredFavoriteAlbum $true .id .items $legacyAlbumId .favoriteIds $restoredFavoriteStore |
| 599 | `script` `Assert-Test` | And Ieq .StatusCode $unfavoriteResponse .favorite $unfavoriteResult $false |
| 611 | `script` `Assert-Test` | And Ieq .StatusCode $thumbnailResponse .Headers Igt .Length $thumbnailBytes Test-Path $thumbnailPath |
| 619 | `script` `Assert-Test` | Ieq .Length .Content $thumbnailReplay $thumbnailBytes |
| 626 | `script` `Assert-Test` | Ieq .StatusCode $legacyThumbnailResponse |
| 633 | `script` `Assert-Test` | And Ieq .StatusCode $deleteWithoutOrigin Test-Path Join-Path $SceneImageRoot $legacyAlbumId |
| 645 | `script` `Assert-Test` | And Ieq .StatusCode $deleteSceneImageResponse .deleted $deleteSceneImageResult $true .permanentlyDeleted .thumbnailDeleted Test-Path Join-Path |
| 674 | `script` `Assert-Test` | And Ieq .StatusCode $deletedSceneImageResponse $duplicateDeleteResponse .id .Body ConvertFrom-Json $legacyAlbumId .deleted $true |
| 708 | `script` `Assert-Test` | And Ieq .favoriteStateAvailable $unavailableFavoriteAlbum $false .Count .items Where-Object Ine $null .favorite |
| 726 | `script` `Assert-Test` | And Ieq .requestReplayed $albumNoApiReplay $true .mockPromptCalls $failureFinalReplay .mockNovelAiCalls |
| 752 | `script` `Assert-Test` | And Ieq .StatusCode $customResponse .userImageRequest $customMetadata .userText .source $sceneUserText .assistantText $sceneAssistantText |
| 770 | `script` `Assert-Test` | And Ieq .requestReplayed $customReplay $true .id $customResult .Count Get-ChildItem $SceneImageRoot Plus |
| 793 | `script` `Assert-Test` | And Ieq .StatusCode $twoCharacterCustomResponse .Count .participants .visualSnapshot $twoCharacterCustomMetadata .userImageRequest |
| 829 | `script` `Assert-Test` | And Ceq .userImageRequest $customAlbumItem $customMetadata $endingAlbumItem |
| 834 | `script` `Assert-Test` | And Ieq .StatusCode $endingSceneResponse .version $endingSceneMetadata .type .source .gameId $RunId .branchId |
| 862 | `script` `Assert-Test` | Ieq .StatusCode $overlongCustomResponse |
| 873 | `script` `Assert-Test` | Ieq .StatusCode $invalidCustomResponse |

### ゲーム本体/tests/areas/03-character-lifecycle.ps1

[ソース](../../ゲーム本体/tests/areas/03-character-lifecycle.ps1)。人物補助。合成した人物と所有ルートで登録・解除・競合を処理し、グループの失敗と後始末を親へ伝える。

呼び得るプロジェクト関数（同名は定義を併記）　`Invoke-CharacterLifecycleGroups → test-support.ps1@862`

1行目から `Invoke-CharacterLifecycleGroups` に委譲。独自の期待値は持たず、呼出し失敗は親へ伝播する。

### ゲーム本体/tests/areas/03-configuration-assets.ps1

[ソース](../../ゲーム本体/tests/areas/03-configuration-assets.ps1)。test-gameの累積領域。隔離サーバー・共有する検査入力を通じて実HTTP、素材またはソース契約を判定する。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-NodeSuitePathChain → node-suite-support.ps1@2` ／ `Assert-OwnedTestPath → test-support.ps1@838` ／ `Assert-Test → test-support.ps1@242` ／ `ConvertFrom-TestJson → test-support.ps1@351` ／ `Invoke-NodeCharacterContractValidation → character-manager.ps1@144,validation-support.ps1@199` ／ `Invoke-TestRequest → test-support.ps1@280` ／ `Select-TestRuntimeContext → test-support.ps1@126` ／ `Start-FunctionalTestRuntime → test-support.ps1@177`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 6 | `script` `Assert-Test` | And Or Is .version $gameConfig Igt Ieq Rem $ConfiguredGameData |
| 17 | `script` `Assert-Test` | And Igt .chatHeightDvh .portrait .display $gameConfig .heightDvh .character Is .breathingEnabled Ilt |
| 25 | `script` `Assert-Test` | And Ieq .currentVersion .save .rules $gameConfig .maxCharacters .synopsis .maxEntries .secretProfile .maxTextCharacters |
| 33 | `script` `Assert-Test` | And Ieq .maxEntries .worldEvent .rules $gameConfig .maxTextCharacters |
| 37 | `script` `Assert-Test` | And Ieq .Count .blocks .storyMode .rules $gameConfig Join .id .maxChoices .maxChoiceCharacters |
| 50 | `script` `Assert-Test` | And Icontains .preferredBackgroundIds $nightStoryBlock |
| 59 | `script` `Assert-Test` | And Ieq .minimumAge .characterCustomization .rules $gameConfig .maxDisplayNameCharacters .maxSelectionDescriptionCharacters .maxInitialMessageCharacters .maxSectionCharacters .maxTotalSectionCharacters |
| 70 | `script` `Assert-Test` | And Ieq Join .Name $memoryCategoryProperties .label .past_event .categories .importantMemory .rules $gameConfig |
| 83 | `script` `Assert-Test` | And Ieq .defaultEnabled .realTime .rules $gameConfig $false .timeZone .utcOffsetMinutes Ige .Count |
| 89 | `script` `Assert-Test` | And Ieq .defaultName .playerProfile .rules $gameConfig .maxNameCharacters .maxDescriptionCharacters .defaultRelationship .maxRelationshipCharacters |
| 100 | `script` `Assert-Test` | And Igt .Count $portraitBackgroundPaths Ieq Where-Object Or .IsNullOrWhiteSpace $_ Imatch .Properties |
| 117 | `script` `Assert-Test` | Ieq .Count .characters $gameConfig Where-Object Or Ine $null .Properties .PSObject .display |
| 170 | `script` `Assert-Test` | And $characterBreathingSettingsValid Is .breathingEnabled .character .portrait .display $gameConfig Imatch $appContent Inotmatch |
| 183 | `script` `Assert-Test` | And Igt .Count $characterIds Icontains .defaultCharacterId $gameConfig |
| 192 | `script` `Invoke-NodeCharacterContractValidation` | Invoke-NodeCharacterContractValidation .Source Get-Command $rawCatalog |
| 195 | `script` `Assert-Test` | .Success $catalogResult |
| 247 | `script` `Assert-Test` | $characterVisualContractValid |
| 254 | `script` `Assert-Test` | And Imatch $managerContent $transactionContent |
| 272 | `script` `Assert-Test` | 268 ／ And Ieq .StatusCode $thumbnailResponse .Headers Igt .RawContentLength Ile |
| 286 | `script` `Assert-Test` | And Ieq .schemaVersion $personalityCatalog $null .Properties .PSObject .sections $personalitySectionOrder .Count .characters |
| 310 | `script` `Assert-Test` | And Ieq .Count .worlds $worldCatalog .id .preset .customWorlds .limits .customWorldCount |
| 321 | `script` `Assert-Test` | And Ieq .mode $diagnosticCatalog .available |
| 325 | `script` `Assert-Test` | Ieq .Count .sources $diagnosticCatalog Plus $characterIds .worlds $worldCatalog |
| 342 | `script` `Assert-Test` | And .defaultSelected $conversationSystemSource Igt .characters $sceneSystemSource $freeDialogueSystemSource $multiSceneSystemSource $situationSystemSource |
| 353 | `script` `Assert-Test` | And Ieq .Count .worlds $worldCatalog Where-Object $worldSourceId .id $_ .sources $diagnosticCatalog |
| 383 | `script` `throw` | 380,379 ／  |
| 386 | `script` `Assert-Test` | Ieq $diagnosticStatus |
| 408 | `script` `Assert-Test` | And Imatch $createdWorldId Ieq .customWorldCount .catalog $createWorld |
| 415 | `script` `Assert-Test` | And Ieq .id .world $editableWorld $createdWorldId .revision .catalog $createWorld |
| 432 | `script` `Assert-Test` | Ieq .Count .worlds .catalog $editedWorld Where-Object And .id $_ $createdWorldId .label |
| 450 | `script` `Assert-Test` | And Ieq .changed $unchangedWorld $false .revision .catalog $editedWorld |
| 464 | `script` `throw` | 462,461 ／  |
| 478 | `script` `throw` | 476,475 ／  |
| 493 | `script` `throw` | 491,490 ／  |
| 495 | `script` `Assert-Test` | And Ieq $conflictStatus $invalidWorldStatus $obsoletePropertyStatus |
| 527 | `script` `throw` | 525,524 ／  |
| 537 | `script` `throw` | 537,536 ／ Ieq $null .Response .Exception $_ |
| 556 | `script` `Assert-Test` | And Ieq $worldLimitStatus $presetDeleteStatus .deletedWorldId $deletedLimitWorld $lastLimitWorldId .customWorldCount .catalog $replacementWorld .Count |
| 575 | `script` `Assert-Test` | And Igt .Count $backgroundIds Ccontains .background .defaults $gameConfig $initialBackgroundIds Ceq Join |
| 587 | `script` `Assert-Test` | 586 ／ And .IsNullOrWhiteSpace .label $set Is .defaultEnabled Igt .Count .backgroundIds Or Ieq |
| 596 | `script` `Assert-Test` | 595 ／ .IsNullOrWhiteSpace .label .Value $background |
| 601 | `script` `Assert-Test` | And Ige .Count $backgroundSegments Ceq Ieq Where-Object Or Iin $_ Imatch |
| 608 | `script` `Assert-OwnedTestPath` | Assert-OwnedTestPath $testBackgroundFile |
| 609 | `script` `Assert-NodeSuitePathChain` | Assert-NodeSuitePathChain $testBackgroundFile |
| 630 | `script` `Assert-Test` | And Ieq .StatusCode $backgroundResponse Imatch .ContentType Igt .Length $localImage Ceq .ToBase64String |
| 644 | `script` `Assert-Test` | And Igt .Count $tracks Ieq $mappings $backgroundIds |
| 647 | `script` `Assert-Test` | 645 ／ Ine $null $tracks $trackId |
| 651 | `script` `Assert-Test` | 650,649 ／ .IsNullOrWhiteSpace .Value $track $property |
| 654 | `script` `Assert-Test` | Ieq .creatorName .credits $gameConfig |
| 659 | `script` `Assert-OwnedTestPath` | Assert-OwnedTestPath $localAudio |
| 660 | `script` `Assert-NodeSuitePathChain` | Assert-NodeSuitePathChain $localAudio |
| 662 | `script` `Assert-Test` | Ieq .Hash Get-FileHash $localAudio .sha256 $audioTrack |
| 670 | `script` `Assert-Test` | And Ieq .StatusCode $audioResponse Imatch .Headers .RawContentLength $length |
| 688 | `script` `Assert-Test` | And Ieq .StatusCode $rangeResponse Imatch .ContentType .Headers $length .Length $received $read |

### ゲーム本体/tests/areas/04-chat-memories.ps1

[ソース](../../ゲーム本体/tests/areas/04-chat-memories.ps1)。test-gameの累積領域。隔離サーバー・共有する検査入力を通じて実HTTP、素材またはソース契約を判定する。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-Test → test-support.ps1@242` ／ `ConvertFrom-TestJson → test-support.ps1@351` ／ `Invoke-TestRequest → test-support.ps1@280` ／ `New-CompleteTestChatRequest → 04-chat-memories.ps1@7` ／ `New-TestWorldlineTurn → test-support.ps1@661` ／ `Select-TestRuntimeContext → test-support.ps1@126`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 120 | `script` `Assert-Test` | 114 ／ Ine $null .naked .outfits $character |
| 123 | `script` `Assert-Test` | 114 ／ Ieq .Count .Properties .PSObject .expressions .naked .outfits $character $validExpressionIds |
| 155 | `script` `Assert-Test` | 128,114 ／ And .IsNullOrWhiteSpace .reply $demoResponse Ile .Length .maxCharacters .rules $gameConfig |
| 162 | `script` `Assert-Test` | 128,114 ／ And Icontains $validExpressionIds .expression $demoResponse $outfitIds .outfit $backgroundIds .background |
| 167 | `script` `Assert-Test` | 128,114 ／ Ine $null .Properties .PSObject $demoResponse |
| 171 | `script` `Assert-Test` | 170,128,114 ／ And Ieq .reply $demoResponse Plus .expression .defaults $gameConfig .outfit .background .Count |
| 201 | `script` `Assert-Test` | 114 ／ Ieq .outfit $nakedResponse |
| 213 | `script` `Assert-Test` | Ine $null $storyBlock |
| 255 | `script` `Assert-Test` | And Ieq .Count .choices $storyOptions Where-Object Inotcontains $backgroundIds .background $_ .requestReplayed |
| 276 | `script` `throw` | 273,272 ／  |
| 285 | `script` `Assert-Test` | And Ieq $reusedStoryOptionsStatus .Count .choices $changedStoryOptions .requestReplayed $false |
| 307 | `script` `Assert-Test` | And Ieq Join .participantCharacterIds $storyEncounter $requestedStoryParticipants .background .choices $storyOptions .blockId |
| 323 | `script` `Assert-Test` | And Ige .Count .participantCharacterIds $randomEncounter Ile Ieq Where-Object Inotcontains .allowedCharacterIds $storyEncounterBody |
| 363 | `script` `Assert-Test` | And .IsNullOrWhiteSpace .reply $storySceneStartResponse Ieq .Count .choices .blockFlow Inotcontains .Name .Properties |
| 390 | `script` `Assert-Test` | And Ieq .Count .choices $storyTurnResponse .blockFlow Inotcontains .Name .Properties .PSObject |
| 439 | `script` `Assert-Test` | And Ieq .Count .characterParameterEndValues $parameterStoryResponse Join $parameterResultValues Format .participantCharacterIds $storyEncounter |
| 457 | `script` `throw` | 457,456 ／ Ieq $null .Response .Exception $_ |
| 460 | `script` `Assert-Test` | Ieq $emptyParameterStatus |
| 474 | `script` `Assert-Test` | Igt .Count $movementBackgroundIds |
| 487 | `script` `Assert-Test` | 476 ／ Ceq .background $backgroundResponse $backgroundId |
| 519 | `script` `Assert-Test` | And Ieq .background $restrictedAssetResponse .defaults $gameConfig .outfit .expression |
| 542 | `script` `throw` | 542,541 ／ Ieq $null .Response .Exception $_ |
| 545 | `script` `Assert-Test` | Ieq $invalidAssetStatus |
| 563 | `script` `Assert-Test` | 551 ／ .IsNullOrWhiteSpace .reply $limitResponse |
| 577 | `script` `throw` | 577,576,551 ／ Ieq $null .Response .Exception $_ |
| 581 | `script` `Assert-Test` | 551 ／ And Ieq $overLimitStatus Or .IsNullOrWhiteSpace $overLimitError Imatch |
| 612 | `script` `Assert-Test` | And .IsNullOrWhiteSpace .reply $profileResponse Inotmatch |
| 627 | `script` `Assert-Test` | .IsNullOrWhiteSpace .reply $profileBoundaryResponse |
| 658 | `script` `throw` | 658,657,646 ／ Ieq $null .Response .Exception $_ |
| 661 | `script` `Assert-Test` | 646 ／ Ieq $invalidStatus |
| 680 | `script` `Assert-Test` | .IsNullOrWhiteSpace .reply $unsetRelationshipResponse |
| 716 | `script` `Assert-Test` | .IsNullOrWhiteSpace .reply $directionalRelationshipResponse |
| 807 | `script` `throw` | 807,806,795 ／ Ieq $null .Response .Exception $_ |
| 810 | `script` `Assert-Test` | 795 ／ Ieq $invalidStatus |
| 832 | `script` `Assert-Test` | And Ieq .Count .characterStates $twoCharacterResponse Icontains ForEach-Object .characterId $_ $primaryId $secondaryId |
| 858 | `script` `throw` | 858,857,844 ／  |
| 860 | `script` `Assert-Test` | 844 ／ Ieq $invalidStatus |
| 881 | `script` `throw` | 878,877 ／  |
| 884 | `script` `Assert-Test` | Ieq $uiEventStatus |
| 907 | `script` `Assert-Test` | .IsNullOrWhiteSpace .reply $firstChat |
| 910 | `script` `Assert-Test` | Ieq .requestReplayed $firstChat $false |
| 927 | `script` `throw` | 927,926 ／ Ieq $null .Response .Exception $_ |
| 930 | `script` `Assert-Test` | Ieq $missingParticipantStatesStatus |
| 945 | `script` `throw` | 945,944 ／ Ieq $null .Response .Exception $_ |
| 948 | `script` `Assert-Test` | Ieq $missingParticipantIdsStatus |
| 958 | `script` `Assert-Test` | Ieq .requestReplayed $secondChat $true |
| 961 | `script` `Assert-Test` | Ieq .reply $secondChat $firstChat |
| 975 | `script` `throw` | 972,971 ／  |
| 978 | `script` `Assert-Test` | Ieq $mismatchStatus |
| 1001 | `script` `throw` | 1001,1000 ／ Ieq $null .Response .Exception $_ |
| 1004 | `script` `Assert-Test` | Ieq $tooManyWorldEventsStatus |
| 1030 | `script` `Assert-Test` | And Ieq .enabled $realTimeEnabled $true .sharedWithGrok .realTimeContext $realTimeChat .timeZone .localDate .weekday |
| 1059 | `script` `Assert-Test` | And Ieq .enabled $realTimeDisabled $false .sharedWithGrok .realTimeContext $realTimeOffChat .realTime $realTimeOffStatus |
| 1078 | `script` `Assert-Test` | Ieq .requestReplayed $regenerateResponse $false |
| 1094 | `script` `Assert-Test` | And Ieq .requestReplayed $editedResponse $false .IsNullOrWhiteSpace .reply |
| 1104 | `script` `Assert-Test` | And Ieq .requestReplayed $editedRetryResponse $true .reply $editedResponse |
| 1159 | `script` `throw` | 1156,1155,1141 ／  |
| 1162 | `script` `Assert-Test` | 1141 ／ Ieq $invalidStatus |
| 1182 | `script` `throw` | 1179,1178 ／  |
| 1185 | `script` `Assert-Test` | Ieq $duplicateStateStatus |
| 1208 | `script` `Assert-Test` | 1198 ／ .IsNullOrWhiteSpace .reply $knownHistoryResponse |
| 1225 | `script` `throw` | 1223,1222 ／  |
| 1227 | `script` `Assert-Test` | Ieq $absentHistoryStatus |
| 1261 | `script` `Assert-Test` | And .IsNullOrWhiteSpace .summary $mediumResponse Ile .Length .Count .ongoingTopics .unresolvedItems Ieq .requestReplayed |
| 1273 | `script` `Assert-Test` | And Ieq .requestReplayed $mediumReplay $true .summary $mediumResponse |
| 1289 | `script` `throw` | 1289,1288 ／ Ieq $null .Response .Exception $_ |
| 1292 | `script` `Assert-Test` | Ieq $fourTurnStatus |
| 1325 | `script` `Assert-Test` | .IsNullOrWhiteSpace .summary $jointMediumResponse |
| 1355 | `script` `Assert-Test` | .IsNullOrWhiteSpace .reply $mediumChatResponse |

### ゲーム本体/tests/areas/05-saves.ps1

[ソース](../../ゲーム本体/tests/areas/05-saves.ps1)。test-gameの累積領域。隔離サーバー・共有する検査入力を通じて実HTTP、素材またはソース契約を判定する。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-Test → test-support.ps1@242` ／ `ConvertFrom-TestJson → test-support.ps1@351` ／ `Invoke-TestRequest → test-support.ps1@280` ／ `New-TestThumbnailDataUrl → test-support.ps1@710` ／ `New-TestWorldlineTurn → test-support.ps1@661` ／ `Select-TestRuntimeContext → test-support.ps1@126`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 6 | `script` `Assert-Test` | And Ieq .Count .slots $slots $ConfiguredSaveSlotCount .slotId Minus |
| 13 | `script` `Assert-Test` | Ieq .Count .slots $slots Where-Object .occupied $_ |
| 178 | `script` `Assert-Test` | And Ieq .saveVersion .save $currentMediumResponse $ConfiguredSaveVersion $currentMediumLoad .Count .entries .mediumMemory .pendingStreams |
| 295 | `script` `Assert-Test` | And Ieq .playStyle .save $storySaveResponse $storySaveLoad .mode .day .story .phase .blockId |
| 368 | `script` `Assert-Test` | And Ieq .rapport .characterParameterValues .story .save $parameterSceneLoad $parameterPrimaryId .blockStartCharacterParameterValues $parameterSecondaryId .pendingCharacterParameterValues |
| 416 | `script` `Assert-Test` | And Ieq .phase .story .save $parameterResultLoad .rapport .characterParameterValues $parameterPrimaryId .before .values |
| 473 | `script` `Assert-Test` | And Ieq .phase .story .save $parameterChoosingLoad .rapport .characterParameterValues $parameterPrimaryId .blockStartCharacterParameterValues .pendingCharacterParameterValues |
| 503 | `script` `throw` | 503,502 ／ Ieq $null .Response .Exception $_ |
| 509 | `script` `Assert-Test` | And Ieq $invalidParameterStatus .rapport .pendingCharacterParameterValues .story .save $parameterLoadAfterRejectedSave $parameterPrimaryId |
| 555 | `script` `Assert-Test` | And Ieq .phase .story .save $storyResultLoad .blockId .blockResult .Count .currentParticipantIds Join |
| 578 | `script` `Assert-Test` | And Ieq .phase .story .save $loopResultLoad .loopCompletedBlockCount .blockCount .loopEncounteredCharacters Join .loopBackgroundIds |
| 615 | `script` `Assert-Test` | And Ieq .phase .story .save $storyChoosingSaveLoad .background .Count .selectedParticipantIds .choices |
| 634 | `script` `throw` | 634,633 ／ Ieq $null .Response .Exception $_ |
| 637 | `script` `Assert-Test` | Ieq $mixedStyleStatus |
| 652 | `script` `throw` | 649,648 ／  |
| 655 | `script` `Assert-Test` | Ieq $unsupportedStatus |
| 687 | `script` `Assert-Test` | And Ieq .saveVersion .save $versionSixteenLoad $ConfiguredSaveVersion .displayName $loadedCustomization .age .selectionDescription .initialMessage |
| 743 | `script` `Assert-Test` | And .enabled .world .save $worldOffLoad Ieq .id .Count .recentTurns Where-Object $_ |
| 784 | `script` `Assert-Test` | And Ieq .saveVersion .save $freeDialogueSaveLoad $ConfiguredSaveVersion .mode .Count .recentTurns .activeCharacterIds |
| 847 | `script` `Assert-Test` | And Ieq .Count .recentTurns .save $mixedTrackLoad $loadedTrackSequence |
| 890 | `script` `Assert-Test` | And Igt .GetByteCount .UTF8 $maxTrackSaveBody Ile .maxRequestBodyBytes .save .rules $gameConfig |
| 903 | `script` `Assert-Test` | And Ieq .Count .recentTurns .save $maxTrackLoad Where-Object .contextTrack $_ |
| 972 | `script` `Assert-Test` | And Ieq .Count .activeCharacterIds .save $twoCharacterSaveLoad .recentTurns .sceneImageIds .id $twoCharacterSceneResult |
| 998 | `script` `Assert-Test` | And Ieq .revision .save $swappedCharacterResponse .primaryCharacterId $swappedCharacterLoad $FunctionalSecondaryId .Count .activeCharacterIds $FunctionalPrimaryId |
| 1023 | `script` `Assert-Test` | And Ieq .revision .save $saved .slotName .Count .sceneImageIds .id $sceneResult $freshSceneResult |
| 1042 | `script` `Assert-Test` | And Ieq .slotId .save $lastSlotSaved $ConfiguredSaveSlotCount .revision |
| 1052 | `script` `Assert-Test` | .deleted $lastSlotDeleted |
| 1063 | `script` `throw` | 1060,1059 ／  |
| 1066 | `script` `Assert-Test` | Ieq $outsideSlotStatus |
| 1075 | `script` `Assert-Test` | And .occupied $savedSlot .hasThumbnail |
| 1081 | `script` `Assert-Test` | And Ieq .StatusCode $thumbnailResponse Imatch .Headers Igt .RawContentLength |
| 1098 | `script` `throw` | 1095,1094 ／  |
| 1101 | `script` `Assert-Test` | Ieq $saveConflictStatus |
| 1108 | `script` `Assert-Test` | And Ieq .Count .recentTurns .save $loaded .content .user .assistant |
| 1118 | `script` `Assert-Test` | And Ieq .Count .characterStates .save $loaded .Properties .PSObject .memoryScopes .Value .category |
| 1197 | `script` `Assert-Test` | And Ieq .id .world .save $customWorldLoad $createdWorldId .Count .recentTurns Where-Object Ine |
| 1230 | `script` `throw` | 1230,1229 ／ Ieq $null .Response .Exception $_ |
| 1233 | `script` `Assert-Test` | And Ieq $referencedWorldDeleteStatus .Count .worlds $worldCatalogBeforeBlockedDelete Where-Object .id $_ $createdWorldId |
| 1244 | `script` `Assert-Test` | And Ieq .StatusCode $loadedSceneImageResponse .Headers |
| 1310 | `script` `throw` | 1307,1306,1294 ／  |
| 1313 | `script` `Assert-Test` | 1294 ／ Ieq $invalidTrackStatus |
| 1379 | `script` `throw` | 1376,1375,1362 ／  |
| 1381 | `script` `Assert-Test` | 1362 ／ Ieq $invalidMemoryScopeStatus |
| 1507 | `script` `throw` | 1507,1506,1494 ／ Ieq $null .Response .Exception $_ |
| 1510 | `script` `Assert-Test` | 1494 ／ Ieq $invalidStatus |
| 1558 | `script` `throw` | 1558,1557,1544 ／ Ieq $null .Response .Exception $_ |
| 1561 | `script` `Assert-Test` | 1544 ／ Ieq $invalidMediumWorldStatus |
| 1581 | `script` `throw` | 1578,1577 ／  |
| 1584 | `script` `Assert-Test` | Ieq $invalidSceneSaveStatus |
| 1605 | `script` `throw` | 1602,1601 ／  |
| 1608 | `script` `Assert-Test` | Ieq $duplicateSceneSaveStatus |
| 1630 | `script` `throw` | 1627,1626 ／  |
| 1633 | `script` `Assert-Test` | Ieq $tooManySceneSaveStatus |
| 1647 | `script` `Assert-Test` | And Ieq .Count .recentTurns .save $missingSceneImageLoad .sceneImageIds .id $freshSceneResult $savedDocumentAfterMissingImage $sceneResult |
| 1663 | `script` `Assert-Test` | And Ieq .Count .recentTurns .save $missingSceneMetadataLoad .sceneImageIds .id $thirdSceneResult |
| 1683 | `script` `Assert-Test` | And Ieq .Count .recentTurns .save $mismatchedSceneCharacterLoad .sceneImageIds .participantCharacterIds .sceneImageItems $secondaryId |
| 1702 | `script` `throw` | 1699,1698 ／  |
| 1705 | `script` `Assert-Test` | Ieq $deleteConflictStatus |
| 1717 | `script` `Assert-Test` | .deleted $deleted |
| 1724 | `script` `Assert-Test` | And .occupied $deletedSlot Ieq .Count Get-ChildItem $SaveRoot |
| 1755 | `script` `Assert-Test` | And Ieq .deletedWorldId $deletedWorld $createdWorldId .customWorldCount .catalog .Count .worlds Where-Object .id |

### ゲーム本体/tests/areas/06-grok-network.ps1

[ソース](../../ゲーム本体/tests/areas/06-grok-network.ps1)。test-gameの累積領域。隔離サーバー・共有する検査入力を通じて実HTTP、素材またはソース契約を判定する。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-OwnedTestPath → test-support.ps1@838` ／ `Assert-Test → test-support.ps1@242` ／ `Assert-TestLauncherCatalogRecovery → test-support.ps1@78` ／ `Assert-TestRuntimeIdentity → test-support.ps1@208` ／ `ConvertFrom-TestJson → test-support.ps1@351` ／ `Get-CharacterChatApiKeys → api-key-store.psm1@184` ／ `Get-CharacterChatApiKeyStatus → api-key-store.psm1@280` ／ `Get-CharacterChatApiKeyStorePath → api-key-store.psm1@90` ／ `Get-FreeTcpPort → test-support.ps1@267` ／ `Get-TestSecureStringPlainText → 06-grok-network.ps1@325` ／ `Invoke-RawHttpTestRequest → test-support.ps1@564` ／ `Invoke-TestLauncherBootstrap → test-support.ps1@54` ／ `Invoke-TestRequest → test-support.ps1@280` ／ `New-TestLauncherBootstrapFixture → test-support.ps1@40` ／ `New-TestSecureString → 06-grok-network.ps1@343` ／ `Remove-CharacterChatApiKeys → api-key-store.psm1@329` ／ `Save-CharacterChatApiKeys → api-key-store.psm1@124` ／ `Select-TestRuntimeContext → test-support.ps1@126` ／ `Start-GrokModelTestServer → test-support.ps1@766` ／ `Start-TestServer → test-support.ps1@729` ／ `Stop-TestServer → test-support.ps1@822` ／ `Test-LauncherEnvironmentInheritance → 06-grok-network.ps1@354` ／ `Test-TcpPortOpen → test-support.ps1@642`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 19 | `script` `Assert-Test` | 15 ／ Ieq .StatusCode $lanModeResponse |
| 40 | `script` `throw` | 38 ／ .HasExited $process |
| 51 | `script` `Assert-Test` | And Ine $null $grokModelStatus Ieq .mode .model .enabled .realTime $false |
| 57 | `script` `Assert-TestRuntimeIdentity` | Assert-TestRuntimeIdentity $FunctionalContext |
| 63 | `script` `Assert-Test` | And .enabled $modelCatalog Ieq .source .Count $catalogIds Icontains Inotcontains |
| 93 | `script` `Assert-Test` | And .changed $changedModel .verified Ieq .model $statusAfterModelChange .promptModel .sceneImages .grokPromptModel $ConfiguredSceneImageData |
| 118 | `script` `Assert-Test` | And .changed $changedModelAgain Ieq .model $statusAfterSecondModelChange .grokModel $replacedModelSetting .enabled .realTime $true |
| 136 | `script` `Assert-Test` | And Ieq .enabled $disabledRealTime $false .grokModel $settingAfterRealTimeChange .realTimeEnabled |
| 152 | `script` `throw` | 149,148 ／  |
| 155 | `script` `Assert-Test` | Ieq $invalidRealTimeStatus |
| 169 | `script` `throw` | 166,165 ／  |
| 172 | `script` `Assert-Test` | Ieq $invalidModelStatus |
| 191 | `script` `throw` | 189 ／ .HasExited $process |
| 202 | `script` `Assert-Test` | And Ine $null $restoredModelStatus Ieq .model .enabled .realTime $false |
| 207 | `script` `Assert-TestRuntimeIdentity` | Assert-TestRuntimeIdentity $FunctionalContext |
| 225 | `script` `throw` | 223 ／ .HasExited $process |
| 236 | `script` `Assert-Test` | And Ine $null $localOnlyStatus Ieq .mode |
| 239 | `script` `Assert-TestRuntimeIdentity` | Assert-TestRuntimeIdentity $FunctionalContext |
| 250 | `script` `Assert-Test` | And Ieq .StatusCode $invalidHost $invalidPort $similarTailscaleHost |
| 265 | `script` `Assert-Test` | And Ieq .StatusCode $tailscaleWithoutIdentity $tailscaleWithIdentity |
| 297 | `script` `Assert-Test` | And Ieq .StatusCode $tailscaleOptions $rewrittenHostOptions $mismatchedTailscaleOrigin |
| 316 | `script` `Assert-Test` | 315 ／ Test-TcpPortOpen $lanAddress $localOnlyPort |
| 357 | `Test-LauncherEnvironmentInheritance` `Assert-OwnedTestPath` | Assert-OwnedTestPath $fixtureRoot |
| 358 | `Test-LauncherEnvironmentInheritance` `Assert-OwnedTestPath` | Assert-OwnedTestPath $storeRoot |
| 359 | `Test-LauncherEnvironmentInheritance` `Assert-Test` | Test-Path $fixtureRoot |
| 396 | `Invoke-TestEnvironmentChild` `Assert-Test` | Ine $null $child |
| 401 | `Invoke-TestEnvironmentChild` `Assert-Test` | .WaitForExit $child |
| 404 | `Invoke-TestEnvironmentChild` `Assert-Test` | Ieq .ExitCode $child |
| 406 | `Invoke-TestEnvironmentChild` `Assert-Test` | And Ieq .xaiKeyMatches $result $true .novelKeyMatches Ceq .xaiUrl .novelUrl |
| 420 | `Read-Host` `throw` |  |
| 430 | `Test-LauncherEnvironmentInheritance` `Assert-Test` | Ieq .Count $observation |
| 432 | `Test-LauncherEnvironmentInheritance` `Assert-Test` | 431 ／ Ieq $null .GetEnvironmentVariable $name |
| 444 | `Test-LauncherEnvironmentInheritance` `throw` | 444,443 ／ Cne .Message .Exception $_ |
| 447 | `Test-LauncherEnvironmentInheritance` `Assert-Test` | And $caughtExpected Ieq .Count $observation |
| 449 | `Test-LauncherEnvironmentInheritance` `Assert-Test` | 448 ／ Ceq .GetEnvironmentVariable $name $sentinels |
| 479 | `script` `Assert-Test` | $emptyRejected |
| 495 | `script` `Assert-Test` | And .XaiConfigured $savedStatus .NovelAiConfigured Ine $storedApiKeyPath $copiedGameApiKeyPath Inotmatch $storedApiKeyText .Escape $dummyXaiText |
| 509 | `script` `Assert-Test` | And Ieq Get-TestSecureStringPlainText .XaiApiKey $loadedApiKeys $dummyXaiText .NovelAiApiKey $dummyNovelAiText .Exists $usableStatus .Usable |
| 526 | `script` `Assert-TestLauncherCatalogRecovery` | Assert-TestLauncherCatalogRecovery $launcherFixture |
| 527 | `script` `Assert-Test` | Test-TcpPortOpen $savedKeyBootstrapPort |
| 528 | `script` `Assert-Test` | And Ieq $savedKeyBootstrapExitCode Imatch $savedKeyBootstrapOutput Inotmatch .Escape $dummyXaiText $dummyNovelAiText |
| 549 | `script` `Assert-Test` | And .XaiConfigured $updatedStatus .NovelAiConfigured Ieq Get-TestSecureStringPlainText .XaiApiKey $updatedApiKeys $updatedXaiText $null .NovelAiApiKey |
| 570 | `script` `Assert-Test` | And .Exists $invalidStatus .Usable Remove-CharacterChatApiKeys $ProjectRoot $ApiKeyStoreTestRoot Get-CharacterChatApiKeyStatus |
| 585 | `script` `Assert-Test` | Test-TcpPortOpen $missingBootstrapPort |
| 586 | `script` `Assert-Test` | And Ine $missingKeyBootstrapExitCode Inotmatch $missingKeyBootstrapOutput |
| 642 | `script` `Assert-Test` | And Imatch $standardGrokLauncher Inotmatch $standardDemoLauncher $outdoorGrokLauncher $outdoorDemoLauncher $savedGrokLauncher $savedOutdoorGrokLauncher $apiKeyManagerLauncher $nodeLauncherScript |

### ゲーム本体/tests/areas/character-lifecycle/common.ps1

[ソース](../../ゲーム本体/tests/areas/character-lifecycle/common.ps1)。人物補助。合成した人物と所有ルートで登録・解除・競合を処理し、グループの失敗と後始末を親へ伝える。

呼び得るプロジェクト関数（同名は定義を併記）　`Compare-CharacterUnregisterState → common.ps1@763` ／ `Copy-CharacterManagerFixtureTree → common.ps1@1` ／ `Get-CharacterManagerFixtureFileSignature → common.ps1@224` ／ `Get-CharacterManagerProtectedSignature → common.ps1@377` ／ `Get-CharacterManagerTreeEntries → common.ps1@234` ／ `Get-CharacterUnregisterPathSignature → common.ps1@727` ／ `Get-CharacterUnregisterSignature → common.ps1@722` ／ `Get-CharacterUnregisterState → common.ps1@736` ／ `Get-CharacterUnregisterTemporaryArtifacts → common.ps1@773` ／ `Get-Sha256FileHash → test-support.ps1@252,validation-support.ps1@15` ／ `Invoke-CharacterManagerRollbackFixture → common.ps1@252` ／ `Invoke-CharacterUnregisterFixture → common.ps1@626` ／ `Set-CharacterUnregisterFixtureMonitorPort → common.ps1@42`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 63 | `Set-CharacterUnregisterFixtureMonitorPort` `throw` | 62 ／ Ine .Count .Matches $scriptText .Escape $monitorCall |
| 237 | `Get-CharacterManagerTreeEntries` `throw` | 236 ／ Test-Path $Root |
| 324 | `Invoke-CharacterManagerRollbackFixture` `throw` | 323,320 ／ Or Cne $afterTree $beforeTree Ige $PortRetry |
| 708 | `Invoke-CharacterUnregisterFixture` `throw` | 705,703 ／ Or Cne Get-CharacterUnregisterSignature $Fixture $beforeSignature Join Get-CharacterUnregisterTemporaryArtifacts $temporaryBefore |
| 711 | `Invoke-CharacterUnregisterFixture` `throw` | 710,703 ／ Ige $PortRetry |
| 844 | `Test-CharacterUnregisterSuccessfulState` `Compare-CharacterUnregisterState` | Compare-CharacterUnregisterState $Before $after |

### ゲーム本体/tests/areas/character-lifecycle/guard-unregister.ps1

[ソース](../../ゲーム本体/tests/areas/character-lifecycle/guard-unregister.ps1)。人物補助。合成した人物と所有ルートで登録・解除・競合を処理し、グループの失敗と後始末を親へ伝える。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-Test → test-support.ps1@242` ／ `Compare-CharacterUnregisterState → common.ps1@763` ／ `Get-CharacterManagerTreeEntries → common.ps1@234` ／ `Get-CharacterUnregisterPathSignature → common.ps1@727` ／ `Get-CharacterUnregisterSignature → common.ps1@722` ／ `Get-CharacterUnregisterState → common.ps1@736` ／ `Get-CharacterUnregisterTemporaryArtifacts → common.ps1@773` ／ `Invoke-CharacterGuardProbe → common.ps1@852` ／ `Invoke-CharacterManagerRollbackFixture → common.ps1@252` ／ `Invoke-CharacterUnregisterFixture → common.ps1@626` ／ `New-CharacterManagerRollbackFixture → common.ps1@83` ／ `New-CharacterUnregisterFixture → common.ps1@493` ／ `Set-CharacterManagerReplacementId → common.ps1@428` ／ `Test-CharacterUnregisterSuccessfulState → common.ps1@795` ／ `Test-TcpPortOpen → test-support.ps1@642`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 47 | `script` `Assert-Test` | 20,9 ／ And Ine .Status $result Ceq Join Get-CharacterManagerTreeEntries .Root $fixture Sort-Object $before |
| 51 | `script` `Assert-Test` | 50,20,9 ／ And Imatch .Output $result Test-TcpPortOpen .MonitorPort $fixture |
| 55 | `script` `Assert-Test` | 50,20,9 ／ And Imatch .Output $result Inotmatch |
| 59 | `script` `Assert-Test` | 50,20,9 ／ And Ieq .Status $check Inotmatch .Output Ceq Join Get-CharacterManagerTreeEntries .Root $fixture |
| 63 | `script` `Assert-Test` | 50,20,9 ／ And Imatch .Output $result Ieq .Count .Matches |
| 67 | `script` `Assert-Test` | 50,20,9 ／ Imatch .Output $result |
| 69 | `script` `Assert-Test` | 50,20,9 ／ Imatch .Output $result |
| 78 | `script` `Assert-Test` | 74,9 ／ And Ieq .Status $result Test-CharacterUnregisterSuccessfulState $fixture $before .TargetId $temporary |
| 87 | `script` `Assert-Test` | 74,9 ／ And Ieq .Status $result Icontains .id .characters $applied $id Test-Path Join-Path |
| 99 | `script` `Assert-Test` | And Ieq .Status $checkResult Ceq Get-CharacterUnregisterSignature $unregisterCheck $checkBefore .Count Get-ChildItem .Root |
| 115 | `script` `Assert-Test` | 112 ／ And Ine .Status $relationshipResult Imatch .Output Ceq Get-CharacterUnregisterSignature $unregisterRelationship $relationshipBefore Join |
| 153 | `script` `Assert-Test` | And Ine .Status $capacityResult Imatch .Output Ceq Get-CharacterUnregisterSignature $unregisterCapacity $capacityBefore Join |
| 170 | `script` `Assert-Test` | And Ine .Status $badResponseResult Imatch .Output Ceq Get-CharacterUnregisterSignature $unregisterBadResponse $badResponseBefore Join |
| 186 | `script` `Assert-Test` | And Ine .Status $nodeFailureResult Imatch .Output Ceq Get-CharacterUnregisterSignature $unregisterNodeFailure $nodeFailureBefore Join |
| 199 | `script` `Assert-Test` | And Ine .Status $missingCliResult Imatch .Output Ceq Get-CharacterUnregisterSignature $unregisterMissingCli $missingCliBefore Join |
| 217 | `script` `Assert-Test` | And Ieq .Status $unregisterSuccessResult Test-CharacterUnregisterSuccessfulState $unregisterSuccess $successBefore $successTemporaryBefore Inotcontains .id .characters |
| 230 | `script` `Compare-CharacterUnregisterState` | Compare-CharacterUnregisterState $successBefore $successAfter |
| 248 | `script` `Assert-Test` | And Ieq .Status $collisionResult Ine .MonitorPort $unregisterCollision $occupiedPort Igt .Count Get-NetTCPConnection |
| 275 | `script` `Assert-Test` | And Ine .MonitorPort $unregisterListening Igt .Count $monitorConnections |
| 281 | `script` `Assert-Test` | And Ine .Status $listeningResult Imatch .Output Compare-CharacterUnregisterState $listeningBefore Get-CharacterUnregisterState $unregisterListening Ceq |
| 284 | `script` `Compare-CharacterUnregisterState` | Compare-CharacterUnregisterState $listeningBefore Get-CharacterUnregisterState $unregisterListening |
| 293 | `script` `Assert-Test` | Ieq .Count Get-NetTCPConnection .MonitorPort $unregisterListening |
| 300 | `script` `Assert-Test` | And Ieq .Status $listeningReleasedResult Test-CharacterUnregisterSuccessfulState $unregisterListening $listeningBefore $listeningTemporaryBefore |
| 324 | `script` `Assert-Test` | And Ieq .Status $interactiveResult Test-CharacterUnregisterSuccessfulState $unregisterInteractive $interactiveBefore $interactiveTemporaryBefore .TargetInstalled $interactiveAfter Ceq |
| 334 | `script` `Compare-CharacterUnregisterState` | Compare-CharacterUnregisterState $interactiveBefore $interactiveAfter |
| 353 | `script` `Assert-Test` | .Contains $mutationScript $mutationNeedle |
| 369 | `script` `Assert-Test` | 366 ／ $false |
| 371 | `script` `Assert-Test` | Test-CharacterUnregisterSuccessfulState $defaultMutation $mutationBefore $mutationTemporaryBefore |
| 382 | `script` `Assert-Test` | And Ine .Status $rollbackResult Ceq Get-CharacterUnregisterSignature $unregisterRollback $rollbackBefore Compare-CharacterUnregisterState $rollbackStateBefore $rollbackStateAfter |
| 385 | `script` `Compare-CharacterUnregisterState` | Compare-CharacterUnregisterState $rollbackStateBefore $rollbackStateAfter |
| 394 | `script` `Assert-Test` | 392 ／ And Ine .Status $partialResult Ceq Get-CharacterUnregisterSignature $unregisterPartial $partialBefore Join Get-CharacterUnregisterTemporaryArtifacts $partialTemporaryBefore |
| 413 | `script` `Assert-Test` | And Ine .Status $lockedResult Ceq Get-CharacterUnregisterSignature $unregisterLocked $lockedBefore Join Get-CharacterUnregisterTemporaryArtifacts $lockedTemporaryBefore |
| 426 | `script` `Assert-Test` | And Ieq .Status $noMarkerResult Test-CharacterUnregisterSuccessfulState $unregisterNoMarker $noMarkerBefore $noMarkerTemporaryBefore Ceq .TargetDisabled $noMarkerAfter |
| 484 | `script` `Assert-Test` | 448 ／ And Ine .Status $singleFailureResult Ieq .Count $singleRetained Imatch .Output .Escape .Label |
| 490 | `script` `Compare-CharacterUnregisterState` | 448 ／ Compare-CharacterUnregisterState $singleBefore $singleAfter $singleStateExceptions |
| 503 | `script` `Assert-Test` | And Ine .Status $failedRollback Ieq .Count $retainedRoots Imatch .Output .Escape .FullName |
| 510 | `script` `Compare-CharacterUnregisterState` | Compare-CharacterUnregisterState $failedRollbackBefore $failedRollbackAfter |
| 526 | `script` `Assert-Test` | And Ine .Status $missingBackupsResult Ieq .Count $missingBackupRoots Imatch .Output .Escape .FullName |
| 534 | `script` `Compare-CharacterUnregisterState` | Compare-CharacterUnregisterState $missingBackupsBefore $missingBackupsAfter |
| 548 | `script` `Assert-Test` | 537 ／ And Ine .Status $preparationResult Ceq Get-CharacterUnregisterSignature $preparationFixture $preparationBefore Join Get-CharacterUnregisterTemporaryArtifacts $preparationTemporaryBefore |
| 566 | `script` `Assert-Test` | And Ine .Status $preparationCleanupResult Ieq .Count $preparationCleanupRoots Imatch .Output .Escape .FullName |
| 571 | `script` `Compare-CharacterUnregisterState` | Compare-CharacterUnregisterState $preparationCleanupState $preparationCleanupAfter |
| 585 | `script` `Assert-Test` | And Ieq .Status $cleanupSuccessResult Test-CharacterUnregisterSuccessfulState $cleanupAfterSuccess $cleanupSuccessBefore $cleanupSuccessTemporaryBefore Imatch .Output .Count |
| 600 | `script` `Compare-CharacterUnregisterState` | Compare-CharacterUnregisterState $cleanupSuccessBefore $cleanupSuccessAfter |
| 608 | `script` `Assert-Test` | And Ine .Status $missingValidatorResult Ceq Get-CharacterUnregisterSignature $unregisterMissingValidator $missingBefore |
| 620 | `script` `Assert-Test` | And Ine .Status $malformedValidatorResult Ceq Get-CharacterUnregisterSignature $unregisterMalformedValidator $malformedBefore |
| 630 | `script` `Assert-Test` | And Ine .Status $noNodeResult $noNodeUnchanged |
| 646 | `script` `Assert-Test` | And Ine .Status $invalidResult Imatch .Output Ceq Get-CharacterUnregisterSignature $unregisterInvalidId $invalidBefore |

### ゲーム本体/tests/areas/character-lifecycle/registration.ps1

[ソース](../../ゲーム本体/tests/areas/character-lifecycle/registration.ps1)。人物補助。合成した人物と所有ルートで登録・解除・競合を処理し、グループの失敗と後始末を親へ伝える。

呼び得るプロジェクト関数（同名は定義を併記）　`Add-CharacterManagerLegacyPortrait → common.ps1@440` ／ `Assert-Test → test-support.ps1@242` ／ `Copy-CharacterManagerFixtureTree → common.ps1@1` ／ `Get-CharacterManagerFixtureFileSignature → common.ps1@224` ／ `Get-CharacterManagerProtectedSignature → common.ps1@377` ／ `Get-CharacterManagerSaveSignature → common.ps1@420` ／ `Get-CharacterManagerTreeEntries → common.ps1@234` ／ `Get-Sha256FileHash → test-support.ps1@252,validation-support.ps1@15` ／ `Invoke-CharacterManagerRollbackFixture → common.ps1@252` ／ `New-CharacterManagerCurrentSave → common.ps1@338` ／ `New-CharacterManagerRollbackFixture → common.ps1@83` ／ `Set-CharacterManagerReplacementId → common.ps1@428` ／ `Test-CharacterManagerRejectedUnchanged → common.ps1@456`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 238 | `script` `Assert-Test` | And Ieq $validPackageStatus $optionalPackageStatus Ine $emptyBasicPackageStatus $visibleNamePackageStatus $boundaryIdPackageStatus $invalidSelectionOutfitStatus $invalidSelectionExpressionStatus $invalidBreathingEnabledStatus |
| 316 | `script` `Assert-Test` | And $beforeAssetBackupPreserved $afterBackupRestored |
| 363 | `script` `Assert-Test` | $rollbackFailurePreserved |
| 386 | `script` `Assert-Test` | $normalEntryIgnoredInjection |
| 405 | `script` `Assert-Test` | And Ieq .Status $successStatus Cne $sourcePortraitSignature $oldPackagePortraitSignature $oldPublicPortraitSignature Ceq Get-CharacterManagerFixtureFileSignature Join-Path |
| 513 | `script` `Assert-Test` | And $signatureExact $signatureLocked $signatureAttributesMatch $signatureChangedContent $signatureAddedFile $signatureRenamedFile $signatureDeletedFile $signatureAddedDirectory $signatureRestored $signatureFailedRead |
| 538 | `script` `Assert-Test` | 528 ／ Test-CharacterManagerRejectedUnchanged $saveReferenceFixture .CharacterId $suffix |
| 561 | `script` `Assert-Test` | 550,549 ／ And Test-CharacterManagerRejectedUnchanged $saveReferenceFixture .ToUpperInvariant .CharacterId $suffix $interactive Ceq Join Get-CharacterManagerTreeEntries .SourcePackagePath |
| 575 | `script` `Assert-Test` | 571,570 ／ And Ine .Status $unknownResult Imatch .Output Or $interactive Inotmatch Ceq Get-CharacterManagerProtectedSignature |
| 637 | `script` `Assert-Test` | 582 ／ Test-CharacterManagerRejectedUnchanged $saveReferenceFixture .CharacterId .Reason $invalidCase |
| 665 | `script` `Assert-Test` | 655 ／ Test-CharacterManagerRejectedUnchanged $portraitReferenceFixture $suffix |
| 704 | `script` `Assert-Test` | And Ieq .Status $safeReplaceResult Ceq .replacedCharacterId $safeReplaceRecord .CharacterId $safeReplaceFixture Ige $safeOriginalIndex |
| 750 | `script` `Assert-Test` | And Ieq .Status $safePortraitResult Ceq Get-CharacterManagerSaveSignature $safePortraitFixture $safePortraitSaveSignature $null .Properties .PSObject |
| 794 | `script` `Assert-Test` | 790 ／ Ceq .id $sourceManifest $id |
| 801 | `script` `Assert-Test` | 799,790 ／ And Ieq .Count $definition Ceq Join .Name .Properties .PSObject .outfits $batchOutfits |
| 809 | `script` `Assert-Test` | 804,799,790 ／ Ceq .normal $expressions $id $outfit |
| 819 | `script` `Assert-Test` | 799,790 ／ And Cnotin $id .id .characters $batchGame Ieq .Count Test-Path $newTargets Where-Object |
| 828 | `script` `Assert-Test` | 823,790 ／ Ceq Join $actual Sort-Object $expected |
| 833 | `script` `Assert-Test` | 831,790 ／ Ieq .Count $hashes Select-Object $fixtureAssets |
| 880 | `script` `Assert-Test` | 868 ／ And Ine $batchFailureStatus Cmatch $batchOutput $batchExpected |
| 882 | `script` `Assert-Test` | 868 ／ And Ceq Get-CharacterManagerProtectedSignature $batchFixture $batchAdditionalIds $batchBefore Join Get-CharacterManagerTreeEntries $batchRegistration .Root Sort-Object |
| 893 | `script` `Assert-Test` | And Ine $batchFailureStatus .Contains $batchOutput Imatch Ieq .Count $batchRecoveryRoots .FullName |
| 901 | `script` `Assert-Test` | And Ceq Get-Sha256FileHash Join-Path .FullName $batchRecoveryRoots $batchGameHashBefore Get-CharacterManagerProtectedSignature $batchFixture $batchAdditionalIds $batchBefore |
| 942 | `script` `Assert-Test` | 911 ／ And Ine .Status $optionalResult .Contains .Output $expectedReason |
| 945 | `script` `Assert-Test` | 944,911 ／ Cmatch .Output $optionalResult |
| 948 | `script` `Assert-Test` | 911 ／ Ceq Get-CharacterManagerProtectedSignature $optionalRollbackFixture $optionalBefore |

### ゲーム本体/tests/areas/character-lifecycle/run-group.ps1

[ソース](../../ゲーム本体/tests/areas/character-lifecycle/run-group.ps1)。人物補助。合成した人物と所有ルートで登録・解除・競合を処理し、グループの失敗と後始末を親へ伝える。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-OwnedTestPath → test-support.ps1@838` ／ `Assert-Test → test-support.ps1@242` ／ `New-TestRuntimeContext → test-support.ps1@91` ／ `Remove-TestData → test-support.ps1@1015` ／ `Select-TestRuntimeContext → test-support.ps1@126` ／ `Stop-AllTestServers → test-support.ps1@844`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 15 | `script` `throw` | 14 ／ Or Cnotmatch $ParentRunId $ChildRunId |
| 36 | `script` `Assert-OwnedTestPath` | Assert-OwnedTestPath $SharedInput |
| 37 | `script` `Assert-OwnedTestPath` | Assert-OwnedTestPath $RunRoot |
| 38 | `script` `Assert-OwnedTestPath` | Assert-OwnedTestPath $JobRoot |
| 41 | `script` `Assert-Test` | Ieq $actualTemp $expectedTemp |

### ゲーム本体/tests/node-suite-support.ps1

[ソース](../../ゲーム本体/tests/node-suite-support.ps1)。全件Node子を所有し、プロセス・両パイプ・報告の集合と件数を照合して親へ返す。 全体検査のNode子はサーバー所有Processとは別に管理する。

呼び得るプロジェクト関数（同名は定義を併記）　`Acquire-TestRun → node-suite-support.ps1@16` ／ `Assert-NodeSuitePathChain → node-suite-support.ps1@2` ／ `Assert-OwnedTestPath → test-support.ps1@838` ／ `Assert-Test → test-support.ps1@242`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 8 | `Assert-NodeSuitePathChain` `Assert-Test` | 6 ／ Ieq Band .Attributes $item .ReparsePoint |
| 18 | `Acquire-TestRun` `Assert-OwnedTestPath` | Assert-OwnedTestPath $RunRoot |
| 19 | `Acquire-TestRun` `Assert-Test` | Ceq .GetFileName .GetFullPath $RunRoot $RunId |
| 20 | `Acquire-TestRun` `Assert-NodeSuitePathChain` | Assert-NodeSuitePathChain $RunRoot |
| 21 | `Acquire-TestRun` `Assert-Test` | Test-Path $RunRoot |
| 23 | `Acquire-TestRun` `Assert-NodeSuitePathChain` | Assert-NodeSuitePathChain $TestRunsRoot |
| 26 | `Acquire-TestRun` `Assert-NodeSuitePathChain` | Assert-NodeSuitePathChain $RunRoot |
| 33 | `Start-FullNodeSuite` `Assert-Test` | Test-Path $report |
| 35 | `Start-FullNodeSuite` `Assert-Test` | Test-Path $entry |
| 48 | `Start-FullNodeSuite` `throw` | 48 ／ Ieq $null $child |
| 61 | `Join-FullNodeSuite` `Assert-Test` | .WaitForExit .Process $suite $ProcessTimeoutMilliseconds |
| 63 | `Join-FullNodeSuite` `Assert-Test` | And Ine $null .Output $suite .Error |
| 65 | `Join-FullNodeSuite` `Assert-Test` | .WaitAll $pipes $PipeTimeoutMilliseconds |
| 69 | `Join-FullNodeSuite` `Assert-Test` | Ieq .ExitCode .Process $suite |
| 70 | `Join-FullNodeSuite` `Assert-NodeSuitePathChain` | Assert-NodeSuitePathChain .Report $suite |
| 71 | `Join-FullNodeSuite` `Assert-Test` | Test-Path .Report $suite |
| 73 | `Join-FullNodeSuite` `Assert-Test` | And Is .discovered $report .completed |
| 76 | `Join-FullNodeSuite` `Assert-Test` | 75 ／ And Is $file Imatch .Contains |
| 78 | `Join-FullNodeSuite` `Assert-Test` | And Ieq .version $report Ceq .runId $RunId .success $true |
| 79 | `Join-FullNodeSuite` `Assert-Test` | And Igt .Count $discovered Ieq $completed Select-Object |
| 80 | `Join-FullNodeSuite` `Assert-Test` | Ceq Join $discovered Sort-Object $completed |
| 81 | `Join-FullNodeSuite` `Assert-Test` | And Ine $null .counts $report Igt .tests Ieq .failed .cancelled .skipped |
| 86 | `Join-FullNodeSuite` `throw` | 84 ／ $RunId .Message .Exception $_ |

### ゲーム本体/tests/source-contracts/01-runtime-http.ps1

[ソース](../../ゲーム本体/tests/source-contracts/01-runtime-http.ps1)。領域1から同一スコープで順に実行。実際の配信物の配線・構造、または隔離HTTPと応答を判定する。個々の観測式を参照。 Node内部試験、隔離サーバー起動、実HTTP・診断APIを確認する。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-Test → test-support.ps1@242` ／ `Assert-TestRuntimeIdentity → test-support.ps1@208` ／ `ConvertFrom-TestJson → test-support.ps1@351` ／ `Invoke-RawHttpTestRequest → test-support.ps1@564` ／ `Invoke-TestRequest → test-support.ps1@280` ／ `Start-TestServer → test-support.ps1@729`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 26 | `script` `throw` | 24 ／ .HasExited $process |
| 35 | `script` `Assert-Test` | Ine $null $status |
| 36 | `script` `Assert-Test` | Ieq .mode $status |
| 37 | `script` `Assert-Test` | And Ieq .checked .diagnostics $status $true .available |
| 41 | `script` `Assert-Test` | And Ieq .available .sceneImages $status $true .mock .twoCharacterEnabled .model .referenceMode .maxUserImageRequestCharacters |
| 49 | `script` `Assert-Test` | And Imatch .Headers $statusResponse Ieq |
| 55 | `script` `Assert-TestRuntimeIdentity` | Assert-TestRuntimeIdentity $ValidationContext |
| 60 | `script` `Assert-Test` | Ieq .StatusCode $indexResponse |
| 61 | `script` `Assert-Test` | And Imatch .Headers $indexResponse Ieq |
| 77 | `script` `Assert-Test` | Ieq .StatusCode $sameOriginOptions |
| 86 | `script` `Assert-Test` | Ieq .StatusCode $missingOrigin |
| 96 | `script` `Assert-Test` | And Ieq .StatusCode $externalOrigin Imatch .Headers |
| 109 | `script` `Assert-Test` | And Ieq .StatusCode $oversizedGeneralRequest Imatch .Body |
| 146 | `script` `Assert-Test` | Ieq .StatusCode $clientDiagnosticResponse |
| 161 | `script` `Assert-Test` | Ieq $invalidClientDiagnosticStatus |
| 171 | `script` `Assert-Test` | And Ieq .StatusCode $oversizedDiagnosticRequest Imatch .Body |
| 190 | `script` `Assert-Test` | Ieq .Count $diagnosticRecords Where-Object And .code $_ .sourceLabel .runtime $expectedSourceLabel .mode |
| 200 | `script` `Assert-Test` | Ieq .Count $diagnosticRecords Where-Object And .source $_ .code .screen .context .client |
| 208 | `script` `Assert-Test` | And Imatch $diagnosticText Inotmatch |

### ゲーム本体/tests/source-contracts/02-screen-layout.ps1

[ソース](../../ゲーム本体/tests/source-contracts/02-screen-layout.ps1)。領域1から同一スコープで順に実行。実際の配信物の配線・構造、または隔離HTTPと応答を判定する。個々の観測式を参照。 画面骨格、CSS、必須素材、JavaScript読込順を静的に確認する。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-Test → test-support.ps1@242` ／ `Get-IndexStyleSources → test-support.ps1@232` ／ `Get-TestJavaScriptBundle → test-support.ps1@356` ／ `Get-TestJavaScriptFunctionSource → test-support.ps1@460` ／ `Invoke-TestRequest → test-support.ps1@280`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 4 | `script` `Assert-Test` | And Imatch $indexContent Inotmatch Plus |
| 17 | `script` `Assert-Test` | Ieq .Count $dialogInitialFocusIds Where-Object $pattern Format $_ $dialogMatch .Match $indexContent And |
| 25 | `script` `Assert-Test` | And Imatch $indexContent Inotmatch |
| 32 | `script` `Assert-Test` | Imatch $indexContent |
| 35 | `script` `Assert-Test` | Imatch $indexContent |
| 38 | `script` `Assert-Test` | And Imatch $indexContent |
| 42 | `script` `Assert-Test` | And Imatch $indexContent Inotmatch |
| 60 | `script` `Assert-Test` | And Ige $menuChangeCharacterPosition Ilt $menuSaveDataPosition $menuSettingsPosition $menuAlbumPosition Inotmatch $indexContent Imatch |
| 68 | `script` `Assert-Test` | And Inotmatch $indexContent Imatch |
| 75 | `script` `Assert-Test` | And Imatch $indexContent |
| 81 | `script` `Assert-Test` | And Imatch $indexContent |
| 86 | `script` `Assert-Test` | And Imatch $indexContent |
| 91 | `script` `Assert-Test` | And Imatch $indexContent |
| 103 | `script` `Assert-Test` | And Imatch $indexContent Ige $homeCharacterPosition Ilt $homeStoryPosition $homeSituationPosition $homeSavePosition $homeSettingsPosition $homeAlbumPosition |
| 132 | `script` `Assert-Test` | Ceq Join $styleSources $expectedStyleSources |
| 140 | `script` `Assert-Test` | And Imatch $indexContent Inotmatch $albumCssContent |
| 179 | `script` `Assert-Test` | 176 ／ And Ieq .StatusCode $styleResponse Imatch .Headers Igt .Length .Trim Ireplace $styleBody |
| 193 | `script` `Assert-Test` | And Ine $homeImageUrl Ieq .AbsoluteUri .new $BaseUri |
| 202 | `script` `Assert-Test` | And Ieq .StatusCode $homeBackgroundResponse Imatch .Headers $homeLogoResponse |
| 212 | `script` `Assert-Test` | .IsMatch $styleContent .Singleline |
| 219 | `script` `Assert-Test` | And .IsMatch $styleContent .Singleline |
| 236 | `script` `Assert-Test` | And Imatch $styleContent Inotmatch $sceneCssContent |
| 259 | `script` `Assert-Test` | And Imatch $styleContent |
| 265 | `script` `Assert-Test` | Imatch $styleContent |
| 270 | `script` `Assert-Test` | And Imatch $appContent Inotmatch Plus |
| 277 | `script` `Assert-Test` | And Imatch $appContent $getApiErrorMessageFunction Inotmatch |
| 286 | `script` `Assert-Test` | And Imatch $appContent |
| 302 | `script` `Assert-Test` | And Imatch $renderCharacterChoicesFunction Inotmatch |

### ゲーム本体/tests/source-contracts/03-settings-story.ps1

[ソース](../../ゲーム本体/tests/source-contracts/03-settings-story.ps1)。領域1から同一スコープで順に実行。実際の配信物の配線・構造、または隔離HTTPと応答を判定する。個々の観測式を参照。 ホーム、設定、場面画像、記憶、物語モードのモジュール接続を静的に確認する。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-Test → test-support.ps1@242` ／ `Get-TestJavaScriptFunctionSource → test-support.ps1@460`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 43 | `script` `Assert-Test` | And Imatch $appShellContent |
| 51 | `script` `Assert-Test` | And Imatch $mediumMemoryStateContent Ieq .maxFailedBatches .mediumMemory .rules $ConfiguredGameData $mediumMemoryContent $summaryFlowContent |
| 62 | `script` `Assert-Test` | And Imatch $indexContent Inotmatch $appContent |
| 71 | `script` `Assert-Test` | And Imatch $indexContent Inotmatch $appContent $worldSettingsContent |
| 82 | `script` `Assert-Test` | And Imatch $worldSettingsContent Inotmatch |
| 100 | `script` `Assert-Test` | And Imatch $appContent |
| 110 | `script` `Assert-Test` | And Imatch $appContent $openCharacterSelectFunction Inotmatch |
| 125 | `script` `Assert-Test` | And Ieq .maxCharacters .input .rules $ConfiguredGameData Imatch $appContent |
| 132 | `script` `Assert-Test` | And Imatch $indexContent $bindEventsFunction Inotmatch $appContent |
| 144 | `script` `Assert-Test` | And Ige $settingsHomePosition Ilt $settingsCustomizationPosition $settingsRealTimePosition $grokModelPosition $grokUsagePosition $settingsCreditsPosition .IndexOf $indexContent |
| 167 | `script` `Assert-Test` | 165 ／ And Ige $sectionPosition Igt $previousCustomizationPosition |
| 173 | `script` `Assert-Test` | And Igt $editBarPosition .IndexOf $customizationContent Ilt |
| 186 | `script` `Assert-Test` | And Imatch $indexContent $settingsNavigationFunction $openCustomizationFunction $closeCustomizationToSettingsFunction |
| 205 | `script` `Assert-Test` | And Ieq .currentVersion .save .rules $ConfiguredGameData .defaultEnabled .realTime $false .timeZone .utcOffsetMinutes |
| 230 | `script` `Assert-Test` | And Imatch $indexContent $adventureConfigurationContent Inotmatch $createDefaultAdventureConfigurationFunction $normalizeAdventureConfigurationStructureFunction $repairUnavailableAdventureConfigurationStructureFunction |
| 253 | `script` `Assert-Test` | Imatch $characterSessionContent |
| 257 | `script` `Assert-Test` | And Imatch $worldSettingsContent $characterSessionContent $changeStorySetupWorldFunction Inotmatch $appShellContent |
| 273 | `script` `Assert-Test` | And Imatch $indexContent Inotmatch $styleContent $appContent $storyModeSource $storyFlowContent $updateMessagePlaceholderFunction $createSaveThumbnailFunction $appShellContent |
| 320 | `script` `Assert-Test` | And Imatch $indexContent $appContent Inotmatch |
| 376 | `script` `Assert-Test` | And Imatch $indexContent Ige $adventureCatalogStart Ilt $storyRosterStart $adventureCatalogPlacementValid Inotmatch $appContent $startScreensContent |

### ゲーム本体/tests/source-contracts/04-character-customization.ps1

[ソース](../../ゲーム本体/tests/source-contracts/04-character-customization.ps1)。領域1から同一スコープで順に実行。実際の配信物の配線・構造、または隔離HTTPと応答を判定する。個々の観測式を参照。 主人公設定、人物設定、関係性、呼称、素材制約を静的に確認する。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-Test → test-support.ps1@242` ／ `Get-TestJavaScriptFunctionSource → test-support.ps1@460`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 21 | `script` `Assert-Test` | Ieq .Count .Where $playerProfileSource $characterRelationshipsSource $characterSettingsSource $assetRestrictionsSource And Imatch $_ Inotmatch |
| 32 | `script` `Assert-Test` | Ieq .Count .Where $playerProfileSource $characterRelationshipsSource $characterSettingsSource $assetRestrictionsSource And Imatch $_ Inotmatch |
| 45 | `script` `Assert-Test` | And Imatch $indexContent Inotmatch Ieq .Count .Matches $appContent $playerProfileSource $applyRelationshipToAllFunction $buildSceneImagePayloadFunction |
| 75 | `script` `Assert-Test` | And Imatch $indexContent Inotmatch $playerProfileSource |
| 92 | `script` `Assert-Test` | And Imatch $indexContent $characterRelationshipsSource $appContent $characterSessionContent |
| 115 | `script` `Assert-Test` | And Imatch $indexContent $appContent |
| 120 | `script` `Assert-Test` | And Imatch $indexContent Inotmatch $characterSettingsSource $appContent Ieq .maxDisplayNameCharacters .characterCustomization .rules $ConfiguredGameData |
| 167 | `script` `Assert-Test` | And Inotmatch $indexContent Imatch Ieq .Count .Matches $characterSettingsSource $appContent |
| 193 | `script` `Assert-Test` | And Ieq .Count .Where Imatch $indexContent Format $_ Inotmatch $appContent $playerProfileSource |
| 223 | `script` `Assert-Test` | And Imatch $indexContent $characterSettingsSource |
| 233 | `script` `Assert-Test` | Imatch $styleContent |
| 240 | `script` `Assert-Test` | And Imatch $characterSettingsSource $indexContent Inotmatch |
| 252 | `script` `Assert-Test` | And Ieq .maxTargetsPerMessage .topicReference .rules $ConfiguredGameData Imatch $indexContent $styleContent $characterMentionsSource Inotmatch |
| 305 | `script` `Assert-Test` | And Ieq .Count $persistentDialogIds Where-Object Imatch $indexContent Format $_ $persistentFormIds .Matches |
| 319 | `script` `Assert-Test` | And Ieq .Count .Where Imatch $indexContent Format $_ .Matches $appContent $playerProfileSource |
| 338 | `script` `Assert-Test` | And Imatch $styleContent Ieq .Count $persistentFormRules Where-Object .Value .Groups $_ .Matches |
| 355 | `script` `Assert-Test` | And Imatch $indexContent $appContent |
| 360 | `script` `Assert-Test` | And Imatch $indexContent $appContent |

### ゲーム本体/tests/source-contracts/05-save-chat.ps1

[ソース](../../ゲーム本体/tests/source-contracts/05-save-chat.ps1)。領域1から同一スコープで順に実行。実際の配信物の配線・構造、または隔離HTTPと応答を判定する。個々の観測式を参照。 保存画面、ロード入口、会話要求とAPI状態の接続を静的に確認する。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-Test → test-support.ps1@242` ／ `Get-TestJavaScriptFunctionSource → test-support.ps1@460`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 22 | `script` `Assert-Test` | And Imatch $openSaveSlotsFunction $renderSaveSlotsFunction $beginConfirmationFunction $loadSavedGameFunction Inotmatch $saveDataContent $deleteSavedGameFunction $appContent $bindEventsFunction |
| 45 | `script` `Assert-Test` | And Imatch $participantFlowContent Inotmatch $appShellContent $appContent |
| 58 | `script` `Assert-Test` | And Imatch $appShellContent |
| 85 | `script` `Assert-Test` | And Imatch $chatRequestContractContent $storyDomainContent $chatResponseContent $chatPromptContent Inotmatch $chatDemoContent $saveValidationContent |

### ゲーム本体/tests/source-contracts/06-memory-dom.ps1

[ソース](../../ゲーム本体/tests/source-contracts/06-memory-dom.ps1)。領域1から同一スコープで順に実行。実際の配信物の配線・構造、または隔離HTTPと応答を判定する。個々の観測式を参照。 記憶操作、人物セッション、必須DOM、場面画像履歴の接続を静的に確認する。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-Test → test-support.ps1@242` ／ `Get-TestJavaScriptFunctionSource → test-support.ps1@460`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 17 | `script` `Assert-Test` | And Imatch $indexContent $styleContent Ieq .Count .Matches $appContent |
| 47 | `script` `Assert-Test` | And Imatch $layoutAppContent Inotmatch |
| 55 | `script` `Assert-Test` | And Imatch $appContent |
| 75 | `script` `Assert-Test` | And Imatch $memoryRenderFunction $appContent Inotmatch $importantMemoryContent |
| 89 | `script` `Assert-Test` | And Imatch $memoryScopeContent Inotmatch |
| 93 | `script` `Assert-Test` | And Imatch $indexContent $importantMemoryStateContent Inotmatch $appShellContent $importantMemoryContent $memoryChatFlowContent |
| 133 | `script` `Assert-Test` | And Imatch $appShellContent Inotmatch $characterSessionContent $saveFlowContent |
| 145 | `script` `Assert-Test` | And Imatch $indexContent $appShellContent $saveFlowContent $chatStartFlowContent $worldlineResetFlowContent |
| 154 | `script` `Assert-Test` | And Imatch $indexContent Inotmatch $appContent $characterSessionContent $appShellContent |
| 167 | `script` `Assert-Test` | And Imatch $indexContent $appContent |
| 185 | `script` `Assert-Test` | And Imatch $importantMemoryContent $memoryRenderFunction $closeImportantMemoryManagerFunction $worldEventContent $mediumMemoryContent $renderMediumMemoryEntryFunction $requestMemoryKindFunction $appShellContent |
| 222 | `script` `Assert-Test` | And Ieq .maxEntries .worldEvent .rules $ConfiguredGameData .maxTextCharacters Imatch $indexContent $worldEventContent $saveFlowContent |
| 243 | `script` `Assert-Test` | Ieq .Count $duplicateHtmlIds |
| 246 | `script` `Assert-Test` | And Imatch $indexContent $appContent Get-Content Join-Path $ProjectRoot |
| 258 | `script` `Assert-Test` | And Imatch $indexContent Inotmatch $appContent $albumContent $appShellContent |
| 339 | `script` `Assert-Test` | And Imatch $indexContent $sceneImageContent $appShellContent $styleContent |
| 354 | `script` `Assert-Test` | And Imatch $sceneImageContent $appContent $showLatestSceneFunction Inotmatch |
| 372 | `script` `Assert-Test` | And Imatch $showSceneAtFunction Inotmatch $appendSceneImageFunction Ige .IndexOf Igt $removeSceneImageFunction $sceneImageContent |
| 391 | `script` `Assert-Test` | And Imatch $sceneImageContent Inotmatch $appShellContent |
| 402 | `script` `Assert-Test` | And Imatch $appContent |
| 408 | `script` `Assert-Test` | And Imatch $styleContent |

### ゲーム本体/tests/source-contracts/07-state-visuals.ps1

[ソース](../../ゲーム本体/tests/source-contracts/07-state-visuals.ps1)。領域1から同一スコープで順に実行。実際の配信物の配線・構造、または隔離HTTPと応答を判定する。個々の観測式を参照。 状態保存・初期化、画面操作、再生成、表示と背景先読みを静的に確認する。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-Test → test-support.ps1@242` ／ `Get-TestJavaScriptFunctionSource → test-support.ps1@460` ／ `Get-TestJavaScriptSegment → test-support.ps1@496`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 10 | `script` `Assert-Test` | Inotmatch $appContent |
| 35 | `script` `Assert-Test` | And Imatch $functionScopeProbe Inotmatch $sceneImageContent $memorySaveHandler $memoryRemoveHandler $memoryManualMutationCallback $saveDataFinalizeLoadCallback $appContent |
| 51 | `script` `Assert-Test` | And Imatch $loadSavedGameFunction $appContent |
| 68 | `script` `Assert-Test` | Ieq .Count $missingElementIds |
| 71 | `script` `Assert-Test` | And Imatch $indexContent Inotmatch $appContent $resetWorldlineFunction |
| 94 | `script` `Assert-Test` | And Ige $locationFunctionStart Igt $outfitFunctionStart $expressionFunctionStart |
| 121 | `script` `Assert-Test` | And Inotmatch $manualLocationFunction Imatch $manualOutfitFunction |
| 135 | `script` `Assert-Test` | And Inotmatch $appContent |
| 148 | `script` `Assert-Test` | And Imatch $sceneImageContent Inotmatch $appContent |
| 176 | `script` `Assert-Test` | And Imatch $getContextTrackFunction $selectForApiFunction Inotmatch $appContent $selectForDisplayFunction $renderWorldlineFunction $selectCharacterFunction $trimWorldlineFunction |
| 201 | `script` `Assert-Test` | And Imatch $appContent $appShellContent $participantFlowContent |
| 221 | `script` `Assert-Test` | And Imatch $appContent $setVisualFunction $selectCharacterFunction $indexContent $appShellContent $chatStartFlowContent Inotmatch $setModeFunction |
| 248 | `script` `Assert-Test` | And Imatch $preloadImageWithRetryFunction $prepareVisualsFunction $applyPreparedVisualFunction $setBackgroundFunction $manualLocationFunction $manualOutfitFunction $manualExpressionFunction |
| 285 | `script` `Assert-Test` | And Imatch $storyModeParameterContent $initializeStartedStoryStateFunction $prepareCommittedStoryFunction $commitChatResponseFunction $advanceStoryBlockFunction $appContent |

### ゲーム本体/tests/source-contracts/08-memory-scene-image.ps1

[ソース](../../ゲーム本体/tests/source-contracts/08-memory-scene-image.ps1)。領域1から同一スコープで順に実行。実際の配信物の配線・構造、または隔離HTTPと応答を判定する。個々の観測式を参照。 中期記憶と場面画像要求・表示・画面幅対応を静的に確認する。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-Test → test-support.ps1@242` ／ `Get-TestJavaScriptFunctionSource → test-support.ps1@460`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 11 | `script` `Assert-Test` | And Imatch $indexContent $appContent $chatRequestContent Inotmatch $appShellContent $discardFailedBatchSourceTurns $summaryFlowContent $mediumMemoryStateContent $mediumMemoryContent |
| 64 | `script` `Assert-Test` | And Imatch $sceneImageContent Inotmatch |
| 78 | `script` `Assert-Test` | And Inotmatch $manualLocationFunction $manualOutfitFunction $manualExpressionFunction $setModeFunction $saveCurrentFunction $applyChatResponseVisualsFunction $participantFlowContent Imatch $appShellContent |
| 96 | `script` `Assert-Test` | And Imatch $requestSceneImageFunction Inotmatch |
| 107 | `script` `Assert-Test` | And Imatch $buildSceneImageRequestFunction $requestSceneImageFunction Inotmatch $appContent |
| 137 | `script` `Assert-Test` | And Inotmatch $selectCharacterFunction Imatch $appContent $openSceneImageRequestFunction $closeSceneImageRequestFunction $showSceneImageFunction $appShellContent $scheduleViewportRecoveryFunction $recoverViewportFunction |

### ゲーム本体/tests/test-support.ps1

[ソース](../../ゲーム本体/tests/test-support.ps1)。HTTP／人物入力／起動・停止の共通支援。準備の失敗と製品の応答不一致の両方を親の失敗にする。

呼び得るプロジェクト関数（同名は定義を併記）　`Assert-NodeSuitePathChain → node-suite-support.ps1@2` ／ `Assert-OwnedTestPath → test-support.ps1@838` ／ `Assert-Test → test-support.ps1@242` ／ `Assert-TestRuntimeIdentity → test-support.ps1@208` ／ `ConvertFrom-TestJson → test-support.ps1@351` ／ `Get-FreeTcpPort → test-support.ps1@267` ／ `Get-LifecycleInputSignature → test-support.ps1@852` ／ `Get-Sha256FileHash → test-support.ps1@252,validation-support.ps1@15` ／ `Get-TestMainArguments → test-support.ps1@832` ／ `Invoke-OwnedTestNodeOperation → test-support.ps1@18` ／ `Invoke-TestRequest → test-support.ps1@280` ／ `New-TestRuntimeContext → test-support.ps1@91` ／ `Select-TestRuntimeContext → test-support.ps1@126` ／ `Start-TestServer → test-support.ps1@729` ／ `Stop-TestServer → test-support.ps1@822` ／ `Wait-TestRuntimeContext → test-support.ps1@192`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 36 | `Invoke-OwnedTestNodeOperation` `Assert-Test` | Ieq .ExitCode $operationProcess |
| 42 | `New-TestLauncherBootstrapFixture` `Assert-OwnedTestPath` | Assert-OwnedTestPath $root |
| 45 | `New-TestLauncherBootstrapFixture` `Assert-Test` | Ieq .Count .stores $fixture |
| 47 | `New-TestLauncherBootstrapFixture` `Assert-Test` | 46 ／ .StartsWith .GetFullPath $store Plus $root .OrdinalIgnoreCase |
| 48 | `New-TestLauncherBootstrapFixture` `Assert-OwnedTestPath` | 46 ／ Assert-OwnedTestPath $store |
| 56 | `Invoke-TestLauncherBootstrap` `Assert-OwnedTestPath` | Assert-OwnedTestPath $Root |
| 57 | `Invoke-TestLauncherBootstrap` `Assert-OwnedTestPath` | Assert-OwnedTestPath $StoreRoot |
| 83 | `Assert-TestLauncherCatalogRecovery` `Assert-OwnedTestPath` | 82,80 ／ Assert-OwnedTestPath $file |
| 85 | `Assert-TestLauncherCatalogRecovery` `Assert-Test` | 82,80 ／ Ceq $actual $expected |
| 97 | `New-TestRuntimeContext` `Assert-Test` | 96 ／ Iin $Label |
| 98 | `New-TestRuntimeContext` `Assert-OwnedTestPath` | 96 ／ Assert-OwnedTestPath $storageRoot |
| 99 | `New-TestRuntimeContext` `Assert-NodeSuitePathChain` | 96 ／ Assert-NodeSuitePathChain $storageRoot |
| 102 | `New-TestRuntimeContext` `Assert-Test` | 101,96 ／ Test-Path $storageRun |
| 104 | `New-TestRuntimeContext` `Assert-NodeSuitePathChain` | 101,96 ／ Assert-NodeSuitePathChain Split-Path $storageRun |
| 108 | `New-TestRuntimeContext` `Assert-Test` | 96 ／ Test-Path $storageRoot |
| 113 | `New-TestRuntimeContext` `Assert-Test` | And Igt .Count $ids Ieq Select-Object Ccontains .defaultCharacterId $config |
| 128 | `Select-TestRuntimeContext` `Assert-Test` | Ine $null $Context |
| 166 | `Initialize-TestRuntimeContexts` `Assert-OwnedTestPath` | 164 ／ Assert-OwnedTestPath $resolved |
| 170 | `Initialize-TestRuntimeContexts` `Assert-OwnedTestPath` | 164 ／ Assert-OwnedTestPath $inputRoot |
| 180 | `Start-FunctionalTestRuntime` `Assert-OwnedTestPath` | 178 ／ Assert-OwnedTestPath $inputRoot |
| 184 | `Start-FunctionalTestRuntime` `Assert-Test` | 178 ／ Ieq .Count .characters .Config $FunctionalContext |
| 196 | `Wait-TestRuntimeContext` `throw` | 196 ／ .HasExited .Process $Context |
| 199 | `Wait-TestRuntimeContext` `Assert-TestRuntimeIdentity` | 199 ／ Assert-TestRuntimeIdentity $Context |
| 201 | `Wait-TestRuntimeContext` `throw` | 201,200 ／ Ilike .Message .Exception $_ |
| 205 | `Wait-TestRuntimeContext` `throw` | .Label $Context |
| 213 | `Assert-TestRuntimeIdentity` `Assert-Test` | And Ceq Join $expectedIds $actualIds .defaultCharacterId $served .Config $Context |
| 216 | `Assert-TestRuntimeIdentity` `Assert-Test` | 214 ／ And Ceq .name $actual $expected ConvertTo-Json |
| 219 | `Assert-TestRuntimeIdentity` `Assert-Test` | Ceq Join .characters $catalog ForEach-Object .characterId $_ Sort-Object $expectedIds |
| 222 | `Assert-TestRuntimeIdentity` `Assert-Test` | 220 ／ Ceq .displayName $actual .Value .Properties .PSObject .Personalities $Context .characterId |
| 224 | `Assert-TestRuntimeIdentity` `Assert-Test` | 220 ／ And Ieq .age $actual $canonical Ceq .selectionDescription .initialMessage |
| 226 | `Assert-TestRuntimeIdentity` `Assert-Test` | 225,220 ／ Ceq .sections .personality $actual $section .Value .Properties .PSObject .Personalities $Context .characterId |
| 248 | `Assert-Test` `throw` | 247 ／ $Condition |
| 431 | `Get-TestJavaScriptBundle` `Assert-Test` | And Ieq .Count $sources $expectedSources Join |
| 438 | `Get-TestJavaScriptBundle` `Assert-Test` | 437 ／ And Inotmatch $source |
| 444 | `Get-TestJavaScriptBundle` `Assert-Test` | 437 ／ And Ieq .StatusCode $response Imatch .Headers |
| 622 | `Invoke-RawHttpTestRequest` `throw` | 621 ／ .Success $statusMatch |
| 759 | `Start-TestServer` `throw` | 758 ／ Ieq $null $started |
| 798 | `Start-GrokModelTestServer` `throw` | 797 ／ Ieq $null $started |
| 818 | `Invoke-NodeServerUnitTests` `Assert-Test` | Ieq $exitCode |
| 828 | `Stop-TestServer` `Assert-Test` | 826 ／ .WaitForExit $Process |
| 833 | `Get-TestMainArguments` `Assert-Test` | Ine $null $ActiveTestContext |
| 834 | `Get-TestMainArguments` `Assert-OwnedTestPath` | Assert-OwnedTestPath .InputRoot $ActiveTestContext |
| 841 | `Assert-OwnedTestPath` `Assert-Test` | .StartsWith .GetFullPath $Path $prefix .OrdinalIgnoreCase |
| 849 | `Stop-AllTestServers` `throw` | 849 ／ Igt .Count $failures |
| 856 | `Get-LifecycleInputSignature` `Assert-Test` | Band .Attributes $_ .ReparsePoint |
| 867 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 865 ／ Test-Path $source |
| 869 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 865 ／ And Ige .Length $bytes Ieq |
| 872 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 865 ／ Ieq .Count $parseErrors |
| 875 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | Test-Path $coordinator |
| 876 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | Ine $null $FunctionalContext |
| 879 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | Ieq $inputRoot $expectedInput |
| 902 | `Invoke-CharacterLifecycleGroups` `throw` | 900 ／ .WaitForExit $child |
| 905 | `Invoke-CharacterLifecycleGroups` `throw` | 904 ／ Or .Wait $outputTask $errorTask |
| 909 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | Test-Path $reportPath |
| 911 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | And Is .version $report Ieq Ceq .parentRunId $RunId |
| 912 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | And Ieq .GetFullPath .codeRoot $report $codeRoot .inputRoot $inputRoot .logRoot $logRoot |
| 913 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | And Is .success $report .resourcesConfirmed |
| 915 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | And Ieq .Count $jobs ForEach-Object .group $_ Select-Object |
| 958 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 956 ／ Ieq .Count $matches |
| 960 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 956 ／ And Is .childRunId $job Cmatch Cne $RunId .Add $ids |
| 962 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 956 ／ And Ieq .GetFullPath .runRoot $job Join-Path $TestRunsRoot .childRunId .jobRoot $jobRoot .temp |
| 964 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 963,956 ／ Ieq .GetFullPath $job $entry Join-Path $logRoot |
| 967 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 966,956 ／ Is $job $field |
| 971 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 971,956 ／ Test-Path .jobRoot $job |
| 972 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 972,956 ／ Test-Path .runRoot $job |
| 973 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 956 ／ Or .started $job And .runAcquired .jobAcquired |
| 976 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 975,974,956 ／ Test-Path $file |
| 979 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 974,956 ／ And Is .version $ownership Ieq Ceq .parentRunId $RunId .childRunId $job .group |
| 981 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 980,974,956 ／ Ieq .GetFullPath $ownership $entry |
| 984 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 974,956 ／ And Is .version $ready Ieq Ceq .parentRunId $RunId .childRunId $job .group |
| 986 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 974,956 ／ And Is .startedAtUtc $ready .TryParse $readyTime |
| 988 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 987,974,956 ／ Ieq .GetFullPath $ready $entry |
| 992 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 974,956 ／ And Ieq .Count $acks .Matches $rawOutput |
| 995 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 994,956 ／ And Is .exitCode $job Ieq $resources |
| 998 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 994,956 ／ Ieq .Count $actualMarkers $expected |
| 999 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 994,956 ／ Ceq $actualMarkers $i $expected |
| 1001 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 994,956 ／ Ieq .Count $rawMarkers $expected |
| 1002 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 994,956 ／ Ceq $rawMarkers $i $expected |
| 1003 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | 994,956 ／ Ieq .Count .markers $job |
| 1007 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | And Ieq .resourcesConfirmed $report $calculatedResources .success $calculatedSuccess |
| 1008 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | And Ceq Get-LifecycleInputSignature $inputRoot $inputBefore .ReferenceEquals $FunctionalContext $contextBefore $BaseUri $baseUriBefore $process |
| 1009 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | $calculatedResources |
| 1011 | `Invoke-CharacterLifecycleGroups` `Assert-Test` | And $calculatedSuccess Ieq .ExitCode $child |
| 1016 | `Remove-TestData` `Assert-Test` | Iin $FullNodeRunOwnership |
| 1017 | `Remove-TestData` `Assert-NodeSuitePathChain` | 1017 ／ Assert-NodeSuitePathChain $RunRoot |
| 1018 | `Remove-TestData` `Assert-Test` | Iin .State $FullNodeSuite |
| 1019 | `Remove-TestData` `Assert-Test` | Or Ieq .State $CharacterLifecycleSuite And Ceq .RunId $RunId |
| 1021 | `Remove-TestData` `Assert-Test` | 1020 ／ .HasExited $owned |
| 1024 | `Remove-TestData` `Assert-OwnedTestPath` | 1023 ／ Assert-OwnedTestPath .StorageRoot $context |
| 1027 | `Remove-TestData` `Assert-Test` | 1025,1023 ／ Ieq .GetFullPath .StorageRoot $context $expected |
| 1029 | `Remove-TestData` `Assert-Test` | 1025,1023 ／ Or Ieq $storageRun $RunRoot Icontains $OwnedExternalStorageRuns |
| 1030 | `Remove-TestData` `Assert-NodeSuitePathChain` | 1025,1023 ／ Assert-NodeSuitePathChain .StorageRoot $context |
| 1034 | `Remove-TestData` `Assert-NodeSuitePathChain` | 1034,1033 ／ Assert-NodeSuitePathChain $storageRun |
| 1042 | `Remove-TestData` `Assert-OwnedTestPath` | Assert-OwnedTestPath $RunRoot |

### ゲーム本体/tests/validation/asset-references.ps1

[ソース](../../ゲーム本体/tests/validation/asset-references.ps1)。設定・素材検査の委譲先。入力は実際に渡されたルート。エラー／警告の蓄積、解決した参照、次の処理への値を区別する。 設定区分が集めたReferencedAssetPathsと実素材を照合し、未参照素材をWarningsへ追記する。

呼び得るプロジェクト関数（同名は定義を併記）　`Add-ValidationWarning → validation-support.ps1@9`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 23 | `script` `Add-ValidationWarning` | 16,12,3 ／ .Contains $ReferencedAssetPaths $fullAssetPath |

### ゲーム本体/tests/validation/browser-and-prompts.ps1

[ソース](../../ゲーム本体/tests/validation/browser-and-prompts.ps1)。設定・素材検査の委譲先。入力は実際に渡されたルート。エラー／警告の蓄積、解決した参照、次の処理への値を区別する。 ブラウザ構造、読込順、分離契約、プロンプト本文を検査する。

呼び得るプロジェクト関数（同名は定義を併記）　`Add-ValidationError → validation-support.ps1@4` ／ `Get-IndexJavaScriptFiles → validation-support.ps1@136` ／ `Get-IndexStylesContent → validation-support.ps1@100`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 81 | `script` `Compare-Object` | 80,8 ／ Compare-Object $expectedJavaScriptSources $actualJavaScriptSources |
| 86 | `script` `Add-ValidationError` | 80,8 ／ Compare-Object $expectedJavaScriptSources $actualJavaScriptSources |
| 114 | `script` `Add-ValidationError` | 108,8 ／ Or Imatch $rootAppContent |
| 124 | `script` `Add-ValidationError` | 118,8 ／ Or Imatch $rootAppContent |
| 139 | `script` `Add-ValidationError` | 131,8 ／ Or Inotmatch $summaryFlowContent $rootAppContent Imatch |
| 157 | `script` `Add-ValidationError` | 146,8 ／ Or Imatch $rootAppContent Inotmatch $characterSessionModuleContent |
| 172 | `script` `Add-ValidationError` | 164,8 ／ Or Imatch $rootAppContent Inotmatch $sceneImageModuleContent |
| 184 | `script` `Add-ValidationError` | 176,8 ／ Or Inotmatch $appContent |
| 200 | `script` `Add-ValidationError` | 189,8 ／ Or Inotmatch $indexContent $appContent |
| 213 | `script` `Add-ValidationError` | 204,8 ／ Or Inotmatch $indexContent $appContent |
| 231 | `script` `Add-ValidationError` | 230,218,8 ／ Imatch $stylesContent .Escape $legacyPattern |
| 240 | `script` `Add-ValidationError` | 234,8 ／ Ine .Count .Matches $stylesContent |
| 254 | `script` `Add-ValidationError` | 253,244,8 ／ Imatch $layoutAppContent .Escape $legacyAppPattern |
| 264 | `script` `Add-ValidationError` | 261,8 ／ And Test-Path $indexPath $stylesPath |
| 276 | `script` `Add-ValidationError` | 275,274,8 ／ Inotcontains $htmlIds $elementId |
| 288 | `script` `Add-ValidationError` | 287,281,8 ／ Inotcontains $htmlIds $worldElementId |
| 298 | `script` `Add-ValidationError` | 297,291,8 ／ Inotcontains $htmlIds $grokModelElementId |
| 312 | `script` `Add-ValidationError` | 311,301,8 ／ Inotcontains $htmlIds $grokUsageElementId |
| 319 | `script` `Add-ValidationError` | 315,8 ／ Or Inotmatch $appContent |
| 327 | `script` `Add-ValidationError` | 321,8 ／ Or Inotmatch $appContent |
| 335 | `script` `Add-ValidationError` | 334,329,8 ／ Inotcontains $htmlIds $sceneImageDeleteElementId |
| 346 | `script` `Add-ValidationError` | 345,340,8 ／ .Contains $appContent $sceneImageDeleteFunction |
| 378 | `script` `Add-ValidationError` | 377,357,354 ／ .Contains $SystemCommonPrompt $requiredCommonRule |
| 386 | `script` `Add-ValidationError` | 385,384,354 ／ .Contains $SystemCommonPrompt $obsoletePlaceholder |
| 394 | `script` `Add-ValidationError` | 389,354 ／ Or .Contains $SystemCommonPrompt |
| 399 | `script` `Add-ValidationError` | 396,354 ／ .Contains $SystemCommonPrompt |
| 412 | `script` `Add-ValidationError` | 411,410,408,403 ／ .Contains $visualPromptContent $requiredVisualRule |
| 452 | `script` `Add-ValidationError` | 451,427 ／ Test-Path .Path $sourceContract |
| 461 | `script` `Add-ValidationError` | 460,459,427 ／ .Contains $sourceContent $requiredSourceText |
| 479 | `script` `Add-ValidationError` | 478,473,470 ／ .Contains $ConversationPrompt $requiredConversationRule |
| 489 | `script` `Add-ValidationError` | 485,470 ／ Or .Contains $ConversationPrompt |
| 502 | `script` `Add-ValidationError` | 501,496,494 ／ .Contains $ScenePrompt $requiredSceneRule |
| 512 | `script` `Add-ValidationError` | 508,494 ／ Or .Contains $ScenePrompt |
| 529 | `script` `Add-ValidationError` | 528,520,517 ／ .Contains $FreeDialoguePrompt $requiredFreeDialogueRule |
| 539 | `script` `Add-ValidationError` | 535,517 ／ Or .Contains $FreeDialoguePrompt |
| 551 | `script` `Add-ValidationError` | 550,545,543 ／ .Contains $MultiCharacterPrompt $requiredRule |

### ゲーム本体/tests/validation/character-packages.ps1

[ソース](../../ゲーム本体/tests/validation/character-packages.ps1)。設定・素材検査の委譲先。入力は実際に渡されたルート。エラー／警告の蓄積、解決した参照、次の処理への値を区別する。 実行設定、登録済み／解除済み人物パッケージ、人格・デモの整合を検査する。

呼び得るプロジェクト関数（同名は定義を併記）　`Add-ValidationError → validation-support.ps1@4` ／ `ConvertTo-NormalizedJson → validation-support.ps1@541` ／ `Get-NormalizedPackageSelectionValue → character-packages.ps1@4` ／ `Get-Sha256FileHash → test-support.ps1@252,validation-support.ps1@15` ／ `Invoke-NodeCharacterContractValidation → character-manager.ps1@144,validation-support.ps1@199` ／ `Read-JsonFile → character-manager.ps1@131,character-unregister.ps1@53,validation-support.ps1@39` ／ `Resolve-SafeChildPath → character-unregister.ps1@117,validation-support.ps1@61`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 22 | `script` `Add-ValidationError` | 21,18 ／ And Ine $null $ProfileConfig $GameConfig |
| 29 | `script` `Add-ValidationError` | 25,18 ／ Ine .defaultCharacterId $ProfileConfig $GameConfig |
| 37 | `script` `Add-ValidationError` | 36,35,18 ／ Inotcontains $profileIds $characterId |
| 49 | `script` `Add-ValidationError` | 48,43,35,18 ／ Test-Path $requiredPackageFile |
| 64 | `script` `Add-ValidationError` | 60,59,55,35,18 ／ Or Ine .schemaVersion $packageManifest .id $characterId |
| 102 | `script` `Add-ValidationError` | 101,72,59,55,35,18 ／ Ine $packageValue $gameValue |
| 121 | `script` `Add-ValidationError` | 114,59,55,35,18 ／ Or Imatch $selectionDescription Ilt .Length $normalizedSelectionDescription Igt $maximumSelectionDescriptionCharacters |
| 131 | `script` `Add-ValidationError` | 127,126,59,55,35,18 ／ Ine ConvertTo-NormalizedJson $packageManifest $objectProperty $gameCharacterDefinition |
| 141 | `script` `Add-ValidationError` | 141,59,55,35,18 ／ $sourceAssetsValid |
| 147 | `script` `Add-ValidationError` | 146,145,144,143,59,55,35,18 ／ Band .Attributes $item .ReparsePoint |
| 156 | `script` `Add-ValidationError` | 155,59,55,35,18 ／ Cne Join $sourceOutfitIds Sort-Object $runtimeOutfitIds |
| 167 | `script` `Add-ValidationError` | 166,165,164,158,59,55,35,18 ／ Or .PSIsContainer $item Band .Attributes .ReparsePoint |
| 171 | `script` `Add-ValidationError` | 170,166,165,164,158,59,55,35,18 ／ Cnotcontains .Name .Properties .PSObject .expressions $GameConfig $expressionId |
| 180 | `script` `Add-ValidationError` | 179,158,59,55,35,18 ／ Cne Join $packageExpressionIds Sort-Object $runtimeExpressionIds |
| 194 | `script` `Add-ValidationError` | 193,182,158,59,55,35,18 ／ Test-Path $packageImagePath |
| 203 | `script` `Add-ValidationError` | 193,182,158,59,55,35,18 ／ And Ine $null $runtimeImagePath Get-Sha256FileHash $packageImagePath |
| 214 | `script` `Add-ValidationError` | 213,35,18 ／ Test-Path $installRecordPath |
| 228 | `script` `Add-ValidationError` | 221,213,35,18 ／ And Ine $null $installRecord Or .schemaVersion .characterId $characterId |
| 236 | `script` `Add-ValidationError` | 235,234,18 ／ Inotcontains $gameCharacterIds $profileId |
| 246 | `script` `Add-ValidationError` | 245,241,240,18 ／ Icontains $gameCharacterIds $disabledId |
| 259 | `script` `Add-ValidationError` | 258,251,241,240,18 ／ Test-Path $requiredDisabledFile |
| 276 | `script` `Add-ValidationError` | 271,267,241,240,18 ／ And Ine $null $disabledManifest Or .schemaVersion .id $disabledId |
| 293 | `script` `Add-ValidationError` | 292,291,285,18 ／ Test-Path $personalityPath |
| 319 | `script` `Add-ValidationError` | 307,292,291,285,18 ／ Or Ine .schemaVersion $personalityData Ieq $null .sections Igt .Count $actualSections Where-Object |
| 328 | `script` `Add-ValidationError` | 324,323,292,291,285,18 ／ Igt .Length .Trim .sections $personalityData $optionalSection .maxSectionCharacters .characterCustomization .rules $gameConfig |
| 343 | `script` `Add-ValidationError` | 339,334,292,291,285,18 ／ Igt $sectionLength .maxSectionCharacters .characterCustomization .rules $gameConfig |
| 352 | `script` `Add-ValidationError` | 348,292,291,285,18 ／ Igt $personalityTotalLength .maxTotalSectionCharacters .characterCustomization .rules $gameConfig |
| 363 | `script` `Add-ValidationError` | 358,292,291,285,18 ／ Or .Contains $personalityText |
| 373 | `script` `Invoke-NodeCharacterContractValidation` | 372,368,292,291,285,18 ／ Invoke-NodeCharacterContractValidation .Source $nodeCommand $runtimeCharacterDefinition $personalityData .characterCustomization .rules $GameConfig $PortraitOutfitCatalog |
| 380 | `script` `Add-ValidationError` | 379,372,368,292,291,285,18 ／ .Success $contractResult |
| 404 | `script` `Add-ValidationError` | 400,399,398,394,285,18 ／ Ieq $null .Properties .PSObject $demoData $requiredDemoProperty |
| 419 | `script` `Add-ValidationError` | 415,410,398,394,285,18 ／ Ine $null .Properties .PSObject $demoData $obsoleteDemoProperty |

### ゲーム本体/tests/validation/character-tools.ps1

[ソース](../../ゲーム本体/tests/validation/character-tools.ps1)。設定・素材検査の委譲先。入力は実際に渡されたルート。エラー／警告の蓄積、解決した参照、次の処理への値を区別する。 キャラクター管理入口の存在確認。Errorsへ追記する。

呼び得るプロジェクト関数（同名は定義を併記）　`Add-ValidationError → validation-support.ps1@4`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 14 | `script` `Add-ValidationError` | 13,3 ／ Test-Path $requiredCharacterTool |

### ゲーム本体/tests/validation/configuration-assets.ps1

[ソース](../../ゲーム本体/tests/validation/configuration-assets.ps1)。設定・素材検査の委譲先。入力は実際に渡されたルート。エラー／警告の蓄積、解決した参照、次の処理への値を区別する。 JSON設定、世界観、画像・音声素材、人物表示設定を検査する。

呼び得るプロジェクト関数（同名は定義を併記）　`Add-ReferencedAssetPath → validation-support.ps1@30` ／ `Add-ValidationError → validation-support.ps1@4` ／ `Add-ValidationWarning → validation-support.ps1@9` ／ `Get-OrphanedSaveThumbnailFiles → validation-support.ps1@304` ／ `Get-Sha256FileHash → test-support.ps1@252,validation-support.ps1@15` ／ `Get-SortedPropertyNames → validation-support.ps1@521` ／ `Invoke-NodeCharacterContractValidation → character-manager.ps1@144,validation-support.ps1@199` ／ `Read-JsonFile → character-manager.ps1@131,character-unregister.ps1@53,validation-support.ps1@39` ／ `Resolve-SafeChildPath → character-unregister.ps1@117,validation-support.ps1@61` ／ `Test-ImageFile → validation-support.ps1@439` ／ `Test-NumericSetting → validation-support.ps1@401`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 17 | `script` `Invoke-NodeCharacterContractValidation` | 16 ／ Invoke-NodeCharacterContractValidation .Source $nodeCommand $rawPortraitOutfits |
| 20 | `script` `Add-ValidationError` | 19,16 ／ Add-ValidationError Plus .Message $catalogResult |
| 24 | `script` `Add-ValidationError` | 23,22 ／ Ine .schemaVersion $DemoRulesConfig |
| 27 | `script` `Add-ValidationError` | 26,22 ／ Ieq .Count .rules $DemoRulesConfig |
| 34 | `script` `Add-ValidationError` | 30,29,22 ／ Or Ine $null .Properties .PSObject $demoRule |
| 72 | `script` `Add-ValidationError` | 64,60 ／ Or Ine .version $GrokModelConfig Ilt .cacheMinutes Igt Ieq .Count $grokModelIds Select-Object |
| 84 | `script` `Add-ValidationError` | 75,74,60 ／ Or Inotmatch .id $grokModel .IsNullOrWhiteSpace .label .description Ieq .Count .availabilityIds Igt |
| 95 | `script` `Add-ValidationError` | 94,93,89 ／ Inotcontains $propertyName |
| 99 | `script` `Add-ValidationError` | 98,89 ／ Ine .version $VisualTransitionConfig |
| 102 | `script` `Add-ValidationError` | 101,89 ／ Ieq $null .outfitAliases $VisualTransitionConfig |
| 105 | `script` `Add-ValidationError` | 104,89 ／ Ieq $null .backgroundAliases $VisualTransitionConfig |
| 120 | `script` `Add-ValidationError` | 119,115,89 ／ Cnotcontains $catalogOutfitIds $outfitId |
| 124 | `script` `Add-ValidationError` | 123,115,89 ／ IsNot .Value $outfitAliasProperty |
| 128 | `script` `Add-ValidationError` | 127,115,89 ／ Ieq .Count .Value $outfitAliasProperty |
| 133 | `script` `Add-ValidationError` | 132,131,115,89 ／ IsNot $rawAlias |
| 144 | `script` `Add-ValidationError` | 143,131,115,89 ／ .IsNullOrWhiteSpace $alias |
| 146 | `script` `Add-ValidationError` | 143,131,115,89 ／ Igt .Length $alias |
| 148 | `script` `Add-ValidationError` | 143,131,115,89 ／ .ContainsKey $outfitTermOwners $alias |
| 159 | `script` `Add-ValidationError` | 158,154,89 ／ .ContainsKey $outfitTermOwners $requiredOutfitTerm |
| 176 | `script` `Add-ValidationError` | 175,165,89 ／ .IsNullOrWhiteSpace $label |
| 181 | `script` `Add-ValidationError` | 175,165,89 ／ And .ContainsKey $backgroundTermOwners $label Ine $backgroundId |
| 191 | `script` `Add-ValidationError` | 190,186,89 ／ Inotcontains $backgroundIds $backgroundId |
| 195 | `script` `Add-ValidationError` | 194,186,89 ／ IsNot .Value $backgroundAliasProperty |
| 199 | `script` `Add-ValidationError` | 198,186,89 ／ Ieq .Count .Value $backgroundAliasProperty |
| 204 | `script` `Add-ValidationError` | 203,202,186,89 ／ IsNot $rawAlias |
| 215 | `script` `Add-ValidationError` | 214,202,186,89 ／ .IsNullOrWhiteSpace $alias |
| 217 | `script` `Add-ValidationError` | 214,202,186,89 ／ Igt .Length $alias |
| 219 | `script` `Add-ValidationError` | 214,202,186,89 ／ .ContainsKey $backgroundTermOwners $alias |
| 227 | `script` `Add-ValidationError` | 226,225,89 ／ .ContainsKey $backgroundTermOwners $broadTopicTerm |
| 234 | `script` `Add-ValidationError` | 233,232 ／ Ine .version $SceneImageConfig |
| 248 | `script` `Add-ValidationError` | 236,232 ／ Or .IsNullOrWhiteSpace .grokPromptModel $SceneImageConfig Inotin .grokReasoningEffort .model .novelAi Ieq $null .twoCharacter |
| 250 | `script` `Test-NumericSetting` | 232 ／ Test-NumericSetting $SceneImageConfig |
| 253 | `script` `Test-NumericSetting` | 232 ／ Test-NumericSetting $SceneImageConfig |
| 256 | `script` `Test-NumericSetting` | 232 ／ Test-NumericSetting $SceneImageConfig |
| 259 | `script` `Test-NumericSetting` | 232 ／ Test-NumericSetting $SceneImageConfig |
| 262 | `script` `Test-NumericSetting` | 232 ／ Test-NumericSetting $SceneImageConfig |
| 271 | `script` `Add-ValidationError` | 270,269 ／ Ine .version $WorldProfileConfig |
| 291 | `script` `Add-ValidationError` | 284,273,269 ／ Or Ine .version $world Inotmatch $worldId .IsNullOrWhiteSpace .label Join $fieldNames Sort-Object |
| 301 | `script` `Add-ValidationError` | 296,269 ／ Or Ine .Count $worldProfileIds Select-Object Inotcontains .defaultWorldId $WorldProfileConfig |
| 319 | `script` `Add-ValidationError` | 312,305 ／ Or Ine .version $catalog Ilt .revision Igt .Count $customIds Select-Object .worlds |
| 326 | `script` `Add-ValidationError` | 325,324 ／ Ine .version $PromptDiagnosticSourceConfig |
| 333 | `script` `Add-ValidationError` | 332,329,324 ／ Inotmatch $sourceId |
| 339 | `script` `Add-ValidationError` | 338,329,324 ／ .ContainsKey $diagnosticSourceIds $sourceId |
| 349 | `script` `Add-ValidationError` | 344,329,324 ／ Or .IsNullOrWhiteSpace .type $source .label Inotcontains $status |
| 363 | `script` `Add-ValidationError` | 359,354,329,324 ／ And Ine $null $promptPath Test-Path |
| 372 | `script` `Add-ValidationError` | 369,324 ／ Igt .Count .sources $PromptDiagnosticSourceConfig Where-Object Ieq .type $_ |
| 417 | `script` `Test-NumericSetting` | 377,376 ／ Test-NumericSetting .rules $GameConfig $setting |
| 428 | `script` `Add-ValidationError` | 424,376 ／ Igt Multiply .minimumTurnsPerParticipant .history .rules $GameConfig .completedTurns |
| 448 | `script` `Add-ValidationError` | 434,376 ／ Or Ine .Count $storyBlocks Join $storyBlockIds Igt Where-Object .IsNullOrWhiteSpace .label $_ |
| 460 | `script` `Add-ValidationWarning` | 459,376 ／ Ine $null $GameConfig |
| 467 | `script` `Add-ValidationWarning` | 466,376 ／ Ine $null $GameConfig |
| 478 | `script` `Add-ValidationError` | 473,376 ／ .IsNullOrWhiteSpace .defaultName .playerProfile .rules $GameConfig |
| 498 | `script` `Add-ValidationError` | 484,376 ／ Or IsNot .defaultEnabled .realTime .rules $GameConfig Ine .timeZone .utcOffsetMinutes Ilt .Count |
| 501 | `script` `Add-ValidationError` | 500,376 ／ Ine $null .Properties .PSObject .display $GameConfig |
| 510 | `script` `Add-ValidationError` | 503,376 ／ Or IsNot .defaultEnabled .worldSettings $GameConfig Ine .defaultWorldId $WorldProfileConfig $null .Properties .PSObject |
| 517 | `script` `Add-ValidationError` | 516,376 ／ Ieq .Count $memoryCategories |
| 528 | `script` `Add-ValidationError` | 523,376 ／ Or Ine .Count $memoryCategories $expectedMemoryCategoryOrder Join .Name |
| 539 | `script` `Add-ValidationError` | 533,532,376 ／ Or .IsNullOrWhiteSpace .label .Value $category .description |
| 548 | `script` `Add-ValidationError` | 545,376 ／ Inotcontains .Name $memoryCategories |
| 565 | `script` `Test-NumericSetting` | 553,376 ／ Test-NumericSetting .display $GameConfig $setting |
| 575 | `script` `Add-ValidationError` | 572,376 ／ IsNot .breathingEnabled .character .portrait .display $GameConfig |
| 584 | `script` `Add-ValidationError` | 580,376 ／ Ige .primaryLeftPercent .twoCharacter .portrait .display $GameConfig .secondaryLeftPercent |
| 589 | `script` `Add-ValidationError` | 588,376 ／ Ieq .Count $backgroundProperties |
| 597 | `script` `Add-ValidationError` | 596,595,592,376 ／ Ine $null .Properties .PSObject $background $retiredProperty |
| 604 | `script` `Add-ValidationError` | 603,592,376 ／ .IsNullOrWhiteSpace .label $background |
| 612 | `script` `Test-ImageFile` | 610,592,376 ／ Test-ImageFile $backgroundPath $backgroundId |
| 620 | `script` `Add-ValidationError` | 616,610,592,376 ／ And Ine $null $backgroundImageInfo Ige .AspectRatio |
| 630 | `script` `Add-ValidationError` | 626,592,376 ／ Or Ine $null .Properties .PSObject $background |
| 644 | `script` `Add-ValidationError` | 643,376 ／ Ilt .Count $backgroundSets |
| 653 | `script` `Add-ValidationError` | 652,649,376 ／ Inotmatch $setId |
| 655 | `script` `Add-ValidationError` | 652,649,376 ／ .ContainsKey $seenBackgroundSetIds $setId |
| 660 | `script` `Add-ValidationError` | 659,649,376 ／ .IsNullOrWhiteSpace $setLabel |
| 663 | `script` `Add-ValidationError` | 662,649,376 ／ IsNot .defaultEnabled $backgroundSet |
| 675 | `script` `Add-ValidationError` | 671,669,649,376 ／ Or IsNot $initialBackgroundId .IsNullOrWhiteSpace Cnotcontains $setBackgroundIds Ieq $null .Properties .PSObject .backgrounds |
| 679 | `script` `Add-ValidationError` | 678,649,376 ／ Ilt .Count $setBackgroundIds |
| 684 | `script` `Add-ValidationError` | 683,682,649,376 ／ IsNot $item |
| 692 | `script` `Add-ValidationError` | 688,682,649,376 ／ Or .IsNullOrWhiteSpace $backgroundId Ieq $null .Properties .PSObject .backgrounds $GameConfig |
| 699 | `script` `Add-ValidationError` | 698,682,649,376 ／ .ContainsKey $seenInSet $backgroundId |
| 707 | `script` `Add-ValidationError` | 706,682,649,376 ／ .ContainsKey $assignedBackgroundIds $backgroundId |
| 722 | `script` `Add-ValidationError` | 721,719,376 ／ .ContainsKey $assignedBackgroundIds $backgroundId |
| 728 | `script` `Add-ValidationError` | 727,376 ／ Ilt $defaultEnabledBackgroundCount |
| 733 | `script` `Add-ValidationError` | 732,376 ／ Ieq .Count $trackProperties |
| 735 | `script` `Test-NumericSetting` | 376 ／ Test-NumericSetting .audio $GameConfig |
| 741 | `script` `Test-NumericSetting` | 376 ／ Test-NumericSetting .audio $GameConfig |
| 755 | `script` `Add-ValidationError` | 754,751,376 ／ Ieq $null .Properties .PSObject .backgrounds $GameConfig $backgroundId |
| 758 | `script` `Add-ValidationError` | 757,751,376 ／ Ieq $null .Properties .PSObject .tracks .audio $GameConfig $trackId |
| 767 | `script` `Add-ValidationError` | 762,761,376 ／ Ieq $null .Properties .PSObject .backgroundTracks .audio $GameConfig .Name $backgroundProperty |
| 778 | `script` `Add-ValidationError` | 777,774,771,376 ／ .IsNullOrWhiteSpace $track $requiredProperty |
| 783 | `script` `Add-ValidationError` | 782,781,771,376 ／ .StartsWith $track $urlProperty |
| 790 | `script` `Add-ValidationError` | 786,771,376 ／ And Ieq .provider $track Ine .attribution |
| 792 | `script` `Test-NumericSetting` | 771,376 ／ Test-NumericSetting $track $trackId |
| 805 | `script` `Add-ValidationError` | 804,802,771,376 ／ Test-Path $audioPath |
| 810 | `script` `Add-ValidationError` | 804,802,771,376 ／ Inotin .ToLowerInvariant .GetExtension $audioPath |
| 812 | `script` `Add-ValidationError` | 804,802,771,376 ／ Ilt .Length Get-Item $audioPath |
| 816 | `script` `Add-ValidationError` | 815,804,802,771,376 ／ Ine $actualHash .ToLowerInvariant .sha256 $track |
| 824 | `script` `Add-ValidationError` | 823,376 ／ Ine .creatorName .credits $GameConfig |
| 827 | `script` `Add-ValidationError` | 826,376 ／ Ieq .Count .production .credits $GameConfig |
| 830 | `script` `Add-ValidationError` | 829,376 ／ Test-Path $AudioLicenseRecordPath |
| 841 | `script` `Add-ValidationError` | 840,376 ／ Ieq .Count $characterList |
| 846 | `script` `Add-ValidationError` | 845,376 ／ Ine $null $GameConfig |
| 850 | `script` `Add-ValidationError` | 849,376 ／ Inotcontains $characterIds .defaultCharacterId $GameConfig |
| 857 | `script` `Add-ValidationError` | 852,376 ／ Ieq $null .Properties .PSObject .backgrounds $GameConfig .background .defaults |
| 870 | `script` `Add-ValidationError` | 869,376 ／ Cne Join $commonExpressionIds Sort-Object $expressionLabelNames |
| 875 | `script` `Add-ValidationError` | 874,376 ／ Cne .expressions $GameConfig $expressionId $commonExpressionLabels $expressionIndex |
| 886 | `script` `Add-ValidationError` | 885,882,879,376 ／ Ine $null .Properties .PSObject $character $retiredProperty |
| 893 | `script` `Add-ValidationError` | 892,879,376 ／ .IsNullOrWhiteSpace $characterId |
| 896 | `script` `Add-ValidationError` | 892,879,376 ／ Inotmatch $characterId |
| 903 | `script` `Add-ValidationError` | 902,879,376 ／ .IsNullOrWhiteSpace $characterName |
| 905 | `script` `Add-ValidationError` | 902,879,376 ／ .Contains $characterName |
| 913 | `script` `Add-ValidationError` | 902,879,376 ／ Or Igt .Length .Trim $characterName $maximumCharacterNameCharacters Imatch |
| 930 | `script` `Add-ValidationError` | 925,879,376 ／ Or $ageIsInteger Ilt .age $character .minimumAge .characterCustomization .rules $GameConfig |
| 938 | `script` `Add-ValidationError` | 937,879,376 ／ .IsNullOrWhiteSpace $initialMessage |
| 943 | `script` `Add-ValidationError` | 937,879,376 ／ Igt .Length .Trim $initialMessage .maxInitialMessageCharacters .characterCustomization .rules $GameConfig |
| 952 | `script` `Add-ValidationError` | 947,879,376 ／ .IsNullOrWhiteSpace .selectionDescription $character |
| 967 | `script` `Add-ValidationError` | 960,879,376 ／ Or Imatch $selectionDescription Ilt .Length $normalizedSelectionDescription Igt $maximumSelectionDescriptionCharacters |
| 973 | `script` `Test-NumericSetting` | 879,376 ／ Test-NumericSetting .display $character $characterLabel |
| 979 | `script` `Test-NumericSetting` | 879,376 ／ Test-NumericSetting .display $character $characterLabel |
| 985 | `script` `Test-NumericSetting` | 879,376 ／ Test-NumericSetting .display $character $characterLabel |
| 994 | `script` `Add-ValidationError` | 993,992,879,376 ／ IsNot .enabled $breathing |
| 998 | `script` `Test-NumericSetting` | 992,879,376 ／ Test-NumericSetting $breathing $characterLabel |
| 1004 | `script` `Test-NumericSetting` | 992,879,376 ／ Test-NumericSetting $breathing $characterLabel |
| 1010 | `script` `Test-NumericSetting` | 992,879,376 ／ Test-NumericSetting $breathing $characterLabel |
| 1022 | `script` `Add-ValidationError` | 1017,879,376 ／ Or Ine $null .Properties .PSObject .display $character |
| 1030 | `script` `Add-ValidationError` | 1028,879,376 ／ Or Igt .Count $referenceOutfitNames Where-Object Cnotcontains $outfitNames $_ $catalogOutfitNames |
| 1034 | `script` `Add-ValidationError` | 1033,879,376 ／ Ieq .Count $outfitNames |
| 1042 | `script` `Add-ValidationError` | 1041,879,376 ／ Ieq $null $selectionOutfitProperty |
| 1048 | `script` `Add-ValidationError` | 1041,879,376 ／ Ieq $null .Properties .PSObject .expressions .Value $selectionOutfitProperty .selectionExpression $character |
| 1059 | `script` `Test-ImageFile` | 1057,879,376 ／ Test-ImageFile $selectionThumbnailPath $characterLabel |
| 1070 | `script` `Add-ValidationError` | 1063,1057,879,376 ／ And Ine $null $selectionThumbnailInfo Igt .Max .Width .Height $SelectionThumbnailMaxDimension |
| 1080 | `script` `Add-ValidationError` | 1075,1057,879,376 ／ And Test-Path $selectionThumbnailPath Igt .Length Get-Item $SelectionThumbnailMaxBytes |
| 1093 | `script` `Add-ValidationError` | 1092,1088,879,376 ／ Cne .label $outfit $expectedOutfitLabels $outfitId |
| 1097 | `script` `Add-ValidationError` | 1096,1095,1088,879,376 ／ Cnotcontains $commonExpressionIds $expressionId |
| 1102 | `script` `Add-ValidationError` | 1101,1088,879,376 ／ Ieq .Count $expressionNames |
| 1106 | `script` `Add-ValidationError` | 1105,1088,879,376 ／ Inotcontains $expressionNames |
| 1112 | `script` `Add-ValidationError` | 1111,1108,1088,879,376 ／ Cne .Value $expressionProperty $expectedImagePath |
| 1122 | `script` `Test-ImageFile` | 1108,1088,879,376 ／ Test-ImageFile $assetPath $characterLabel $outfitId $expressionId |
| 1152 | `script` `Add-ValidationWarning` | 1148,1137,879,376 ／ Igt $ratioDifference |
| 1163 | `script` `Add-ValidationError` | 1162,879,376 ／ Ieq $null $defaultOutfitProperty |
| 1169 | `script` `Add-ValidationError` | 1162,879,376 ／ Ieq $null .Properties .PSObject .expressions .Value $defaultOutfitProperty .expression .defaults $GameConfig |

### ゲーム本体/tests/validation/files-and-documents.ps1

[ソース](../../ゲーム本体/tests/validation/files-and-documents.ps1)。設定・素材検査の委譲先。入力は実際に渡されたルート。エラー／警告の蓄積、解決した参照、次の処理への値を区別する。 必須ファイルと全ユーザー向けHTML相対リンクを検査する。Errorsへ追記する。

呼び得るプロジェクト関数（同名は定義を併記）　`Add-ValidationError → validation-support.ps1@4`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 175 | `script` `Add-ValidationError` | 174,3 ／ Test-Path $requiredPath |
| 198 | `script` `Add-ValidationError` | 197,190 ／ Add-ValidationError .Name $documentFile |
| 230 | `script` `Add-ValidationError` | 229,204,190 ／ Add-ValidationError Plus .Name $documentFile $href |
| 243 | `script` `Add-ValidationError` | 240,204,190 ／ Test-Path $linkedDocumentPath |

### ゲーム本体/tests/validation/image-runtime.ps1

[ソース](../../ゲーム本体/tests/validation/image-runtime.ps1)。設定・素材検査の委譲先。入力は実際に渡されたルート。エラー／警告の蓄積、解決した参照、次の処理への値を区別する。 画像検査に必要なWindows標準機能の準備。Errorsへ追記する。

呼び得るプロジェクト関数（同名は定義を併記）　`Add-ValidationError → validation-support.ps1@4`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 6 | `script` `Add-ValidationError` | 5 ／ Add-ValidationError |

### ゲーム本体/tests/validation/runtime.ps1

[ソース](../../ゲーム本体/tests/validation/runtime.ps1)。設定・素材検査の委譲先。入力は実際に渡されたルート。エラー／警告の蓄積、解決した参照、次の処理への値を区別する。 PowerShell／Node.js実行環境、構文、BOM、依存物、保存状態を検査する。

呼び得るプロジェクト関数（同名は定義を併記）　`Add-ValidationError → validation-support.ps1@4` ／ `Add-ValidationWarning → validation-support.ps1@9` ／ `Invoke-NodeSceneImageStorageInspection → validation-support.ps1@262` ／ `Read-JsonFile → character-manager.ps1@131,character-unregister.ps1@53,validation-support.ps1@39` ／ `Test-PowerShellFileSyntax → validation-support.ps1@179`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 38 | `script` `Test-PowerShellFileSyntax` | 37,4 ／ Test-PowerShellFileSyntax $powerShellPath |
| 44 | `script` `Add-ValidationError` | 43 ／ Ieq $null $nodeCommand |
| 55 | `script` `Add-ValidationError` | 51,43 ／ Or .Success $nodeVersionMatch Ine .Value .Groups |
| 68 | `script` `Add-ValidationError` | 64,61,43 ／ And Ine $null $nodePackage .node .engines |
| 76 | `script` `Add-ValidationError` | 72,61,43 ／ And Ine $null $nodePackage .sharp .dependencies |
| 114 | `script` `Add-ValidationError` | 113,83,43 ／ And .Success $nodeVersionMatch Ieq .Value .Groups Test-Path $nodePackagePath $nodePackageLockPath |
| 124 | `script` `Add-ValidationError` | 123,83,43 ／ Ieq $sharpProbeExitCode |
| 128 | `script` `Add-ValidationError` | 123,83,43 ／ Ine $sharpProbeExitCode |
| 138 | `script` `throw` | 137,43 ／ Test-Path $syntaxCheckerPath |
| 149 | `script` `throw` | 148,43 ／ Ine $syntaxExitCode |
| 158 | `script` `throw` | 158,155,153,43 ／ Ine $LASTEXITCODE |
| 164 | `script` `Add-ValidationWarning` | 163,43 ／ .Success $sceneImageInspection |
| 182 | `script` `Add-ValidationWarning` | 170,163,43 ／ Add-ValidationWarning Plus $label $relativePath |
| 233 | `script` `Add-ValidationError` | 232,220 ／ $hasUtf8Bom |

### ゲーム本体/tests/validation/validation-support.ps1

[ソース](../../ゲーム本体/tests/validation/validation-support.ps1)。設定・素材検査の委譲先。入力は実際に渡されたルート。エラー／警告の蓄積、解決した参照、次の処理への値を区別する。 共通支援。ProjectRoot、各パス、Errors／Warnings、件数、参照素材集合を入口から受け取る。

呼び得るプロジェクト関数（同名は定義を併記）　`Add-ValidationError → validation-support.ps1@4` ／ `Add-ValidationWarning → validation-support.ps1@9` ／ `Get-NestedPropertyValue → validation-support.ps1@381` ／ `Resolve-SafeChildPath → character-unregister.ps1@117,validation-support.ps1@61`

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 6 | `Add-ValidationError` `$script:Errors.Add` | .Add $script:Errors $Message |
| 11 | `Add-ValidationWarning` `$script:Warnings.Add` | .Add $script:Warnings $Message |
| 46 | `Read-JsonFile` `Add-ValidationError` | 45 ／ Test-Path $Path |
| 56 | `Read-JsonFile` `Add-ValidationError` | 55 ／ Add-ValidationError $Label .Message .Exception $_ |
| 69 | `Resolve-SafeChildPath` `Add-ValidationError` | 68 ／ .IsNullOrWhiteSpace $RelativePath |
| 73 | `Resolve-SafeChildPath` `Add-ValidationError` | 72 ／ .IsPathRooted $RelativePath |
| 82 | `Resolve-SafeChildPath` `Add-ValidationError` | 81 ／ Add-ValidationError $Label $RelativePath |
| 93 | `Resolve-SafeChildPath` `Add-ValidationError` | 89 ／ .StartsWith $fullPath $rootPrefix .OrdinalIgnoreCase |
| 115 | `Get-IndexStylesContent` `Add-ValidationError` | 114 ／ Cne Join $sources $expected |
| 122 | `Get-IndexStylesContent` `Add-ValidationError` | 121,119 ／ Test-Path $path |
| 127 | `Get-IndexStylesContent` `Add-ValidationError` | 126,119 ／ Ieq .Length .Trim Ireplace $body |
| 153 | `Get-IndexJavaScriptFiles` `Add-ValidationError` | 148,140 ／ Or .IsNullOrWhiteSpace $source Imatch |
| 165 | `Get-IndexJavaScriptFiles` `Add-ValidationError` | 164,140 ／ Test-Path $path |
| 174 | `Get-IndexJavaScriptFiles` `Add-ValidationError` | 173 ／ Ieq .Count $files |
| 190 | `Test-PowerShellFileSyntax` `Add-ValidationError` | 189 ／ Add-ValidationError Plus $Path .StartLineNumber .Extent $parseError .Message |
| 412 | `Test-NumericSetting` `Add-ValidationError` | 411 ／ Ieq $null $value |
| 422 | `Test-NumericSetting` `Add-ValidationError` | 421 ／ Add-ValidationError $Label $PropertyPath |
| 432 | `Test-NumericSetting` `Add-ValidationError` | 426 ／ Or .IsNaN $number .IsInfinity Ilt $Minimum Igt $Maximum |
| 448 | `Test-ImageFile` `Add-ValidationError` | 447 ／ Test-Path $Path |
| 455 | `Test-ImageFile` `Add-ValidationError` | 454,453 ／ $RequirePng |
| 458 | `Test-ImageFile` `Add-ValidationWarning` | 453 ／ Ine $extension |
| 465 | `Test-ImageFile` `Add-ValidationError` | 464 ／ And $RequirePng Ine .Guid .RawFormat $bitmap .Png |
| 469 | `Test-ImageFile` `Add-ValidationError` | 468 ／ Or Ile .Width $bitmap .Height |
| 494 | `Test-ImageFile` `Add-ValidationWarning` | 493,473 ／ Ilt $transparentCorners |
| 509 | `Test-ImageFile` `Add-ValidationError` | 508 ／ Add-ValidationError Plus $Label $Path .Message .Exception $_ |
| 554 | `Compare-NameSets` `Compare-Object` | Compare-Object $ReferenceNames $TargetNames |
| 557 | `Compare-NameSets` `Add-ValidationWarning` | 556 ／ Ine $null $difference |

### ゲーム本体/validate-project.ps1

[ソース](../../ゲーム本体/validate-project.ps1)。独立した設定・素材検査の親。必須支援の存在、BOM、構文を先に確認し、集めたエラーを終了値に反映する。

| 判定行 | 所有関数／検出方法 | 条件行／観測する式の要素 |
|---|---|---|
| 76 | `script` `$Errors.Add` | 75,73 ／ .Add $Errors $validationScriptName |
| 86 | `script` `$Errors.Add` | 80,73 ／ .Add $Errors $validationScriptName |
| 96 | `script` `$Errors.Add` | 95,73 ／ .Add $Errors Plus $validationScriptName .StartLineNumber .Extent $validationParseError .Message |
| 115 | `script` `exit` | 103 ／ Igt .Count $Errors |
| 167 | `script` `exit` | 160 ／ Igt .Count $Errors |
| 175 | `script` `exit` |  |
