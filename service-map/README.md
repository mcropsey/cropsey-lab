# Lab service map

Generated **2026-12-04 05:40** (America/Chicago) by [servicemap-agent](https://github.com/mcropsey/mikes-agents/tree/main/servicemap-agent) on .98. Live page (in Grafana and on the lab network): `http://192.168.1.98:9440/`. Open [`index.html`](index.html) locally for the interactive version.

## Changes since the previous map

- ➕ `litellm` (root podman on hv-rocky-linux-3)
- ➕ `litellm-db` (root podman on hv-rocky-linux-3)
- ➕ `searxng` (root podman on hv-rocky-linux-3)
- ➕ `ai-sim-traffic` (systemd on hv-rocky-linux-3)
- ➕ `cloudflared` (systemd on hv-rocky-linux-3)
- ➕ `litellm-backup` (timer on hv-rocky-linux-3)
- ➕ `mcp-heartbeat` (systemd on hv-rocky-linux-3)
- ➕ `mcp-sweep` (systemd on hv-rocky-linux-3)
- ➕ `api.mypremiumdealership.com` (docker on hv-rocky-linux-4)
- ➕ `cadvisor` (docker on hv-rocky-linux-4)
- ➕ `chromadb` (docker on hv-rocky-linux-4)
- ➕ `crapi-chatbot` (docker on hv-rocky-linux-4)
- ➕ `crapi-community` (docker on hv-rocky-linux-4)
- ➕ `crapi-identity` (docker on hv-rocky-linux-4)
- ➕ `crapi-web` (docker on hv-rocky-linux-4)
- ➕ `crapi-workshop` (docker on hv-rocky-linux-4)
- ➕ `dvga` (docker on hv-rocky-linux-4)
- ➕ `juice-shop` (docker on hv-rocky-linux-4)
- ➕ `mailhog` (docker on hv-rocky-linux-4)
- ➕ `mongodb` (docker on hv-rocky-linux-4)
- ➕ `postgresdb` (docker on hv-rocky-linux-4)
- ➕ `vampi` (docker on hv-rocky-linux-4)
- ➕ `vnotes` (docker on hv-rocky-linux-4)
- ➕ `containerd` (systemd on hv-rocky-linux-4)
- ➕ `docker` (systemd on hv-rocky-linux-4)
- ➕ `containerd` (systemd on rk1)
- ➕ `docker` (systemd on rk1)
- ➕ `alloy` (systemd on jellyfin)
- ➕ `homemovies-sync` (timer on jellyfin)
- ➕ `hv-kvp-daemon` (systemd on jellyfin)
- ➕ `hv-vss-daemon` (systemd on jellyfin)
- ➕ `jellyfin` (systemd on jellyfin)
- ➕ `multipathd` (systemd on jellyfin)
- ➕ `node_exporter` (systemd on jellyfin)
- ➕ `alloy` (systemd on ubuntu-2)
- ➕ `containerd` (systemd on ubuntu-2)
- ➕ `docker` (systemd on ubuntu-2)
- ➕ `hv-kvp-daemon` (systemd on ubuntu-2)
- ➕ `hv-vss-daemon` (systemd on ubuntu-2)
- ➕ `multipathd` (systemd on ubuntu-2)
- ➕ `node_exporter` (systemd on ubuntu-2)
- ➕ `alloy` (systemd on ubuntu-3)
- ➕ `containerd` (systemd on ubuntu-3)
- ➕ `docker` (systemd on ubuntu-3)
- ➕ `hv-kvp-daemon` (systemd on ubuntu-3)
- ➕ `hv-vss-daemon` (systemd on ubuntu-3)
- ➕ `multipathd` (systemd on ubuntu-3)
- ➕ `node_exporter` (systemd on ubuntu-3)
- ➕ `artex-artex-1` (docker on hv-rocky-linux-2)
- ➕ `artex-postgres-1` (docker on hv-rocky-linux-2)
- ➕ `containerd` (systemd on hv-rocky-linux-2)
- ➕ `docker` (systemd on hv-rocky-linux-2)
- ➕ `192.168.1.221:445` (external on )
- ➕ `192.168.1.77:9100 (reserved, not mapped)` (external on )
- ➕ `registry` (k8s on rk1)
- ➕ `pulseboard` (k8s on 192.168.1.77)
- ➖ `api.mypremiumdealership.com` (root podman on hv-rocky-linux-4)
- ➖ `chromadb` (root podman on hv-rocky-linux-4)
- ➖ `crapi-chatbot` (root podman on hv-rocky-linux-4)
- ➖ `crapi-community` (root podman on hv-rocky-linux-4)
- ➖ `crapi-identity` (root podman on hv-rocky-linux-4)
- ➖ `crapi-web` (root podman on hv-rocky-linux-4)
- ➖ `crapi-workshop` (root podman on hv-rocky-linux-4)
- ➖ `dvga` (root podman on hv-rocky-linux-4)
- ➖ `juice-shop` (root podman on hv-rocky-linux-4)
- ➖ `litellm` (root podman on hv-rocky-linux-4)
- ➖ `litellm-db` (root podman on hv-rocky-linux-4)
- ➖ `mailhog` (root podman on hv-rocky-linux-4)
- ➖ `mongodb` (root podman on hv-rocky-linux-4)
- ➖ `postgresdb` (root podman on hv-rocky-linux-4)
- ➖ `searxng` (root podman on hv-rocky-linux-4)
- ➖ `litellm-backup` (timer on hv-rocky-linux-4)
- ➖ `generate_traffic.py` (process on hv-rocky-linux-1)
- ➖ `mcp-heartbeat` (systemd on hv-rocky-linux-1)
- ➖ `mcp-sweep` (systemd on hv-rocky-linux-1)
- ➖ `cloudflared` (systemd on hv-rocky-linux-2)
- ➖ `k3s` (systemd on hv-rocky-linux-2)
- ➖ `192.168.1.78:9100 (reserved, not mapped)` (external on )
- ➖ `nginx` (k8s on hv-rocky-linux-2)
- ➖ `ingress-nginx-controller` (k8s on hv-rocky-linux-2)
- ➖ `juice-shop` (k8s on hv-rocky-linux-2)
- ➖ `vampi` (k8s on hv-rocky-linux-2)
- ➖ `vampi` (k8s on rk1)
- `vnotes` on hv-rocky-linux-1: state running → exited
- host jellyfin: kernel  → 6.8.0-149-generic
- host ubuntu-2: kernel  → 6.8.0-151-generic
- host ubuntu-3: kernel  → 6.8.0-151-generic
- host hv-rocky-linux-4: kernel 5.14.0-687.66.1.el9_8.x86_64 → 5.14.0-741.29.1.el9_9.x86_64

## AI agents & dependencies

Solid arrows: live connections seen at collection time. Dotted: configured in the service environment.

```mermaid
flowchart LR
  subgraph ned5a715a["hv-rocky-linux-1 (192.168.1.98)"]
    n8f651301["alertmanager<br/><small>docker</small>"]
    n8dc796a2["cvewatch<br/><small>timer</small>"]
    nd6fb9104["labwatch<br/><small>timer</small>"]
    n8203cbf4["llmredteam<br/><small>timer</small>"]
    n941b31c1["loki<br/><small>docker</small>"]
    nce8753db["patchwatch<br/><small>timer</small>"]
    n02586a2d["prometheus<br/><small>docker</small>"]
    n6d57d599["secnews<br/><small>timer</small>"]
    n6a5837e4["servicemap<br/><small>timer</small>"]
    na22c2867["servicemap-web<br/><small>systemd</small>"]
    n4542db86["weekrollup<br/><small>timer</small>"]
  end
  subgraph n3f73df33["hv-rocky-linux-3 (192.168.1.100)"]
    nd88ecde4["ai-sim-traffic<br/><small>systemd</small>"]
    nabdfa33b["litellm<br/><small>root podman</small>"]
    ndaa101f8["litellm-backup<br/><small>timer</small>"]
    n7dffea4e["litellm-db<br/><small>root podman</small>"]
    n0fbefd3e["mcp-heartbeat<br/><small>systemd</small>"]
    nd00a940a["mcp-sweep<br/><small>systemd</small>"]
    na87c5178["searxng<br/><small>root podman</small>"]
  end
  subgraph n36ab8e4d["hv-rocky-linux-4 (192.168.1.101)"]
    ne5c7107a["chromadb<br/><small>docker</small>"]
    n79a34d7d["crapi-chatbot<br/><small>docker</small>"]
    na7b42971["crapi-web<br/><small>docker</small>"]
  end
  subgraph nb61e3590["hv-rocky-linux-5 (192.168.1.102)"]
    nfaf72a42["ai-sim<br/><small>systemd</small>"]
    n0286a0d8["crapi-mcp<br/><small>systemd</small>"]
    n3a63784e["vampi-mcp<br/><small>root podman</small>"]
  end
  subgraph n27d5482e["outside the map"]
    nda547473["LM Studio (qwen3.8-27b, RTX 5090)<br/><small>external</small>"]
  end
  n8dc796a2 -.->|4000| nabdfa33b
  n8dc796a2 -.->|3100| n941b31c1
  n8dc796a2 -.->|9090| n02586a2d
  n8dc796a2 -.->|9093| n8f651301
  nd6fb9104 -.->|4000| nabdfa33b
  nd6fb9104 -.->|3100| n941b31c1
  nd6fb9104 -.->|9090| n02586a2d
  nd6fb9104 -.->|9093| n8f651301
  n8203cbf4 -.->|4000| nabdfa33b
  n8203cbf4 -.->|3100| n941b31c1
  n8203cbf4 -.->|9090| n02586a2d
  n8203cbf4 -.->|9093| n8f651301
  nce8753db -.->|4000| nabdfa33b
  nce8753db -.->|3100| n941b31c1
  nce8753db -.->|9090| n02586a2d
  nce8753db -.->|9093| n8f651301
  n6d57d599 -.->|4000| nabdfa33b
  n6a5837e4 -.->|4000| nabdfa33b
  n6a5837e4 -.->|3100| n941b31c1
  n6a5837e4 -.->|9090| n02586a2d
  n6a5837e4 -.->|9093| n8f651301
  n4542db86 -.->|4000| nabdfa33b
  n4542db86 -.->|3100| n941b31c1
  n4542db86 -.->|9090| n02586a2d
  n4542db86 -.->|9093| n8f651301
  nd88ecde4 -->|8011,8012| nfaf72a42
  nabdfa33b -.->|1234| nda547473
  n0fbefd3e -.->|8009| n0286a0d8
  nd00a940a -.->|8009| n0286a0d8
  n0286a0d8 -.->|8888| na7b42971
```

## Hosts

| Host | Role | Services | Scheduled | Containers | k8s | Notable components |
|---|---|---|---|---|---|---|
| **rk1** `192.168.1.75` | Raspberry Pi 5 microk8s node, registry, ingress | 9 | 1 | 0 | 2 | alloy, node_exporter, nginx-ingress-microk8s-controller, registry, scheduled-reboot, containerd, docker, microk8s (snap) ×5 |
| **rk2** `192.168.1.76` | Raspberry Pi 5 microk8s node with ingress | 7 | 1 | 0 | 1 | alloy, node_exporter, nginx-ingress-microk8s-controller, scheduled-reboot, microk8s (snap) ×5 |
| **rasp5** `192.168.1.85` | Raspberry Pi 5 control node with Docker, Apache, Twingate | 6 | 1 | 1 | 0 | alloy, glances, node_exporter, apache2, twingate-jade-limpet, scheduled-reboot, containerd, docker |
| **jellyfin** `192.168.1.90` | Jellyfin media server, home movie sync | 6 | 1 | 0 | 0 | alloy, node_exporter, homemovies-sync, hv-kvp-daemon, hv-vss-daemon, jellyfin, multipathd |
| **ubuntu-1** `192.168.1.91` | Ubuntu general-purpose VM with Artex, Postgres, Docker | 8 | 0 | 2 | 0 | alloy, node_exporter, artex-artex-1, hv-fcopy-daemon, hv-kvp-daemon, hv-vss-daemon, multipathd, artex-postgres-1, containerd, docker |
| **ubuntu-2** `192.168.1.92` | Ubuntu general-purpose VM with Docker and Hyper-V tools | 7 | 0 | 0 | 0 | alloy, node_exporter, hv-kvp-daemon, hv-vss-daemon, multipathd, containerd, docker |
| **ubuntu-3** `192.168.1.93` | Ubuntu general-purpose VM with Docker and Hyper-V tools | 7 | 0 | 0 | 0 | alloy, node_exporter, hv-kvp-daemon, hv-vss-daemon, multipathd, containerd, docker |
| **hv-rocky-linux-1** `192.168.1.98` | Observability hub with Prometheus, Grafana, Loki, VulnNotes, agents | 6 | 8 | 8 | 0 | 🤖 cvewatch, 🤖 labwatch, 🤖 llmredteam, 🤖 patchwatch, 🤖 secnews, 🤖 servicemap, 🤖 weekrollup, agenthub, alloy, monitoring stack ×6, node_exporter, 🤖 servicemap-web, vnotes, vulnnotes, labinventory, containerd, docker |
| **hv-rocky-linux-2** `192.168.1.99` | Rocky host running Artex and PostgreSQL | 4 | 0 | 2 | 0 | alloy, node_exporter, artex-artex-1, artex-postgres-1, containerd, docker |
| **hv-rocky-linux-3** `192.168.1.100` | Kong gateway, Jenkins CI, LiteLLM, Cloudflare | 9 | 1 | 8 | 0 | 🤖 ai-sim-traffic, 🤖 mcp-heartbeat, 🤖 mcp-sweep, 🤖 litellm, 🤖 searxng, alloy, cadvisor, node_exporter, prometheus-podman-exporter, cloudflared, kong, jenkins, jenkins-docker, 🤖 litellm-backup, containerd, docker, kong-db, 🤖 litellm-db |
| **hv-rocky-linux-4** `192.168.1.101` | Rocky host running crAPI, Juice Shop, Vampi | 5 | 0 | 15 | 0 | alloy, node_exporter, prometheus-podman-exporter, vnotes, containerd, docker, 🤖 crapi stack ×10, labapps stack ×4 |
| **hv-rocky-linux-5** `192.168.1.102` | Noname sensor, MCP servers, AI simulator | 6 | 1 | 1 | 0 | 🤖 ai-sim, 🤖 crapi-mcp, 🤖 vampi-mcp, alloy, node_exporter, prometheus-podman-exporter, noname-sensor, sensor_updater.sh |
| hv-rocky-linux-6 `192.168.1.103` | unreachable | | | | | |
| hv-rocky-linux-7 `192.168.1.104` | unreachable | | | | | |
| utility `192.168.1.105` | unreachable | | | | | |

## AI components

| Component | Host | Runtime | Category | Purpose | Schedule / ports |
|---|---|---|---|---|---|
| cvewatch | hv-rocky-linux-1 | timer | AI agents | Matches CVEs to lab software. | *-*-* 06:30:00 America/Chicago |
| labwatch | hv-rocky-linux-1 | timer | AI agents | Generates lab health briefings. | *-*-* 06:15:00 America/Chicago |
| llmredteam | hv-rocky-linux-1 | timer | AI agents | Weekly LLM guardrail evaluation agent. | Sun *-*-* 06:50:00 America/Chicago |
| patchwatch | hv-rocky-linux-1 | timer | AI agents | Daily AI patch and image drift planning | *-*-* 06:45:00 America/Chicago |
| secnews | hv-rocky-linux-1 | timer | AI agents | Creates daily cybersecurity news digest. | *-*-* 06:00:00 America/Chicago |
| servicemap | hv-rocky-linux-1 | timer | AI agents | Daily SSH inventory and LLM labeling for lab service map | *-*-* 05:40:00 America/Chicago |
| weekrollup | hv-rocky-linux-1 | timer | AI agents | Weekly lab digest and agent quality check. | Fri *-*-* 06:55:00 America/Chicago |
| ai-sim-traffic | hv-rocky-linux-3 | systemd | AI agents | AI traffic simulator client for .102 LLM server. |  |
| mcp-heartbeat | hv-rocky-linux-3 | systemd | AI agents | Long-lived MCP heartbeat client to .102 crapi-mcp. |  |
| mcp-sweep | hv-rocky-linux-3 | systemd | AI agents | Long-lived MCP read sweep client to .102 crapi-mcp. |  |
| ai-sim | hv-rocky-linux-5 | systemd | AI agents | AI traffic simulator for sensor discovery |  |
| litellm | hv-rocky-linux-3 | root podman | AI platform | LiteLLM gateway for AI model routing | 4000->4000/tcp |
| searxng | hv-rocky-linux-3 | root podman | AI platform | Web search backend for AI agents | 8088->8080/tcp |
| chromadb | hv-rocky-linux-4 | docker | AI platform | Chroma vector database for AI |  |
| crapi-mcp | hv-rocky-linux-5 | systemd | AI platform | crAPI MCP server exposing lab API tools |  |
| vampi-mcp | hv-rocky-linux-5 | root podman | AI platform | VAmPI MCP server for AI tool access | 5000->5000/tcp |
| LM Studio (qwen3.8-27b, RTX 5090) |  | external | AI platform | Local LLM model server for lab AI work |  |
| servicemap-web | hv-rocky-linux-1 | systemd | Observability | Web server for LLM-labeled lab service map reports |  |
| litellm-backup | hv-rocky-linux-3 | timer | Ops & CI | Nightly backup of LiteLLM database and config | *-*-* 02:30:00 |
| litellm-db | hv-rocky-linux-3 | root podman | Platform & data | PostgreSQL database for LiteLLM gateway |  |
| crapi-chatbot | hv-rocky-linux-4 | docker | Lab target apps | crAPI chatbot service | 0.0.0.0:5500->5500/tcp |

## Every component

<details><summary><b>rk1</b> (192.168.1.75): 12 components</summary>

| Component | Runtime | Category | Purpose | State | Schedule / ports | Image / program |
|---|---|---|---|---|---|---|
| alloy | systemd | Observability | Collects OpenTelemetry telemetry for lab monitoring | running |  | `/usr/bin/alloy run` |
| node_exporter | systemd | Observability | Exports host metrics for Prometheus | running |  | `/usr/local/bin/node_exporter` |
| nginx-ingress-microk8s-controller | k8s | Network & ingress | Ingress controller for MicroK8s traffic | running |  | `registry.k8s.io/ingress-nginx/controller:v1.11.5` |
| registry | k8s | Ops & CI | Local container image registry for microk8s | running | 32000/TCP | `registry:2.8.1` |
| scheduled-reboot | timer | Ops & CI | Guarded daily reboot maintenance job | inactive | *-*-* 03:00:00 | `/usr/local/sbin/safe-reboot.sh` |
| containerd | systemd | Platform & data | Container runtime for lab workloads | running |  | `/usr/bin/containerd` |
| docker | systemd | Platform & data | Docker engine for lab containers | running |  | `/usr/bin/dockerd fd://` |
| snap.microk8s.daemon-apiserver-kicker | systemd | Platform & data | Supports microk8s API server on rk2 | running |  | `/usr/bin/snap run` |
| snap.microk8s.daemon-cluster-agent | systemd | Platform & data | Runs microk8s cluster agent on rk2 | running |  | `/usr/bin/snap run` |
| snap.microk8s.daemon-containerd | systemd | Platform & data | Runs containers for microk8s on rk2 | running |  | `/usr/bin/snap run` |
| snap.microk8s.daemon-k8s-dqlite | systemd | Platform & data | Stores microk8s cluster state on rk2 | running |  | `/usr/bin/snap run` |
| snap.microk8s.daemon-kubelite | systemd | Platform & data | Manages microk8s node workload on rk2 | running |  | `/usr/bin/snap run` |

</details>

<details><summary><b>rk2</b> (192.168.1.76): 9 components</summary>

| Component | Runtime | Category | Purpose | State | Schedule / ports | Image / program |
|---|---|---|---|---|---|---|
| alloy | systemd | Observability | Collects OpenTelemetry telemetry for lab monitoring | running |  | `/usr/bin/alloy run` |
| node_exporter | systemd | Observability | Exports host metrics for Prometheus | running |  | `/usr/local/bin/node_exporter` |
| nginx-ingress-microk8s-controller | k8s | Network & ingress | Ingress controller for MicroK8s traffic | running |  | `registry.k8s.io/ingress-nginx/controller:v1.11.5` |
| scheduled-reboot | timer | Ops & CI | Guarded daily reboot maintenance job | inactive | *-*-* 03:15:00 | `/usr/local/sbin/safe-reboot.sh` |
| snap.microk8s.daemon-apiserver-kicker | systemd | Platform & data | Supports microk8s API server on rk2 | running |  | `/usr/bin/snap run` |
| snap.microk8s.daemon-cluster-agent | systemd | Platform & data | Runs microk8s cluster agent on rk2 | running |  | `/usr/bin/snap run` |
| snap.microk8s.daemon-containerd | systemd | Platform & data | Runs containers for microk8s on rk2 | running |  | `/usr/bin/snap run` |
| snap.microk8s.daemon-k8s-dqlite | systemd | Platform & data | Stores microk8s cluster state on rk2 | running |  | `/usr/bin/snap run` |
| snap.microk8s.daemon-kubelite | systemd | Platform & data | Manages microk8s node workload on rk2 | running |  | `/usr/bin/snap run` |

</details>

<details><summary><b>rasp5</b> (192.168.1.85): 8 components</summary>

| Component | Runtime | Category | Purpose | State | Schedule / ports | Image / program |
|---|---|---|---|---|---|---|
| alloy | systemd | Observability | Collects OpenTelemetry telemetry for lab monitoring | running |  | `/usr/bin/alloy run` |
| glances | systemd | Observability | Glances system monitoring on control node | running |  | `/usr/bin/glances 127.0.0.1` |
| node_exporter | systemd | Observability | Exports host metrics for Prometheus | running |  | `/usr/local/bin/node_exporter` |
| twingate-jade-limpet | docker | Network & ingress | Twingate zero-trust connector on control node | running |  | `twingate/connector:1` |
| apache2 | systemd | Network & ingress | Apache HTTP server on control node | running |  | `/usr/sbin/apachectl start` |
| scheduled-reboot | timer | Ops & CI | Guarded daily reboot maintenance job | inactive | *-*-* 04:00:00 | `/usr/local/sbin/safe-reboot.sh` |
| containerd | systemd | Platform & data | Container runtime for lab workloads | running |  | `/usr/bin/containerd` |
| docker | systemd | Platform & data | Docker engine for lab containers | running |  | `/usr/bin/dockerd fd://` |

</details>

<details><summary><b>jellyfin</b> (192.168.1.90): 7 components</summary>

| Component | Runtime | Category | Purpose | State | Schedule / ports | Image / program |
|---|---|---|---|---|---|---|
| alloy | systemd | Observability | Collects OpenTelemetry telemetry for lab monitoring | running |  | `/usr/bin/alloy run` |
| node_exporter | systemd | Observability | Exports host metrics for Prometheus | running |  | `/usr/local/bin/node_exporter` |
| hv-kvp-daemon | systemd | Ops & CI | Hyper-V key-value pair protocol daemon | running |  | `/usr/sbin/hv_kvp_daemon` |
| hv-vss-daemon | systemd | Ops & CI | Hyper-V volume shadow copy daemon | running |  | `/usr/sbin/hv_vss_daemon` |
| jellyfin | systemd | Ops & CI | Jellyfin media server for streaming home movies | running |  | `/usr/bin/jellyfin $JELLYFIN_WEB_OPT` |
| multipathd | systemd | Ops & CI | Device-mapper multipath storage controller | running |  | `/sbin/multipathd` |
| homemovies-sync | timer | Ops & CI | Daily Jellyfin Home Movies view maintenance job | inactive | *-*-* 03:00:00 | `/usr/local/bin/homemovies-sync.py` |

</details>

<details><summary><b>ubuntu-1</b> (192.168.1.91): 10 components</summary>

| Component | Runtime | Category | Purpose | State | Schedule / ports | Image / program |
|---|---|---|---|---|---|---|
| alloy | systemd | Observability | Collects OpenTelemetry telemetry for lab monitoring | running |  | `/usr/bin/alloy run` |
| node_exporter | systemd | Observability | Exports host metrics for Prometheus | running |  | `/usr/local/bin/node_exporter` |
| artex-artex-1 | docker | Ops & CI | Local Artex operations service | running | 0.0.0.0:8787->8787/tcp, 127.0.0.1:8788->8788/tcp | `artex:local` |
| hv-fcopy-daemon | systemd | Ops & CI | Hyper-V file copy protocol daemon | running |  | `/usr/sbin/hv_fcopy_daemon` |
| hv-kvp-daemon | systemd | Ops & CI | Hyper-V key-value pair protocol daemon | running |  | `/usr/sbin/hv_kvp_daemon` |
| hv-vss-daemon | systemd | Ops & CI | Hyper-V volume shadow copy daemon | running |  | `/usr/sbin/hv_vss_daemon` |
| multipathd | systemd | Ops & CI | Device-mapper multipath storage controller | running |  | `/sbin/multipathd` |
| artex-postgres-1 | docker | Platform & data | PostgreSQL database for Artex | running |  | `postgres:16-alpine@sha256:f2f98726820d0342055351c6e9d36e705f5bfffb3dd53ff556325114b08afb6d` |
| containerd | systemd | Platform & data | Container runtime for lab workloads | running |  | `/usr/bin/containerd` |
| docker | systemd | Platform & data | Docker engine for lab containers | running |  | `/usr/bin/dockerd fd://` |

</details>

<details><summary><b>ubuntu-2</b> (192.168.1.92): 7 components</summary>

| Component | Runtime | Category | Purpose | State | Schedule / ports | Image / program |
|---|---|---|---|---|---|---|
| alloy | systemd | Observability | Collects OpenTelemetry telemetry for lab monitoring | running |  | `/usr/bin/alloy run` |
| node_exporter | systemd | Observability | Exports host metrics for Prometheus | running |  | `/usr/local/bin/node_exporter` |
| hv-kvp-daemon | systemd | Ops & CI | Hyper-V key-value pair protocol daemon | running |  | `/usr/sbin/hv_kvp_daemon` |
| hv-vss-daemon | systemd | Ops & CI | Hyper-V volume shadow copy daemon | running |  | `/usr/sbin/hv_vss_daemon` |
| multipathd | systemd | Ops & CI | Device-mapper multipath storage controller | running |  | `/sbin/multipathd` |
| containerd | systemd | Platform & data | Container runtime for lab workloads | running |  | `/usr/bin/containerd` |
| docker | systemd | Platform & data | Docker engine for lab containers | running |  | `/usr/bin/dockerd fd://` |

</details>

<details><summary><b>ubuntu-3</b> (192.168.1.93): 7 components</summary>

| Component | Runtime | Category | Purpose | State | Schedule / ports | Image / program |
|---|---|---|---|---|---|---|
| alloy | systemd | Observability | Collects OpenTelemetry telemetry for lab monitoring | running |  | `/usr/bin/alloy run` |
| node_exporter | systemd | Observability | Exports host metrics for Prometheus | running |  | `/usr/local/bin/node_exporter` |
| hv-kvp-daemon | systemd | Ops & CI | Hyper-V key-value pair protocol daemon | running |  | `/usr/sbin/hv_kvp_daemon` |
| hv-vss-daemon | systemd | Ops & CI | Hyper-V volume shadow copy daemon | running |  | `/usr/sbin/hv_vss_daemon` |
| multipathd | systemd | Ops & CI | Device-mapper multipath storage controller | running |  | `/sbin/multipathd` |
| containerd | systemd | Platform & data | Container runtime for lab workloads | running |  | `/usr/bin/containerd` |
| docker | systemd | Platform & data | Docker engine for lab containers | running |  | `/usr/bin/dockerd fd://` |

</details>

<details><summary><b>hv-rocky-linux-1</b> (192.168.1.98): 22 components</summary>

| Component | Runtime | Category | Purpose | State | Schedule / ports | Image / program |
|---|---|---|---|---|---|---|
| cvewatch | timer | AI agents (AI) | Matches CVEs to lab software. | inactive | *-*-* 06:30:00 America/Chicago | `/usr/bin/podman run localhost/labagents:latest` |
| labwatch | timer | AI agents (AI) | Generates lab health briefings. | inactive | *-*-* 06:15:00 America/Chicago | `/usr/bin/podman run localhost/labagents:latest` |
| llmredteam | timer | AI agents (AI) | Weekly LLM guardrail evaluation agent. | inactive | Sun *-*-* 06:50:00 America/Chicago | `/usr/bin/podman run localhost/labagents:latest` |
| patchwatch | timer | AI agents (AI) | Daily AI patch and image drift planning | inactive | *-*-* 06:45:00 America/Chicago | `/usr/bin/podman run localhost/labagents:latest` |
| secnews | timer | AI agents (AI) | Creates daily cybersecurity news digest. | inactive | *-*-* 06:00:00 America/Chicago | `/usr/bin/podman run localhost/secnews:latest` |
| servicemap | timer | AI agents (AI) | Daily SSH inventory and LLM labeling for lab service map | activating | *-*-* 05:40:00 America/Chicago | `/usr/sbin/runuser mcropsey` |
| weekrollup | timer | AI agents (AI) | Weekly lab digest and agent quality check. | inactive | Fri *-*-* 06:55:00 America/Chicago | `/usr/bin/podman run SECNEWS_REPORTS=/secnews-reports` |
| alertmanager | docker | Observability | Routes lab monitoring alerts. | running |  | `prom/alertmanager:v0.34.1` |
| cadvisor | docker | Observability | Container metrics exporter for Prometheus | running |  | `ghcr.io/google/cadvisor:v0.60.6` |
| grafana | docker | Observability | Dashboards for lab metrics and logs. | running |  | `grafana/grafana:13.2.2` |
| loki | docker | Observability | Collects and stores lab logs. | running |  | `grafana/loki:3.7.8` |
| loki-proxy | docker | Observability | Nginx reverse proxy for Loki logs on observability hub. | running |  | `nginx:1.28.0-alpine` |
| prometheus | docker | Observability | Collects and stores lab metrics. | running |  | `prom/prometheus:v3.14.0` |
| agenthub | systemd | Observability | Exports agent reports to Prometheus and Loki. | running |  | `/usr/bin/python3 /opt/agenthub/agenthub.py` |
| alloy | systemd | Observability | Collects OpenTelemetry telemetry for lab monitoring | running |  | `/usr/bin/alloy run` |
| node_exporter | systemd | Observability | Exports host metrics for Prometheus | running |  | `/usr/local/bin/node_exporter` |
| servicemap-web | systemd | Observability (AI) | Web server for LLM-labeled lab service map reports | running |  | `/usr/bin/python3 /opt/labagents/app/servicemap_web.py` |
| vnotes | docker | API security | Vulnerability notes web interface. | exited |  | `vnotes:latest` |
| vulnnotes | docker | API security | Vulnerability notes API. | exited |  | `vulnnotes:latest` |
| labinventory | timer | Ops & CI | Collects lab software inventory over SSH. | inactive | *-*-* 05:30:00 America/Chicago | `/usr/bin/python3 /opt/labagents/app/labinventory.py` |
| containerd | systemd | Platform & data | Container runtime for lab workloads | running |  | `/usr/bin/containerd` |
| docker | systemd | Platform & data | Docker engine for lab containers | running |  | `/usr/bin/dockerd fd://` |

</details>

<details><summary><b>hv-rocky-linux-2</b> (192.168.1.99): 6 components</summary>

| Component | Runtime | Category | Purpose | State | Schedule / ports | Image / program |
|---|---|---|---|---|---|---|
| alloy | systemd | Observability | Collects OpenTelemetry telemetry for lab monitoring | running |  | `/usr/bin/alloy run` |
| node_exporter | systemd | Observability | Exports host metrics for Prometheus | running |  | `/usr/local/bin/node_exporter` |
| artex-artex-1 | docker | Ops & CI | Local Artex operations service | running | 0.0.0.0:8787->8787/tcp, 127.0.0.1:8788->8788/tcp | `artex:local` |
| artex-postgres-1 | docker | Platform & data | PostgreSQL database for Artex | running |  | `postgres:16-alpine@sha256:f2f98726820d0342055351c6e9d36e705f5bfffb3dd53ff556325114b08afb6d` |
| containerd | systemd | Platform & data | Container runtime for lab workloads | running |  | `/usr/bin/containerd` |
| docker | systemd | Platform & data | Docker engine for lab containers | running |  | `/usr/bin/dockerd fd://` |

</details>

<details><summary><b>hv-rocky-linux-3</b> (192.168.1.100): 18 components</summary>

| Component | Runtime | Category | Purpose | State | Schedule / ports | Image / program |
|---|---|---|---|---|---|---|
| ai-sim-traffic | systemd | AI agents (AI) | AI traffic simulator client for .102 LLM server. | running |  | `/usr/bin/python3 generate_traffic.py` |
| mcp-heartbeat | systemd | AI agents (AI) | Long-lived MCP heartbeat client to .102 crapi-mcp. | running |  | `/usr/bin/python3 /home/mcropsey/mcp-heartbeat/mcp_heartbeat.py` |
| mcp-sweep | systemd | AI agents (AI) | Long-lived MCP read sweep client to .102 crapi-mcp. | running |  | `/usr/bin/python3 /home/mcropsey/mcp-heartbeat/crapi_sweep.py` |
| litellm | root podman | AI platform (AI) | LiteLLM gateway for AI model routing | running | 4000->4000/tcp | `ghcr.io/berriai/litellm:v1.108.11` |
| searxng | root podman | AI platform (AI) | Web search backend for AI agents | running | 8088->8080/tcp | `docker.io/searxng/searxng:latest` |
| cadvisor | docker | Observability | Container metrics exporter for Prometheus | running |  | `ghcr.io/google/cadvisor:v0.60.6` |
| alloy | systemd | Observability | Collects OpenTelemetry telemetry for lab monitoring | running |  | `/usr/bin/alloy run` |
| node_exporter | systemd | Observability | Exports host metrics for Prometheus | running |  | `/usr/local/bin/node_exporter` |
| prometheus-podman-exporter | systemd | Observability | Exports Podman container metrics for Prometheus | running |  | `/usr/bin/prometheus-podman-exporter $PODMAN_EXPORTER_OPTS` |
| kong | root podman | Network & ingress | Current Kong API gateway instance | running | 80->8000/tcp, 8001->8001/tcp | `localhost/kong-noname:3.9.4-5.0.1-src5` |
| cloudflared | systemd | Network & ingress | Exposes lab services through Cloudflare tunnel | running |  | `/usr/bin/cloudflared tunnel` |
| jenkins | docker | Ops & CI | Jenkins CI server for lab builds | running | 0.0.0.0:50000->50000/tcp, 0.0.0.0:8080->8080/tcp, [::]:50000->50000/tcp | `myjenkins-noname:2.568.3-jdk21` |
| jenkins-docker | docker | Ops & CI | Docker daemon for Jenkins CI builds | running | 0.0.0.0:2376->2376/tcp, [::]:2376->2376/tcp | `docker:dind` |
| litellm-backup | timer | Ops & CI (AI) | Nightly backup of LiteLLM database and config | inactive | *-*-* 02:30:00 | `/opt/litellm/backup.sh` |
| kong-db | root podman | Platform & data | Postgres database backing Kong gateway | running |  | `docker.io/library/postgres:16` |
| litellm-db | root podman | Platform & data (AI) | PostgreSQL database for LiteLLM gateway | running |  | `docker.io/library/postgres:16.15` |
| containerd | systemd | Platform & data | Container runtime for lab workloads | running |  | `/usr/bin/containerd` |
| docker | systemd | Platform & data | Docker engine for lab containers | running |  | `/usr/bin/dockerd fd://` |

</details>

<details><summary><b>hv-rocky-linux-4</b> (192.168.1.101): 20 components</summary>

| Component | Runtime | Category | Purpose | State | Schedule / ports | Image / program |
|---|---|---|---|---|---|---|
| chromadb | docker | AI platform (AI) | Chroma vector database for AI | running |  | `chromadb/chroma:latest` |
| cadvisor | docker | Observability | Container metrics exporter for Prometheus | running | 0.0.0.0:8081->8080/tcp | `ghcr.io/google/cadvisor:v0.60.6` |
| alloy | systemd | Observability | Collects OpenTelemetry telemetry for lab monitoring | running |  | `/usr/bin/alloy run` |
| node_exporter | systemd | Observability | Exports host metrics for Prometheus | running |  | `/usr/local/bin/node_exporter` |
| prometheus-podman-exporter | systemd | Observability | Exports Podman container metrics for Prometheus | running |  | `/usr/bin/prometheus-podman-exporter $PODMAN_EXPORTER_OPTS` |
| vnotes | docker | API security | Vulnerability notes web interface. | running | 0.0.0.0:8000->8000/tcp | `vnotes:latest` |
| mongodb | docker | Platform & data | MongoDB database for crAPI | running |  | `mongo:4.4` |
| postgresdb | docker | Platform & data | PostgreSQL database for crAPI | running |  | `postgres:14` |
| containerd | systemd | Platform & data | Container runtime for lab workloads | running |  | `/usr/bin/containerd` |
| docker | systemd | Platform & data | Docker engine for lab containers | running |  | `/usr/bin/dockerd fd://` |
| api.mypremiumdealership.com | docker | Lab target apps | crAPI gateway service | running |  | `crapi/gateway-service:latest` |
| crapi-chatbot | docker | Lab target apps (AI) | crAPI chatbot service | running | 0.0.0.0:5500->5500/tcp | `crapi/crapi-chatbot:latest` |
| crapi-community | docker | Lab target apps | crAPI community service | running |  | `crapi/crapi-community:latest` |
| crapi-identity | docker | Lab target apps | crAPI identity service | running |  | `crapi/crapi-identity:latest` |
| crapi-web | docker | Lab target apps | crAPI web frontend for lab | running | 0.0.0.0:30080->80/tcp, 0.0.0.0:30443->443/tcp, 0.0.0.0:8443->443/tcp | `crapi/crapi-web:latest` |
| crapi-workshop | docker | Lab target apps | crAPI workshop backend service | running |  | `crapi/crapi-workshop:latest` |
| dvga | docker | Lab target apps | Vulnerable API gateway demo target | running | 0.0.0.0:5013->5013/tcp | `dolevf/dvga:latest` |
| juice-shop | docker | Lab target apps | Vulnerable web shop demo target | running | 0.0.0.0:3000->3000/tcp | `bkimminich/juice-shop:latest` |
| mailhog | docker | Lab target apps | MailHog email catcher for lab | running | 0.0.0.0:8025->8025/tcp | `crapi/mailhog:latest` |
| vampi | docker | Lab target apps | Vulnerable API security demo target | running | 0.0.0.0:5000->5000/tcp | `erev0s/vampi:latest` |

</details>

<details><summary><b>hv-rocky-linux-5</b> (192.168.1.102): 8 components</summary>

| Component | Runtime | Category | Purpose | State | Schedule / ports | Image / program |
|---|---|---|---|---|---|---|
| ai-sim | systemd | AI agents (AI) | AI traffic simulator for sensor discovery | running |  | `/opt/ai-sim/.venv/bin/python /opt/ai-sim/ai_sim_server.py` |
| vampi-mcp | root podman | AI platform (AI) | VAmPI MCP server for AI tool access | exited | 5000->5000/tcp | `localhost/vampi-mcp:latest` |
| crapi-mcp | systemd | AI platform (AI) | crAPI MCP server exposing lab API tools | running |  | `/opt/crapi-mcp/.venv/bin/python /opt/crapi-mcp/server.py` |
| alloy | systemd | Observability | Collects OpenTelemetry telemetry for lab monitoring | running |  | `/usr/bin/alloy run` |
| node_exporter | systemd | Observability | Exports host metrics for Prometheus | running |  | `/usr/local/bin/node_exporter` |
| prometheus-podman-exporter | systemd | Observability | Exports Podman container metrics for Prometheus | running |  | `/usr/bin/prometheus-podman-exporter $PODMAN_EXPORTER_OPTS` |
| sensor_updater.sh | cron | API security | Hourly updater for Noname security sensor | scheduled | 0 * * * * | `/usr/bin/noname-sensor/sensor_updater.sh` |
| noname-sensor | systemd | API security | API security sensor for Noname | running |  | `/usr/bin/noname-sensor/ebpf_entry_point.sh` |

</details>


<sub>fingerprint 9f2767be84220f49 · command lines and secrets are never collected into this map; only program/script paths, images, schedules and ports.</sub>
