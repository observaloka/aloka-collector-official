# aloka-collector 0.4.0

The Observaloka host package is renamed from `aloka-client` to `aloka-collector`. Installing 0.4.0 over `aloka-client` 0.3.0 upgrades in place: the old package and service are removed and disabled, and the existing enrollment state and API configuration move to the new paths with owner-only permissions, so the host does not need a new enrollment token.

| Before 0.4.0 | From 0.4.0 |
| --- | --- |
| Package `aloka-client` | Package `aloka-collector` (deb and rpm replace and provide `aloka-client`) |
| `/usr/bin/aloka-client` | `/usr/bin/aloka-collector` |
| `aloka-client.service`, account `aloka-client` | `aloka-collector.service`, account `aloka-collector` |
| `/etc/aloka-client/client.env` | `/etc/aloka-collector/collector.env` |
| `/var/lib/aloka-client/client.properties` | `/var/lib/aloka-collector/collector.properties` |
| `ALOKA_CLIENT_STATE_PATH` | `ALOKA_COLLECTOR_STATE_PATH` (the old name remains a fallback) |
| Signer `observaloka/aloka-client` release workflow | Signer `observaloka/aloka-collector` release workflow |

The API protocol is unchanged apart from the `User-Agent`, which is now `aloka-collector/0.4.0`.

Public release assets are the executable JAR, `.deb`, `.rpm`, `sbom.cdx.json`, `release.json`, `SHA256SUMS`, and `SHA256SUMS.sigstore.json`. Private source and ProGuard mappings are not release assets. Source revision and toolchain details are recorded in `release.json`. The Java runtime is supplied and patched through the OS package manager.

See [INSTALL.md](INSTALL.md) for verification, installation, enrollment, the upgrade from `aloka-client`, diagnostics and removal. The package reports observed configuration metadata; it does not claim telemetry is working or assign a maturity score.
