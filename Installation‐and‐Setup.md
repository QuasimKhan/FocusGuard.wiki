# Installation & First-Time Setup

## 1. Where to Download FocusGuard

Choose any of the official distribution channels below (all use the exact same signing certificate, so updates install cleanly in place):

- **Direct APK (GitHub Releases):** Download the latest `FocusGuard-v*-Quasim.apk` from [GitHub Releases](https://github.com/quasimkhan/FocusGuard/releases/latest).
- **Indus Appstore (PhonePe):** Search for **FocusGuard** on Indus Appstore for one-click installation and automatic store updates.
- **Obtainium (Auto-Updates from GitHub):** Add `https://github.com/quasimkhan/FocusGuard` in [Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/quasimkhan/FocusGuard) to track new releases automatically.

---

## 2. Enabling Accessibility on Android 13, 14, and 15+

When installing an APK outside Google Play, Android disables the Accessibility toggle by default under **Restricted Settings**. Follow these three steps once after installation:

1. Open **FocusGuard** and tap **Open Accessibility settings** on the warning banner (or go to **Android Settings → Accessibility → FocusGuard**).
2. If you see a popup saying *"Restricted setting — For your security, this setting is currently unavailable"*, tap **OK**.
3. Open **Android Settings → Apps → See all apps → FocusGuard**, tap the **three-dot menu (`⋮`)** in the top-right corner, and tap **Allow restricted settings** (authenticate with your fingerprint or PIN).
4. Return to **Settings → Accessibility → FocusGuard** and toggle **Use FocusGuard** **ON**.

---

## 3. Recommended Optional Permissions

| Permission | Purpose | Required? |
| :--- | :--- | :--- |
| **Accessibility Service** | Detects blocked apps, Shorts/Reels, and protected Settings screens | **Yes** (Core blocking) |
| **Local VPN Permission** | Runs the on-device DNS firewall for websites and adult content | Only if using the **Web** tab |
| **Alarms & Reminders** | Triggers exact Daily Auto-Lock Window start and end boundaries | Recommended for **Study OS** |
| **Notifications** | Sends study timer completions, schedule alerts, and comic nudges | Optional |
| **Device Admin** | Adds a deactivation warning during active focus locks | Optional (Extra armor) |