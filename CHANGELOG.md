# Changelog

## v1.0.0 — Initial Public Release

- **Windows 10 / 11 (x64) — Stable:**
  - Native Rust + Win32 GUI utility (no Electron, no external GUI libraries).
  - Full-screen break countdown with temporary keyboard/mouse input lock and configurable blackout windows.
  - Non-blocking "Time to Sleep" bedtime overlay dismissed with a configurable global hotkey (`Ctrl+Shift+Q` by default) and optional reshow reminders.
  - Per-user multilingual MSI installer (~1.5 MB) with 11 embedded language transforms (`en`, `de`, `es`, `fr`, `pl`, `pt-BR`, `pt-PT`, `ru`, `uk`, `zh-CN`, `zh-TW`), no admin rights required.
- **macOS 11+ Universal (`arm64` + `x86_64`) — Beta:**
  - Cross-compiled `.app` bundle packaged as `BreakSleep-1.0.0-macos-universal.zip`.
- **Linux (`amd64` and `arm64`) — Beta:**
  - Packaged as `.deb` and `.tar.gz` archives (`X11`/`XWayland`).
- **Common features:**
  - 100% offline, zero telemetry, no accounts, no ads.
  - Strict `config.json` validation with atomic writes.
  - Portable mode via `portable.txt` or `--make-portable`.
  - CLI diagnostics: `--version`, `--help`, `--check`, `--break [seconds]`, `--bedtime [seconds]`, `--make-portable`.
