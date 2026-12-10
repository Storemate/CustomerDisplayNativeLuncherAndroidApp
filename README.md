# Customer Display Launcher: Android app

Signed release builds of the Storemate Customer Display Launcher. Source code:
https://github.com/Storemate/CustomerDisplayNativeLuncher

## Latest: 1.2 (versionCode 3)

| File | SHA-256 |
| --- | --- |
| `CustomerDisplayLauncher-1.2-release.apk` | `cf5764acd025783c4adc81baebf160259f45c84f9fafabd5929ec34c8ce433f1` |

Package: `lk.storemate.displaylauncher` · minSdk 26 (Android 8.0)

### Install
1. Copy the APK to the device and open it (allow installs from that source if asked),
   or: `adb install -r CustomerDisplayLauncher-1.2-release.apk`
2. In the POS: **Customer Display → Settings → Android Customer Display Devices → Generate Pairing Link**
   (do this in the browser of the POS terminal the display is attached to).
3. Paste the link into the launcher and tap **Pair**. The display opens on the second screen.

### Updating
Every release is signed with the same key, so a new APK installs over the old one and keeps the pairing.
If a device paired on 1.0 shows a blank display, tap **Forget this pairing** and pair again.

### What's new in 1.2
- Storemate logo on the launcher screen.
- New app icon: a customer display showing the Storemate logo (adaptive icon, works with round and
  squircle launcher masks).

### 1.1
- Upgrades an `http` server address to `https` when it matches the pairing link, which fixes a
  blank display behind a TLS-terminating proxy (mixed content).
