# Architecture

One Fedora Server VM carries the whole monitoring stack. The design goal is
boring reliability: few moving parts, every part reachable only from where
it should be.

## Components

- **Nginx + PHP-FPM** serve the Cacti UI over HTTPS. Two names reach the
  same vhost: the office LAN name (Let's Encrypt certificate, DNS-01) and
  the private overlay name (overlay-issued certificate). The legacy HTTP
  port answers only with a redirect to the canonical HTTPS address.
- **MariaDB** listens on localhost only. Nothing off-box can reach the
  database, including the LAN.
- **Poller** runs every five minutes, querying roughly two dozen enabled
  hosts over SNMP with ICMP availability checks. A cycle takes about two
  minutes, leaving headroom inside the five-minute interval.
- **RRD files** hold the time-series history — the asset the migration was
  designed to preserve. Graphs and the weathermap render from them.
- **Weathermap** draws the topology map each poller cycle. Its configuration
  and rendered output directories are denied at the web server; the UI
  serves map images through a permission-checked endpoint instead.
- **SELinux** stays Enforcing. File contexts are fixed properly rather than
  switching the policy off to make a problem disappear.

## Access paths

| Path | Who | How |
| --- | --- | --- |
| Office LAN | Staff | HTTPS, firewall rich rules scoped to the LAN subnet |
| Private overlay | Admins | HTTPS + key-only SSH, dedicated firewall zone on the overlay interface |
| Internet | Nobody | No port forwarding, no public DNS record, no tunnel |

An identity-protected public path was designed (outbound tunnel plus an
access gateway with one-time-code login) but deliberately not activated:
the free tier required a credit card for overage billing. Rather than
publish the UI without that gate, the server stays LAN + overlay only.

## Local patch

One small patch to a Cacti library file works around an SNMP session-reuse
bug that appears with the current PHP and net-snmp combination: each SNMP
operation gets a fresh session. The patch is clearly marked in the file, a
pristine backup is kept beside it, its checksum is part of the backup
manifest, and the upgrade checklist says to reapply and retest it whenever
Cacti or PHP is upgraded.
