# Bifrost Lite and Bifrost Tunnel v1.0.7

## Firewall recovery after restart

Both modules check the live IPv4 and IPv6 firewall rules again after installing them. If Android drops a rule, the supervisor restores the app UID barriers, cancels the previous connectivity check and verifies the new path before reopening app traffic. These repairs can start while the selected uplink is still offline.

The startup helper checks for a missing watcher at intervals of up to 15 seconds during the first two minutes after Android reports that boot is complete. A temporary failure to read the Android system process ID no longer triggers a tunnel restart.

If both startup processes are lost later, opening the WebUI can restart supervision when setup is complete and both autostart and the VPN are enabled. This respects a manual stop, disabled autostart and disabled or removed modules. A normal command-line status query stays read-only.

The WebUI retries a failed firewall check once. If either family remains unconfirmed, the warning takes priority over cached connection state. Lite also clears its old exit address while offline. Mobile Data mode recognizes additional Android IPv4 translation interfaces, including `v4-ccmni0` and `v4-pdp0`.

## Installation and checks

Install the ZIP matching your existing module in KernelSU or Magisk, then reboot. Keep Strict protection selected. Wait for **Kill switch on** and a verified connection. A mobile-only selection still requires a compatible mobile route.

If the warning persists, check root access and the **Logs** tab. The root manager must run at least one startup hook for unattended protection. If it skips every hook, opening the WebUI can help restore a previously enabled session, but protection before recovery cannot be assumed.

## Verification

Lite upgraded from v1.0.6 Enhanced on an Android 17 Pixel 10 Pro XL emulator with KernelSU. In one reboot test, the supervisor started at 18 seconds, detected Wi-Fi at 51 seconds and switched to Ethernet at 60 seconds. App routing and TLS passed at 66 seconds without opening the WebUI. A separate unprivileged HTTPS request to GitHub returned HTTP 200 with a verified certificate.

Both variants passed isolated Android 17 checks for missing IPv4 and IPv6 firewall rules, cancellation of stale verification and selection of a simulated `v4-ccmni0` uplink. Only Lite was installed for the Android 17 reboot test. Physical carrier networks remain untested.
