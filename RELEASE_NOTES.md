# Woven Companion v1.0.0 for Windows

A calm, lightweight top-edge Dynamic Notch & Floating Card productivity bar built with Tauri 2, Rust, and WebView2 for Windows 10 & Windows 11.

---

## What's Included in v1.0.0

### Top-Edge Dynamic Notch & Floating Card

- **Dynamic Edge Notch & Floating Card Modes**: Seamlessly switch between the pinned top-edge Dynamic Island notch and a compact floating card window, complete with dark & warm stone light skins.
- **Fullscreen & Overlap Auto-Hide**: Automatically tucks away behind fullscreen or notch-overlapping windows and reappears when you minimize or switch focus.
- **Modular Tabs**: Toggle only the widgets you need directly from Preferences or the Notch menu.

### Built-In Focus, Clock & Local Productivity Tools

- **Clock Styles**: Big, Classic, LED, and Flip Tiles clock styles in 12-hour or 24-hour format with optional seconds and hourly milestone greetings.
- **Focus Timers**: Integrated Pomodoro focus sprints, stopwatch, and countdown timer with Woven task duration commits.
- **Media Controls (SMTC)**: Native Windows media playback controls and source detection right inside your notch.
- **Local-First Shelf**: Rich-text scratchpad notes, pinned local apps, quick links, files, screenshot gallery, and Windows notification mirroring—all saved locally on your PC.
- **Local AI Assistant**: Supports local Ollama models alongside configured Woven assistant providers right from the notch or Hub window.

### Woven Tracker Sync & Windows Integration

- **Woven Task Sync**: Pair or sign in to sync workspace tasks, log focus hours, and view break/task updates from the Companion Hub.
- **Global Shortcuts & Tray Control**: Toggle the notch, switch modes, or reset timers from anywhere, with optional Launch on Windows Startup.

---

## Trial & Licensing (14-Day Free Trial · ₱99 After)

- **14-Day Free Trial**: Every Windows installation includes a hardware-bound 14-day free trial with full Woven Sync & Pro tools (no card required upfront).
- **₱99 After Trial**: Unlock continued Woven Cloud Sync & Companion features for **₱99** after day 14 (local clocks, timers, quick notes, and shelf tools stay usable on-device).
- Includes commercial Terms & Privacy acceptance in both the installer and Hub Preferences (`Legal & Privacy` + bundled `THIRD_PARTY_NOTICES.txt`).

---

## System Requirements & Installers

- **OS**: Windows 10 or Windows 11 (64-bit)
- **Runtime**: Microsoft Edge WebView2 (bootstrapped automatically if missing)
- **Installers**:
  - `Woven Companion_1.0.0_x64-setup.exe` _(NSIS Installer — recommended for individual users)_
  - `Woven Companion_1.0.0_x64_en-US.msi` _(MSI Installer — enterprise / silent deployment)_

---

## Checksums (SHA-256)

Replace the placeholders below with the output of `Get-FileHash "<filename>" -Algorithm SHA256` before publishing:

```text
SHA-256 (Woven Companion_1.0.0_x64-setup.exe): 38b9ed391917ed50022e61055aec693c0b9c66926f5d5eabc07bd72f018cb2d6
SHA-256 (Woven Companion_1.0.0_x64_en-US.msi): 8c0a227bd3b6760e47d9f277779e08fa0e5ee7ba1f52c7b964e6e29c07d484ca
```

---

## First-Launch Note (Windows SmartScreen)

Because v1.0.0 is an initial independent release prior to EV code-signing reputation buildup, Windows Defender SmartScreen may display _"Windows protected your PC"_ on first run. Verify the SHA-256 checksum above matches your downloaded file, then click **More info → Run anyway** once to proceed with setup.
