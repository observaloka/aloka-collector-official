# aloka-client 0.3.0

This release adds installable Debian and RPM packages, an unprivileged systemd service, secret-safe token input, API-origin-bound credential storage, and bounded Linux host inventory.

Public release assets are the executable JAR, `.deb`, `.rpm`, `sbom.cdx.json`, `release.json`, `SHA256SUMS`, and `SHA256SUMS.sigstore.json`. Private source and ProGuard mappings are not release assets. Source revision and toolchain details are recorded in `release.json`. The Java runtime is supplied and patched through the OS package manager.

See [INSTALL.md](INSTALL.md) for verification, installation, enrollment, diagnostics, upgrades and removal. The package reports observed configuration metadata; it does not claim telemetry is working or assign a maturity score.
