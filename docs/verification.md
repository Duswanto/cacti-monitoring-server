# Verification

Every stage was verified against criteria written before the change, not
invented after it. The standing baseline for the twice-daily anomaly check
looks like this:

- Poller completing five-minute cycles, enabled-host count matching the
  written baseline, RRD count in the expected range
- Weathermap rendering with zero warnings
- HTTPS login page answering 200 on the LAN and overlay names
- Sensitive paths (map config, map output, backups) answering 403
- Legacy HTTP port answering only a redirect to HTTPS
- fail2ban active with no unexpected bans
- Nightly backup snapshot present and recent; offsite retention exactly
  three sets
- Certificate renewal timers active with future expiry dates
- Disk usage within bounds; no auto-installed updates

## Rules that keep verification honest

- **Anomaly-only reporting.** Checks run morning and afternoon; silence
  means normal. A check that could not run (for example, an approval that
  nobody was awake to grant) is reported as *unverified*, never as healthy.
- **Baseline changes are decisions.** When new hosts are enabled, the
  baseline is updated explicitly and approved — the monitor never quietly
  learns a new normal.
- **Known noise is named.** A test host that is down on its own, or a
  decommissioned device still drawn on the map, is documented in the
  baseline so it does not cry wolf — and so a real outage is not waved
  away as noise.
- **Verify from the affected seat.** Hardening groups were tested as a
  normal monitoring user as well as admin, because permission changes fail
  differently per role.
- **From outside, too.** After the public-access phase was cancelled, the
  would-be public address was checked from the internet to confirm no
  login page is reachable there.
