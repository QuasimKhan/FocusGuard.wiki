# Local DNS & Web Shield

The **Web** tab uses Android's `VpnService` API to create a **local loopback DNS filter** directly on your device.

## How It Works
1. **100% On-Device Packet Inspection:** FocusGuard intercepts only outbound DNS lookup packets (UDP port 53) locally in RAM. **Zero internet traffic ever leaves your phone to any external VPN server.**
2. **Built-in Domain Blocklist + Mirror Engine:** Blocks adult content domains and known mirror variations automatically when enabled.
3. **Custom Domains & Wildcards:** Add specific websites (e.g., `reddit.com`) or wildcard patterns (e.g., `*shorts*`) to block them system-wide across all browsers and apps.

## Privacy & Battery Impact
- Because non-DNS traffic bypasses the local tunnel, internet download/upload speeds are unaffected and battery usage remains negligible.
- Custom domain rules are stored exclusively in local `SharedPreferences` on your device.