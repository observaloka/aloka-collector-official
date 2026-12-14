# Install aloka-collector 0.6.0

Download the release assets from [observaloka/aloka-collector-official](https://github.com/observaloka/aloka-collector-official/releases/tag/v0.6.0). The package installs a Java 17 collector, an unprivileged `aloka-collector` account and the `aloka-collector` systemd service. Java is managed by the operating system package manager; no JDK is bundled. Ubuntu 24.04 and Amazon Linux 2023 are the release smoke-test targets.

Before 0.4.0 the package was named `aloka-client`. Installing `aloka-collector` over it upgrades in place; see [Upgrade from aloka-client](#upgrade-from-aloka-client).

| Asset | Download |
| --- | --- |
| Debian package | [aloka-collector_0.6.0_all.deb](https://github.com/observaloka/aloka-collector-official/releases/download/v0.6.0/aloka-collector_0.6.0_all.deb) |
| RPM package | [aloka-collector-0.6.0-1.noarch.rpm](https://github.com/observaloka/aloka-collector-official/releases/download/v0.6.0/aloka-collector-0.6.0-1.noarch.rpm) |
| Executable JAR | [aloka-collector-0.6.0.jar](https://github.com/observaloka/aloka-collector-official/releases/download/v0.6.0/aloka-collector-0.6.0.jar) |
| Checksums | [SHA256SUMS](https://github.com/observaloka/aloka-collector-official/releases/download/v0.6.0/SHA256SUMS) |
| Signature bundle | [SHA256SUMS.sigstore.json](https://github.com/observaloka/aloka-collector-official/releases/download/v0.6.0/SHA256SUMS.sigstore.json) |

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
sudo yum install ./aloka-collector-0.6.0-1.noarch.rpm
```

Ubuntu 24.04 / Debian-family hosts:

```sh
sudo apt-get update
sudo apt-get install ./aloka-collector_0.6.0_all.deb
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

## Connect with a collector key

A collector key is the alternative to enrollment tokens (ADR-077). In the Observaloka workspace, create a collector key; it is shown **once**. Save it as `api_key` in `/etc/observaloka/collector.yaml`, owned by `aloka-collector` and readable only by it. Use Bash to read the key without echo or shell history:

```bash
sudo -v
read -r -s -p 'Collector key: ' ALOKA_COLLECTOR_KEY
printf '\n'
sudo install -o aloka-collector -g aloka-collector -m 0600 /dev/null /etc/observaloka/collector.yaml
printf 'api_key: %s\n' "$ALOKA_COLLECTOR_KEY" | sudo tee /etc/observaloka/collector.yaml >/dev/null
unset ALOKA_COLLECTOR_KEY
sudo -u aloka-collector /usr/bin/aloka-collector send
sudo systemctl enable --now aloka-collector
```

`collector.yaml` accepts three settings:

| Setting | Meaning |
| --- | --- |
| `api_key` | The collector key from the workspace (required). |
| `api_origin` | The HTTPS API origin; defaults to `ALOKA_API_BASE_URL` from `/etc/aloka-collector/collector.env`. |
| `snapshot_interval_seconds` | How often `run` sends a snapshot: 300 to 86400, default 3600. |

The collector refuses the file when it is a symbolic link, owned by another user, or readable by group or others (anything looser than 0600), and refuses unknown settings. It never prints or logs the key. `send` sends one snapshot now; `run` (the service) sends one at start and then every `snapshot_interval_seconds`, alongside heartbeats when the host is also enrolled. When the key is revoked or replaced in the workspace, Observaloka answers 401, the collector logs "The collector key was refused by Observaloka. Create a new key in the workspace and save it in /etc/observaloka/collector.yaml." and exits with status 78; save the new key and run `sudo systemctl restart aloka-collector`.

## Offline report

If the collector must not reach Observaloka, write an offline report instead. It needs no key and never contacts Observaloka:

```sh
sudo -u aloka-collector /usr/bin/aloka-collector report --output /tmp/observaloka-report.json
```

The report is a new mode-0600 file (an existing file is never replaced; without `--output` it is `observaloka-report-<host>-<UTC time>.json` in the current directory). Copy it to a workstation and upload it in the Observaloka workspace while signed in; Observaloka analyses it like a connected snapshot, and the upload is recorded in the audit log. It holds the same metadata as `inspect`, never configuration contents, process arguments or environment values.

## Disk forecasts and approved disk remediation

From 0.6.0 every heartbeat carries a forecast for each local disk (ext2/3/4, xfs, btrfs, zfs, f2fs, jfs, reiserfs; at most 8): its size, used bytes and percent, and when it will fill at the rate of the last 24 hours (`hours_to_full`, status `fills_within_24h`, `fills_within_7d`, `fills_later`, `not_filling`, `full` or `insufficient_history` for the first hour). The samples stay in `/var/lib/aloka-collector/disk-history.properties` (mode 0600). Nothing else about the disk or its files leaves the host.

The collector never changes the host on its own. It cleans a disk only when all four of these hold:

1. **You enable it on the host.** Create `/etc/observaloka/remediation.conf`, owned by root (or by `aloka-collector`) and not writable by group or others:

   ```sh
   sudo install -o root -g aloka-collector -m 0640 /dev/stdin /etc/observaloka/remediation.conf <<'CONF'
   enabled=true
   # Directories the collector may clean (absolute, at least two levels deep; never /etc, /usr, /var/lib, /home and similar)
   clean_old_files.paths=/var/log/myapp/archive
   # Only files older than this many days (1 to 3650, default 30)
   clean_old_files.min_age_days=30
   # At most this many bytes per remediation (default 1073741824, 1 GiB)
   clean_old_files.max_bytes=1073741824
   CONF
   ```

2. **You give the service write access to those directories** (the unit runs with `ProtectSystem=strict`), and the `aloka-collector` user can delete files there:

   ```sh
   sudo systemctl edit aloka-collector   # add: [Service] ReadWritePaths=/var/log/myapp/archive
   sudo systemctl restart aloka-collector
   ```

3. **A member of your Observaloka workspace approves** `clean_old_files` for this host and that disk.
4. **The approval reaches the host through its enrollment.** With `enabled=true` the collector asks `POST /v1/client/remediations/next` at most once a minute, with its client credential, on the enrolled API origin only.

The only action is `clean_old_files`: delete regular files older than `min_age_days` inside the listed directories that are on the approved disk (up to four levels down), oldest first, up to `max_bytes`. It never follows a symbolic link, never deletes a directory and never runs the same approval twice. Growing a disk is not done by the collector. Every approval gets an outcome record (`POST /v1/client/remediations/<id>/outcome`): `succeeded`, `failed` or `refused`, the reason (for example `cleaned`, `nothing_to_clean`, `mount_not_reported`, `no_guardrail_path_on_mount`, `guardrails_missing`), the files removed, the bytes freed and the disk's used percent before and after. Remove the file or set `enabled=false` to stop at once.

## Upgrade from aloka-client

Install the verified 0.6.0 package with the same native command shown above. The package declares that it replaces `aloka-client`, so apt and yum remove `aloka-client` in the same step (apt lists it under packages to be removed). During the upgrade the package:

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
