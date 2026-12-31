# Hardening

Hardening ran as a sequence of approved groups. The rules for every group:
read-only audit first, backup before the change, an explicit approval for
that exact scope, verification afterwards — including from a normal user's
seat — and a written rollback path.

## What the audit found

- Weathermap configuration files downloadable without login — effectively a
  free network diagram for anyone on the LAN
- Rendered map output also directly reachable
- Database backup dumps readable by every local account
- SSH password authentication enabled, broad sudo rules
- An unused web management socket listening on the LAN
- UI served over plain HTTP; no fail2ban; automatic updates not configured
- One firewall zone for everything; the overlay interface not zoned at all
- Most devices still polled with SNMPv1

## Groups applied

1. **Close the leaks first.** Deny the weathermap config and output paths at
   Nginx (403), lock the backup directory to root-only, disable the unused
   management socket and remove it from the firewall. Verified the map
   still renders through the permission-checked UI endpoint.
2. **SSH and sudo.** Key-only authentication, root login disabled, an
   allow-list of named admins, forwarding disabled, per-user sudo rules
   replacing a broad group rule. A first attempt failed verification
   because a vendor drop-in won over the new file (OpenSSH uses the first
   value it reads); it was rolled back cleanly and reapplied with a
   drop-in name that sorts earlier — the vendor file itself untouched.
3. **fail2ban.** SSH jail with a fake-address ban/unban test proving the
   firewall action actually works, not just that the daemon runs.
4. **Firewall zones.** Dedicated zone for the overlay interface (SSH +
   HTTPS), LAN access narrowed to rich rules scoped to the office subnet,
   version banners removed from HTTP and PHP responses.
5. **Identity.** Stale client accounts deleted after a database backup;
   password policy set (minimum length, complexity, lockout after repeated
   failures, no forced periodic expiry).
6. **HTTPS everywhere.** Let's Encrypt certificate for the LAN name via
   DNS-01 (no inbound port needed), overlay certificate for the private
   name, force-HTTPS in the application, legacy port reduced to a
   redirect, renewal timers for both certificates. Tested as a normal
   user on both names before the redirect was switched on.
7. **Patching.** Security updates download automatically; installation
   stays a planned window with a pre-patch backup and checksum manifest,
   because the poller must not be surprised.

## Deliberately not done

- **Public access gateway** — designed, then cancelled: the free tier
  required a credit card. The monitoring UI is never published freely.
- **SNMPv3 migration on production devices** — a pilot against a test
  router passed (authPriv, read-only, source-restricted), but another
  office tool still polls devices with the old parameters. Removing
  communities before inventorying that tool could blind it, so device
  migration waits for its own project: add v3 alongside, never yank the
  old access first.
