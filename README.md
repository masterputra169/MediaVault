<h1 align="center">MediaVault</h1>

<p align="center">
  <strong>A 100% Pure-Rust, local-first desktop downloader &amp; media previewer for public videos, audio, photos, and multi-slide albums — with zero external runtime dependencies.</strong>
</p>

<p align="center">
  <a href="https://github.com/masterputra169/MediaVault/releases/download/v0.8.0/MediaVault_0.8.0_x64-setup.exe">
    <img src="https://img.shields.io/badge/Download_for_Windows_x64-v0.8.0-6366f1?style=for-the-badge&logo=windows&logoColor=white" alt="Download MediaVault v0.8.0 for Windows x64" height="38" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/masterputra169/MediaVault/actions/workflows/ci.yml"><img src="https://github.com/masterputra169/MediaVault/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://github.com/masterputra169/MediaVault/releases/latest"><img src="https://img.shields.io/github/v/release/masterputra169/MediaVault?label=Release&color=6366f1" alt="Latest Release" /></a>
  <a href="https://github.com/masterputra169/MediaVault/releases"><img src="https://img.shields.io/github/downloads/masterputra169/MediaVault/total?label=Downloads&color=10b981" alt="Total Release Downloads" /></a>
  <img src="https://img.shields.io/badge/100%25-Pure_Rust-f97316?logo=rust&logoColor=white" alt="100% Pure Rust" />
  <img src="https://img.shields.io/badge/External_Deps-0-10b981" alt="Zero External Dependencies" />
  <img src="https://img.shields.io/badge/Platform-Windows_10%2F11_x64-0ea5e9" alt="Windows 10/11 x64" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981" alt="MIT License" /></a>
</p>

<p align="center">
  <sub>Local &amp; Private · No Accounts · No Telemetry · No yt-dlp · No FFmpeg · No Node.js · No WebView2 · SHA-256 Verified Releases</sub>
</p>

<p align="center">
  <a href="#download-windows-x64">Download</a> ·
  <a href="#why-mediavault">Why MediaVault</a> ·
  <a href="#supported-platforms">Platforms</a> ·
  <a href="#key-features">Features</a> ·
  <a href="#keyboard-shortcuts">Shortcuts</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#privacy--security-design">Security</a> ·
  <a href="#build-from-source">Build</a> ·
  <a href="#release-highlights">Changelog</a> ·
  <a href="#faq">FAQ</a>
</p>

<p align="center">
  <img src="docs/screenshots/mediavault-main.png" alt="MediaVault Desktop — 100% Pure-Rust Native GUI" width="920" />
</p>

---

## Overview

**MediaVault Desktop (`v0.8.0`)** is a self-contained, single-binary desktop application written **100% in Rust** — native GPU GUI (`eframe`/`egui`), 7-platform media extractors, built-in ISO-BMFF MP4/fMP4 muxer & probe, D3D11/DXGI hardware-accelerated dual-thread in-app video player, seekable audio player, image decoder, streaming ZIP album archiver, and embedded SQLite history database.

Unlike wrappers that bundle Chromium/Electron/WebView2 alongside `yt-dlp`, `FFmpeg`, `ffprobe`, `gallery-dl`, and Python/Node runtimes, MediaVault runs **everything natively in compiled Rust** with zero external tools to install or keep in sync.

---

## Download (Windows x64)

| Package | Direct Download (`v0.8.0`) | Size | Description |
|---|---|---|---|
| **Windows Installer (Recommended)** | [MediaVault_0.8.0_x64-setup.exe](https://github.com/masterputra169/MediaVault/releases/download/v0.8.0/MediaVault_0.8.0_x64-setup.exe) | ~6.28 MiB | Per-user NSIS installer with selectable install directory, Start Menu &amp; Desktop shortcuts, and clean uninstaller (no admin required). |
| **Portable Executable** | [MediaVault.exe](https://github.com/masterputra169/MediaVault/releases/download/v0.8.0/MediaVault.exe) | ~21.26 MiB | Single standalone `.exe` (with BoringSSL statically linked) — run directly from any folder with zero installation. |
| **SHA-256 Checksums** | [SHA256SUMS.txt](https://github.com/masterputra169/MediaVault/releases/download/v0.8.0/SHA256SUMS.txt) | 180 B | Official SHA-256 hashes for verifying every release artifact. |

Browse all releases &amp; release notes: **https://github.com/masterputra169/MediaVault/releases**

### Verify Download Integrity (PowerShell)
```powershell
Get-FileHash .\MediaVault_0.8.0_x64-setup.exe -Algorithm SHA256
# Compare the hash output against SHA256SUMS.txt from the GitHub Release page
```

### Quick Start
1. **Install or Run**: Launch `MediaVault_0.8.0_x64-setup.exe` (or run portable `MediaVault.exe` directly).
2. **Paste Any Supported Public Link**: Click **Paste** + **Analyze URL**, press **`Ctrl+V`** anywhere in the window, or drag-and-drop a `.url` shortcut onto MediaVault.
3. **Download &amp; Preview**: Pick your format (`MP4`, `M4A`, `WAV`, `JPG`, `PNG`, `WEBP`, or multi-slide `ZIP`), save locally, and click **Preview** to watch videos, listen to audio, or browse photo albums directly inside the app.

---

## Why MediaVault?

| Aspect | Traditional GUI Wrappers | **MediaVault (`v0.8.0`)** |
|---|---|---|
| **Runtime Dependencies** | `yt-dlp` + `FFmpeg` + `ffprobe` + `Python` / `Node.js` + `WebView2` / `Electron` | **0 external dependencies** (100% compiled Rust) |
| **Installer Footprint** | Typically 100–250+ MB | **~6.28 MiB** NSIS installer |
| **UI Rendering &amp; Idle GPU** | Browser DOM / Chromium process (~150–400 MB RAM) | Native GPU `eframe`/`egui` (**~0% idle GPU**, low RAM, instant startup) |
| **MP4 Muxing &amp; Probing** | Spawns external `ffmpeg` / `ffprobe` subprocesses | Built-in pure-Rust **ISO-BMFF muxer &amp; `<1 ms` probe** (`mp4_engine.rs`) |
| **In-App Media Preview** | Usually opens external system player only | **Built-in video, audio, photo &amp; ZIP album viewer** with seek &amp; volume |
| **Telemetry &amp; Accounts** | Varies | **100% local &amp; private** — zero telemetry, zero cloud relay |

---

## Supported Platforms

| Platform | Video (`MP4`) | Audio (`M4A` / `WAV`) | Photos / Albums (`JPG`/`PNG`/`WEBP`/`ZIP`) | Extraction Highlights |
|---|---|---|---|---|
| **YouTube** | Up to 1080p (`avc1` + `mp4a`) | Lossless `M4A`, 16-bit `WAV` | — | Native InnerTube client extraction + 4 MiB HTTP `Range` chunked streaming to avoid 1× playback throttling, losslessly muxed in pure Rust. |
| **Facebook** | Progressive HD + Adaptive 1080p DASH (`avc1` + `mp4a`) | Lossless `M4A`, 16-bit `WAV` | Single photo &amp; multi-photo albums | Public Reels, Watch videos, and photo posts with validated `fbcdn.net` redirect handling and pure-Rust DASH muxing. |
| **TikTok** | Public videos (`MP4`) | Lossless `M4A`, 16-bit `WAV` | Slideshow photo posts | Dedicated native TikTok engine (`rust-desktop/src/tiktok/`) supporting public video and photo posts. |
| **X (Twitter)** | Public videos &amp; GIFs (`MP4`) | Lossless `M4A`, 16-bit `WAV` | Single &amp; multi-photo posts | Fast syndication extraction including quoted-tweet media fallback. |
| **Instagram** | Public Reels &amp; video posts (`MP4`) | Lossless `M4A`, 16-bit `WAV` | Single &amp; multi-slide carousels | Native Polaris &amp; embed extraction for public Reels and carousels. |
| **Threads** | Public video posts (`MP4`) | Lossless `M4A`, 16-bit `WAV` | Single &amp; carousel photos | Extracts main, quoted, and reposted thread media. |
| **Pinterest** | Public video pins (`MP4`) | Lossless `M4A`, 16-bit `WAV` | High-resolution original image pins | Direct `pinimg.com` original-resolution image &amp; video pin extraction. |

---

## Key Features

- **100% Pure Rust, Zero External Runtime Tools**
  - No `yt-dlp`, no `FFmpeg`/`ffprobe`, no `gallery-dl`, no `Node.js`, no `Python`, and no `WebView2`.
  - Sub-second URL analysis, minimal memory footprint, and instant native startup.
- **Modern Animated Native GPU UI (Full English)**
  - Hardware-accelerated native UI (`eframe`/`egui`) with crisp Windows system typography (`Segoe UI` / `Segoe UI Semibold`) and 100% custom anti-aliased vector icons (zero missing-glyph boxes).
  - Seamless Windows 11 DWM integration: synced dark/light titlebar &amp; border colors, native rounded corners (`DWMWCP_ROUND`), zero white flash (`clear_color` matched to canvas), and smooth launch / minimize / maximize / restore transitions.
  - Animated sliding tab pill indicator, glowing shimmer progress bars, animated modal transitions, slide-in toast notifications with countdown bar, and one-click Dark/Light theme switching with **0% idle GPU repaint overhead**.
- **Built-in Pure-Rust ISO-BMFF MP4 &amp; Audio Engine (`mp4_engine.rs`)**
  - Parses both standard `stbl` and fragmented DASH (`moof`/`trun`/`tfhd`/`trex`) containers.
  - Losslessly muxes adaptive H.264 (`avc1`) video + AAC (`mp4a`) audio into interleaved `co64` fast-start `.mp4` files compatible with Windows, mobile, messaging apps, and video editors.
  - Extracts lossless `.m4a`, transcodes 16-bit PCM `.wav` via `symphonia` + `hound`, and probes resolution, codecs, and duration in `<1 ms`.
- **Ultra-Lightweight Dual-Thread In-App Media Preview**
  - **Video (`.mp4`)**: Real-time playback directly inside the app via decoupled Windows Media Foundation threads (separate audio-only thread → `rodio` cushion buffer for **zero audio stuttering**, video-only thread with 854px precomputed integer LUT scaler, 30fps cap, smart late-frame skip, and zero-clone GPU texture handoff). Responsive cinema stage built for both **16:9 widescreen landscape** and **9:16 portrait** videos, with interactive seek scrubber, floating hover timestamp tooltip, volume/mute controls, and expandable cinema stage (`F` / double-click).
  - **Audio (`.m4a` / `.wav`)**: Native in-app playback (`Symphonia` + `Rodio`) with interactive seek scrubber, hover timestamp tooltip, live timecode, volume/mute controls, and animated equalizer bars.
  - **Photos &amp; Multi-Slide ZIP Albums**: GPU-rendered viewer with keyboard slide navigation (`←`/`→`) and bounded memory/archive safety limits.
- **Complete Download Manager &amp; Productivity**
  - Global **`Ctrl+V`** instant paste-and-analyze and drag-and-drop `.url` support.
  - Concurrent download queue with live progress bar, transfer speed (`MB/s`), byte counter, and ETA.
  - Clean job cancellation (with temporary file cleanup), one-click retry, move completed files to another folder, **Clear Completed** / **Clear Failed** history buttons (keeping files safe on disk), search/tab/platform filters, pagination, SQLite persistence, and manual **Check for Updates** in Settings.

---

## Keyboard Shortcuts

| Shortcut | Context | Action |
|---|---|---|
| `Ctrl + V` | Main window (no input focused) | Paste URL from clipboard and immediately start analysis |
| `Enter` | URL input field | Analyze pasted URL |
| `Space` | Video / Audio Preview | Toggle Play / Pause |
| `←` / `→` | Video / Audio Preview | Seek backward / forward by 5 seconds |
| `←` / `→` | ZIP Album Preview | Previous / Next photo slide |
| `F` or Double-click | Video Preview | Toggle Expanded Cinema Stage |
| `M` | Video / Audio Preview | Toggle Mute / Unmute |
| `Esc` | Any open modal | Close modal (and immediately stop playback / release file handle) |

---

## Architecture

| Module | File | Responsibility |
|---|---|---|
| Native Entrypoint | [`rust-desktop/src/main.rs`](rust-desktop/src/main.rs) | Native window bootstrap, Tokio async runtime, bounded `crash.log` |
| Modern UI &amp; Design System | [`rust-desktop/src/ui.rs`](rust-desktop/src/ui.rs), [`rust-desktop/src/ui_kit.rs`](rust-desktop/src/ui_kit.rs) | Animated native GPU UI, custom vector icons, Windows 11 DWM chrome sync, modals, GPU viewer |
| Pure-Rust MP4 &amp; Media Players | [`rust-desktop/src/mp4_engine.rs`](rust-desktop/src/mp4_engine.rs), [`rust-desktop/src/video_player.rs`](rust-desktop/src/video_player.rs), [`rust-desktop/src/audio_player.rs`](rust-desktop/src/audio_player.rs) | ISO-BMFF muxer/demuxer/probe, lossless M4A extraction, WAV transcoding, decoupled dual-thread in-app MP4 player, seekable audio player |
| 7-Platform Extractors | [`rust-desktop/src/extractors.rs`](rust-desktop/src/extractors.rs) | Native HTTP/JSON/HTML extractors, bounded GPU thumbnail `PreviewCache`, streaming ZIP album bundler, manual GitHub release check |
| TikTok Engine | [`rust-desktop/src/tiktok/`](rust-desktop/src/tiktok) | Dedicated modular TikTok extraction pipeline (`http.rs`, `challenge.rs`, `device.rs`, `parse.rs`, `mod.rs`) |
| Download Queue &amp; FS Ops | [`rust-desktop/src/engine.rs`](rust-desktop/src/engine.rs) | Concurrent job runner, cancelable streaming, validated CDN redirects, ranged YouTube streaming, safe Windows Explorer integration |
| URL &amp; SSRF Security Policy | [`rust-desktop/src/url_policy.rs`](rust-desktop/src/url_policy.rs) | Strict platform &amp; CDN allowlists, `PublicOnlyResolver` (anti-SSRF &amp; DNS rebinding), IPv4/IPv6 global unicast enforcement |
| Storage &amp; Path Guard | [`rust-desktop/src/db.rs`](rust-desktop/src/db.rs) | Embedded SQLite (`rusqlite`), destination folder validation (anti-UNC, traversal, symlink, ADS, system directory blocks), bulk history cleanup |
| Structured Errors | [`rust-desktop/src/errors.rs`](rust-desktop/src/errors.rs) | Clean user-facing English error codes without raw stack traces |
| Windows Installer | [`rust-desktop/installer.nsi`](rust-desktop/installer.nsi) | Native per-user NSIS installer script |

---

## Privacy &amp; Security Design

- **100% Local &amp; Private**: No telemetry, no analytics, no accounts, and no third-party relay servers. All download history, settings, and media files stay strictly on your machine.
- **Anti-SSRF &amp; DNS Rebinding Protection**: Outbound HTTP requests enforce a custom `PublicOnlyResolver` that rejects loopback, RFC1918 private, CGNAT, link-local, documentation, and non-global IPv6 addresses at connect time, paired with strict per-platform domain and CDN allowlists on every redirect hop.
- **Strict Filesystem &amp; Archive Safety**: Rejects UNC network paths (`\\server\share`), path traversal (`..`), symlinks, NTFS Alternate Data Streams (`:`), reserved DOS device names (`CON`, `NUL`, etc.), and protected Windows system directories; enforces bounded image decode (`16384×16384`, `128 MiB`) and ZIP extraction limits.
- **Safe External Launches**: Explorer and default-player handoffs use canonicalized local paths and direct argument arrays (never `cmd.exe` shell execution); manual update checks only inspect GitHub Releases and never auto-execute installers.

---

## Local Data Locations (Windows)

- **Default Downloads Folder**: `%USERPROFILE%\Downloads\MediaVault` *(customizable globally in Settings or per download)*
- **App Database &amp; Crash Log**: `%LOCALAPPDATA%\MediaVault\app.db` and `%LOCALAPPDATA%\MediaVault\crash.log`

---

## Build from Source

### Prerequisites
- **Rust** (`rustup`, stable 1.85+ with the MSVC toolchain on Windows)
- **Visual Studio Build Tools** (*Desktop development with C++* workload, which includes **CMake** and **Ninja**)
- **NASM** and **LLVM (`libclang`)** — required to compile BoringSSL statically via `wreq` / `btls` (the first build compiles BoringSSL once; subsequent builds are fast and incremental)
- *(Optional, for building the installer)* **NSIS** (`makensis`)

### Build &amp; Test Commands
```powershell
cd rust-desktop

# One-time: point the build at NASM and LLVM
$env:NASM_DIR      = "C:\Program Files\NASM"
$env:LIBCLANG_PATH = "C:\Program Files\LLVM\bin"

# Run all offline unit tests (no internet required)
.\build-env.bat test --locked

# Build optimized standalone executable
.\build-env.bat build --release --locked
# Output: rust-desktop\target\release\mediavault.exe

# Build Windows NSIS installer (optional)
makensis installer.nsi
# Output: rust-desktop\target\release\MediaVault_0.8.0_x64-setup.exe
```

> Plain `cargo test --locked` and `cargo build --release --locked` also work directly when the MSVC environment is loaded and `PATH` includes `cmake`, `nasm`, and `LIBCLANG_PATH`.

---

## Release Highlights

- **`v0.8.0`** — Ultra-lightweight Video Preview: D3D11 + DXGI hardware video decoding (`HW D3D11` badge) with graceful software fallback, zero-allocation pixel buffer recycling, background &amp; 44px blur-shadow redraw elimination during playback, and configurable `Video preview` modes in Settings (`In-App Lite 640p/24fps`, `In-App Sharp 854p/30fps`, and `System Player` zero-copy <2% CPU).
- **`v0.7.0`** — Dedicated modular TikTok extraction engine (`rust-desktop/src/tiktok/`), BoringSSL static linking via `wreq`, updated installer and live photo tests.
- **`v0.6.0`** — Ultra-lightweight decoupled dual-thread VideoPlayer (dedicated audio thread eliminates stuttering; 854px integer LUT scaler, 30fps cap, zero-clone GPU handoff, 0% idle GPU) + Facebook DASH `avc1` H.264 codec preference.
- **`v0.5.0`** — Smooth GPU window open/minimize/maximize transitions + Windows 11 DWM rounded corners, Facebook 1080p DASH muxing, seekable Audio Player with volume/timecode, hover timestamp tooltip &amp; expanded cinema stage (`F`), Bulk Clear History, global `Ctrl+V` &amp; `.url` drag-drop, manual GitHub update checker.
- **`v0.4.0`** — Real-time in-app hardware-accelerated MP4 video playback (landscape 16:9 &amp; portrait 9:16 cinema stage) with timeline seeking and keyboard shortcuts.
- **`v0.3.0`** — Modern animated English UI redesign (`ui_kit.rs`), custom anti-aliased vector icons, Windows 11 seamless DWM dark/light chrome, validated CDN redirect handling fixing Facebook Reels/Watch downloads.
- **`v0.2.0`** — Full rewrite to 100% Pure Rust (`eframe`/`egui`), custom ISO-BMFF MP4/fMP4 muxer &amp; probe, 7-platform native extractors, ranged YouTube streaming, zero external dependencies.

---

## Known Limitations &amp; FAQ

- **Why does Windows SmartScreen show a warning on first run?**
  MediaVault is a free, open-source community release without a paid commercial EV code-signing certificate. Every official build is compiled reproducibly in public GitHub Actions and published with `SHA256SUMS.txt` so you can verify exact integrity.
- **Which video codecs play directly in the built-in Preview?**
  Windows Media Foundation natively supports **H.264 (`avc1`) + AAC (`mp4a`)** on every Windows 10/11 PC out of the box, which is why MediaVault prioritizes `avc1` + `mp4a` streams across platforms. An **External** button is also always available in Preview to launch any file in your system's default media player.
- **Platform &amp; network behavior:**
  Extraction targets public posts and can be affected by platform markup changes or IP-level rate limits/blocks (for example, TikTok signed CDN URLs expire quickly, so analyze and start the download in the same session).

---

## Contributing &amp; License

- Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
- To report a security issue privately, see [SECURITY.md](SECURITY.md).
- Released under the [MIT License](LICENSE).
