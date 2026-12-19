# BooTube

**English** | [日本語](README.ja.md)

BooTube is a Windows app that saves videos obtained from YouTube to your PC and serves them to your home LAN over HTTP / HTTPS.
It covers downloading videos, playing them in a built-in player, organizing them by category and rating, editing chapters, and streaming them to player apps on the LAN, all in one app.

BooTube uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [ffmpeg](https://ffmpeg.org/) to download and convert videos. Many thanks to the developers of these excellent tools.

![image](https://user-images.githubusercontent.com/11642381/161997295-9f653e7e-c4e3-43da-9f23-b9121914a8e5.png)

> [!NOTE]
> BooTube is an experimental implementation. There is no installer, so build it from source to use it.

> [!WARNING]
> The server has no authentication. Use it only on a trusted home LAN, and do not expose its ports to the internet.
> When downloading and using videos, follow YouTube's Terms of Service and copyright law.

## Features

- **Downloading** — Register a YouTube URL and BooTube downloads it as an MP4 video with yt-dlp. Shorts and playlist URLs are also supported.
- **Audio extraction** — You can extract an MP3 from a downloaded video, or download the audio only.
- **Built-in player** — Play downloaded videos in the embedded player or in a separate player window.
- **Organizing and filtering** — Attach a category, mark (Star / Flag / Heart), rating (5 levels), and description, then sort, filter, and search by text.
- **Chapters** — Register chapters manually, or automatically by detecting silent sections. Chapters marked to be skipped are skipped during playback.
- **Trimming** — Set the start and end positions of playback.
- **Exporting** — Write out a video with trimming and chapter skips applied. You can also split it by chapter or export the audio only.
- **Streaming to the LAN** — A built-in HTTP / HTTPS server streams video and audio to player apps on the LAN. It supports Range requests, so clients can seek.
- **Server advertising over mDNS** — BooTube advertises itself on the LAN as a `_booapi._tcp` service, so compatible clients can find the server without typing an IP address.
- **Pairing by QR code** — BooTube shows a QR code containing the host, port, and certificate fingerprint. Scan it with a client to register the server.
- **Sync between BooTube instances** — Sync the database and video files from another BooTube on the LAN.

## Clients

The BooTube server streams videos over the BooTube protocol (a REST API). The following player apps can use it.

| App | Platform | Description |
|---|---|---|
| [BooDroid](https://github.com/toyota-m2k/boodroid) | Android | Player app for Android |
| [ButlerDeck](https://github.com/toyota-m2k/boo-win) | Windows | Player app for Windows |
| [BooTauri2](https://github.com/toyota-m2k/boo-tauri2) | Mac / iOS | Cross-platform player |

[DukeBox](https://github.com/toyota-m2k/boo-dukebox) is another server app based on the same protocol. It serves the media files (videos, music, and photos) in folders on your PC, and comes with an installer.

## Requirements

- Windows 10 / 11
- .NET Framework 4.8
- [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (used by the built-in browser)
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) (`yt-dlp.exe`)
- [ffmpeg](https://ffmpeg.org/) (`ffmpeg.exe`)

## Setup

1. Get `yt-dlp.exe` and `ffmpeg.exe` and put them in any folder.
2. Clone this repository.

   ```powershell
   git clone https://github.com/toyota-m2k/ytplayer.git
   ```

3. Open `ytplayer.sln` in Visual Studio 2022 or later, restore the NuGet packages, and build (the x64 configuration is recommended). To build from the command line:

   ```powershell
   nuget restore ytplayer.sln
   msbuild ytplayer.sln /p:Configuration=Release /p:Platform=x64
   ```

4. Run `ytplayer\bin\x64\Release\BooTube.exe`.

## Settings

The Settings dialog opens on first launch. To change the settings later, open it with the settings button on the toolbar.

### Basic settings

| Item | Description |
|---|---|
| Data File | Path of the database file. If omitted, `default.ytpdb` is used. |
| yt-dlp.exe in | The folder containing `yt-dlp.exe`. Leave it blank if it is on your PATH. |
| ffmpeg.exe in | The folder containing `ffmpeg.exe`. Leave it blank if it is on your PATH. |
| Video output to | Where video files are saved. If omitted, the user's Videos folder is used. |
| Audio output to | Where audio files are saved. If omitted, the user's Music folder is used. |
| Work directory | Where temporary files are created. If omitted, the system temporary folder is used. |
| Cookie File | A cookie file passed to yt-dlp with `--cookies`. Specify it to get videos that require login. |
| Accept PlayList | Accept playlist URLs (`list=xxxxx`) and expand the videos in the list. When off, only the single video the URL points to is registered. |

The **Update yt-dlp** button updates yt-dlp to the latest version.

### Server settings

| Item | Description | Default |
|---|---|---|
| HTTP / Port | Serve over HTTP, and its port number | Off / 3500 |
| HTTPS / Port | Serve over HTTPS, and its port number | Off / 3501 |
| Server Name | The server name shown to clients (the mDNS service name) | BooTube |
| mDNS Enable Advertizing | Advertise the server on the LAN over mDNS | On |
| PFX file / Password | The certificate (PFX) used for HTTPS, and its password | - |
| Web page root | A folder of static files served under `/web/` (optional) | - |

HTTP and HTTPS can be enabled at the same time. The server starts when either one is enabled.

If you do not have a certificate for HTTPS, you can create a self-signed one from **Generate…**.

If Windows Firewall asks for confirmation when the server starts for the first time, allow communication on private networks.

### Where settings are stored

Settings are saved to `settings.xml` in the folder the app was started from. The PFX password is stored encrypted with DPAPI (current user).

## Usage

### Registering URLs

Register a YouTube URL in one of the following ways.

- Drag and drop a link from a web browser onto the main window
- Turn on **Clipboard Watching** and copy a URL to the clipboard
- Open the video page in the built-in browser (**Open Browser**)
- Send a URL from a client app (the `/register` API)
- Send it from [Barium](https://github.com/toyota-m2k/ytbrowser) (a separate browser app)
- Load a list of URLs with **Import URL List** in the **Export & Import** menu

If **Auto Download** is on, the download starts as soon as the URL is registered. If it is off, select items in the list and download them.

### Playing and organizing

- Play an item in the list to open the player. With **Auto Play On Downloaded** on, a video is played automatically when its download completes.
- **Show Rating & Category Panel** shows the panel for setting the category and rating.
- Filter the list with the rating buttons on the toolbar, the category, and **Filter Text**. Click a column header to sort.
- The context menu offers the following operations.

  | Menu | Description |
  |---|---|
  | Open in Web Browser | Open the original page in [Barium](https://github.com/toyota-m2k/ytbrowser) (requires Barium to be installed) |
  | Play in Web Browser | Play the video in the default web browser through the built-in server |
  | Delete & Block | Delete the item and block the URL so it is not registered again |
  | Reset & Download | Download the item again |
  | Extract Audio | Extract the audio (MP3) |
  | Description / Edit Name | Edit the description / name |
  | Copy Video Path | Copy the path of the video file |

### Chapters and trimming

In the player's control panel, you can add, delete, and skip chapters, and set the trimming positions (start and end).
**Auto Chapter** detects silent sections and registers chapters automatically. You can specify the threshold and the length used to judge silence.

### Exporting and importing

The **Export & Import** menu offers the following operations.

| Menu | Description |
|---|---|
| Export URL List / Import URL List | Write out / load the list of registered URLs |
| Export Video Files / Export Audio Files | Write out the video / audio files of the selected items |
| Import Video Files | Import the video files in a chosen folder by moving them to the video output folder |
| Move Files | Move the video / audio files to another folder |
| Sync | Sync with another BooTube on the LAN. The peer is discovered over mDNS, or you can specify its host name |
| Rapair | Re-link the files in the video output folder to the database |
| Pairing QR Code | Show the QR code for registering a client |

## API overview

This is the REST API the server provides. Responses are JSON.

| Method | Path | Description |
|---|---|---|
| GET | `/nop` | Connectivity check |
| GET | `/capability` | Server capability information |
| GET | `/categories` | List of categories |
| GET | `/marks` | List of marks |
| GET | `/ratings` | List of ratings |
| GET | `/list` | List of media |
| GET | `/check?date=<ms>` | Check for updates after the given time |
| GET | `/video?id=<id>` `/audio?id=<id>` `/item?id=<id>` | Get the media itself (supports Range) |
| GET / PUT | `/chapter` | Get / update chapters |
| GET / PUT | `/reputation` | Get / update the category, rating, and mark |
| PUT | `/props` | Update the name, description, and other properties |
| GET / PUT | `/current` | Get / set the item playing in BooTube |
| GET | `/seq?item=<current\|next\|prev>` | Get the item before or after the one that is playing |
| GET | `/register?url=<url>` | Register a URL (request a download) |
| GET | `/sync` `/sync.chapter` | Get the data used for sync between BooTube instances |
| GET | `/web/<path>` | Get a static file under `Web page root` |

`/list` accepts the following query parameters for filtering.

| Parameter | Description |
|---|---|
| `c` | Category name |
| `r` | Minimum rating |
| `m` | Marks (multiple values separated by `.`) |
| `f` | Types (a combination of `v`: video / `a`: audio) |
| `t` | Search text |

How server discovery over mDNS works is described in [docs/mdns.md](docs/mdns.md) (in Japanese).

## Project structure

```plaintext
ytplayer/               The app (WPF / .NET Framework 4.8) → BooTube.exe
├─ browser/             Built-in browser (WebView2)
├─ data/                Database (SQLite), data model, and sync
├─ dialog/              Settings and other dialogs
├─ download/            Download management (invokes yt-dlp / ffmpeg)
├─ export/              Export processing
├─ player/              Player and chapter editing
├─ server/              HTTP / HTTPS server and mDNS
└─ wav/                 Silence detection (auto chapter)
ytplayerTests/          Unit tests (MSTest)
docs/                   Documentation
```

### Main libraries

- [ReactiveProperty](https://github.com/runceel/ReactiveProperty)
- [System.Data.SQLite](https://system.data.sqlite.org/)
- [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)
- [QRCoder](https://github.com/Shane32/QRCoder)
- [log4net](https://logging.apache.org/log4net/)
- Windows API Code Pack

## License

BooTube is released under the [GNU General Public License v3.0](LICENSE).
