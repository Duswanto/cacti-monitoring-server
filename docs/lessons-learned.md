# Lessons Learned

- **Record the baseline before you touch anything.** Knowing which hosts
  were already down before the migration turned "the migration broke
  monitoring" arguments into a lookup.
- **A weathermap is a network diagram.** Its config and output files are as
  sensitive as a firewall ruleset. Deny them at the web server and serve
  images through a permission-checked endpoint.
- **First value wins.** OpenSSH reads the first value for most options, so
  a hardening drop-in can silently lose to a vendor file. Verify the
  *effective* configuration (`sshd -T`), and name drop-ins to sort early
  instead of editing vendor files.
- **Never store backups where daemons scan.** A cron backup inside the
  cron directory kept an old poller alive. The same applies to web roots,
  systemd unit directories, and config include paths.
- **The backup script belongs in the backup.** The restore drill found the
  timer would have been restored without the script it runs. Drill the
  restore, or the backup is a hope.
- **Live backups need honest manifests.** Files that change during backup
  will fail checksum verification through no fault of the backup. Exclude
  the legitimately volatile set from the manifest and cover it with the
  repository's own integrity check.
- **Blocked is not healthy.** A monitoring check that could not run must
  say so. The most dangerous status page is a green one nobody verified.
- **Cancelling a phase is a valid outcome.** The identity-protected public
  access design was sound, but its free tier demanded a credit card.
  Stopping there — and verifying from outside that nothing is exposed —
  beat publishing the UI without the gate.
- **Add new access before removing old.** SNMPv3 works on the test bench,
  but production devices are also polled by another tool. Inventory first;
  migration that blinds a colleague's system is not hardening.
- **Small patches need paperwork.** One marked local patch, a pristine
  backup beside it, its checksum in the manifest, and a line in the
  upgrade checklist keep a workaround from becoming a mystery.
