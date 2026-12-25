# Yunatype Privacy / プライバシー

English first, 日本語は下にあります。

---

## English

A plain account of what Yunatype reads on your computer and what it sends out.

### What is never sent

- Your font files, file names, file locations, and personal information are never sent anywhere.
- Settings and data are stored only on your own computer (on Windows in `%LOCALAPPDATA%\Yunatype`, on macOS in `~/Library/Application Support/Yunatype`).

### Usage statistics (optional)

- On first launch, Yunatype asks whether it may send anonymous counts of which features are used.
- In the EU, the UK, Switzerland, South Korea, Brazil, and similar regions, nothing is sent until you agree (opt-in). Elsewhere it is sent unless you turn it off, and you can turn it off at any time.
- You can see what is sent under "View what is sent" in Preferences. You can also reset your device ID and delete the data on the server from within the app.
- Never sent: personal information, the names of your own fonts, and file locations. For Google Fonts, only names from the public catalog.

### When Yunatype connects to the internet

Only in these three cases.

1. Checking for updates (you can turn this off in Preferences)
2. When you turn on Google Fonts
3. When you agree to usage statistics

When checking for updates, your IP address reaches GitHub. When sending usage statistics, it reaches the statistics server (it is not stored there).

Google Fonts connects to Google and GitHub servers to fetch the catalog and to show and download previews. The number of requests is kept down by spacing them out and limiting simultaneous connections. To show a preview, it sends Google the characters used in the preview and the name of the Google Fonts font. Information about your own fonts is not sent.

### Communication with connected apps

- Communication between Yunatype and the Adobe extension, the Figma plugin, and Affinity takes place only on your own computer.
- The Figma plugin talks only to the Yunatype app on the same computer (`http://localhost:59123`). It sends only the name of the open file, the names of the fonts it uses, and the result of each drop (font names and timing). It never sends your designs, text content, or images.

### Operator and contact

- Yunatype is operated by yunatype.
- Contact us at support@yunatype.com or through [GitHub Issues](https://github.com/yunatype/yunatype/issues).

---

## 日本語

Yunatype が PC 内で読み取る情報と外部との通信について

### 外部へ送信しないもの

- フォントファイル本体、ファイル名、保存場所のパス、個人情報を外部へ送信することは一切ありません。
- すべての設定とライブラリデータは、お使いの PC 内にのみ保存されます（Windows は `%LOCALAPPDATA%\Yunatype`、macOS は `~/Library/Application Support/Yunatype`）。

### 利用統計の送信（任意）

- どの機能がよく使われているかを把握して改善に役立てるため、初回起動時に匿名の利用統計を送信してよいか確認します。
- EU・英国・スイス・韓国・ブラジルなどの地域では、明示的に同意するまで送信されません（オプトイン）。それ以外の地域では、オフにしない限り送信されます。環境設定からいつでもオフにできます。
- 送信される具体的な内容は、環境設定の「送信内容を見る」からいつでも確認できます。端末 ID のリセットや、サーバー上のデータ削除もアプリ内から実行できます。
- 個人情報、手持ちのフォント名、フォルダパスは一切送信されません（Google Fonts については公開カタログ上のフォント名のみ対象となります）。

### インターネットに接続するケース

外部通信を行うのは、以下の 3 つの場合のみです。

1. アップデートの確認（環境設定でオフにできます）
2. Google Fonts 機能を有効にしてカタログやフォントを取得するとき
3. 匿名の利用統計の送信に同意しているとき

アップデートの確認では GitHub に、利用統計の送信ではサーバーに、お使いの IP アドレスが伝わります（統計のサーバーには保存しません）。

Google Fonts は、カタログの取得と見本の表示・ダウンロードのために、Google と GitHub のサーバーに接続します。アクセスの数は、間隔と同時接続数を絞って抑えています。見本を表示するときは、見本に使う文字と Google Fonts のフォント名を Google に送ります。手持ちのフォントの情報は送りません。

### 連携ソフトとの通信

- Adobe のエクステンション、Figma プラグイン、Affinity と Yunatype の通信は、すべてお使いの PC の中だけで行います。
- Figma プラグインが通信する相手は、同じ PC で動いている Yunatype（`http://localhost:59123`）だけです。送るのは、開いている書類の名前、使っているフォントの名前、ドロップの結果（フォント名とかかった時間）だけです。デザイン、文字の中身、画像は送りません。

### 運営者と連絡先

- Yunatype は yunatype が運営しています。
- お問い合わせは、support@yunatype.com または [GitHub Issues](https://github.com/yunatype/yunatype/issues) で受け付けています。
