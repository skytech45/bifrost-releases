# Bifrost Lite and Bifrost Tunnel v1.0.8

## Faster Wi-Fi and mobile switching

Both modules now check for a changed uplink before waiting to retry a failed connection. Previously, a retry could delay detection of a new network for up to 80 seconds. A new route, address or interface resets the old delay. Retries on the same uplink wait 5 seconds, then 10, then at most 20 seconds.

The supervisor listens for link, address and route changes. If the Android network monitor is unavailable or exits, timed polling continues. Both modules check the new uplink twice with a 100 ms pause between samples.

**Any Uplink can use mobile data.** After two consecutive Wi-Fi connectivity failures, the module prefers an available mobile route for 60 seconds. Ethernet keeps priority. Choose **Wi-Fi Only** to avoid mobile data charges. Explicit network and interface selections stay in effect.

## Startup and protection

Both modules check readiness more frequently during startup and skip a fixed wait after an Android framework restart. Lite's Auto mode reuses the last verified protocol and now saves that preference atomically. A burst of network events no longer counts as multiple failed Tunnel core status checks in the same second.

Strict mode keeps app access closed while the new path is being verified. The supervisor log records when the uplink settles and when app routing and TLS pass, so you can distinguish time spent waiting for Android from tunnel startup time.

## Install or update

Install **one** ZIP in KernelSU or Magisk and reboot. Choose **Bifrost Lite** for Cloudflare WARP or **Bifrost Tunnel** for the full VPN client and WARP options. When upgrading, use the ZIP matching your installed module. Both version codes are higher than v1.0.8-rc1.

## Test coverage

Both modules passed simulated Wi-Fi and mobile handoffs, including a switch during retry backoff. Isolated Android 17 tests exercised route notifications, a simulated mobile interface and polling fallback. In one Lite reboot test on an Android 17 Pixel emulator, the uplink settled 31 seconds after the service started and app routing and TLS passed 7 seconds later. Startup time varies with network availability. The mobile interfaces were simulated. Physical carrier handoffs and a full Tunnel reboot were not tested.
