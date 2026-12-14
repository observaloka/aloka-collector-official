# aloka-collector 0.4.1

A fix release of 0.4.0.

- When Observaloka refuses a heartbeat with HTTP 401 (the host was revoked in Observaloka, or its credential is otherwise no longer accepted), the collector logs "This host's enrollment was revoked in Observaloka. Uninstall, or re-enroll with a new token." and exits with status 78. The packaged systemd unit sets `RestartPreventExitStatus=78` and `SuccessExitStatus=78`, so the service stops instead of retrying every 30 seconds (aloka-collector#3, CLIENT-1). 0.4.0 exited with status 2 and kept restarting.
- The `User-Agent` is `aloka-collector/0.4.1`. The API protocol, paths, state files and signer identity are unchanged from 0.4.0.

Installing 0.4.1 over 0.4.0 keeps the enrollment; installing it over `aloka-client` 0.3.0 upgrades in place as described for 0.4.0.

Public release assets are the executable JAR, `.deb`, `.rpm`, `sbom.cdx.json`, `release.json`, `SHA256SUMS`, and `SHA256SUMS.sigstore.json`. See [INSTALL.md](INSTALL.md) for verification, installation, enrollment, diagnostics and removal.
