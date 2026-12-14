# Woven Companion Desktop (`/clock`) — $0 Licensing & 14-Day Trial Guide

You can legally ship Woven Companion for Windows with a strict 14-day free trial at **$0 upfront cost**.

## 1. Free ($0) Licensing & Compliance Stack

1. **Your Own Commercial EULA ($0)**:
   - Bundled in `src-tauri/windows/WOVEN_TERMS_AND_PRIVACY.rtf` (shown in the Windows NSIS/MSI installer) and `src/utils/legalCompliance.ts` (shown in Hub → Preferences → Legal & Privacy).
   - Governs the 14-day trial and requires an active Pro/Scale workspace plan for continued cloud sync after day 14.
2. **Open-Source Attribution ($0)**:
   - Tauri, React, Vite, Tailwind, Lucide, `ed25519-dalek`, `sha2`, `windows`, and `reqwest` are MIT / ISC / Apache-2.0, which explicitly permit closed-source commercial apps.
   - `src-tauri/windows/THIRD_PARTY_NOTICES.txt` is automatically packaged via `bundle.resources` in `src-tauri/tauri.conf.json` and viewable in-app under **Legal & Privacy → Notices**.
3. **Windows Distribution & Signing on a $0 Budget**:
   - **Start today ($0)**: Ship your `.exe` / `.msi` from GitHub Releases alongside its published SHA-256 checksum (`sha256sum`) and a VirusTotal link. Early users click **More info → Run anyway** once until Windows SmartScreen builds download reputation.
   - **Free OSS signing ($0)**: If you ever open-source the thin desktop shell under MIT/GPL (keeping your Woven backend & trial enforcement proprietary), **SignPath.io** provides free Windows code signing for verified open-source projects.
   - **Upgrade once revenue starts**: Register a **$19 one-time** Microsoft Partner Center (Individual) account for Microsoft Store MSIX distribution (Microsoft signs the package for you) or use **Microsoft Trusted Signing (~$9.99/mo)**.

## 2. How the Integrated 14-Day Trial Works in `/clock`

- **Rust Guard (`src-tauri/src/trial_guard.rs`)**:
  - Reads Windows `MachineGuid` + `ProductId` from HKLM and hashes them locally with SHA-256 (`compute_device_hash`). Raw IDs never leave the PC.
  - Calls `POST /api/companion/trial/activate` on your Woven server, verifies the returned **Ed25519** signed token, and seals `{ token, lastSeenUtc }` with Windows **DPAPI** (`CryptProtectData`) inside `companion.entitlement.bin`.
  - Grants a **48-hour offline lease** when disconnected and blocks system clock rollbacks (`> 10 min`).
- **UI & Grace Behavior (`src/App.tsx`, `src/components/HubWindow.tsx`, `src/components/SettingsDrawer.tsx`)**:
  - Shows remaining trial days or active Pro status cleanly in Hub Preferences and Settings.
  - After day 14 expires, local timers, quick notes, and shelf tools stay usable while cloud sync & Pro features show an **Upgrade to Pro** CTA linking to `/pricing`.

## 3. Production Release Checklist

1. Generate a persistent Ed25519 private key on your Woven server:
   `openssl genpkey -algorithm ed25519 -out private.pem`
   and set `COMPANION_ED25519_PRIVATE_KEY` in your server secrets.
2. Fetch `publicKeyRawBase64` from `GET /api/companion/license/public-key`.
3. Build your Windows release binary on Windows with:
   `WOVEN_COMPANION_PUBLIC_KEY_B64="<publicKeyRawBase64>" npm --prefix clock run tauri build`
   (or paste it into `EMBEDDED_PUBLIC_KEY_B64` in `clock/src-tauri/src/trial_guard.rs`).
4. Run Supabase migration `supabase/migrations/0018_companion_device_trials.sql`.

## 4. Distributing the Built Installer for Free ($0)

After running `npm --prefix clock run tauri build` on Windows, Tauri outputs:

- NSIS setup `.exe` (recommended for 99% of users): `clock/src-tauri/target/release/bundle/nsis/Woven Companion_1.0.0_x64-setup.exe`
- MSI bundle (enterprise): `clock/src-tauri/target/release/bundle/msi/Woven Companion_1.0.0_x64_en-US.msi`

1. Generate the SHA-256 checksum on PowerShell (`Get-FileHash "Woven Companion_1.0.0_x64-setup.exe" -Algorithm SHA256`) or Git Bash (`sha256sum ...`).
2. Create a free public **GitHub Release** (`v1.0.0`) on GitHub (never commit `.exe`/`.msi` binaries into your Git branch or Vercel serverless bundle) and attach the `.exe` (and optional `.msi`).
   - GitHub gives you a permanent HTTPS CDN URL with unlimited public download bandwidth:
     `https://github.com/<your-org>/<your-repo>/releases/latest/download/Woven.Companion_1.0.0_x64-setup.exe`
3. Set `COMPANION_WINDOWS_DOWNLOAD_URL` (and optionally `COMPANION_WINDOWS_MSI_URL`, `COMPANION_WINDOWS_SHA256`, `COMPANION_VERSION`) in your Woven server environment (or Vercel project environment variables).
4. Once configured, clicking **Download for Windows** or **Try for 14 Days** on `/companion` automatically starts the `.exe` download immediately and opens a compact post-download guide (SHA-256 copy + Windows SmartScreen tip).
