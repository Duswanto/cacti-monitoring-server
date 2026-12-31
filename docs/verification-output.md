# Verification Output Examples

Sanitized examples of the checks described in
[verification.md](verification.md). Values are representative; names and
addresses are generic.

## Poller cycle

```text
POLLER: System stats: Time:119.8 Method:cmd.php Processes:4 Threads:1
        Hosts:24 HostsPerProcess:6 DataSources:412 RRDsProcessed:202
WEATHERMAP: Map rendered, Warnings:0
```

## Access paths

```text
GET https://monitoring.example.invalid/cacti/            -> 200
GET https://monitoring.example.invalid/cacti/plugins/weathermap/configs/ -> 403
GET https://monitoring.example.invalid/cacti/plugins/weathermap/output/  -> 403
GET http://monitoring.example.invalid:<legacy-port>/cacti/ -> 301 to HTTPS
GET https://<public-name>.example.invalid/cacti/         -> not reachable
```

## SSH policy (effective configuration)

```text
passwordauthentication no
permitrootlogin no
allowusers <named-admins>
x11forwarding no
allowagentforwarding no
maxauthtries 3
```

## Backup

```text
snapshot <id> saved, repository check --read-data: no errors
manifest: 5,601 entries verified, 0 mismatches (certificates excluded by design)
offsite sets: 3 (retention limit reached, oldest deletion needs approval)
restore drill: database 136 tables imported, 1,194 RRD files validated
```

## Twice-daily anomaly check

```text
morning check: normal (silent)
afternoon check: 1 host down since 09:25, ping 100% loss,
                 RRD count below baseline -> reported with ticket reference
blocked check: approval pending -> reported as UNVERIFIED, not healthy
```
