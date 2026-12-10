# Customer Display Launcher: Android app

Signed release builds of the Storemate Customer Display Launcher. Source code:
https://github.com/Storemate/CustomerDisplayNativeLuncher

## Latest: 1.3 (versionCode 4)

| File | SHA-256 |
| --- | --- |
| `CustomerDisplayLauncher-1.3-release.apk` | `12122143696852993abced592fa8bc2445fe50d442b0ed9d41f421b2c9e5ef45` |

Package: `lk.storemate.displaylauncher` · minSdk 26 (Android 8.0)

### Install
1. Copy the APK to the device and open it (allow installs from that source if asked),
   or: `adb install -r CustomerDisplayLauncher-1.3-release.apk`
2. In the POS: **Customer Display → Settings → Android Customer Display Devices → Generate Pairing Link**
   (do this in the browser of the POS terminal the display is attached to).
3. Paste the link into the launcher and tap **Pair**.
4. When asked, allow **Display over other apps** for the launcher. This is what lets the display
   run on the second screen with the app closed. Also allow notifications.
5. Optional, for automatic updates: tap **Check for updates** once and allow **Install unknown apps**
   for the launcher.

After that the display runs in the background and starts again every time the device boots. You do
not need to open the app.

### Updating
Releases are signed with the same key, so a new APK installs over the old one and keeps the pairing.
With **Update automatically** on (the default) the app checks GitHub Releases every 6 hours,
downloads the newer APK, verifies its checksum and installs it. The first automatic update needs one
tap on the system's "Update this app?" prompt. After that, Android 12 and later apply updates
without a prompt, because the launcher is then the installer of record. Older Android versions
always show the prompt.

### What's new in 1.3
- Runs in the background (foreground service with a small notification) and starts on boot.
- Automatic updates from GitHub Releases, on by default, with a **Check for updates** button.
- Switches for "Start when the device boots" and "Update automatically".
- The display is now an overlay window on the secondary display instead of belonging to the app screen.

### 1.2
- Storemate logo on the launcher screen and a new app icon.

### 1.1
- Upgrades an `http` server address to `https` when it matches the pairing link, which fixes a
  blank display behind a TLS-terminating proxy (mixed content).
