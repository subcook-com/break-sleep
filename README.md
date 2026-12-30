![Break & Sleep](assets/og-banner.jpg)

# Break & Sleep

A lightweight, 100% offline desktop utility for Windows, macOS (beta), and Linux (beta) that helps prevent eye strain, fatigue, and late-night overwork.

[Download v1.0.0](https://github.com/subcook-com/break-sleep/releases/latest) · [Official Website](https://subcook.com/break-sleep/) · [Report a Bug](https://github.com/subcook-com/break-sleep/issues/new/choose) · [SHA256SUMS.txt](SHA256SUMS.txt)

> **Freeware (closed-source):** This repository hosts official release binaries, SHA-256 checksums, VirusTotal report links, documentation, and the public issue tracker for Break & Sleep. Source code is not public.

## Key Features

- **Full-screen break countdown** — temporary input lock during breaks (default: every 45 min for 90 sec) with configurable blackout windows (default: `16:55-17:30`).
- **Gentle "Time to Sleep" bedtime overlay** — non-blocking screen at night (default: `23:00`) dismissed with a global hotkey (`Ctrl+Shift+Q` by default), with optional reshow reminders.
- **100% offline & private** — zero network requests, no telemetry, no accounts, no ads.
- **Lightweight native Rust app** — ~1.5 MB Windows MSI installer (no Electron, no external GUI bloat).
- **No admin rights required on Windows** — installs per-user into `%LOCALAPPDATA%\Programs\BreakSleep`.
- **Portable mode** — place `portable.txt` next to the executable (or run `--make-portable`) to store `config.json` alongside the app.
- **11 languages** — `en`, `de`, `es`, `fr`, `pl`, `pt-BR`, `pt-PT`, `ru`, `uk`, `zh-CN`, `zh-TW` (automatic OS language detection, including the Windows MSI installer).

## Downloads (v1.0.0)

| Platform | File | Status | Size | Verification |
|---|---|---|---|---|
| Windows 10/11 (x64) | [BreakSleep-1.0.0-Setup.msi](https://github.com/subcook-com/break-sleep/releases/download/v1.0.0/BreakSleep-1.0.0-Setup.msi) | Stable | 1.5 MB | [VirusTotal](https://www.virustotal.com/gui/file/27925dc3d3ee7e36c4d1d58566ac2fd01559ac8031550c9e533f6a6627501687) |
| macOS 11+ (Apple Silicon & Intel) | [BreakSleep-1.0.0-macos-universal.zip](https://github.com/subcook-com/break-sleep/releases/download/v1.0.0/BreakSleep-1.0.0-macos-universal.zip) | Beta | 6.1 MB | [VirusTotal](https://www.virustotal.com/gui/file/d0784ba8b1aaed69a09abd84e82af552177add795e5a4a869579cf8776261de9) |
| Linux x64 (Debian/Ubuntu) | [BreakSleep-1.0.0-linux-amd64.deb](https://github.com/subcook-com/break-sleep/releases/download/v1.0.0/BreakSleep-1.0.0-linux-amd64.deb) | Beta | 4.2 MB | [VirusTotal](https://www.virustotal.com/gui/file/a40f0045849b63296b5e4004a85c97192c7a7fec880e28a8ea7c46b70fa2ec16) |
| Linux x64 (Tarball) | [BreakSleep-1.0.0-linux-amd64.tar.gz](https://github.com/subcook-com/break-sleep/releases/download/v1.0.0/BreakSleep-1.0.0-linux-amd64.tar.gz) | Beta | 4.2 MB | [VirusTotal](https://www.virustotal.com/gui/file/3cc75852ea723e5a4764a5058e45d52c1e3265548b211f783bd9dcd75842ee8d) |
| Linux ARM64 (Debian/Ubuntu) | [BreakSleep-1.0.0-linux-arm64.deb](https://github.com/subcook-com/break-sleep/releases/download/v1.0.0/BreakSleep-1.0.0-linux-arm64.deb) | Beta | 3.8 MB | [VirusTotal](https://www.virustotal.com/gui/file/5e7b149306aabe34614e6febf35ee4c80034d24d8d653506af660e89df07a398) |
| Linux ARM64 (Tarball) | [BreakSleep-1.0.0-linux-arm64.tar.gz](https://github.com/subcook-com/break-sleep/releases/download/v1.0.0/BreakSleep-1.0.0-linux-arm64.tar.gz) | Beta | 3.8 MB | [VirusTotal](https://www.virustotal.com/gui/file/1b58ff53c44abafccd53fcc8b391b7d73add67c6df8a229d39610a37b86cb668) |

All checksums are listed in [SHA256SUMS.txt](SHA256SUMS.txt).

## Screenshots

| Break screen | Time to Sleep screen |
|---|---|
| ![Break screen](assets/break-screen.png) | ![Time to Sleep screen](assets/bedtime-screen.png) |

| Settings | Tray menu |
|---|---|
| ![Settings](assets/settings.png) | ![Tray menu](assets/tray-menu.png) |

## Platform Notes

- **Windows:** The installer is currently unsigned, so Windows SmartScreen may display a warning on first downloads. Always verify the file's SHA-256 checksum against [SHA256SUMS.txt](SHA256SUMS.txt) and the VirusTotal report. Installs per-user without admin privileges.
- **macOS (Beta):** Ad-hoc signed on `arm64` (`x86_64` is unsigned). On first launch, use Right-click → **Open** or run `xattr -dr com.apple.quarantine BreakSleep.app`. Grant **Accessibility** permission so Break & Sleep can temporarily lock input during breaks.
- **Linux (Beta):** Full input lock and the global hotkey work on X11 / XWayland (native Wayland windows cannot be input-locked by design). On GNOME, install the AppIndicator extension for the tray icon.

## CLI Diagnostics & Portable Mode

```text
BreakSleep --version
BreakSleep --help
BreakSleep --check
BreakSleep --break [seconds]
BreakSleep --bedtime [seconds]
BreakSleep --make-portable
```

- `--check` — validate `config.json`, hotkey, autostart, and display parameters.
- `--break [seconds]` — trigger the break screen standalone (defaults to configured duration).
- `--bedtime [seconds]` — show the bedtime screen standalone (`seconds` sets auto-hide; `0` waits for hotkey).
- `--make-portable` — create `portable.txt` next to the executable and copy your existing `config.json` there if absent.

## Checksum Verification

**Windows (PowerShell):**

```powershell
Get-FileHash BreakSleep-1.0.0-Setup.msi -Algorithm SHA256
```

**Linux:**

```bash
sha256sum -c SHA256SUMS.txt
```

**macOS:**

```bash
shasum -a 256 BreakSleep-1.0.0-macos-universal.zip
```

## License & Support

- Free for personal and commercial use — see [LICENSE](LICENSE).
- Open-source component notices — see [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).
- Bug reports and feature requests — open an issue in [GitHub Issues](https://github.com/subcook-com/break-sleep/issues/new/choose).
- Official website — [subcook.com/break-sleep/](https://subcook.com/break-sleep/).
