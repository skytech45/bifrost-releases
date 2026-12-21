## Bifrost Lite and Bifrost Tunnel v1.0.3

Both modules now wait for the network to settle at boot, check the route used by the VPN engine and refresh routing after Android starts. DNS redirection waits for a successful tunnel check. The supervisor retries failed checks and records startup milestones in the local log.

- New installations default to a strict kill switch, medium WARP performance, automatic Encrypted ClientHello and MASQUE gateway certificate verification. Upgrades keep saved choices. Check **Uplink** if you previously used Pause mode.
- The tunnel interface gets a randomized name at installation. Android apps may still detect the VPN.
- The built-in updater verifies the signed manifest and checks the downloaded ZIP against its SHA-256 before staging.

Install **one** ZIP in KernelSU or Magisk and reboot. Choose Lite for WARP only or Tunnel for the full client. Automatic updates require a reboot after staging.

### Boot requirement

Your root manager must run the module’s startup scripts. If those scripts never run, the module cannot start the VPN or enforce its kill switch. Boot and network handoff tests for this build used simulated networks. Physical reboot testing is pending.
