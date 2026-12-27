# File Search 0.13.3

**v0.13.3**　フォルダーの選択から検索までの流れと、索引の作成状況を確認しやすくしました。

See which folders are being indexed and when you can start searching.

**BenriApp** · Windows 10 / 11 (x64) · .NET Framework 4.8 · [日本語](#日本語) · [English](#english) · [利用条件 / License](LICENSE.txt)

[公式サイト / Website](https://benriapp.com/) · [公式版をダウンロード / Download ZIP](https://benriapp.com/downloads/FileSearch-v0.13.3.zip) · [GitHub 上の同じ ZIP / Same ZIP on GitHub](https://github.com/benriappcom-spec/file-search/releases/download/v0.13.3/FileSearch-v0.13.3.zip)

Windows実行ファイルは未署名です。 / The Windows executables are unsigned.

**SHA-256** · `FileSearch-v0.13.3.zip`

```text
1d7fc9ebcb1c911f4554f013bb22add70380d49cc226781b9250c4acb804ed8e
```

## 日本語

ファイル名を忘れても、Excel のシート名やセルの値、Word やテキストファイルの本文から資料を探せます。パソコン内の複数のフォルダーや共有フォルダーをまとめて検索し、更新日・作成日・拡張子で絞り込めます。Office のインストールは不要です。

**個人・法人ともに無料です。** このリポジトリでは配布用 ZIP と説明書を公開しています。ソースコードは非公開です。

### サンプルで試す

1. 上の `FileSearch-v0.13.3.zip` を保存し、書き込み可能な専用フォルダーにすべて展開します。`FileSearch.exe` を起動してください。
2. 「フォルダー登録・自動巡回」→「フォルダーを追加」で `Sample\営業部` を登録します。営業部の行を選び、「巡回開始」→ 本文の保存を有効にして「巡回を開始」を押します。
3. 巡回が終わったら「検索」で営業部を選び、検索対象を「シート名」にして **支店** を検索します。`営業月報.xlsx` の「東京支店」と「大阪支店」が同じ行に表示されます。

### 共有フォルダーで使う前に

> **索引には元ファイルごとの閲覧制限が引き継がれません。** 索引を読める人は、パス、保存された本文、非表示シートの情報も読めます。利用者全員が閲覧できる資料だけを同じ索引にまとめてください。

索引は対象フォルダー内に保存されます。書き込み権限のある担当者が作成・更新すると、ほかの利用者はそのフォルダーを登録して検索できます。元ファイルの変更・削除後も古い情報が索引に残ることがあるため、再巡回して「注意」を確認してください。

### 更新とお問い合わせ

「アプリ更新」→「今すぐ確認」で [公式の更新情報](https://benriapp.com/updates/v1/file-search.txt) を取得します。文書や索引は送信しません。起動時の確認は初期設定でオフです。更新は手動です。

[公式配布ページ](https://benriapp.com/#file-search) から新版の ZIP を保存し、検索と巡回が終わってから本体を閉じます。現在の本体と同じ場所の `BenriUpdate.exe` で ZIP を選びます。更新ツールは公式サイトの SHA-256 とオンラインで照合し、一致した場合に本体を差し替えます。

導入と削除は同梱の `START-HERE.txt`、詳しい操作と旧版への戻し方は `README.txt` をご覧ください。

- 作者・問い合わせ先　BenriApp · [benriapp.com@gmail.com](mailto:benriapp.com@gmail.com)
- 製品の版、Windows の版、現象をお知らせください。パスワード、社内のファイル名、文書、索引は送らないでください。
- 公式配布ページのリンクは自由にご紹介いただけます。ZIP、実行ファイル、同梱物の再配布には BenriApp の事前許可が必要です。詳しくは同梱の `LICENSE.txt` をご覧ください。

## English

Find a workbook by its Excel sheet names or saved cell values, or search the contents of Word documents and text files. Search multiple local and shared folders together and narrow the results by extension, creation date or modification date. Microsoft Office is optional.

**Free for individuals and organizations.** This repository provides the Windows ZIP and documentation. The source code is private.

### Try the sample

1. Download `FileSearch-v0.13.3.zip` above. Extract all files into a dedicated writable folder. Run `FileSearch.exe` and select **English** at the top right.
2. Under **Folders & schedules**, select **Add folders** and choose `Sample\営業部`. Select its row, click **Scan**, leave content indexing on and click **Start scan**.
3. When the scan finishes, select the same folder on the **Search** tab. Choose **Sheet name** and paste **支店** into the search box. The result for `営業月報.xlsx` lists both matching sheets, 東京支店 and 大阪支店.

### Before indexing a shared folder

> **The index does not inherit permissions from individual files.** Anyone who can read it can see paths, indexed text and information from hidden worksheets. Only group documents that everyone with access to the index may read.

The app stores the index inside the selected folder. Assign one person with write access to create and refresh it. Others can add that folder to search the existing index. Old information may remain after files change or are deleted. Rescan and check **Notes** for errors.

### Updates and support

Select **App updates** → **Check now** to retrieve [release information](https://benriapp.com/updates/v1/file-search.txt). This check sends no documents or indexes. Startup checks are off by default. Install updates manually.

Download the new ZIP from the [official download page](https://benriapp.com/en/#file-search). Wait for searches and scans to finish, then close the app. Open `BenriUpdate.exe` beside your current copy and select the ZIP. The updater verifies its SHA-256 online against the official website before replacing the application.

The second half of the bundled `README.txt` includes instructions in English, including how to restore an earlier version.

- Author and support · BenriApp · [benriapp.com@gmail.com](mailto:benriapp.com@gmail.com)
- Include the app version, Windows version and what happened. Please omit passwords, internal file names, documents and indexes.
- You may freely share the official download page link. Redistribution of the ZIP, executables or bundled files requires prior permission from BenriApp. See the included `LICENSE.txt`.

© 2026 BenriApp
