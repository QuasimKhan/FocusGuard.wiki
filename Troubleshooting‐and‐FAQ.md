# Troubleshooting & FAQ

### 1. Why does Accessibility turn off after a few hours on Xiaomi, Vivo, Oppo, or Samsung?
Aggressive OEM battery managers sometimes kill background services when a device enters deep sleep. To prevent this:
- Open **Android Settings → Apps → FocusGuard → Battery** and set it to **Unrestricted** (or **No restrictions**).
- On MIUI / HyperOS / ColorOS, lock **FocusGuard** in the Recent Apps overview and enable **Autostart**.

### 2. Why can't I toggle Accessibility ON after installing the APK?
Android 13+ restricts Accessibility permissions for sideloaded APKs by default. Go to **Settings → Apps → FocusGuard → `⋮` (top right) → Allow restricted settings**, then return to Accessibility settings. See [Installation & Setup](Installation-and-Setup) for screenshots and steps.

### 3. Can someone bypass an active Daily Auto-Lock Window by changing the phone's clock?
No. Once a Daily Auto-Lock Window begins, FocusGuard anchors the remaining duration against Android's monotonic uptime clock (`SystemClock.elapsedRealtime()`) and guards the **Date & Time** settings screen while a lock is active.

### 4. How do I uninstall FocusGuard if Strict Lock is active?
During an active Strict Lock, FocusGuard protects itself against impulsive uninstallation. To uninstall intentionally:
1. Open the **Armor** tab and tap **Start Unlock Cooldown**.
2. Wait until the cooldown timer completes (`00:00:00`).
3. Disable **Device Admin** (if enabled) in **Settings → Security → Device admin apps**, then uninstall FocusGuard normally.