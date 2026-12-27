# Bifrost Lite and Bifrost Tunnel v1.0.6 Enhanced

## Faster startup and reconnects

- Both modules check the network twice, about 250 ms apart, before starting the tunnel. They skip redundant startup checks and avoid rebuilding unchanged routing rules during verification.
- Tunnel remembers when WireGuard worked for WARP and tries it first on the next connection. Lite continues to remember the last successful protocol in Auto mode. Manual protocol selections stay fixed.
- When Auto starts with MASQUE, it switches to WireGuard if the first attempt fails or reaches the eight-second discovery limit. Network setup, the handshake and verification take additional time.
- If the first connectivity check fails or takes more than a second, a second Cloudflare endpoint can verify the connection. Both checks use the tunnel and require valid TLS certificates.

## Protection

This build keeps the Android DNS routing fix from v1.0.6. Strict mode blocks app internet while the tunnel connects, after a manual stop and during outages. Protection starts when the root manager runs the module hooks and initial setup is complete. It does not cover tethered clients. Monitoring remains opt-in.

## Installation

Install **one ZIP** through KernelSU or Magisk and reboot. Existing users should update the same module they already use. Choose **Lite** for Cloudflare WARP or **Tunnel** for the full VPN client with WARP options. Both builds have higher update codes than v1.0.6 and the v1.0.7-rc1 test builds.
