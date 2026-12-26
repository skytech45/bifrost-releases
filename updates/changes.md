# Bifrost Tunnel and Lite v1.0.5

Choose **Tunnel** for Firefox VPN and WARP options or **Lite** for Cloudflare WARP only.

Install one module per Android system. Both manage system-wide routes and a firewall. Flash the matching ZIP over the same variant, reboot and check **Uplink → Connection protection**. Upgrades retain the saved mode. New installs default to **Strict**.

## Startup recovery

Both modules check for a missing startup watcher after Android finishes booting. The extra checks run at about 3, 15, 45 and 120 seconds. They reattach to a running supervisor without interrupting a working VPN, or start the supervisor if it was lost. Manual stops during the current boot, disabled autostart and module removal cancel recovery. No battery settings or memory limits are changed.

To use this feature, turn on **Early-Boot Autostart**. The root manager must run the module hooks. If the system skips every hook or terminates every recovery process, the module cannot start itself. On Tunnel, finish setup first.

## Connection behavior

- **Strict** keeps the IPv4 and IPv6 firewall active even after **Seal Bridge** or with autostart off. Apps wait for the tunnel DNS and TLS checks and a second check of the system routing policy. Direct app bypasses and direct WARP rules are disabled. Closing the tunnel can interrupt network ADB access.
- **Pause** permits direct access, including during outages. To restore ordinary internet intentionally, select **Pause**, save the policy and stop the bridge. If the WebUI is inaccessible, disable the module locally in the root manager and reboot.
- **Early-Boot Autostart** controls whether the VPN starts on reboot. If enabled, it reconnects even after a previous manual stop.

The supervisor samples the uplink twice about one second apart, then checks the marked route. It no longer waits for Android boot completion. After the tunnel passes verification, it enables DNS redirection if configured and checks the app path. A routine boot notification leaves healthy routes intact.

## Scope

Tunnel uses the ordinary network during initial account setup. Finish setup before relying on Strict mode. On subsequent boots, protection starts when the root manager executes the early hook. Lite has no account setup step. The firewall permits loopback, network configuration traffic, marked root upstream sockets and root checks through the tunnel. The network and VPN provider can still see the source of the VPN connection.

These are device output rules. They do not cover tethered clients, the period before module hooks run, other privileged software changing the rules, or a disabled module. If the dashboard says **Firewall unconfirmed**, do not rely on the kill switch. The routing fallback for app UIDs requires kernel support for UID ranges.

## Verification

Check the Bridge firewall indicator, the active tunnel and the latest verification result. The supervisor log uses seconds since Android startup. A successful start ends with `app routing and TLS verified`. The local checks run independently of optional monitoring.

The new recovery scripts were tested with isolated processes in an Android emulator. Results on physical devices with manufacturer-specific battery management may vary.
