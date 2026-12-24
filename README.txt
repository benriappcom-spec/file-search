File Search 0.13.2
BenriApp    https://benriapp.com/    benriapp.com@gmail.com
START-HERE.txt    導入と削除のご案内
Windows 10 / 11 x64   •   .NET Framework 4.8   •   日本語 / English
For instructions in English, see the second half of this file.

■ まず同梱のファイルで試す

1. ZIP を書き込み可能な場所に展開し、FileSearch.exe を起動します。
   インストールは不要です。言語は画面右上で切り替えられます。
2. 「フォルダー登録・自動巡回」で「フォルダーを追加」を押し、Sample\営業部 を登録します。
   登録だけでは巡回は始まりません。一覧で営業部を選び、「巡回開始」を押します。
   本文の保存を有効にしたまま「巡回を開始」を押し、完了まで待ちます。
3. 親の Sample も登録して同じ手順で巡回します。営業部に2件、親に3件が収録されます。
4. 「検索」で検索先に Sample を選び、「名前と本文」で以下の語を一つずつ試してください。
   小型ライト    親と営業部を合わせて5件。両方を検索先に指定しても同じパスは1件です。
   みなと企画    営業月報.xlsx の「大阪支店」が該当します。
   販売実績      テキスト、Word、Excel の計3件。Excel は「東京支店」「大阪支店」の両方に一致します。
5. 「シート名」に切り替えて 支店 と入力すると、営業月報.xlsx の2つのタブ名を確認できます。

■ アプリの更新と復元

右上の「アプリ更新」から「今すぐ確認」を押すと、新版と変更点が表示されます。起動時の確認は初期設定でオフです。有効にすると起動時に1日1回（24時間に1回）まで確認します。設定は %LOCALAPPDATA%\BenriApp\Updates に保存します。インストールは手動です。
確認先は https://benriapp.com/updates/v1/file-search.txt です。

1. 更新画面から公式配布ページを開き、この製品の Windows 版 ZIP を保存します。
2. 手動・自動の巡回と検索が終わり、次の巡回が始まらない時間帯に本体を終了します。旧 FileSearch.exe を別の場所にコピーします。
3. 本体と同じフォルダーの BenriUpdate.exe を起動します。保存した ZIP を選び、版を確認して承認します。更新ツールがオンラインで公式の SHA-256 と照合し、一致した場合に本体のみを差し替えます。
4. 元に戻す場合は本体を終了し、.bak のバックアップまたは保管した旧版を元の場所に FileSearch.exe として戻します。

製品ごとに別のフォルダーを使います。旧版に BenriUpdate.exe がない場合は、手順 2 の後で ZIP を展開し、本体と同梱の BenriUpdate.exe を元の場所に置きます。%LOCALAPPDATA%\TotalFileSearchPortable、各フォルダーの検索DB（.TotalFileSearch）、編集したサンプルは残します。自動巡回（--night）では更新を確認しません。

■ 本体の名前や保存場所が変わる場合

・アプリ名は File Search、実行ファイルは FileSearch.exe に変わりました。
  既存の検索DB（.TotalFileSearch）と %LOCALAPPDATA%\TotalFileSearchPortable 内の登録一覧や
  作業データはそのまま使います。フォルダー名の変更や移動は不要です。
・FileSearch.exe の保存先と名前が同じなら、更新のためのタスク再登録は不要です。
  名前や保存場所が変わると、登録済みの自動巡回は、再保存するまで旧版の EXE を起動します。旧版の EXE を削除する前に、
  FileSearch.exe で対象フォルダーごとに「自動巡回」を開き、設定を確認して「自動巡回を保存」を押します。
  二重起動を避けるため既存のタスク名は維持し、起動先を新しい FileSearch.exe に更新します。

■ 会社の共有フォルダーで使う前に

検索DBを読める人は、ファイル名、パス、保存された本文、非表示の Excel シートも読めます。
元ファイルごとの閲覧制限は引き継がれません。隠し属性にアクセス制御や暗号化の効果はありません。
全員がすべての対象ファイルを閲覧できる範囲で使い、権限の異なる場所は別々に管理してください。
検索DBへの書き込みは信頼できる担当者に限り、外部に公開される場所には置かないでください。
巡回は元ファイルを編集・削除しません。削除前や変更前の情報も索引の更新まで残ることがあります。

■ フォルダーを複数登録する

・「フォルダーを追加」で複数選択するか、フォルダーをまとめて画面へドロップします。
  ローカルの絶対パスや \\server\share\部署 のような共有パスを入力して「登録」もできます。
  登録済みの場所とチェック状態はこの Windows ユーザー用に保存されます。
・既存の検索DBを使う人は、そのフォルダーを登録するだけで検索できます。
  新しいDBの作成や更新を行う担当者には、対象フォルダーへの書き込み権限が必要です。
・「まとめて巡回」はチェックした複数のフォルダーを同じ設定で順番に処理します。
  親と子が含まれるときは子が先です。使用中などで対象外の場所は開始前に件数を確認できます。
  1件だけ巡回するときは対象の行を選び「巡回開始」を押します。巡回中も別の場所を登録できます。
  別の行の「巡回に追加」で次の巡回を予約します。「巡回中断」で現在の処理を中断し、待ち行列を空にします。
  「巡回再開」で中断した場所から続けます。待ち行列から外れた分は改めて巡回を指定します。
・「検索」タブの「検索先」で「チェックした全フォルダー」または個別の場所を選びます。
  接続できない場所があっても他の場所は検索できます。「注意」で対象外になった範囲を確認してください。
・初回巡回中は、巡回を行うPCとユーザーで処理済みの範囲を順次検索できます。
  まだ検索できる部分がない間は準備中と表示されます。更新巡回中は前回の完成版を検索します。
  結果は自動更新されません。F5 で登録先の状態を確認し、必要な時点で検索をやり直してください。
・「登録解除」で一覧から外しても検索DBは残ります。自動巡回を設定してある場合は先に解除します。

■ 検索条件を組み合わせる

・キーワードを空欄にすると、他の条件に合うファイルを一覧表示できます。
  検索対象は「名前と本文」「ファイル名」「本文」「シート名」です。
  英字の大小や全角・半角を正規化します。1文字や条件の少ない検索は時間がかかる場合があります。
・空白は AND と同じです。1行の中では NOT、AND、OR の順で評価し、括弧で順序を変えられます。
  (見積 OR 請求) NOT 下書き     見積か請求を含み、下書きを含まないもの
  "東京 支店"                 空白を含むフレーズ
  "OR"                        演算子そのものを文字として検索
・「＋ 条件を追加」で下に行を追加できます。各行の AND、OR、NOT は上までの結果に順番に適用します。
  例として、先頭に「見積」、次に「OR 請求」、最後に「NOT 下書き」と指定すれば上の括弧の例と同じです。
  追加行の演算子は左の欄で選びます。空欄の行は無視します。全体で32語まで指定できます。
・拡張子は xlsx, docx, txt のように指定します。「更新日」または「作成日」を選び、使う日付に
  チェックを入れます。片側だけでも指定できます。PCの現地日付で開始日と終了日の両方を含みます。
  作成日はファイルシステム上の日時です。旧DBなどで作成日が不明なファイルは「—」で表示し、
  作成日を絞り込むと警告して除外します。対象フォルダーを再巡回すると取得できます。

■ Excel のシート名と検索結果

・巡回時に本文の保存を有効にします。ファイル名だけの巡回ではシート名を取得できません。
  「シート名」はタブ名のみを検索し、「本文」はシート名とセルの値も検索します。
  シート名の絞り込み欄では、タブ名に含まれる文字を指定できます。
・キーワードとシート名の条件はシートごとに照合します。別々のタブの語をまたいで AND は成立しません。
  NOT もシート単位です。あるタブが除外されても、別のタブがすべての条件を満たせばブックは残ります。
・1ファイルにつき1行です。「Excel シート名」列には一致したタブ名が並びます。
  ファイル名だけの一致やキーワードなしの検索では、絞り込みに合う収録済みの全タブを表示します。
  列をダブルクリックするか、結果を選んで「シート名」を押すと一覧を開けます。
・1ページ150件です。見出しをクリックすると表示ページ内を並べ替えます。
  ほかの列をダブルクリックするか「保存場所を開く」を押すと、エクスプローラーで場所を表示します。
・Ctrl+F で検索欄、Ctrl+L でフォルダー登録、検索欄の Enter で検索、Esc で検索を中止します。
  結果一覧の Ctrl+C で選択したパスをコピー、Enter で保存場所を開きます。

■ 毎日自動で巡回する

1. EXE を移動しないローカルの場所に置きます。「フォルダー登録・自動巡回」で対象の行を選び、
   「自動巡回」を開いて「毎日自動で巡回する」にチェックを入れます。
2. 開始・終了時刻、本文の設定、下記の実行方法を選び「自動巡回を保存」を押します。
   初期値は 01:00～05:00 です。日付をまたげます。開始と終了には異なる時刻を指定します。
3. 解除するときは同じ画面でチェックを外し「自動巡回を解除」を押します。EXE の移動後は再保存します。

Windows タスク スケジューラが毎日指定時刻に EXE を起動します。Windows サービスのインストールは不要です。
PC起動時の実行や常駐は行いません。初期状態ではタスクは未登録です。設定後はアプリを閉じて構いません。
設定はPC・ユーザー・フォルダーごとです。現在の Windows アカウントのタスクだけを管理します。
他のユーザーのタスクには変更を加えません。旧版のサインイン中の設定（FS1）と S4U 設定（FS1U）も使えます。

実行方法を選ぶ

・「サインイン中のみ」が初期設定です。サインインしていれば画面ロック中も実行できます。
  共有先には \\server\share\部署 のような UNC パスを推奨します。
・「サインアウト中も実行（パスワード不要・ローカル専用）」
  Windows の S4U 方式で、パスワードは保存しません。
  EXE と対象は両方ともローカル固定ドライブに置きます。ネットワーク共有、割り当てたネットワーク
  ドライブ、EFS 暗号化ファイルには使えません。
・「サインアウト中も実行（Windows にパスワードを保存）」
  サインアウト中に共有先も巡回したい場合に選びます。
  EXE はローカル固定ドライブ、巡回先はローカル固定ドライブまたは UNC パスの共有フォルダーです。
  サインアウト中は Z:\部署 のように割り当てたネットワークドライブは使えません。
  タスク スケジューラで「ユーザーがログオンしているかどうかにかかわらず実行する」を選び、
  「パスワードを保存しない」のチェックを外した設定に相当します。

Windows パスワードを使う場合

・パスワード方式で自動巡回を新規保存または更新するときだけ、Windows 標準の資格情報ダイアログが
  開きます。現在の Windows アカウントのパスワードを入力してください。ほかのアカウントや
  Windows Hello の PIN は使えません。キャンセルするとタスクを作成・変更せずに閉じます。
・File Search はパスワードをメモリ上で一時的に受け取り、Windows タスク スケジューラの API に
  渡した後、アプリの一時バッファーを消去します。設定、ファイル、ログ、プロセスの起動引数に
  パスワードを記録しません。資格情報の保存は Windows が管理します。
・Windows パスワードを変更したら、該当する各フォルダーの設定を保存し直し、新しいパスワードを入力してください。

実行できない場合に確認すること

・旧版でパスワードの入力画面が開かなかった場合は、まず新版の FileSearch.exe で保存をやり直してください。
  0x80004005 は複数の原因で起こり得る一般的なエラーです。再発したらエラー画面に表示される
  処理の段階とエラーコードを両方確認してください。
・どの方式でもタスクの登録権限が必要です。サインアウト中の実行には「バッチ ジョブとしてログオン」
  権限も必要です。パスワードを入力しても権限は追加されません。会社のポリシーでタスク登録や
  資格情報の保存が制限される場合は、許可されている方式を選択してください。
・共有先には、実行アカウントでの SMB 接続、対象の読み取り、検索DBの作成・更新に必要な
  共有およびファイルシステムの権限が必要です。VPN が必要なら、巡回時にも接続できることを確認します。
  サインアウト時に切れる VPN では、パスワード方式でもその共有先に接続できません。
・PCの電源を入れ、スリープしないようにします。タスクはPCを自動で起こしません。
  遅れて起動しても時間外なら巡回しません。終了時刻に中断を要求し、処理中の読み書きが終わってから停止します。
  続きから巡回するには同じPC、ユーザー、パス、本文設定を使用します。
・共有先は1フォルダーに担当PC 1台を推奨します。複数の自動巡回は負荷が重ならないように
  開始時刻をずらしてください。子DBにも個別の設定が必要です。

■ 収録範囲と制限

・ファイル名、相対パス、サイズ、更新日時、取得できた作成日時を保存します。
  本文の既定値は1ファイル16 MiB以下、先頭10万文字です。上限は64 MiB、400万文字です。
  サイズ超過時は名前などの情報のみ、文字数超過時は本文の先頭部分を保存します。
・Excel は .xlsx .xlsm .xltx .xltm と BIFF8 の .xls のシート名・保存済みセル値を対象にします。
  文字数の上限に達しても取得済みのタブ名は残します。後続シートの本文は省略される場合があります。
・Word は .docx .docm .dotx .dotm と一般的な Word 97～2003 の .doc の本文を対象にします。
・テキストは .txt .csv .log .md .tsv .ini .json .xml .sql .ps1 .py .cs などに対応します。
  UTF-8、BOM 付き UTF-16/32、CP932 を判定します。文字コードを誤判定することがあります。
・Office のインストールは不要です。マクロ実行、数式の再計算、OCR、PDF 本文、埋め込みオブジェクトの解析は行いません。
  一部の旧形式、暗号化ファイル、大きすぎる内部 XML などは本文を取得できない場合があります。
  リンク、ジャンクション、オフライン属性の項目、~$ で始まる Office 一時ファイルなどは除外します。
・無効な Unicode 文字は置き換えて処理を続けます。旧版で Unicode エラーが出た場合は新版で再巡回し、
  「注意」を確認してください。読み取りに失敗したファイルは名前だけで登録されることがあります。

■ 大規模な共有と保存場所

・権限が同じ小さな単位で速度と容量を実測してください。部署や年度の子フォルダーを先に巡回すると、
  親は次の巡回で子の .TotalFileSearch を検出し、子の内容を重複して収録しません。
  子の更新は親からの再検索で確認できます。子DBを新設・移動したら親も再巡回してください。
・毎回フォルダーを列挙し、通常はサイズと更新日時が同じファイルの本文を再利用します。
  同じサイズ・更新日時のまま差し替えた場合は、手動巡回で「変更のないファイルの本文も読み直す」を選びます。
  本文設定の変更は全体を再確認します。列挙に失敗した箇所がある場合は、未確認の既存情報を保持します。
・指定したフォルダーの .TotalFileSearch に検索DB、子DBへの相対パス、世代情報、排他用ファイルを置きます。
  使用中や巡回中に中のファイルを移動・編集しないでください。
・%LOCALAPPDATA%\TotalFileSearchPortable の folders.json は登録一覧、work は作業用DB、
  night.log は自動巡回の簡易ログです。作業領域にもパスや本文が残ることがあります。
  利用終了時は自動巡回を解除し、検索DBと作業領域を組織の保管ルールに沿って管理してください。
・動作確認には同梱サンプルと架空のデータを使えます。ソース版では .\Build.ps1 -Test で本体と BenriUpdate.exe を作成し、自動テストを実行できます。
  180 TB の実環境や複数PCからの SMB 同時操作は未検証です。導入前に権限、切断時の動作、
  同時アクセス、空き容量、実際の自動巡回の動作を利用先の環境で確認してください。


■ English guide

Getting started

1. Extract the ZIP to a writable folder. Run FileSearch.exe and click English at the top right.
   No installation or external database server is required.
2. In Folders & schedules, click Add folders and choose Sample\営業部. Select its row and click Scan.
   Leave content indexing on and click Start scan. Wait for it to finish.
3. Add and scan the parent Sample folder. The child index contains two files and the parent contains three.
4. On the Search tab, choose Sample and Name + text. Try each query separately.
   小型ライト    Five files across the two indexes. Selecting both folders also returns five distinct paths.
   みなと企画    The 大阪支店 worksheet in 営業月報.xlsx.
   販売実績      Three files, including both the 東京支店 and 大阪支店 worksheets in the workbook.
5. Choose Sheet name and search for 支店 to see both worksheet names in one result.

Updating and restoring the app

Select App updates at the top right, then Check now to see the latest release and changes. Startup checks are off by default. If enabled, the app checks at most once every 24 hours on launch. It saves this preference in %LOCALAPPDATA%\BenriApp\Updates. Installation is manual.
The app checks https://benriapp.com/updates/v1/file-search.txt for release information.

1. Open the official download page from the update dialog. Save the Windows ZIP for this product.
2. Wait for searches and scans to finish. Choose a time between scheduled scans. Close the app. Copy the old FileSearch.exe to a separate location.
3. Run BenriUpdate.exe beside the app. Select the saved ZIP, review the version and approve the update. The utility checks the ZIP against the official SHA-256 online and replaces only the app if it matches.
4. To roll back, close the app and restore the .bak backup or your saved copy as FileSearch.exe in its original folder.

Use a separate folder for each product. If your old release has no BenriUpdate.exe, extract the ZIP after step 2 and copy both executables to the original folder. Keep %LOCALAPPDATA%\TotalFileSearchPortable, every .TotalFileSearch index and any edited samples. Background scans (--night) skip app update checks.

Moving from a previous EXE name or location

• File Search uses the same .TotalFileSearch indexes and the existing folder list and working data in
  %LOCALAPPDATA%\TotalFileSearchPortable. Leave these folders in their current locations.
• If the name and path of FileSearch.exe stay the same, you can keep your tasks unchanged.
  If either changes, scheduled tasks continue to launch the old EXE until you save them again. Before removing the old EXE,
  open FileSearch.exe, choose Daily scan for each scheduled folder, review its settings and click Save schedule.
  The existing task keeps its name and now launches FileSearch.exe, avoiding duplicate starts.

Before using a shared folder

Anyone who can read the index can see indexed names, paths and text, including hidden Excel sheets.
The index has its own permissions. The hidden attribute provides no access control or encryption.
Use one access group per index. Give write access only to trusted operators and keep the index private.
Scanning leaves the original files untouched. Old content may remain visible until the next successful update.

Managing folders and scans

• Select several folders with Add folders, drop them onto the window, or enter an absolute local path
  or a UNC path such as \\server\share\Team and click Add. The list and checkboxes are saved for this user.
  Adding a folder does not start a scan. Anyone with access to an existing index can search it immediately.
  Creating or updating an index requires write access in the target folder.
• Scan runs for the selected row. Scan checked processes available checked folders one at a time using
  the same settings, with nested folders ahead of their parents. Check the count of unavailable folders.
  You can add folders while scanning. Use Queue scan to add another folder to the queue.
  Pause all pauses the current scan and clears the queue. Use Resume for the current folder and queue
  any remaining folders again. Keep the same PC, account, path and content settings to resume.
• Under Search, choose All checked folders or an individual folder. If a folder is unavailable, other
  folders remain searchable. Read Notes to see which areas or files could not be searched.
  During the first scan, the account and PC running the scan can search completed portions as they
  become available. Later scans keep the last complete index available. F5 refreshes folder status.
  Results do not refresh automatically. Repeat your search to see changes.
• Turn off any daily scan before using Remove. Removing the folder from the list keeps its index and files.

Search and Excel tabs

• Choose Name + text, File name, Contents or Sheet name. Leave keywords blank to list files matching
  the other filters. Case and character width are normalized. Short or broad queries may take longer.
• A space means AND. Within one row the order is NOT, AND, then OR. Use parentheses to change it.
  (invoice OR estimate) NOT draft     Finds either word while excluding drafts.
  "sales report"                     Matches a phrase.
  "OR"                               Searches for the word OR.
• Click + Add rule to add rows below the first query. Each row applies to the result above it.
  Enter invoice first, add OR with estimate, then NOT with draft to reproduce the first example.
  Choose the operator in the dropdown. Empty rows are ignored. The overall limit is 32 search terms.
• Filter extensions with xlsx, docx, txt. Select Modified or Created and check either date or both.
  Both endpoints include the full local calendar day. Created uses the file system timestamp.
  Files with unknown creation dates display a dash. A Created filter excludes those files with a warning.
  Rescan older indexes to populate the missing dates.
• Enable content indexing to capture Excel tabs. Contents includes worksheet names and saved cell values.
  Sheet name matches only tab names. The separate Excel sheet contains field limits eligible worksheets.
  Conditions, including NOT, are evaluated within each sheet. Words on different sheets cannot satisfy AND.
  A workbook is listed once with all matching tabs. Filename-only matches and empty searches show all
  indexed tabs that pass the sheet filter. Double-click the Excel sheets cell or click Sheets for a full list.
• Results are shown in pages of 150. Click a header to sort the current page. Double-click another column
  or use Show in folder to reveal the file in Explorer.
• Ctrl+F focuses keywords. Ctrl+L opens folder management. Enter starts a search and Esc cancels it.
  In the results grid, Ctrl+C copies the selected path and Enter reveals it in Explorer.

Daily scans

1. Keep the EXE in a stable local location. In Folders & schedules, select a row and click Daily scan.
2. Check Schedule daily scan. Choose the hours, content settings and a mode below, then click Save schedule.
   The default window is 01:00–05:00. The window can cross midnight. Start and end times must differ.
3. To remove the task, clear the checkbox and click Remove schedule. Save again after moving the EXE.

Windows Task Scheduler launches the EXE daily. No Windows service, background app or boot trigger is needed.
Tasks are created only when you save an enabled schedule. You can then close the app.
Schedules are per PC, account and folder. The app manages tasks for the current Windows account only.
Other users' tasks are unchanged. Existing signed-in (FS1) and S4U (FS1U) schedules remain supported.

Choosing a mode

• “Only while signed in” is the default. A locked desktop is fine if you remain signed in.
  For shared folders, use a UNC path such as \\server\share\Team.
• “Run when signed out (no password, local only)”
  Windows S4U runs the task without storing a password. The EXE and folder must both be on local
  fixed drives. Network shares, mapped drives and EFS-encrypted files are unavailable.
• “Run when signed out (Windows stores the password)”
  Select this option to access a shared folder while signed out.
  Keep the EXE on a local fixed drive. The folder can be on a local fixed drive or a UNC share.
  Mapped network drives such as Z:\Team are unavailable when signed out. This mode is equivalent to
  selecting “Run whether user is logged on or not” with “Do not store password” cleared in Task Scheduler.

Entering a Windows password

• The Windows credentials dialog opens only when creating or updating a schedule in password mode.
  Enter the password for your current Windows account. Other accounts and Windows Hello PINs are
  unavailable here. Cancel closes the dialog without creating or changing the task.
• File Search briefly holds the password in memory, passes it to the Windows Task Scheduler API and then
  clears its temporary buffers. The app never writes the password to settings, files, logs or process
  arguments. Windows manages credential storage.
• If your Windows password changes, save each affected schedule again and enter the new password.

If scheduling or a scan fails

• If the previous version failed to open the password prompt, first retry saving the schedule in the new
  FileSearch.exe. Error 0x80004005 is a generic failure with multiple possible causes. If it recurs,
  check both the failing step and the error code shown in the message.
• All modes require permission to register tasks. Both signed-out modes also require the “Log on as a batch job”
  right. Providing a password grants no extra permissions. Company policies may restrict task registration
  or credential storage. Choose a mode permitted by your organization.
• For a share, the account needs SMB access and both share and file system permissions to read the source
  and create or update the index. If a VPN is required, it must be connected during the scan.
  A VPN that disconnects at sign-out prevents access to that share even in password mode.
• The PC must be on and awake. The task does not wake the PC. A delayed launch outside the window
  skips that run. At the end of the window, the app requests a pause and waits for pending I/O to finish.
  Resume on the same PC with the same account, path and content settings.
• Use one writer per shared folder. Schedule child indexes separately and stagger start times to limit load.

Indexing limits, storage and testing

• The index records names, relative paths, sizes, modification times and available creation times.
  Default content limits are 16 MiB and 100,000 characters per file. Maximums are 64 MiB and
  4,000,000 characters. Oversized files keep only metadata. Long text is truncated.
• Excel supports .xlsx .xlsm .xltx .xltm and BIFF8 .xls. Tab names already discovered remain available
  when the text limit is reached. Some later sheets may lack cell text.
  Word supports .docx .docm .dotx .dotm and common Word 97–2003 .doc files.
  Plain text includes .txt .csv .log .md .tsv .ini .json .xml .sql .ps1 .py .cs and other common extensions.
  The app detects UTF-8, BOM-marked UTF-16/32 and CP932. Detection may be imperfect.
• Office is optional. There is no macro execution, formula recalculation, OCR, PDF text extraction or
  embedded object parsing. Some legacy, encrypted or oversized files yield metadata only.
  The scanner skips links, junctions, offline entries and Office temporary files starting with ~$.
  Invalid Unicode characters are replaced. After a Unicode error in an older version, rescan and read Notes.
• Create smaller child indexes before scanning a large parent. A parent picks up new or moved child
  indexes on its next scan. Updated children are visible on the next search through the parent.
  Scans enumerate folders and normally reuse text if size and modification time are unchanged.
  Use Read unchanged files again after replacing files with identical size and time. Changing content
  settings rechecks files. An incomplete listing preserves unverified records.
• Each .TotalFileSearch folder contains the index, relative child links, version data and lock files.
  Leave these files in place while scanning or searching. Under %LOCALAPPDATA%\TotalFileSearchPortable,
  folders.json holds the folder list, work stores working data and night.log records scheduled runs.
  Working data may contain paths and text. Remove schedules and manage both stored copies when retiring the app.
• For a quick check, use the bundled samples above. In the source distribution, run .\Build.ps1 -Test
  to build FileSearch.exe and BenriUpdate.exe and run automated tests. Production use at 180 TB and simultaneous SMB access across multiple PCs remain
  unverified. Pilot a small folder first and check capacity, permissions, disconnections, concurrent access
  and scheduled runs in your own environment.
