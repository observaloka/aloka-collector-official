# Install aloka-client 0.3.0

Download the release assets from [observaloka/aloka-client-official](https://github.com/observaloka/aloka-client-official/releases/tag/v0.3.0). The package installs a Java 17 client, an unprivileged `aloka-client` account and a systemd service. Java is managed by the operating system package manager; no JDK is bundled. Ubuntu 24.04 and Amazon Linux 2023 are the release smoke-test targets.

## Verify the download

Install [Cosign](https://docs.sigstore.dev/cosign/system_config/installation/) on a trusted workstation. Download `SHA256SUMS`, `SHA256SUMS.sigstore.json` and the assets you intend to install. Verify the signer and then the file hashes:

```sh
cosign verify-blob --bundle SHA256SUMS.sigstore.json \
  --certificate-identity 'https://github.com/observaloka/aloka-client/.github/workflows/release.yml@refs/heads/main' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

The signature covers the checksums of the RPM, Debian package, executable JAR, SBOM and release metadata. This is a Sigstore signature, not an RPM GPG signature. Keep package-manager repository signature checking enabled. If your policy requires local RPM GPG signatures, import a separately managed organization signing key and sign the verified package before installation.

## Install the matching package

Amazon Linux 2023 / compatible RPM hosts:

```sh
sudo yum install ./aloka-client-0.3.0-1.noarch.rpm
```

Ubuntu 24.04 / Debian-family hosts:

```sh
sudo apt-get update
sudo apt-get install ./aloka-client_0.3.0_all.deb
```

Use the native package for the host OS. Testing the RPM inside an Amazon Linux container on Ubuntu does not install the client on the Ubuntu host.

## Enroll and start

In Observaloka, prepare a Client Host token for the intended solution. This is a single-use 128-bit enrollment token; the API binds it to the tenant and solution. `/etc/aloka-client/client.env` defaults to `ALOKA_API_BASE_URL=https://observaloka.com`.

Use Bash to read the token without echo or shell history, then pass it on standard input. Authenticate sudo before entering the token:

```bash
sudo -v
read -r -s -p 'Enrollment token: ' ALOKA_ENROLLMENT_TOKEN
printf '\n'
printf '%s\n' "$ALOKA_ENROLLMENT_TOKEN" | sudo -u aloka-client \
  /usr/bin/aloka-client enroll --solution YOUR_SOLUTION --token-stdin
unset ALOKA_ENROLLMENT_TOKEN
sudo systemctl enable --now aloka-client
sudo systemctl status aloka-client --no-pager
sudo -u aloka-client /usr/bin/aloka-client status
```

The package does not enroll or start automatically. Enrollment credentials are stored in `/var/lib/aloka-client/client.properties` as mode 0600, inside an account-owned mode-0700 directory. The API origin is recorded with the credential; changing it requires re-enrollment. Never put tokens in `client.env`, command-line arguments, logs or tickets. Configure any private CA using a Java truststore; TLS verification must remain enabled.

Verify the Client Hosts page shows the expected host, version, current heartbeat and typed inventory. The default heartbeat interval is 30 seconds. The service limits memory to 256 MiB and the Java heap to 96 MiB. Transient failures cause systemd to restart the client after 30 seconds. For diagnostics:

```sh
sudo -u aloka-client /usr/bin/aloka-client inspect
sudo journalctl -u aloka-client --since '-10 minutes' --no-pager
```

`inspect` prints credential-free observations and performs no API calls. The client reads `/proc/*/comm`, `/proc/uptime`, `/proc/loadavg`, `/etc/os-release`, network-interface counts and metadata at a fixed list of configuration paths. It never reads process arguments, environment variables, telemetry payloads or configuration contents. Collection can be partial because a process exited or access was denied. A missing known path or an unobserved collector is a coverage gap to investigate, not proof that telemetry is absent. Containers and custom configuration paths can hide host details. The client does not infer hygiene scores from mere installation.

## Upgrade and remove

Install the newer verified package using the same native command. Configuration and credential state are preserved; an already running service restarts on upgrade. To remove:

```sh
sudo systemctl disable --now aloka-client
# Choose the native command:
sudo apt-get remove aloka-client
# sudo yum remove aloka-client
```

Credential state is intentionally retained across uninstall. Revoke the client server-side before explicitly deleting `/var/lib/aloka-client/client.properties` when decommissioning the host. Package removal does not revoke server-side credentials.
