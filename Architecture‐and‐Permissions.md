# Architecture & Permissions

FocusGuard is built with **100% native Kotlin** and **Jetpack Compose** (Material 3) with zero third-party analytics, crash-reporting, or ad SDKs.

## Key Components

| File / Component | Responsibility |
| :--- | :--- |
| `MainActivity.kt` | Jetpack Compose dashboard (`Apps`, `Web`, `Study OS`, `Armor`), confirmation dialogs, and responsive layouts |
| `FocusAccessibilityService.kt` | Monitors foreground window events to enforce app blocks, 15s pauses, Shorts/Reels exits, and Settings watchdog rules |
| `DnsVpnService.kt` & `DomainBlocklist.kt` | Local loopback `VpnService` that parses DNS queries and drops blocked or wildcard-matched domains |
| `FocusPrefs.kt` | Encrypted/private `SharedPreferences` state manager for app modes, schedules, Strict Lock cooldowns, and monotonic uptime anchors |
| `ScheduleCoordinator.kt` | Manages `AlarmManager` exact schedule boundary transitions and timezone/boot recovery |
| `FocusDeviceAdminReceiver.kt` | Optional `DeviceAdminReceiver` warning before deactivation |
| `UpdateChecker.kt` | Queries `api.github.com/repos/quasimkhan/FocusGuard/releases/latest` every 24h for new releases |

## Building from Source
```bash
git clone [https://github.com/quasimkhan/FocusGuard.git](https://github.com/quasimkhan/FocusGuard.git)
cd FocusGuard
./gradlew --no-daemon testDebugUnitTest assembleDebug