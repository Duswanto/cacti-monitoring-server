# Migration

The legacy server ran an old Fedora release and Cacti 1.2.22, with about
49 defined hosts, hundreds of graphs and data sources, and over a thousand
RRD files. A meaningful share of the enabled hosts were already down before
the move — that baseline was recorded first, so pre-existing outages would
not be blamed on the migration.

## Approach

1. **Build beside, not over.** The new Fedora Server VM was installed and
   configured while the legacy server kept polling. No flag day.
2. **Move the data, prove it.** Database dump, RRD files, configuration,
   plugins, and weathermap definitions were copied across and verified with
   SHA-256 checksums — over a thousand RRD files, all matching.
3. **Upgrade in the move.** Cacti went from 1.2.22 to a current 1.2.x
   release on the new VM. PHP 8 incompatibilities in a vendor plugin's
   scripts were fixed on the new server only, never on the running legacy
   box.
4. **Verify as a user.** Login, graph rendering, weathermap output, and a
   full poller cycle were checked before cutover. Plugin permissions were
   granted per role: view-only for the NOC role, full for admins.
5. **Cut over, keep the exit.** The legacy VM stayed powered on for several
   days after cutover and was shut down only after a final health check on
   the new server. Deleting the old VM remained a separate, later decision.

## Cleanup after cutover

- Hosts that had been down since long before the migration were disabled
  with the owner's approval, so "enabled" now means "expected up" and a
  down host is a real signal.
- Guest access was disabled; accounts are named and role-scoped.
- A final full backup of the migrated system was taken and stored in three
  places before hardening began.

## Pitfalls found

- A backup copy of a cron file left inside the cron directory kept the old
  poller definition alive. Rule since then: never store backups where a
  daemon scans for configuration.
- An Nginx deny rule initially also blocked theme static assets. Deny rules
  must be tested against what the UI actually loads, not only against what
  they are meant to block.
- Internal names did not resolve everywhere they were expected to. The
  canonical address was chosen deliberately and tested from the seats that
  actually use it.
