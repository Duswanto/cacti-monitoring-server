# Backup and Restore

A monitoring server's history is its value. Backup design therefore covers
the database, the RRD files, configuration, plugins, certificates, timers,
and the backup script itself — and is only trusted after a restore drill.

## Design

- **Nightly snapshot** by a systemd timer in the small hours, taken while
  the poller keeps running. Monitoring is never paused for backup.
- **Encrypted repository** (restic). The repository password was created
  and installed by the owner directly into a root-only file; it never
  travelled through chat or a shared folder, and offline copies exist.
- **SHA-256 manifest** beside every snapshot, so integrity can be checked
  without trusting the backup tool alone. Volatile files that legitimately
  change during a live backup (rendered map output, RRD files mid-write)
  are excluded from the manifest and covered by the repository's own
  data check instead.
- **Offsite sync** each morning, when a human is awake to approve the
  connection, with a retention of exactly three sets. Older sets are
  reported and deleted only with explicit approval — never silently.
- **Least-privilege cloud scope.** The sync deliberately avoids granting
  the server broad cloud-drive access; a compromised monitoring box must
  not be able to delete the organisation's documents.

## Restore drill

The drill restored a snapshot into an isolated staging directory (root-only,
no production name, address, certificate, or poller bound to it) and
checked:

- Repository integrity check reading all data: clean
- Manifest verified entry by entry (certificate material excluded by
  design and counted separately)
- Database dump imported into a staging database: 136 tables, production
  database untouched
- Every RRD file (over a thousand) validated individually
- Web, firewall, cron, and timer configuration complete
- The marked local patch present with the expected checksum
- Permissions matching production

Two real findings came out of the drill: the backup script itself was
missing from the backup scope (a restored timer would have had nothing to
run), and a firewall configuration file looked world-writable until it
turned out to be a symlink whose target was already correct. Both were
fixed and re-verified with a fresh snapshot.

## Failure handling

A scheduled backup once failed on a shell race (`pipefail` plus a truncating
pipe). It was reported as failed — not silently retried into a green
status — root-caused, fixed, and rerun manually with verification. Blocked
or unverified runs are always reported as unverified, never as healthy.
