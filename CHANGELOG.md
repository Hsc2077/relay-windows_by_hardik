# Releases

## 0.3.0 — Gesture controller capabilities and display controls

- Reports real media, audio, monitor, window, and brightness capabilities to the Android controller.
- Adds monitor layout and supported Windows projection modes, with a 15-second preview/keep/revert flow.
- Adds app-window placement and supported DDC/CI or internal-panel brightness controls.
- Adds authenticated phone-layout backups, persistent PC storage, and restore-copy support after a phone reinstall.
- Supports the separately supplied Android 0.3 gesture interface and editable portrait/landscape control layouts.
- Public release remains Windows binaries/documentation only; no application source, browser frontend, debug symbols, or Android APK.
- Resolution/orientation are information only. Physical display writes and cutout behavior require hardware testing.

## 0.2.1 — Windows public distribution

- Portable Windows x64 desktop companion.
- Nearby phone list, Windows-approved passkeys, remembered reconnects, and Forget device.
- Compatible with the separately supplied Relay 0.2 Android app.
- Windows-only package: no Android APK, application source, debug symbols, or browser-preview assets.
- Pairing guide replaces the private build's browser-preview button.
- The .NET runtime and native dependencies are bundled in the executable.

Saved 0.2 pairings are preserved for the same Windows user. First-time connections still require a Windows-approved passkey.
