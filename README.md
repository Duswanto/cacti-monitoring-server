# Cacti Monitoring Server

A production network-monitoring server migrated from an aging legacy VM to a
new Fedora Server VM, then hardened in approved groups: audit first, backup
before every change, and verification from the user's seat after each group.
It polls roughly two dozen hosts every five minutes, renders graphs and a
network weathermap, and is backed up nightly to an encrypted offsite copy
with a tested restore.

> This repository is a sanitized portfolio case study. It documents the
> architecture, migration, hardening, backup/restore, and verification
> results. Credentials, internal addresses, host names, site names, and
> monitoring data are intentionally not included.

## Problem and solution

The legacy monitoring server ran an old operating system and an old Cacti
release. It still worked, but it was hard to patch, its web UI was plain
HTTP, backups were ad hoc, and several paths that should never have been
reachable — map configuration files, rendered map output, database dumps —
were exposed to the local network. Rebuilding from scratch would have lost
years of graph history.

The solution was a staged migration to a fresh Fedora Server VM, keeping the
database, RRD history, graphs, and weathermap intact, followed by a
group-by-group hardening programme. The server stays reachable only from the
office LAN and a private overlay network; it is never published freely to
the internet.

## Key features

- Cacti 1.2.x on Fedora Server, Nginx + PHP-FPM, MariaDB bound to localhost
- SELinux in Enforcing mode throughout the migration and hardening
- Five-minute poller cycle over roughly 24 enabled hosts and ~200 RRD data
  sources, finishing each cycle in about two minutes
- Weathermap plugin rendering a live topology map every poller cycle
- HTTPS on both access paths: a Let's Encrypt certificate (DNS-01) for the
  LAN name and an overlay-network certificate, both auto-renewed by timers
- Key-only SSH with an allow-list, fail2ban, and a firewall that accepts
  connections only from the LAN and the private overlay interface
- Sensitive paths (map configs, map output, backups) denied at the web
  server and locked down on disk
- Nightly encrypted backup (restic) with a SHA-256 manifest, synced offsite
  with a retention of exactly three sets
- Restore drill on isolated staging: database imported and counted, every
  RRD validated, configuration completeness checked
- Anomaly-only health checks twice a day — silent when everything is normal
- One small, clearly marked local patch, reapplied and retested on upgrades

## Tech stack

| Layer | Technology |
| --- | --- |
| Operating system | Fedora Server (virtual machine), SELinux Enforcing |
| Monitoring | Cacti 1.2.x, five-minute poller, Weathermap plugin |
| Web server | Nginx + PHP-FPM |
| Database | MariaDB (localhost-only) |
| Polling | SNMP and ICMP availability checks |
| Private access | Tailscale overlay network with HTTPS certificate |
| Certificates | Let's Encrypt via DNS-01, auto-renewal timers |
| Firewall | firewalld zones: LAN rich rules + overlay interface zone |
| Intrusion prevention | fail2ban (SSH jail) |
| Backup | restic encrypted repository, SHA-256 manifest, offsite sync |
| Patching | Automatic download of security updates, manual install window |

## Architecture

```text
Office users ──HTTPS (LAN)──────┐
                                ├──> Nginx ──> PHP-FPM ──> Cacti UI
Admins ──HTTPS (overlay)────────┘        │            │
                                         │            └──> MariaDB (localhost)
Poller (every 5 min) ──SNMP/ICMP──> monitored hosts
        │
        └──> RRD files ──> graphs + weathermap

Nightly timer ──> restic snapshot ──> encrypted offsite copy (keep 3)
Twice-daily check ──> anomaly-only report (silent when normal)
```

Details: [docs/architecture.md](docs/architecture.md)

## Project journey

1. **Migration** — new Fedora Server VM built beside the legacy one; database,
   RRD history (over a thousand files, checksum-verified), graphs, users, and
   weathermap moved across; the old VM was powered off only after a final
   health check on the new server.
2. **Cleanup** — long-dead hosts disabled with the owner's approval so the
   enabled list means "should be up"; guest access removed.
3. **Audit** — a read-only audit found the exposed paths, password SSH,
   world-readable backup dumps, an unused management socket, and an
   HTTP-only UI. Findings became a phased plan with rollback steps.
4. **Hardening groups** — each group approved separately, backed up first,
   verified after: deny sensitive paths, key-only SSH, fail2ban, firewall
   zones, account cleanup and password policy, HTTPS everywhere.
5. **Backup and restore** — nightly encrypted snapshots, offsite sync with
   fixed retention, and an isolated restore drill before calling it done.
6. **Operations** — anomaly-only checks twice daily against a written
   baseline, security updates downloaded automatically and installed in a
   planned window.

Details: [docs/migration.md](docs/migration.md) ·
[docs/hardening.md](docs/hardening.md) ·
[docs/backup-restore.md](docs/backup-restore.md)

## Results and verification

- Migration kept the full graph history: RRD files checksum-verified after
  the move, poller back to a stable five-minute cycle on the new server.
- After hardening, sensitive URLs return 403, the old HTTP port only
  redirects to HTTPS, and the UI answers on both the LAN and overlay names
  with valid certificates and no redirect loop — tested as a normal user,
  not only as admin.
- Restore drill passed: snapshot restored to isolated staging, manifest
  verified entry by entry, database dump imported (136 tables), every RRD
  file validated, and the backup script itself added to the backup scope
  when the drill showed it was missing.
- A deliberate honest limit: an identity-protected public access phase
  (Cloudflare Access) was designed but cancelled, because activating the
  free tier required a credit card. The server therefore stays LAN +
  overlay only rather than being exposed without that protection.

Verification notes: [docs/verification.md](docs/verification.md)

## Repository structure

```text
cacti-monitoring-server/
├── README.md
├── SECURITY.md
├── .gitignore
├── docs/                 # architecture, migration, hardening, backup
├── configs/              # sanitized configuration examples
├── images/               # screenshot checklist (add redacted images here)
```

## Deployment overview

This is a case-study repository, not a one-click installer. The order that
worked in production: build the new VM beside the old one → migrate data
with checksums → verify poller and maps → power off the legacy server →
read-only audit → hardening groups with backup and rollback → HTTPS →
encrypted backup → restore drill → anomaly-only monitoring.

## Topology, verification, and lessons

- [Topology diagram](docs/topology.md)
- [Verification output examples](docs/verification-output.md)
- [Lessons learned](docs/lessons-learned.md)

## Screenshots

Redacted screenshots belong in [images/](images/README.md). Host names,
site names, internal addresses, and graph data must be masked before
publishing.

## Author

Duswanto — IT infrastructure, automation, and data dashboards. [GitHub](https://github.com/duswanto) · [Portfolio](https://danto-portfolio.iternal-work.workers.dev/)
