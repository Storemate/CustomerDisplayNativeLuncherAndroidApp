# Customer Display Launcher: Android app

Signed release builds of the Storemate Customer Display Launcher. Source code:
https://github.com/Storemate/CustomerDisplayNativeLuncher

## Latest: 1.1 (versionCode 2)

| File | SHA-256 |
| --- | --- |
| `CustomerDisplayLauncher-1.1-release.apk` | `7de241392dc9cbdd56da58b10806693e176ed14799465ad344e9e9415edf05c2` |

Package: `lk.storemate.displaylauncher` · minSdk 26 (Android 8.0)

### Install
1. Copy the APK to the device and open it (allow installs from that source if asked),
   or: `adb install -r CustomerDisplayLauncher-1.1-release.apk`
2. In the POS: **Customer Display → Settings → Android Customer Display Devices → Generate Pairing Link**
   (do this in the browser of the POS terminal the display is attached to).
3. Paste the link into the launcher and tap **Pair**. The display opens on the second screen.

### Updating
1.1 is signed with the same key as 1.0, so it installs over 1.0 and keeps the pairing.
If a device paired on 1.0 shows a blank display, tap **Forget this pairing** and pair again.

### What's new in 1.1
- Upgrades an `http` server address to `https` when it matches the pairing link, which fixes a
  blank display behind a TLS-terminating proxy (mixed content).
