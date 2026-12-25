# Blocking a Docker service from the internal network (keep internet access)

A runbook for stopping a container from reaching anything on the LAN (or the Docker
host itself) while it keeps internet access and its published web UI still works.

Worked example: **ARTEX on 192.168.1.99**, done 2026-12-15.

---

## How it works

```
                 ┌──────────────────────── Docker host (.99) ───────────────────────┐
 Browser ──:8787─┼─► eth0 ──► DNAT ──► br-artex ──► container                       │
                 │                                    │                             │
                 │       new connection from the container                          │
                 │                                    ▼                             │
                 │   nftables "forward" chain (table inet artex_egress)             │
                 │     • reply to a connection someone else opened? ──► allow       │
                 │     • container ↔ container?                     ──► allow       │
                 │     • on the allowlist (e.g. the LLM)?           ──► allow       │
                 │     • destination is internal/private?           ──► REJECT      │
                 │     • anything else (the internet)               ──► allow       │
                 │                                                                  │
                 │   nftables "input" chain: container → host itself ──► REJECT     │
                 └──────────────────────────────────────────────────────────────────┘
```

Key ideas:

- **Container traffic passes through the host's kernel.** Every packet a container sends
  goes over its bridge interface (`br-xxx`). The host's netfilter firewall (managed with
  `nft`) can filter it there, outside the container, so a process inside it can't turn the
  filter off.
- **Two chains are needed.** Traffic going *through* the host to other machines hits the
  `forward` hook. Traffic going *to* the host (its LAN IP or the bridge gateway, e.g.
  `172.18.0.1`) hits the `input` hook. Docker's `DOCKER-USER` chain only covers `forward`,
  so it leaves the host itself exposed.
- **Connection tracking keeps the UI working.** When you browse to a published port, *you*
  start the connection. The container's replies are `ct state established`, so they're
  allowed. Only connections the container *starts* get checked against the internal-range
  rules.
- **Use a separate nft table, not Docker's.** Docker rebuilds its own `ip filter`/`ip nat`
  tables when it restarts. A separate `inet` table at priority `filter - 10` runs before
  Docker's chains, and a `reject` there is final whatever Docker's rules say.
- **Pin the bridge name.** By default Docker names a compose bridge `br-<random id>`, and the
  ID changes whenever the network is recreated. A fixed name (`br-<svc>`) keeps the rules
  matching.

---

## Prerequisites

- A Linux host using nftables (Rocky/RHEL 9: `nftables` package installed. Docker 29 uses
  iptables-nft, which is nftables underneath.)
- sudo
- The service runs on its **own bridge network**. This does **not** work for
  `network_mode: host`, because then the container shares the host's network stack and
  there's no bridge to filter on.

---

## Step 1: Look at what's running and what it needs

```bash
# Containers, their networks and published ports
docker ps --format "table {{.Names}}\t{{.Networks}}\t{{.Ports}}"

# The network's subnet and current bridge name
docker network ls
docker network inspect <project>_default --format '{{json .IPAM.Config}} {{.Id}}'
ip -br link | grep br-

# Where is the compose file?
docker inspect <container> --format '{{index .Config.Labels "com.docker.compose.project.config_files"}}'

# What INTERNAL hosts does the app legitimately need? (LLM endpoint, DB on another box, etc.)
docker inspect <container> --format '{{json .Config.Env}}' | tr , '\n' | grep -Ei 'url|host|endpoint'

# Existing firewall state (don't clobber anything)
sudo nft list tables
systemctl is-active firewalld
```

For ARTEX this showed:
- network `artex_default`, subnet `172.18.0.0/16`, bridge `br-8d35d7b3e17b` (random name)
- one required internal dependency: the LLM at `192.168.1.194:1234`
- firewalld inactive; an existing `inet monitoring_acl` table, loaded by a systemd unit

---

## Step 2: Pin the bridge name and subnet

Create `docker-compose.override.yml` **next to** the project's `docker-compose.yml`.
Compose loads it automatically, and since it isn't one of the project's own files, an
upgrade that replaces the project's files won't overwrite it.

```yaml
# docker-compose.override.yml
networks:
  default:
    driver_opts:
      com.docker.network.bridge.name: br-<svc>      # ≤15 chars (Linux interface name limit)
    ipam:
      config:
        - subnet: 172.18.0.0/16                       # pick one not used by another network
          gateway: 172.18.0.1
```

> If the service is defined on a named network instead of `default`, put the same
> `driver_opts` / `ipam` under that network's name.

Validate it, then recreate the network (**this restarts the service**):

```bash
cd /path/to/project
docker compose config --quiet          # no output = valid
docker compose down                    # removes containers + network (named volumes are kept)
docker compose up -d
ip -br link show br-<svc>              # should exist now
```

**Not using compose?** Create the network yourself:

```bash
docker network create \
  -o com.docker.network.bridge.name=br-<svc> \
  --subnet 172.30.0.0/16 <svc>-net
docker run --network <svc>-net ...
```

---

## Step 3: Write the nftables rules

`/etc/nftables/<svc>-egress.nft`. Replace `<svc>` everywhere and fill in the
`allow4` set:

```nft
#!/usr/sbin/nft -f
# <svc> containers (bridge br-<svc>) may reach the internet but NOT the internal network.
# Inbound to published ports is unaffected: replies ride ct established.

# Idempotent reload: create-if-missing, delete, then define fresh.
table inet <svc>_egress {}
delete table inet <svc>_egress

table inet <svc>_egress {
  set internal4 {
    type ipv4_addr; flags interval
    elements = { 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16,   # RFC1918
                 100.64.0.0/10,                               # CGNAT / Tailscale
                 169.254.0.0/16,                              # link-local / cloud metadata
                 127.0.0.0/8, 224.0.0.0/4, 255.255.255.255 }  # loopback, multicast, bcast
  }
  set internal6 {
    type ipv6_addr; flags interval
    elements = { fc00::/7, fe80::/10, ff00::/8, ::1 }         # ULA, link-local, mcast, lo
  }

  # Internal exceptions the app genuinely needs: IP . port
  set allow4 {
    type ipv4_addr . inet_service
    elements = { 192.168.1.194 . 1234 }        # e.g. LLM backend; remove if none needed
  }

  chain forward {
    type filter hook forward priority filter - 10; policy accept;
    iifname != "br-<svc>" accept                # only touch this service's traffic
    ct state established,related accept         # replies (keeps the web UI working)
    oifname "br-<svc>" accept                   # container <-> container (e.g. its DB)
    ip daddr . tcp dport @allow4 accept         # explicit internal exceptions
    ip daddr @internal4 limit rate 6/minute log prefix "<svc>-egress-drop " reject with icmpx admin-prohibited
    ip daddr @internal4 counter reject with icmpx admin-prohibited
    ip6 daddr @internal6 counter reject with icmpx admin-prohibited
    # anything left = internet -> falls through to policy accept
  }

  # Container -> the Docker host itself (bridge gateway, host LAN IP, etc.)
  chain input {
    type filter hook input priority filter - 10; policy accept;
    iifname != "br-<svc>" accept
    ct state established,related accept
    counter reject with icmpx admin-prohibited
  }
}
```

Notes on the choices:

| Choice | Why |
|---|---|
| `table inet` | One table covers both IPv4 and IPv6 |
| `priority filter - 10` | Runs before Docker's `filter` (priority 0) chains |
| `iifname != "br-<svc>" accept` first | Nothing else on the host is affected, so you can't lock yourself out of SSH |
| `reject` instead of `drop` | Probes fail instantly instead of hanging until timeout, and it's easier to debug |
| `limit` **before** `log` | Rule order matters: `log … limit` would log every packet. `limit … log` logs at most 6 per minute, and the next rule rejects the rest |
| `169.254.0.0/16` | Also blocks cloud metadata endpoints (169.254.169.254) if this ever runs in a cloud VM |
| Docker DNS still works | The container's resolver (127.0.0.11) is handled by dockerd *inside* the container's namespace. It never crosses the bridge, so no DNS exception is needed |

Check the syntax **before** loading anything:

```bash
sudo nft -c -f /etc/nftables/<svc>-egress.nft && echo SYNTAX_OK
```

---

## Step 4: Load it and make it persistent

`/etc/systemd/system/<svc>-egress.service`:

```ini
[Unit]
Description=nftables: block <svc> containers (br-<svc>) from the internal network
After=network-pre.target
Before=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/sbin/nft -f /etc/nftables/<svc>-egress.nft
ExecStop=/usr/sbin/nft delete table inet <svc>_egress

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now <svc>-egress.service
systemctl is-active <svc>-egress           # -> active
sudo nft list table inet <svc>_egress      # rules are live
```

`Before=docker.service` loads the rules before any container can start at boot.

---

## Step 5: Verify

Many images don't include `curl`, `nc`, or `python`. The reliable approach is to start a
**throwaway test container on the same network**. It enters through the same bridge, so
it's filtered exactly like the real service:

```bash
NET=<project>_default      # e.g. artex_default

for t in 192.168.1.1:80 192.168.1.98:22 192.168.1.100:8000 \
         172.18.0.1:22 192.168.1.99:22 \
         192.168.1.194:1234 1.1.1.1:443; do
  docker run --rm --network $NET curlimages/curl -s -o /dev/null \
    --connect-timeout 4 -w "$t -> rc=%{exitcode}\n" telnet://$t </dev/null
done
```

Reading the results:
- `rc=7` immediately = connection refused/rejected (**blocked**, or the port is simply closed)
- `rc=0` = connected (**allowed**)
- `rc=28` = timeout (something dropped it silently, or the host is down)

To tell "blocked by my firewall" apart from "nothing listening", check the log. A blocked
connection shows up there. A closed port on an allowed destination doesn't:

```bash
sudo journalctl -k --since "5 min ago" | grep <svc>-egress-drop
```

Then confirm the UI still works from another machine:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://<docker-host>:<published-port>/
```

Expected ARTEX results: LAN hosts, `.99` and `172.18.0.1` blocked; `1.1.1.1:443` connects;
`192.168.1.194:1234` passes the firewall (no log entry) and connects if LM Studio is
running; UI returns `200`.

---

## Day-2 operations

```bash
# What has it blocked?
sudo journalctl -k | grep <svc>-egress-drop
sudo nft list table inet <svc>_egress             # counters show hits per rule

# Allow another internal dependency: edit the allow4 set, then
sudo nft -c -f /etc/nftables/<svc>-egress.nft && sudo systemctl restart <svc>-egress

# Allow it live without editing the file (lost on reload/reboot)
sudo nft add element inet <svc>_egress allow4 '{ 192.168.1.100 . 8000 }'

# Temporarily lift the lockdown
sudo systemctl stop <svc>-egress                  # deletes the table
sudo systemctl start <svc>-egress                 # puts it back

# Remove completely
sudo systemctl disable --now <svc>-egress
sudo rm /etc/systemd/system/<svc>-egress.service /etc/nftables/<svc>-egress.nft
sudo systemctl daemon-reload
rm docker-compose.override.yml && docker compose down && docker compose up -d   # optional
```

---

## Adding another service on the same host

Each service gets its **own** pinned bridge, table, rules file and unit. Don't share one
table between services:

| Service | Bridge | Subnet | Table | Unit |
|---|---|---|---|---|
| ARTEX | `br-artex` | 172.18.0.0/16 | `inet artex_egress` | `artex-egress.service` |
| (next) | `br-<svc>` | 172.2x.0.0/16 (unique) | `inet <svc>_egress` | `<svc>-egress.service` |

Alternatively, extend one table to cover several bridges with `iifname { "br-a", "br-b" }`.
Separate tables are easier to remove one at a time.

---

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| Rules loaded but nothing gets blocked | Bridge name doesn't match: `ip -br link \| grep br-`. Was the network recreated without the override? |
| `docker compose up` fails with "Pool overlaps" | The pinned subnet clashes with another Docker network. Pick a different one |
| UI stopped working | Rule order: `ct state established,related accept` must come **before** the reject rules |
| App can't reach a needed internal service | Add it to `allow4` (check `journalctl -k \| grep egress-drop` for the exact IP:port) |
| Rules gone after reboot | `systemctl is-enabled <svc>-egress` should say `enabled` |
| Need to block the internet too | Change it to an allowlist: replace the internal-range reject rules with a final catch-all `reject`, and list permitted external `IP . port` in a set. For cloud APIs whose IPs change, put them behind a filtering proxy (Squid/tinyproxy) instead. Don't use compose `internal: true`, because it also blocks published ports (no UI) |
| Service uses `network_mode: host` | This method doesn't apply. Move it to a bridge network, or filter by UID with `meta skuid` in the `output` hook |
