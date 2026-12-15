# Relay for Windows

A Windows companion for controlling your laptop's media, sound, and supported display settings from the Relay Android app.

**[Download Relay for Windows (x64)](https://github.com/Hsc2077/relay-windows_by_hardik/releases/latest/download/Relay-Windows-x64.zip)** · [All releases](https://github.com/Hsc2077/relay-windows_by_hardik/releases)

This is a **Windows binary distribution repository**. Application source code and the Android APK are not published here.

## Install

1. Download and extract `Relay-Windows-x64.zip`.
2. Open `Relay.Companion.exe`. No separate .NET installation is required.
3. Allow Relay through Windows Firewall on your trusted **Private** network when prompted.
4. Open the separately supplied Relay Android app on your phone. Keep both devices on the same local network.
5. Select the phone in the Windows device list and click **Pair selected phone**.
6. Enter the displayed six-digit passkey on the phone.

Close any older Relay companion before starting this version. The download is a portable, personally built Windows app; it is not signed with a commercial Windows code-signing certificate.

## Features

- Nearby Android device discovery on the local network.
- Windows-approved pairing with a device-specific, time-limited passkey.
- Remembered reconnects without another passkey, including after restarting the companion.
- **Forget device** to immediately revoke saved access. Connecting afterward requires fresh Windows approval and pairing.
- Encrypted, certificate-pinned connections from the Relay Android app.
- Windows media app selection, playback controls, supported seeking, master volume/mute, audio output selection, and audio-session volume through the Android remote.
- Monitor layout, supported Windows display topologies, moving app windows to a monitor, and brightness when the hardware exposes a working control.
- A 15-second keep/revert preview for display-mode changes.
- Capability-driven control discovery and authenticated layout backups for the Relay 0.3 Android controller.

The Windows app manages devices and connections; the touch controls are in the separately supplied Relay 0.3 Android app. Its controller uses vertical category swipes, horizontal page swipes, an editable control grid, and phone/PC layout persistence. The public Windows package contains no Android APK or browser-preview frontend.

## Requirements and connectivity

- Windows 10 version 2004 or newer, **x64**.
- A compatible Relay Android companion, distributed separately.
- A trusted private local network. Ethernet-connected laptops work when reachable from the phone's network.

Automatic discovery uses UDP **48722**. Android control traffic uses HTTPS/TCP **48723**. TCP **48721** provides health information for manual address lookup. If discovery is filtered, enter the laptop's private IPv4 address in the Android app.

Phone hotspots and USB tethering can provide the same network transport, depending on device/network policies; these have not been verified on a physical phone in this release. Bluetooth transport and resolution/orientation changes are not implemented. Monitor-mode and brightness controls appear only when Windows reports support. Deck can hold existing library controls; custom macros are deferred.

## Saved devices and privacy

Pairings are stored for your Windows user in `%LOCALAPPDATA%\Relay`, separately from the downloaded program. Updating the Windows executable preserves these pairings. Layout backups are stored separately in `%LOCALAPPDATA%\Relay\layouts.json`. After reinstalling Android, approve the new device and use Layouts → Restore copy on the phone to recover a backup.

Selecting **Forget device** revokes that phone's previous credential and any pending pairing request. It may pair again only after fresh approval in Windows. Closing the Windows window stops the companion; it does not install a service or an automatic startup entry.

Use a trusted local network for first pairing. You can compare the certificate fingerprint in Windows **Connection help** with the laptop details in Android. Do not expose Relay's ports directly to the internet.

## Support and validation

Use [Issues](https://github.com/Hsc2077/relay-windows_by_hardik/issues) for problems. Include the Windows version, Relay version, and steps to reproduce. Do not upload pairing data, credentials, or private logs.

Discovery, pairing, persistence, revocation, media/audio APIs, certificate pinning, authenticated layout backup, and real monitor enumeration have been tested. Display preview timing and rollback were checked with a fake display controller; no physical monitor arrangement was changed during those tests. Physical-phone cutouts/rotation, real display-mode changes, window movement, brightness writes, router discovery, and hotspot/USB tethering still need device testing.

Relay is closed source. See [LICENSE.txt](LICENSE.txt). Included Microsoft runtime components retain their respective licenses, supplied in the Windows download.


You can always reach out to me on linkedin for any queries: https://www.linkedin.com/in/hsethia3

A project by Hardik Sethia
