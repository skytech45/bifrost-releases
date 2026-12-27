# Bifrost Lite and Bifrost Tunnel v1.0.6

## Faster WARP fallback

Automatic WARP selection gives the first MASQUE attempt eight seconds to establish a tunnel. If discovery fails early or reaches that limit, WireGuard gets the next turn. A working connection cancels the deadline. If neither transport connects, Auto can still try HTTP/3 and wider scans.

The eight seconds cover initial gateway discovery. Network startup, process changes, WireGuard negotiation and verification take additional time. Lite still remembers the last successful protocol. Manually selected Lite protocols stay fixed.

## Android DNS fix

Some Android networks supply a private IPv4 address as their DNS server. With Strict protection and DNS interception enabled, Android could send those queries toward the physical interface, where the kill switch blocked them. Chrome then reported `DNS_PROBE_FINISHED_BAD_CONFIG` even though the tunnel passed its checks.

Both modules now select the tunnel before redirecting those queries and check that the firewall still blocks other private destinations. The two-stage DNS and TLS checks and IPv4 and IPv6 kill switch remain in place. Pause mode and configurations with DNS interception disabled retain their previous LAN routing.

## Installation

Install **one** ZIP through KernelSU or Magisk and reboot. Update the same variant you already use. Choose **Lite** for Cloudflare WARP or **Tunnel** for the full VPN client with WARP options. For automatic fallback, keep Lite on **Auto** or enable WARP in Tunnel. Saved protection settings are preserved.

Strict protection blocks app internet while connecting, after a manual stop and during outages. On Tunnel, complete initial setup first. Protection starts when the root manager runs the module hooks. The rules cover device traffic and do not cover tethered clients. Monitoring remains opt-in.

## Verification

Tested on an Android Studio x86_64 Pixel 10 Pro XL virtual device with Strict protection. During a simulated MASQUE stall, each module switched to WireGuard at the eight-second deadline. From the first MASQUE attempt to verified app routing, Lite took about 13 seconds and Tunnel in WARP Only mode took about 15 seconds. Both resolved GitHub through Android's private DNS server address and passed HTTPS checks. Timings vary by device and network.
