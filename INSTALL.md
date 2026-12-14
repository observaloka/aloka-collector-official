# Install aloka-collector 0.4.1

Download the release assets from [observaloka/aloka-collector-official](https://github.com/observaloka/aloka-collector-official/releases/tag/v0.4.1). The package installs a Java 17 collector, an unprivileged `aloka-collector` account and the `aloka-collector` systemd service. Java is managed by the operating system package manager; no JDK is bundled. Ubuntu 24.04 and Amazon Linux 2023 are the release smoke-test targets.

Before 0.4.0 the package was named `aloka-client`. Installing `aloka-collector` over it upgrades in place; see [Upgrade from aloka-client](#upgrade-from-aloka-client).

| Asset | Download |
| --- | --- |
| Debian package | [aloka-collector_0.4.1_all.deb](https://github.com/observaloka/aloka-collector-official/releases/download/v0.4.1/aloka-collector_0.4.1_all.deb) |
| RPM package | [aloka-collector-0.4.1-1.noarch.rpm](https://github.com/observaloka/aloka-collector-official/releases/download/v0.4.1/aloka-collector-0.4.1-1.noarch.rpm) |
| Executable JAR | [aloka-collector-0.4.1.jar](https://github.com/observaloka/aloka-collector-official/releases/download/v0.4.1/aloka-collector-0.4.1.jar) |
| Checksums | [SHA256SUMS](https://github.com/observaloka/aloka-collector-official/releases/download/v0.4.1/SHA256SUMS) |
| Signature bundle | [SHA256SUMS.sigstore.json](https://github.com/observaloka/aloka-collector-official/releases/download/v0.4.1/SHA256SUMS.sigstore.json) |

## Verify the download

Install [Cosign](https://docs.sigstore.dev/cosign/system_config/installation/) on a trusted workstation. Download `SHA256SUMS`, `SHA256SUMS.sigstore.json` and the assets you intend to install. Verify the signer and then the file hashes:

```sh
cosign verify-blob --bundle SHA256SUMS.sigstore.json \
  --certificate-identity 'https://github.com/observaloka/aloka-collector/.github/workflows/release.yml@refs/heads/main' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

The signature covers the checksums of the RPM, Debian package, executable JAR, SBOM and release metadata. This is a Sigstore signature, not an RPM GPG signature. Keep package-manager repository signature checking enabled. If your policy requires local RPM GPG signatures, import a separately managed organization signing key and sign the verified package before installation.

Releases up to 0.3.0 were signed by the workflow identity `https://github.com/observaloka/aloka-client/.github/workflows/release.yml@refs/heads/main`. Use that identity only to verify those older releases.

## Install the matching package

Amazon Linux 2023 / compatible RPM hosts:

```sh
sudo yum install ./aloka-collector-0.4.1-1.noarch.rpm
```

Ubuntu 24.04 / Debian-family hosts:

```sh
sudo apt-get update
sudo apt-get install ./aloka-collector_0.4.1_all.deb
```

Use the native package for the host OS. Testing the RPM inside an Amazon Linux container on Ubuntu does not install the collector on the Ubuntu host.

## Enroll and start

In Observaloka, prepare a Client Host token for the intended solution. This is a single-use 128-bit enrollment token; the API binds it to the tenant and solution. `/etc/aloka-collector/collector.env` defaults to `ALOKA_API_BASE_URL=https://observaloka.com`.

Use Bash to read the token without echo or shell history, then pass it on standard input. Authenticate sudo before entering the token:

```bash
sudo -v
read -r -s -p 'Enrollment token: ' ALOKA_ENROLLMENT_TOKEN
printf '\n'
printf '%s\n' "$ALOKA_ENROLLMENT_TOKEN" | sudo -u aloka-collector \
  /usr/bin/aloka-collector enroll --solution YOUR_SOLUTION --token-stdin
unset ALOKA_ENROLLMENT_TOKEN
sudo systemctl enable --now aloka-collector
sudo systemctl status aloka-collector --no-pager
sudo -u aloka-collector /usr/bin/aloka-collector status
```

The package does not enroll or start automatically. Enrollment credentials are stored in `/var/lib/aloka-collector/collector.properties` as mode 0600, inside an account-owned mode-0700 directory. The API origin is recorded with the credential; changing it requires re-enrollment. Never put tokens in `collector.env`, command-line arguments, logs or tickets. Configure any private CA using a Java truststore; TLS verification must remain enabled.

To re-enroll (for example after the host was revoked in Observaloka), prepare a new token and repeat the `enroll` command above, then run `sudo systemctl restart aloka-collector`. Enrollment atomically replaces the existing `/var/lib/aloka-collector/collector.properties`; do not delete it by hand first.

When Observaloka refuses a heartbeat with HTTP 401 (the host was revoked, or its credential is no longer accepted), the collector logs "This host's enrollment was revoked in Observaloka. Uninstall, or re-enroll with a new token." and exits with status 78. The systemd unit does not restart it after that exit, so `systemctl is-active aloka-collector` reports `inactive` until you re-enroll and restart it. Other failures still restart after 30 seconds.

`ALOKA_COLLECTOR_STATE_PATH` overrides the credential state path. The pre-0.4.0 name `ALOKA_CLIENT_STATE_PATH` is still accepted when the new variable is unset.

Verify the Client Hosts page shows the expected host, version, current heartbeat and typed inventory. The default heartbeat interval is 30 seconds. The service limits memory to 256 MiB and the Java heap to 96 MiB. Transient failures cause systemd to restart the collector after 30 seconds. For diagnostics:

```sh
sudo -u aloka-collector /usr/bin/aloka-collector inspect
sudo journalctl -u aloka-collector --since '-10 minutes' --no-pager
```

`inspect` prints credential-free observations and performs no API calls. The collector reads `/proc/*/comm`, `/proc/uptime`, `/proc/loadavg`, `/etc/os-release`, network-interface counts and metadata at a fixed list of configuration paths. It never reads process arguments, environment variables, telemetry payloads or configuration contents. Collection can be partial because a process exited or access was denied. A missing known path or an unobserved collector is an observability gap to investigate, not proof that telemetry is absent. Containers and custom configuration paths can hide host details. The collector does not infer hygiene scores from mere installation.

## Upgrade from aloka-client

Install the verified 0.4.1 package with the same native command shown above. The package declares that it replaces `aloka-client`, so apt and yum remove `aloka-client` in the same step (apt lists it under packages to be removed). During the upgrade the package:

- stops and disables `aloka-client.service`;
- creates the `aloka-collector` system account;
- moves `/var/lib/aloka-client/client.properties` to `/var/lib/aloka-collector/collector.properties`, owned by `aloka-collector`, mode 0600, inside a mode-0700 directory. The credential is moved, never printed or re-entered;
- moves a customised `/etc/aloka-client/client.env` to `/etc/aloka-collector/collector.env`;
- enables and starts `aloka-collector.service` when it moved enrollment state, so heartbeats continue without re-enrollment.

If `/var/lib/aloka-collector/collector.properties` already exists, the old state is left where it is and the upgrade prints a notice. The old `aloka-client` system account is left in place and owns no files afterwards; remove it with `sudo userdel aloka-client` once you no longer need it. Confirm the upgrade:

```sh
sudo systemctl status aloka-collector --no-pager
sudo -u aloka-collector /usr/bin/aloka-collector status
```

## Upgrade and remove

Install a newer verified `aloka-collector` package using the same native command. Configuration and credential state are preserved; an already running service restarts on upgrade. To remove:

```sh
sudo systemctl disable --now aloka-collector
# Choose the native command:
sudo apt-get remove aloka-collector
# sudo yum remove aloka-collector
```

Credential state is intentionally retained across uninstall. Revoke the collector server-side before explicitly deleting `/var/lib/aloka-collector/collector.properties` when decommissioning the host. Package removal does not revoke server-side credentials.
