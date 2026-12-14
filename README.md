# Woven Companion — Tauri 2 Desktop Clock & Productivity Timer

**Woven Companion** is a standalone, floating, frameless, always-on-top Windows desktop clock and productivity timer built with **Tauri 2 (Rust)**, **React 19 + TypeScript**, and **Tailwind CSS v4** inside the `clock/` workspace.

---

## Architecture Overview

### Timestamp-Based Timer Engine (Zero Drift)

Both the Rust backend (`src-tauri/src/timer.rs`) and TypeScript engine (`src/utils/timerEngine.ts`) compute durations from wall-clock timestamps rather than decrementing JavaScript interval counters:

- **Stopwatch**: `accumulatedMs + (nowMs - startedAtMs)` when running.
- **Countdown**: `max(0, endsAtMs - nowMs)` when running; persists `remainingAtPauseMs` on pause.
- **Pomodoro**: `max(0, endsAtMs - nowMs)` with automatic transitions between `Focus`, `Short Break`, and `Long Break`, cycle tracking, and configurable auto-start behavior.
- **Boot & Sleep Recovery**: `reconcile_state_on_boot` checks stored deadlines at startup or wake and fires completion notices for timers that expired while closed.
- **Background Supervisor**: A Rust thread ticks every 250ms independently of window visibility (`hide` to tray never interrupts active timers), emits `companion://state-sync` and `companion://timer-completed` events across both `main` and `hub` windows, updates the Windows system tray tooltip, and triggers OS desktop notifications.

### Desktop Integration (`src-tauri/`)

- **Frameless Floating Widget (`main`) & Secondary Window (`hub`)**: Configured in `src-tauri/tauri.conf.json` with `decorations: false`, `transparent: true`, `alwaysOnTop: true`, and `resizable: true` (plus frameless corner resize dragging).
- **System Tray (`src-tauri/src/tray.rs`)**: Left-click toggles visibility; context menu provides **Show Widget**, **Hide Widget**, **Start / Resume Timer**, **Pause Timer**, **Reset Timer**, **Switch Compact / Expanded**, **Open Tasks & Preferences**, and **Quit Woven Companion**. Closing a window hides it to the tray rather than killing active timers.
- **Global Shortcuts (`src-tauri/src/shortcuts.rs`)**: Default bindings (`CommandOrControl+Shift+Space`, `CommandOrControl+Shift+S`, `CommandOrControl+Shift+R`) with pre-validation and automatic rollback if registration fails.
- **Persistence (`tauri-plugin-store`)**: Saved atomically in `companion-state.json` for timers, presets, preferences, linked task, and Woven auth session.
- **Windows Autostart (`tauri-plugin-autostart`)**: Optional launch on startup with `--minimized` flag so it starts quietly in the tray.
- **Narrow Capabilities (`src-tauri/capabilities/default.json`)**: Scoped strictly to `main` and `hub` windows.

### Woven Backend Integration (`src/services/wovenApi.ts` & `src/services/supabaseRest.ts`)

- **Google / Browser Handoff (`Connect via Browser (Google / SSO)` & Pairing Codes):**
  - Clicking **Connect via Browser (Google / SSO)** in `hub` invokes Rust's `companion_start_browser_auth` (`127.0.0.1:<port>/callback`), opening Woven in the user's real desktop browser so Google OAuth works outside WebView2 restrictions.
  - Signing in to Woven in the browser (or clicking **Connect Desktop Clock** from Woven's top-right user menu) generates a single-use, 5-minute pairing code (`WVN-XXXX-XXXX-XXXX`, or `WVN2.<payload>` on static hosts) via `POST /api/auth/companion-link`, which the Companion redeems via `POST /api/auth/companion-link/exchange`.
- **Direct Email & Password Login:** Also supports `/api/auth/login` (`includeBearerToken: true`) or Supabase Auth password grant (`/auth/v1/token?grant_type=password`).
- **Task Fetching & Time Logging:**
  - Google / Supabase sessions query and patch Supabase PostgREST (`tasks`, `projects`, `users`, `workspaces`) using auto-refreshed Supabase tokens, respecting Postgres Row-Level Security policies.
  - Express sessions fetch from `/api/tasks` and commit tracked time via `POST /api/tasks`.

---

## Setup & Development

### Prerequisites (Windows Build Machine)

1. **Node.js 20+** and **npm 10+**
2. **Rust toolchain** (`rustup` + stable MSVC target `x86_64-pc-windows-msvc`)
3. **Microsoft C++ Build Tools** (Desktop development with C++)
4. **Microsoft Edge WebView2 Runtime** (pre-installed on Windows 10/11)

### Install & Run Frontend Preview

```bash
cd clock
npm install
npm run test      # Run timerEngine, wovenClient & supabaseRest unit tests
npm run lint      # TypeScript check (tsc --noEmit)
npm run build     # Production Vite bundle
npm run dev       # Start Vite frontend on http://localhost:1420
```

### Run Native Tauri 2 Desktop App (Development)

```bash
cd clock
npm run tauri dev
```

### Build Windows Installer (`.exe` NSIS & `.msi`)

```bash
cd clock
npm run tauri build
```

Artifacts will be generated under:

- `clock/src-tauri/target/release/bundle/nsis/Woven Companion_1.0.0_x64-setup.exe`
- `clock/src-tauri/target/release/bundle/msi/Woven Companion_1.0.0_x64_en-US.msi`

> **Environment Limitation Note:** In Linux container environments without the Rust toolchain (`cargo`/`rustc`), Windows MSVC linker, or WebView2/GTK display server, native `.exe`/`.msi` compilation cannot execute directly inside the container; all Rust source files, Tauri 2 manifests, capabilities, and frontend builds are verified via TypeScript/Vite/unit-test checks and browser UI inspection, while native compilation (`cargo check` / `npm run tauri build`) should be executed on Windows.

### Troubleshooting Windows Build Errors

#### `An Application Control policy has blocked this file. (os error 4551)`

Cargo compiles and executes unsigned helper binaries (`build_script_build.exe`) inside `clock/src-tauri/target/release/build/...` for crates like `quote`, `serde`, and `thiserror`. On Windows 11, **Smart App Control**, **Windows Defender Application Control (WDAC)**, or **AppLocker** can block those unsigned build-script executables (`ERROR_SYSTEM_INTEGRITY_POLICY_VIOLATION`):

1. **Identify the blocking policy:** Check **Event Viewer → Applications and Services Logs → Microsoft → Windows → CodeIntegrity → Operational** (Event IDs `3076`/`3077`) or **AppLocker → EXE and DLL** (`8004`).
2. **If on a managed/corporate PC (WDAC / AppLocker):** Move Cargo's target directory into an IT-approved developer path via `CARGO_TARGET_DIR`:
   ```powershell
   $env:CARGO_TARGET_DIR = "C:\Dev\cargo-target"
   npm.cmd run tauri build
   ```
   _(If no local path is allowlisted, request a WDAC developer exception from IT or build the Windows `.exe`/`.msi` via a clean Windows VM or CI runner such as `windows-latest`.)_
3. **If on a personal Windows 11 PC (Smart App Control):** Open **Windows Security → App & browser control → Smart App Control settings**. Turning Smart App Control **Off** allows unsigned Rust `build.rs` executables to run (note: disabling Smart App Control is permanent until Windows is reset). Defender folder exclusions / Dev Drive alone do not bypass Smart App Control or WDAC.

---

## Verification & Testing Checklist

### 1. Timer Accuracy & Timestamp Math

- [ ] Start **Stopwatch**, note time, minimize/hide to tray for 30s, reopen, and verify elapsed time matches wall-clock duration without drift.
- [ ] Record multiple laps and verify split + cumulative times align; click **Reset** and confirm laps and elapsed time clear.
- [ ] Select a **Countdown** preset (`5m`, `15m`, `25m`, etc.) and set a custom `HH:MM:SS` duration; pause, wait 10s, resume, and verify `endsAtMs` preserves exact remaining time.
- [ ] Edit countdown presets (rename, add, delete) and confirm changes persist across restarts.
- [ ] Run **Pomodoro** Focus session to `00:00` and verify automatic transition to Short Break (and Long Break after configured cycles), desktop notification delivery, and audio chime.

### 2. Persistence & Recovery

- [ ] Start a 10-minute Countdown or Pomodoro session, **Quit** Woven Companion via Tray → **Quit Woven Companion**, wait 15s, relaunch, and confirm remaining time adjusted accurately for the closed interval.
- [ ] Start a 10-second Countdown, immediately **Quit**, wait 15s, relaunch, and confirm boot reconciliation marks the countdown complete and fires a completion notification.

### 3. Floating Window, Compact/Expanded & Tray Lifecycle

- [ ] Drag the widget from the title bar across monitors and resize from the bottom-right corner grip.
- [ ] Toggle **Always on Top** (`Pin` button) and confirm the widget stays above other Windows apps when active.
- [ ] Switch between **Compact** and **Expanded** layout modes and **Dark** / **Light** themes.
- [ ] Click the title bar **Hide (`-`)** button or press `Alt+F4` / close window: verify the widget hides to the Windows System Tray without stopping the active timer, and tray tooltip shows live status.
- [ ] Right-click the tray icon and test **Show Widget**, **Hide Widget**, **Start / Resume Timer**, **Pause Timer**, **Reset Timer**, **Open Tasks & Preferences**, and **Quit Woven Companion**.

### 4. Global Shortcuts & Startup

- [ ] While another Windows application is focused, press `Ctrl+Shift+Space` to toggle widget visibility, `Ctrl+Shift+S` to start/pause, and `Ctrl+Shift+R` to reset.
- [ ] Update a shortcut in **Settings** or **Hub → Shortcuts**, test invalid syntax rejection (e.g., single key `S` without modifier), and confirm rollback keeps prior shortcuts working.
- [ ] Enable **Launch on Windows startup**, verify startup registry entry, and confirm `--minimized` starts the app in the system tray.

### 5. Woven Task Integration (Google Browser Handoff & Email/Password)

- [ ] Open **Tasks & Preferences** (`hub` window), enter Woven server URL (`http://localhost:3000`), and click **Connect via Browser (Google / SSO)**. Confirm the browser opens Woven, sign in with Google, and verify the browser redirects back to `127.0.0.1` and logs the companion in automatically.
- [ ] Alternatively, sign in to Woven in any browser, open **Account Menu → Connect Desktop Clock**, copy the `WVN-XXXX-XXXX-XXXX` pairing code, paste it in **Google / Browser Code → Pairing code**, and click **Connect Code**.
- [ ] Select an active task, run a timer for >= 10s (or complete a Pomodoro Focus session), click **Log Time**, and confirm `actualHours` and `timeLogs` update in Woven (Supabase for Google/Supabase accounts, or `/api/tasks` for Express accounts).
