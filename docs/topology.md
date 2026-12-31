# Topology

```mermaid
flowchart LR
    U[Office users] -->|HTTPS, LAN only| NG[Nginx + PHP-FPM]
    A[Admins] -->|HTTPS + key-only SSH<br/>private overlay| NG
    NG --> UI[Cacti UI]
    UI --> DB[(MariaDB<br/>localhost only)]
    P[Poller<br/>every 5 minutes] -->|SNMP + ICMP| H[Monitored hosts<br/>routers, servers, sites]
    P --> RRD[(RRD history)]
    RRD --> G[Graphs + weathermap]
    G --> UI
    T[Nightly timer] --> B[Encrypted backup<br/>restic + SHA-256 manifest]
    B --> O[Offsite copy<br/>retention: 3 sets]
    C[Twice-daily check] -->|anomaly only| A
    X[Internet] -.->|no route, no public record| NG
```

Redraw this diagram in draw.io or Lucidchart for the portfolio page if a
polished image is preferred; keep all names generic. Never publish the real
weathermap: it is a labelled network diagram.
