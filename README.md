<div align="center">

# Kroma

**An adaptive, color-reactive desktop music player for Windows.**  
Built with **Rust**, **Tauri v2**, **React**, **TypeScript**, and **WebGL2**.

Every track reshapes the interface — fluid shaders, glass surfaces, ambient glow, and accent palettes adapt live to the album artwork and react to the beat in real time.

<br />

[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0f172a?style=flat-square&logo=windows&logoColor=white)](https://github.com/Briekdr/Kroma)
[![Version](https://img.shields.io/badge/version-0.1.0-86efac?style=flat-square&labelColor=0f172a)](https://github.com/Briekdr/Kroma)
[![Stack](https://img.shields.io/badge/built%20with-Rust%20%2B%20Tauri%20v2-f97316?style=flat-square&labelColor=0f172a)](https://github.com/Briekdr/Kroma)
[![Auto-Update](https://img.shields.io/badge/auto--update-SHA--1%20verified-38bdf8?style=flat-square&labelColor=0f172a)](https://github.com/Briekdr/Kroma)

<br />

[**Download Installer (`Kroma-Setup.exe`)**](https://github.com/Briekdr/Kroma/raw/main/Kroma-Setup.exe) &nbsp;•&nbsp; [**Portable Executable (`Kroma.exe`)**](https://github.com/Briekdr/Kroma/raw/main/Kroma.exe) &nbsp;•&nbsp; [Features](#-features) &nbsp;•&nbsp; [How It Works](#-architecture) &nbsp;•&nbsp; [Shortcuts](#-keyboard-shortcuts) &nbsp;•&nbsp; [Troubleshooting](#-faq--troubleshooting)

</div>

---

## Downloads

This repository hosts the latest compiled Windows binaries and powers Kroma's built-in auto-updater.

| File | Size | Description |
| :--- | :--- | :--- |
| [**`Kroma-Setup.exe`**](https://github.com/Briekdr/Kroma/raw/main/Kroma-Setup.exe) | ~31.8 MB | Recommended. Custom dark-glass installer with Desktop & Start Menu shortcuts, Add/Remove Programs registration, and matching uninstaller. |
| [**`Kroma.exe`**](https://github.com/Briekdr/Kroma/raw/main/Kroma.exe) | ~22.3 MB | Standalone portable binary. Run directly with no installation required — also checked automatically by the in-app updater. |

> **Note:** On first launch, Windows SmartScreen may show a warning because the binaries are unsigned indie builds. Click **More info → Run anyway** if you trust this repository.

### System Requirements
- **OS:** Windows 10 or Windows 11 (64-bit)
- **Runtime:** Microsoft Edge WebView2 (pre-installed on Windows 11 and modern Windows 10)
- **Optional:** [`yt-dlp`](https://github.com/yt-dlp/yt-dlp) + Node.js on `PATH` for full-length tail stitching & offline downloads of online streams

---

## Features

### Adaptive Visuals & Real-Time Shaders
- **Kroma ON (Kawarp Mode) / OFF (Liquid Mode):** One-click toggle in the titlebar and fullscreen overlay switches between diffused Kawarp fluid backdrops and a hyper-reactive, beat-driven Liquid WebGL2 shader.
- **Live Album Palette Extraction:** Accent colors, borders, ambient glows, and controls shift smoothly to match the currently playing cover.
- **Audio-Reactive Visuals:** Real-time 60 fps FFT analysis drives bass breathing, drop shockwaves, glow pulses, and the mini equalizer across rows and headers.
- **Discover Hero Blend:** Right-half full-bleed ambient artwork with 4-edge feathered masks and a toggle in **Profile → Settings → Appearance** to pick **Artist Photo** or **Album Cover**.
- **Fullscreen Now Playing & App Fullscreen (`F11`):** Dedicated animated fullscreen lyrics/artwork stage (`F`) plus true OS-level borderless fullscreen (`F11`).

### Instant Streaming & Smart Matching
- **Zero-Disk Default Streaming:** Streams directly through an in-memory local HTTP range proxy (`127.0.0.1`) — zero audio clutter written to disk unless you explicitly download a track or playlist offline.
- **~0.5s – 1.0s Instant Start:** Pure-Rust YouTube Innertube (`IOS 20.10.4`) fetches the first `960 KB` fragmented MP4 head immediately with native `Accept-Ranges: bytes` (`206 Partial Content`) seeking from second 0, then seamlessly stitches the byte-verified `itag=140` tail in the background.
- **Strict Studio Track Matching:** Matches tracks against Deezer studio duration (±2.5s–4.5s) using word-boundary artist checks to reject 8-bit covers, karaoke, instrumental/tribute albums, slowed/sped-up edits, and music-video skits. Automatically falls back to high-view YouTube Music video uploads for tracks hidden from the unauthenticated Songs tab (e.g. *One Dance*, *Hotline Bling*).
- **SponsorBlock Auto-Skip:** Fetches `music_offtopic` segments in parallel to skip non-music intros and outros cleanly.
- **RAM LRU Cache & Hover Prefetch:** Keeps up to 14 recent tracks in RAM for instant replays and skips, with lightweight head-only hover prefetching.

### Dual-Deck Automix & Pro Audio Engine
- **Web Audio API Dual-Deck Mixer (Deck A / Deck B):** True DJ-style transitions with selectable duration (**4s / 8s / 12s**) and style (**EQ Swap** or **Fade**).
  - *EQ Swap:* Equal-power volume curve with outgoing low-pass sweep & bass cut while the incoming track enters filtered and swaps its bass in at the midpoint.
  - *Fade:* Smooth equal-power crossfade.
- **Right-Click Volume Control (also in Profile Settings):**
  - **Stereo Balance:** True `StereoPannerNode` slider (`L ↔ C ↔ R`, quick L/R buttons, double-click to center).
  - **Extreme Bass Boost (`0 → +24 dB`):** Stacked `58 Hz` sub-shelf + `108 Hz` punch peaking filter + optional **Sub Rumble & Drive** (`42 Hz` + soft-clip saturator). Bit-transparent bypass at `0 dB`.
- **4-Band Mastering EQ Presets:** `Studio`, `Bass`, `Vocal`, and `Flat`, with transparent soft-limiting and headroom protection.
- **Pure-Rust Local Playback Engine:** Local files decode natively via `symphonia`, output low-latency audio through `cpal` + `ringbuf`, and stream live FFT frames via `rustfft`.

### Spotify Importer, Playlists & Offline Mode
- **Zero-Key Spotify Importer:** Paste any public Spotify playlist or album link — Kroma fetches **all** tracks with unlimited pagination (up to 1,500 tracks via anonymous embed session + Pathfinder API), paces & retries Deezer matching with iTunes Search fallback, and animates the entire build with live cover blooms and progress rings.
- **Full Playlist Management:** Custom covers, accent colors, genre/vibe tags, inline renaming, pinning, filtering, sorting (`Custom`, `Title`, `Artist`, `Duration`, `Recent`), reliable pointer-based drag-and-drop reordering, and a built-in **Quick Add** discovery panel.
- **Active Playlist Indicator:** Header card frames the playlist accent glow with rounded corners, displays a live **`NOW PLAYING` / `PAUSED`** badge, and flips the main action button to **`Pause` / `Resume`**.
- **Offline Downloads & Storage Manager:** Download whole playlists (or manage individual offline tracks) to `%LOCALAPPDATA%\kroma\offline\` with live SVG ring progress, instant RAM-to-disk saving, offline playback priority, and one-click cache clearing in Settings.

### Discovery, Lyrics & Personal Profile
- **Smart Autoplay Radio:** Automatically stocks **Up Next** with related, popular tracks (`nb_fan` floor & Deezer `rank` weighting) while filtering slowed/sped-up/karaoke/duplicate uploads.
- **Synced Lyrics:** Live scrolling lyrics in the side drawer and fullscreen mode with click-to-seek timing.
- **Artist Profiles & Story/History Modal:** Top tracks, deduplicated discography, clickable featured artists and albums, plus an artist bio/timeline modal.
- **Personalized Profile & Sound DNA:** Custom display name, avatar, accent styling derived from your top listened artists, playlist showcase, and a cohesive **Settings** hub (`All`, `Playback`, `Audio`, `Appearance`, `Storage`) right below *Your Playlists*.

### Native Windows Integration & Auto-Updater
- **Windows SMTC & Hardware Media Keys:** Powered by `souvlaki` — supports keyboard/headset Play, Pause, Next, Previous, and the Windows volume overlay with artwork, title, and scrub bar.
- **Custom Dark-Glass System Tray Popup:** Right-click the tray icon for a themed dark-glass mini controller (`Prev`, `Play/Pause`, `Next`, `Open Kroma`, `Quit Kroma`) instead of a white Win32 menu. Toggle **Keep playing in Tray** in Settings.
- **SHA-1 Verified GitHub Auto-Update:** Computes the Git blob SHA-1 of the running `Kroma.exe` and compares it against `Briekdr/Kroma`. When a newer binary is available, an in-app glass banner offers **`Restart & Update`**, verifies file size, `MZ` header, and exact SHA-1 before swapping the executable and relaunching automatically.

---

## Architecture

```mermaid
flowchart LR
    UI["React + TypeScript + Tailwind v4<br/>WebGL2 Shaders (Kawarp / Liquid)"] --> Store["Zustand Player Store"]
    Store --> Mixer["Dual-Deck Web Audio Mixer<br/>EQ • Pan • Bass Boost • FFT"]
    Store --> IPC["Tauri v2 IPC"]
    IPC --> Proxy["Local RAM Range Proxy (127.0.0.1)<br/>IOS Innertube + Byte-Verified Tail"]
    IPC --> Native["Pure-Rust Audio Engine<br/>symphonia • cpal • rustfft"]
    IPC --> DB["SQLite FTS5 Library<br/>Playlists • Likes • History"]
    IPC --> SMTC["Windows SMTC & Tray<br/>souvlaki"]
    IPC --> Updater["GitHub Auto-Updater<br/>RFC 3174 SHA-1 Verify"]
    Mixer --> Proxy
```

### Data & Storage Locations (Windows)
| Path | Purpose |
| :--- | :--- |
| `%LOCALAPPDATA%\kroma\offline\` | Explicitly downloaded offline tracks (`.m4a` / `.webm` / `.mp3`) |
| `%LOCALAPPDATA%\kroma\stream-debug.log` | Stream resolver, matching, timing, and `<audio>` error/stall diagnostics |
| WebView2 `localStorage` | UI preferences, audio tuning (pan/bass/EQ), Automix settings, and last playback session |

---

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause |
| `←` / `→` | Seek backward / forward 5 seconds |
| `F` | Toggle Now Playing Fullscreen overlay |
| `F11` | Toggle true OS App Fullscreen |
| `L` | Toggle Synced Lyrics drawer |
| `Q` | Toggle Up Next Queue drawer |
| `Esc` | Close Now Playing overlay, then exit OS Fullscreen |
| Media Keys | Hardware Play / Pause / Next / Previous via Windows SMTC |

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Desktop Shell** | Tauri v2, Rust (2021 edition), Tokio, `parking_lot`, `reqwest` (rustls) |
| **Frontend** | React 19, TypeScript, Vite 7, Tailwind CSS v4, Lucide Icons |
| **Graphics** | Custom WebGL2 fragment shaders (Kawarp & Liquid Mode) |
| **Audio** | Web Audio API (dual-deck mixing, biquad EQ, StereoPanner, AnalyserNode), `symphonia`, `cpal`, `ringbuf`, `rustfft` |
| **Storage & Metadata** | `rusqlite` (bundled SQLite + FTS5), `lofty`, `walkdir`, `image` |
| **Windows OS** | `souvlaki` (SMTC), Tauri Tray Icon, WebView2 |

---

## FAQ & Troubleshooting

<details>
<summary><b>Why does a track show a warning or take longer than ~1s?</b></summary>
Kroma starts playback in ~0.5–1.0s via pure-Rust Innertube and stitches the rest of the track in the background. If YouTube temporarily throttles or rejects a connection, the proxy automatically retries across fallback clients and logs details to <code>%LOCALAPPDATA%\kroma\stream-debug.log</code>.
</details>

<details>
<summary><b>How does the auto-updater work?</b></summary>
On startup (and manually from <b>Profile → Settings → Check for Updates</b>), Kroma checks the Git blob SHA-1 of <code>Kroma.exe</code> in <code>Briekdr/Kroma</code>. If yours differs, a banner appears in the app. Clicking <b>Restart & Update</b> downloads the new binary, verifies its size, <code>MZ</code> executable header, and exact SHA-1, replaces the file cleanly, and restarts Kroma.
</details>

<details>
<summary><b>Does Kroma fill up my hard drive with cached songs?</b></summary>
No. Regular streaming stays strictly in RAM (capped at 14 recent tracks, ~42 MB). Audio is only written to disk when you explicitly download a playlist or track for offline listening, and you can inspect or clear that folder anytime under <b>Profile → Settings → Storage</b>.
</details>

<details>
<summary><b>Where are the playback & error logs?</b></summary>
Open <code>%LOCALAPPDATA%\kroma\stream-debug.log</code> in any text editor to inspect YouTube Music matches, Innertube TTFB timings, tail stitch status, SponsorBlock skips, and any <code>&lt;audio&gt;</code> error or stall events.
</details>

<details>
<summary><b>Can I add local music folders or self-hosted servers?</b></summary>
Yes — open <b>Profile → Settings</b> and jump to <b>Self-Hosted Servers / Local Folders</b> to scan local audio files into SQLite FTS5 with native Rust decoding via <code>symphonia</code> and <code>cpal</code>.
</details>

---

## Disclaimer

Kroma is an independent desktop client built for personal music playback and discovery. It is not affiliated with Spotify, Deezer, or YouTube/Google. All third-party trademarks, album artwork, and audio remain the property of their respective owners.

<div align="center">

Made with Rust & WebGL2 by [**Briekdr**](https://github.com/Briekdr)

</div>
