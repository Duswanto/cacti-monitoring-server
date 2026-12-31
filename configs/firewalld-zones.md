# Firewall Zones (example)

Principle: the monitoring UI and SSH are reachable from exactly two
places — the office LAN and the private overlay interface. Everything else
gets the default drop.

## Overlay zone

A dedicated zone bound to the overlay interface, so overlay traffic is
never governed by the LAN rules:

```bash
firewall-cmd --permanent --new-zone=overlay
firewall-cmd --permanent --zone=overlay --add-interface=<overlay-iface>
firewall-cmd --permanent --zone=overlay --add-service=ssh
firewall-cmd --permanent --zone=overlay --add-service=https
```

## LAN rich rules

LAN access is scoped to the office subnet instead of opening services to
the whole zone:

```bash
firewall-cmd --permanent --zone=public \
  --add-rich-rule='rule family="ipv4" source address="<office-subnet>" service name="https" accept'
firewall-cmd --permanent --zone=public \
  --add-rich-rule='rule family="ipv4" source address="<office-subnet>" service name="ssh" accept'
```

## Removed

- The unused web management service, removed from both runtime and
  permanent configuration, and its socket disabled.
- Broad `ssh`/`https` services in the default zone, replaced by the rich
  rules above.
- The legacy HTTP port, opened only as far as the redirect requires and
  scoped the same way.

## Verify

```bash
firewall-cmd --get-active-zones
firewall-cmd --zone=overlay --list-all
firewall-cmd --zone=public --list-rich-rules
```

Then test from three seats: a LAN workstation (works), the overlay
(works), and anywhere else (dropped).
