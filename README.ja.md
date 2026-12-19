# BooTube

[English](README.md) | **日本語**

BooTube は、YouTube から取得した動画を PC に保存し、HTTP / HTTPS で宅内 LAN に配信する Windows 用アプリです。
動画のダウンロード、内蔵プレーヤーでの再生、カテゴリーやレーティングによる整理、チャプター編集、そして LAN 上のプレーヤーアプリへの配信までを 1 つのアプリで行います。

動画のダウンロードと変換には [yt-dlp](https://github.com/yt-dlp/yt-dlp) と [ffmpeg](https://ffmpeg.org/) を利用しています。これらの優れたツールの開発者の皆さんに感謝します。

![image](https://user-images.githubusercontent.com/11642381/161997295-9f653e7e-c4e3-43da-9f23-b9121914a8e5.png)

> [!NOTE]
> BooTube は実験目的の実装です。インストーラーは用意していないので、ソースからビルドして使用します。

> [!WARNING]
> サーバー機能には認証がありません。信頼できる宅内 LAN でのみ使用し、ポートをインターネットに公開しないでください。
> また、動画のダウンロードと利用にあたっては、YouTube の利用規約と著作権法を守ってください。

## 主な機能

- **ダウンロード** — YouTube の URL を登録すると、yt-dlp で MP4 動画としてダウンロードします。ショート動画やプレイリストの URL にも対応します。
- **音声の抽出** — ダウンロード済みの動画から MP3 を抽出するか、音声だけをダウンロードし直すことができます。
- **内蔵プレーヤー** — ダウンロードした動画を、内蔵プレーヤーまたは別ウィンドウのプレーヤーで再生します。
- **整理と絞り込み** — カテゴリー、マーク（Star / Flag / Heart）、レーティング（5 段階）、説明を付けて、並べ替えやフィルター、テキスト検索ができます。
- **チャプター** — チャプターを手動で登録できるほか、無音区間を検出して自動で登録できます。スキップ指定したチャプターは再生時に飛ばします。
- **トリミング** — 再生の開始位置と終了位置を指定できます。
- **エクスポート** — トリミングやチャプターのスキップを反映した動画を書き出します。チャプターごとの分割や、音声のみの書き出しもできます。
- **LAN への配信** — HTTP / HTTPS サーバーを内蔵し、LAN 上のプレーヤーアプリに動画と音声を配信します。Range リクエストに対応しているので、シーク再生が可能です。
- **mDNS によるサーバー広告** — `_booapi._tcp` サービスとして LAN に広告するので、対応クライアントは IP アドレスを入力せずにサーバーを見つけられます。
- **QR コードによるペアリング** — ホスト・ポート・証明書フィンガープリントを含む QR コードを表示し、クライアントに読み取らせてサーバーを登録できます。
- **BooTube 間の同期** — LAN 上の別の BooTube から、データベースと動画ファイルを同期できます。

## クライアント

BooTube のサーバーは BooTube プロトコル（REST API）で動画を配信します。次のプレーヤーアプリから利用できます。

| アプリ | プラットフォーム | 説明 |
|---|---|---|
| [BooDroid](https://github.com/toyota-m2k/boodroid) | Android | Android 版プレーヤーアプリ |
| [ButlerDeck](https://github.com/toyota-m2k/boo-win) | Windows | Windows 版プレーヤーアプリ |
| [BooTauri2](https://github.com/toyota-m2k/boo-tauri2) | Mac / iOS | クロスプラットフォーム版プレーヤー |

同じプロトコルに基づくサーバーアプリに [DukeBox](https://github.com/toyota-m2k/boo-dukebox/blob/main/README.ja.md) があります。こちらは PC 上のフォルダーにあるメディアファイル（動画・音楽・写真）を配信するサーバーで、インストーラーも用意しています。

## 動作環境

- Windows 10 / 11
- .NET Framework 4.8
- [WebView2 ランタイム](https://developer.microsoft.com/microsoft-edge/webview2/)（内蔵ブラウザーで使用）
- [yt-dlp](https://github.com/yt-dlp/yt-dlp)（`yt-dlp.exe`）
- [ffmpeg](https://ffmpeg.org/)（`ffmpeg.exe`）

## セットアップ

1. `yt-dlp.exe` と `ffmpeg.exe` を入手し、任意のフォルダーに置きます。
2. このリポジトリをクローンします。

   ```powershell
   git clone https://github.com/toyota-m2k/ytplayer.git
   ```

3. `ytplayer.sln` を Visual Studio 2022 以降で開き、NuGet パッケージを復元してビルドします（構成は x64 を推奨）。コマンドラインでビルドする場合は次のとおりです。

   ```powershell
   nuget restore ytplayer.sln
   msbuild ytplayer.sln /p:Configuration=Release /p:Platform=x64
   ```

4. `ytplayer\bin\x64\Release\BooTube.exe` を実行します。

## 設定

初回起動時に Settings ダイアログが開きます。あとから変更する場合は、ツールバーの設定ボタンで開きます。

### 基本設定

| 項目 | 説明 |
|---|---|
| Data File | データベースファイルのパス。省略すると `default.ytpdb` を使用します。 |
| yt-dlp.exe in | `yt-dlp.exe` を置いたフォルダー。PATH が通っていれば空欄で構いません。 |
| ffmpeg.exe in | `ffmpeg.exe` を置いたフォルダー。PATH が通っていれば空欄で構いません。 |
| Video output to | 動画ファイルの保存先。省略するとユーザーの「ビデオ」フォルダーを使用します。 |
| Audio output to | 音声ファイルの保存先。省略するとユーザーの「ミュージック」フォルダーを使用します。 |
| Work directory | 一時ファイルの作成先。省略するとシステムの一時フォルダーを使用します。 |
| Cookie File | yt-dlp に `--cookies` で渡す Cookie ファイル。ログインが必要な動画を取得する場合に指定します。 |
| Accept PlayList | プレイリストの URL（`list=xxxxx`）を受け付けて、リスト内の動画を展開します。オフの場合は、URL が指す動画 1 本だけを登録します。 |

**Update yt-dlp** ボタンで、yt-dlp を最新版に更新できます。

### サーバー設定

| 項目 | 説明 | 既定値 |
|---|---|---|
| HTTP / Port | HTTP での配信とポート番号 | オフ / 3500 |
| HTTPS / Port | HTTPS での配信とポート番号 | オフ / 3501 |
| Server Name | クライアントに表示されるサーバー名（mDNS のサービス名） | BooTube |
| mDNS Enable Advertizing | mDNS でサーバーを LAN に広告する | オン |
| PFX file / Password | HTTPS で使用する証明書（PFX）とそのパスワード | - |
| Web page root | `/web/` 以下で配信する静的ファイルのフォルダー（任意） | - |

HTTP と HTTPS は同時に有効化できます。どちらかを有効にすると、サーバーが起動します。

HTTPS 用の証明書がなければ、**Generate…** から自己署名証明書を作成できます。

初回のサーバー起動時に Windows ファイアウォールの確認が表示された場合は、プライベートネットワークでの通信を許可してください。

### 設定の保存場所

設定は、アプリを起動したフォルダーの `settings.xml` に保存されます。PFX のパスワードは DPAPI（現在のユーザー）で暗号化して保存します。

## 使い方

### URL を登録する

YouTube の URL は、次のいずれかの方法で登録します。

- Web ブラウザーから、リンクをメインウィンドウにドラッグ＆ドロップする
- **Clipboard Watching** をオンにして、URL をクリップボードにコピーする
- 内蔵ブラウザー（**Open Browser**）で動画のページを開く
- クライアントアプリから URL を送信する（`/register` API）
- [Barium](https://github.com/toyota-m2k/ytbrowser)（別アプリのブラウザー）から送信する
- **Export & Import** メニューの **Import URL List** で、URL の一覧を読み込む

**Auto Download** がオンであれば、登録と同時にダウンロードを開始します。オフの場合は、一覧で選択してダウンロードします。

### 再生・整理する

- 一覧の項目を再生すると、プレーヤーが開きます。**Auto Play On Downloaded** をオンにすると、ダウンロードが完了した動画を自動で再生します。
- **Show Rating & Category Panel** で、カテゴリーとレーティングの設定パネルを表示します。
- ツールバーのレーティングボタン、カテゴリー、**Filter Text** で一覧を絞り込めます。列ヘッダーをクリックすると並べ替えます。
- 右クリックメニューから、次の操作ができます。

  | メニュー | 内容 |
  |---|---|
  | Open in Web Browser | 元のページを [Barium](https://github.com/toyota-m2k/ytbrowser) で開く（Barium のインストールが必要） |
  | Play in Web Browser | 内蔵サーバー経由で、既定の Web ブラウザーで再生する |
  | Delete & Block | 削除し、同じ URL が再登録されないようにブロックする |
  | Reset & Download | ダウンロードをやり直す |
  | Extract Audio | 音声（MP3）を抽出する |
  | Description / Edit Name | 説明・名前を編集する |
  | Copy Video Path | 動画ファイルのパスをコピーする |

### チャプターとトリミング

プレーヤーのコントロールパネルで、チャプターの追加・削除・スキップ指定と、トリミング位置（開始・終了）の設定ができます。
**Auto Chapter** は、無音区間を検出してチャプターを自動で登録します。無音と判定するしきい値と長さを指定できます。

### エクスポートとインポート

**Export & Import** メニューから、次の操作ができます。

| メニュー | 内容 |
|---|---|
| Export URL List / Import URL List | 登録した URL の一覧を書き出す / 読み込む |
| Export Video Files / Export Audio Files | 選択した項目の動画・音声ファイルを書き出す |
| Import Video Files | 指定したフォルダーの動画ファイルを、動画の保存先に移動して取り込む |
| Move Files | 動画・音声ファイルを別のフォルダーに移動する |
| Sync | LAN 上の別の BooTube と同期する。相手は mDNS で検出するか、ホスト名を指定します |
| Rapair | 動画の保存先にあるファイルをデータベースに関連付け直す |
| Pairing QR Code | クライアント登録用の QR コードを表示する |

## API の概要

サーバーが提供する REST API です。レスポンスは JSON です。

| メソッド | パス | 説明 |
|---|---|---|
| GET | `/nop` | 疎通確認 |
| GET | `/capability` | サーバーの機能情報 |
| GET | `/categories` | カテゴリー一覧 |
| GET | `/marks` | マーク一覧 |
| GET | `/ratings` | レーティング一覧 |
| GET | `/list` | メディア一覧 |
| GET | `/check?date=<ms>` | 指定日時以降の更新の確認 |
| GET | `/video?id=<id>` `/audio?id=<id>` `/item?id=<id>` | メディア本体の取得（Range 対応） |
| GET / PUT | `/chapter` | チャプターの取得・更新 |
| GET / PUT | `/reputation` | カテゴリー・レーティング・マークの取得・更新 |
| PUT | `/props` | 名前・説明などの更新 |
| GET / PUT | `/current` | BooTube で再生中のアイテムの取得・設定 |
| GET | `/seq?item=<current\|next\|prev>` | 再生中のアイテムを基準にした前後のアイテムの取得 |
| GET | `/register?url=<url>` | URL の登録（ダウンロードの要求） |
| GET | `/sync` `/sync.chapter` | BooTube 間の同期用データの取得 |
| GET | `/web/<path>` | `Web page root` 以下の静的ファイルの取得 |

`/list` は次のクエリパラメーターで絞り込めます。

| パラメーター | 説明 |
|---|---|
| `c` | カテゴリー名 |
| `r` | レーティングの下限 |
| `m` | マーク（`.` 区切りで複数指定） |
| `f` | 種類（`v`: 動画 / `a`: 音声 の組み合わせ） |
| `t` | 検索文字列 |

mDNS によるサーバー検出の仕組みは [docs/mdns.md](docs/mdns.md) で説明しています。

## プロジェクト構成

```plaintext
ytplayer/               アプリ本体 (WPF / .NET Framework 4.8) → BooTube.exe
├─ browser/             内蔵ブラウザー (WebView2)
├─ data/                データベース (SQLite) とデータモデル、同期
├─ dialog/              設定などのダイアログ
├─ download/            ダウンロード管理 (yt-dlp / ffmpeg の呼び出し)
├─ export/              エクスポート処理
├─ player/              プレーヤー、チャプター編集
├─ server/              HTTP / HTTPS サーバー、mDNS
└─ wav/                 無音検出 (自動チャプター)
ytplayerTests/          単体テスト (MSTest)
docs/                   ドキュメント
```

### 使用している主なライブラリ

- [ReactiveProperty](https://github.com/runceel/ReactiveProperty)
- [System.Data.SQLite](https://system.data.sqlite.org/)
- [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)
- [QRCoder](https://github.com/Shane32/QRCoder)
- [log4net](https://logging.apache.org/log4net/)
- Windows API Code Pack

## ライセンス

BooTube は [GNU General Public License v3.0](LICENSE) のもとで公開しています。
