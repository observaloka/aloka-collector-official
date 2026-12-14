# aloka-collector 0.6.0

Adds disk-fill forecasts and approved disk remediation (aloka-blueprint FEAT-033: FR-067, FR-040, FR-068; ADR-101).

- **Disk forecasts (FR-067).** Each heartbeat carries, for each local disk (at most 8), its size, used bytes and percent and when it will fill at the rate of the last 24 hours (`hours_to_full` and a status: `fills_within_24h`, `fills_within_7d`, `fills_later`, `not_filling`, `full` or `insufficient_history`). Samples are kept at most every 10 minutes in `/var/lib/aloka-collector/disk-history.properties` (0600). An API that does not accept the field (HTTP 400 or 422) gets the heartbeat without it, as in 0.5.0.
- **Approved remediation (FR-040).** Off unless the operator creates `/etc/observaloka/remediation.conf` (owned by root or `aloka-collector`, not writable by group or others) with `enabled=true` and the directories that may be cleaned, and grants the unit `ReadWritePaths` to them. Then the collector asks for an approved remediation with its client credential on the enrolled origin (`POST /v1/client/remediations/next`, at most once a minute; a 404 means the API has it switched off and the collector asks again an hour later). The only action is `clean_old_files`: regular files older than `min_age_days` in the listed directories on the approved disk, oldest first, up to `max_bytes`; no symbolic links, no directories, never the same approval twice.
- **Outcome record (FR-068).** Every approval the host receives gets `POST /v1/client/remediations/<id>/outcome` with the status (`succeeded`, `failed`, `refused`), the reason, the files removed, the bytes freed and the used percent before and after.
- Enrollment, heartbeats, the collector key, snapshots and the offline report are unchanged from 0.5.0. The `User-Agent` is `aloka-collector/0.6.0`.

See [INSTALL.md](INSTALL.md) ("Disk forecasts and approved disk remediation").
