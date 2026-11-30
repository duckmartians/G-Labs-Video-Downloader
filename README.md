<h1 align="center">G-Labs Video Downloader</h1>

<p align="center"><b>A free desktop app to download videos, MP3 audio, photo posts, thumbnails and subtitles from YouTube, TikTok, Facebook, Instagram, X and 1,800+ other sites - nothing else to install.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/G-Labs-Video-Downloader/releases/latest/download/G-Labs-Video-Downloader-setup.exe"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white"></a>&nbsp;
  <a href="https://github.com/duckmartians/G-Labs-Video-Downloader/releases/latest/download/G-Labs-Video-Downloader-mac-arm64.dmg"><img alt="Download for macOS (Apple Silicon)" src="https://img.shields.io/badge/Download-macOS%20Apple%20Silicon-000000?style=for-the-badge&logo=apple&logoColor=white"></a>&nbsp;
  <a href="https://github.com/duckmartians/G-Labs-Video-Downloader/releases/latest/download/G-Labs-Video-Downloader-mac-intel.dmg"><img alt="Download for macOS (Intel)" src="https://img.shields.io/badge/Download-macOS%20Intel-555555?style=for-the-badge&logo=apple&logoColor=white"></a>
</p>

---

## Install

### Step 1 - Pick the right build for your machine

Download the latest build from **[Releases](https://github.com/duckmartians/G-Labs-Video-Downloader/releases/latest)**, then choose the file that matches your machine:

| Your machine | Download | Notes |
|---|---|---|
| 🪟 **Windows 64-bit (x64)** | [`G-Labs-Video-Downloader-setup.exe`](https://github.com/duckmartians/G-Labs-Video-Downloader/releases/latest/download/G-Labs-Video-Downloader-setup.exe) | Installer |
| 🍎 **Mac with Apple chip (M1/M2/M3/M4)** | [`G-Labs-Video-Downloader-mac-arm64.dmg`](https://github.com/duckmartians/G-Labs-Video-Downloader/releases/latest/download/G-Labs-Video-Downloader-mac-arm64.dmg) | Macs from about late 2020 onward |
| 🍎 **Mac with Intel chip** | [`G-Labs-Video-Downloader-mac-intel.dmg`](https://github.com/duckmartians/G-Labs-Video-Downloader/releases/latest/download/G-Labs-Video-Downloader-mac-intel.dmg) | Older Macs (before 2020), from version 1.0.2 |

**Not sure which chip your Mac has?** Click the  menu at the top left → **About This Mac**:
- A **Chip** line saying "Apple M1 / M2 / M3…" → get the **arm64** build.
- A **Processor** line saying "Intel…" → get the **intel** build.

> The **Intel** build still runs on an Apple-chip Mac, just slower; the **arm64** build **won't open** on an Intel Mac. Pick the right one.

### Step 2 - Install

<details open>
<summary><b>🪟 On Windows</b></summary>

1. Open the downloaded **`G-Labs-Video-Downloader-setup.exe`**.
2. The installer is digitally signed by **DUCKMARTIANS**. If **"Windows protected your PC"** (SmartScreen) still appears for a brand-new version, check that the publisher shows DUCKMARTIANS, then click **More info** → **Run anyway**.
3. Follow the installer (you can change the install folder), then finish.
4. Launch it from the **Start Menu** or the **Desktop** shortcut.

</details>

<details open>
<summary><b>🍎 On macOS</b></summary>

1. Open the downloaded **`.dmg`**, then **drag G-Labs Video Downloader into the Applications folder**.
2. Go to **Applications**, **right-click** (or Control-click) **G-Labs Video Downloader** → **Open** → click **Open** again in the dialog. *(The app isn't signed by Apple, so you must open it this way the **first time**; afterwards it opens normally.)*
3. If macOS says the app is **"damaged / can't be opened"**, or there's no Open button, open **Terminal** and paste:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/G-Labs Video Downloader.app"
   ```
   Then open the app again.

</details>

### Step 3 - Free, no account

The app is **free**: no account, no license key, no locked features. The download engine (yt-dlp) and FFmpeg are bundled - no Python, yt-dlp or FFmpeg to install.

The app **checks GitHub Releases for a new version** on launch (the version badge in the title bar). Click **Update now**: on Windows it downloads and runs the new installer, then restarts; on macOS it closes the app and opens the new `.dmg` - drag the app into Applications to replace the old one.

---

## First run

1. **Paste one or more links** into **Download link** - a single video, a playlist, a whole channel or YouTube Shorts; one link per line.
2. **Pick formats** under **Format & quality** - MP4, MP3, images, thumbnail, subtitles, in any combination.
3. **Add to the queue.** For a playlist or channel, use **Preview & select** to tick exactly the videos you want.
4. **Press Start.** Files land in `Documents/G-Labs Video Downloader` by default (change it under **Settings → Download folder**).

---

## Features

![G-Labs Video Downloader](docs/screenshots/en/01-main.png)

- **Paste anything** - single videos, playlists, whole channels, YouTube Shorts; one link per line for bulk adds. A **?** button opens a guide to every supported platform and link shape.
- **Formats, multi-select** - any combination in one pass: MP4 (best / 1080p / 720p / 480p, applied as a **height cap**) · MP3 (320 / 256 / 192 / 128 kbps) · **Images** (every picture of a photo post: TikTok slideshows, X picture tweets, Instagram photos and carousels, Facebook photos and albums) · JPG thumbnail · SRT subtitles · **extras only** (thumbnail/subtitles without the video).
- **Add first, download when ready** - links go into a table; **Start / Pause / Stop** are separate actions.
- **Parallel queue** - 1-10 concurrent downloads (3 by default) with per-item progress, speed and ETA; **status filters** (in progress / finished / errors / canceled) and row selection to run just the ticked rows.
- **Playlist / channel preview** - fetch the item list first and tick what you want (Videos/Shorts tabs for YouTube channels); the list streams in live.
- **Smart dedup** - a persistent history skips videos you already have (per format); one click re-downloads anyway.
- **Retry** - per item, or retry every failed download (plus the engine's own retry with backoff).
- **Export CSV / direct links** - export the queue and errors (Excel-friendly UTF-8 BOM), or resolve direct media URLs without downloading; an activity log with copy/export buttons.
- **Cookies, saved per platform** - Netscape `cookies.txt`, extension JSON, or a raw `a=1; b=2` header string, for age-restricted / login-only videos and **private playlists**.
- **Proxy pool** - any proxy format, saved list, round-robin rotation, re-check and one-click removal of dead proxies.
- **Self-updating engine** - the download engine checks for a new version every 24 h (plus a manual **Update engine** button) so site changes don't break you.
- **6 languages** - English, Tiếng Việt, 简体中文, Español, العربية (RTL), Русский.

---

## Sections

### ⬇️ Download link, formats &amp; queue

![Main window](docs/screenshots/en/01-main.png)

The left column holds **Download link**, **Format & quality**, **Settings** (parallel downloads, download folder), **Cookies** and **Proxy**; the right column is the **Download queue** with Start / Pause / Stop, status filters, **Retry failed**, **Export CSV**, the direct-link resolver and the engine version with its **Update engine** button. A high parallel-download value risks YouTube rate limits (HTTP 429) - 3 is the safe default.

### 🖼️ Photos from photo posts

![Photos from photo posts](docs/screenshots/en/02-images.png)

Tick **Images** under **Format & quality** to save every picture of a post: TikTok slideshows (short `vt.tiktok.com` links too), X picture tweets at original size, Instagram photos and carousels, Facebook photos and albums. Each picture is its own numbered file (`…_01.jpg`, `…_02.jpg`), downloaded through your proxies like a video. Tick both **Video** and **Images** for a channel or a mixed list: photo posts give pictures, videos give videos, and the row that does not fit the post says **Skipped** instead of failing.

### 📋 Playlist / channel preview

![Playlist / channel preview](docs/screenshots/en/03-preview.png)

**Preview & select** fetches the playlist or channel item list first; it streams in live so you can start before it finishes. Tick the videos you want (or drag to select quickly); YouTube channels let you choose the Videos or Shorts tab. If a pasted video link sits inside a playlist, the app asks whether to download just that video or preview the whole playlist.

### ❓ Supported-links guide

![Supported-links guide](docs/screenshots/en/04-help.png)

The **?** button opens a detailed guide to every supported platform and the link shapes each one accepts.

### 🍪 Cookies

![Cookies](docs/screenshots/en/05-cookies.png)

For age-restricted / login-required videos and private playlists. Paste or import cookies in ANY format - Netscape `cookies.txt`, browser-extension JSON export, or a raw `a=1; b=2` header string (a raw string needs a specific platform selected so the domain is known). Cookies are saved per platform, and each saved cookie shows whether it is actually **logged in**.

#### Cookies that last (YouTube)

YouTube **rotates its login cookies every few hours**, so a cookie file exported from your everyday browser goes stale quickly - it works right after import, then fails on the next session even though the file is still saved in full. For long-lived cookies:

1. Open an **Incognito / Private window** and sign in to YouTube.
2. **Export the cookies** (e.g. the Cookie-Exporter extension) right away.
3. **Close the incognito window** immediately - don't open any other YouTube tab.

The frozen incognito session isn't refreshed by a running browser, so the exported cookies stay valid far longer. A copied `document.cookie` header string won't work at all - the login cookies are HttpOnly and invisible to it.

### 🌐 Proxy pool

![Proxy pool](docs/screenshots/en/06-proxy.png)

Paste proxies in any format (`host:port:user:pass`, `user:pass@host:port`, full `socks5://` URLs, IPv6) and **add them to a saved list**; each download rotates through it round-robin. Lines without their own scheme use the default type; lines starting with `#` are ignored. **Re-check** tests the proxies (up to 20 per round), auto-detects HTTP / SOCKS4 / SOCKS5 and tags the dead ones - then **Remove the dead proxies** in one click.

### 🕘 History

![Download history](docs/screenshots/en/07-history.png)

A persistent download history. Videos already downloaded in a given format are skipped automatically; one click downloads them again.

### 🌍 Languages &amp; right-to-left

![RTL (العربية)](docs/screenshots/08-rtl-arabic.png)

Switch between English, Tiếng Việt, 简体中文, Español, Русский and العربية - Arabic uses a full right-to-left layout.

---

## Where your data lives

| What | Windows | macOS |
|---|---|---|
| Downloads (default) | `%USERPROFILE%\Documents\G-Labs Video Downloader` | `~/Documents/G-Labs Video Downloader` |
| Settings (incl. proxy list), history | `%APPDATA%\G-Labs Video Downloader` (`settings.json`, `history.json`) | `~/Library/Application Support/G-Labs Video Downloader` |
| Saved cookies (one `.txt` per platform) | `%APPDATA%\G-Labs Video Downloader\ytdlp-cookies` | `~/Library/Application Support/G-Labs Video Downloader/ytdlp-cookies` |
| Download engine (self-updating copy) | `%APPDATA%\G-Labs Video Downloader\engine` | `~/Library/Application Support/G-Labs Video Downloader/engine` |

Everything stays on your computer. Uninstalling on Windows keeps this data folder.

---

## Troubleshooting

**Age-restricted, login-only or private-playlist videos fail** - add cookies for that platform under **Cookies**, and check that the saved cookie shows as logged in. For YouTube, export from an incognito window as described in [Cookies that last](#cookies-that-last-youtube).

**YouTube cookies worked yesterday but not today** - YouTube rotated them. Re-export from a fresh incognito session and close the window right away.

**Downloads start failing with HTTP 429 / rate limits** - lower **Parallel downloads** (3 is the safe default), or enable a proxy pool.

**A site that used to work suddenly breaks** - click **Update engine** in the queue toolbar (wait for running downloads to finish first); the engine also checks for updates once a day.

**"No links resolved" when getting direct links** - check your cookies and proxy settings.

**Windows shows "Windows protected your PC"** - the installer is digitally signed by DUCKMARTIANS, but SmartScreen can still warn about a version that was just released. Check that the publisher is DUCKMARTIANS, then click **More info → Run anyway**.

**macOS says the app is damaged / can't be opened** - it isn't signed by Apple. Right-click → **Open** the first time, or run `xattr -dr com.apple.quarantine "/Applications/G-Labs Video Downloader.app"`.

**An update won't install** - download the latest build manually from [Releases](https://github.com/duckmartians/G-Labs-Video-Downloader/releases/latest).

---

Only download content you own, have rights to, or are permitted to download, in line with each platform's terms. The app uses yt-dlp (open source) and is not affiliated with or endorsed by any of these platforms.
