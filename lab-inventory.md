# Lab Inventory — 192.168.1.x home lab
**Updated:** 2026-12-03 (**re-purpose .98–.102**: .100 = infra (Kong, Jenkins, LiteLLM, searxng) · .101 = vulnerable test API apps on Docker, safe to power off · .99 = idle (k3s uninstalled, cloudflared moved to .100) · .85 relabelled web origin · VNotes off .98) | 2026-11-16 (VM swap: .103–.105 off, .91–.93 on · Noname sensors: .101 and .99 removed, .102 moved to mikec-lab) | 2026-10-30 (ubuntu-1..3 added) | 13 hosts verified live via SSH (2026-10-07) | Rocky Linux 9.8 / 10.2 Hyper-V VMs + 5x Raspberry Pi 5 (Ubuntu 24.04)
New since 2026-09-29: **mikes-agents** (lab agents on .98 using the local LLM through LiteLLM): the original
set (secnews, labwatch, cvewatch, patchwatch, labinventory, servicemap) plus **five added 2026-10-19** —
alertwatch (event-driven Alertmanager triage), patchrun (approval-gated OS patching), weekrollup (weekly digest
+ agent quality check), agentdemo (safe-vs-hijacked AI agent demo via crAPI MCP) and llmredteam (LiteLLM
guardrail eval). The **Agent Lab** traffic generator was retired (~2026-10-05);
**security patching of all 11 managed hosts** on 2026-10-07 (reboots 22:05 the same night).

### Where the documentation lives

| Doc | Location | Use it for |
|---|---|---|
| Lab inventory (this file) | `~/cropsey-lab/lab-inventory.md` (git clone on .98) | every host, service, port and change |
| **Service map (auto, daily)** | [`service-map/`](service-map/) in this repo · live page `http://192.168.1.98:9440/` | every service, timer, cron job, container, k8s workload and AI agent per host, with dependencies; regenerated 05:40 by servicemap-agent and committed here when it changes |
| **Agent reports (all agents)** | `http://192.168.1.98:9440/reports/` (LAN only) · Grafana *Agent Lab · Daily Reports* + *Agent Lab · Agents II* | every agent's reports by date with its headline (the ten agents incl. alertwatch/patchrun/weekrollup/agentdemo/llmredteam); linked from the cropseyit.com footer on rasp5 |
| Lab agents (mikes-agents) | `~/mikes-agents/` on .98 (git) · per-agent READMEs | what each ops agent does, install, operate, troubleshoot |
| Patching log | `~/patching/2026-10-07/` on .98 | per-host dnf/apt output, `reboots.log` from the reboot run |
| Agent Lab (retired) | `~/agent-lab/` on .101 (README, `docs/MANUAL-SETUP.md`, `docs/BUILD-NOTES.md`) | history of the retired traffic generator |
| Monitoring runbook | `~/MONITORING_SETUP.md` on rasp5 (.85) | Prometheus/Grafana/Loki/Alloy install |
| Previous diagrams | `~/cropsey-lab/archive/2026-09-19/` · hand-made topology (`home-lab-topology.html` + PNGs) removed 2026-10-13, last version in commit `c08a50f` | the 2026-09-19 PNGs; restore the topology with `git checkout c08a50f -- home-lab-topology.html home-lab-topology.png cropsey-lab.png` |
| GitHub | `github.com/mcropsey/cropsey-lab` (these docs) · `mikes-agents` (lab agents) · `agent-lab` (retired) · `vnotes` — all **public** | Clones on .98 push over HTTPS with the token in `~/.git-credentials` (repo-local `credential.helper=store`). The old per-repo deploy keys on .101 are no longer accepted by GitHub. No keys or passwords in any repo. |


---

## Network & Service Diagram

```
┌──────────────────────────────────────────────────────────────────────────────────────────────┐
│                                  192.168.1.x Home Lab                                          │
│                                                                                                │
│  .85 rasp5 (RPi 5)            WEB ORIGIN cropseyit.com (Apache) · admin box (Claude Code)       │
│    [Docker] twingate-jade-limpet · node_exporter · alloy                                        │
│                                                                                                │
│  .98  hv-rocky-linux-1  ★ OBSERVABILITY HUB   grafana:3000 prometheus:9090 alertmanager:9093    │
│                                               loki:3100 cadvisor:8081                           │
│                         ★ LAB AGENTS (podman+timers): secnews·labwatch·cvewatch·patchwatch      │
│                           servicemap·alertwatch(:9435)·patchrun·weekrollup·agentdemo·llmredteam │
│  .99  hv-rocky-linux-2  IDLE — no workloads (node_exporter + Alloy only) since 2026-12-03       │
│  .100 hv-rocky-linux-3  ★ INFRA: cloudflared tunnel · Kong:80/8001 · LiteLLM:4000 · searxng:8088│
│                           Jenkins:8080 (Docker)                                                │
│  .101 hv-rocky-linux-4  ★ VULNERABLE APPS (Docker, can be powered off): crAPI · juice-shop      │
│                           dvga · vampi · vnotes                                                │
│  .102 hv-rocky-linux-5  Noname sensor · crapi-mcp:8009 ai-sim:8011/8012 (vampi-mcp not running)│
│                                                                                                │
│  .75 rk1 ┐                                                                                      │
│  .76 rk2 ┼ microk8s v1.29 (3 nodes): pulseboard (Apache 2.4.70+HTTP/2 + Flask), ingress          │
│  .77 rk3 ┘   joined as worker 2026-12-03 (was rk4 @ .78, renamed/readdressed)                   │
│                                                                                                │
│  .103 hv-rocky-linux-6 ┐ RHCSA RHEL10 practice lab — POWERED OFF since 2026-11-16 (host RAM)    │
│  .104 hv-rocky-linux-7 ┘                                                                        │
│  .105 utility.lab      dnf repo mirror (httpd :80) + NFS exports                                │
│                                                                                                │
│  .91 ubuntu-1 ┐ Ubuntu 24.04 general-purpose VMs (new 2026-10-30): Docker + compose,           │
│  .92 ubuntu-2 │ Claude Code + opencode, git push; node_exporter + alloy                        │
│  .93 ubuntu-3 ┘                                                                                │
│                                                                                                │
│  .194 (not managed here)  LM Studio on RTX 5090 :1234 — qwen3.8-27b, backend for LiteLLM        │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## AI Gateway & Lab Agents (mikes-agents, new 2026-10-07)

Scheduled ops agents on **.98** that use the local LLM (qwen3.8-27b on the RTX 5090) **only through LiteLLM**.
No cloud models. Code, install docs and diagrams: `~/mikes-agents` on .98 = `github.com/mcropsey/mikes-agents`.

```
 .98 hv-rocky-linux-1 (podman + systemd timers)         GATEWAY (.101)                   MODEL (.194)
 05:30 labinventory ──ssh──► 11 hosts (no LLM)                                       ┌───────────────────┐
 05:40 servicemap  ──ssh──► Grafana's hosts, labels ─┐                                 │                   │
 06:00 secnews     ─┐                                  ┌──────────────┐              │ LM Studio :1234   │
 06:15 labwatch    ─┼── one virtual key + agent ──────►│ LiteLLM :4000├─────────────►│ qwen3.8-27b       │
 06:30 cvewatch    ─┤   registry entry per agent       │ qwen3.8-27b  │              │ RTX 5090          │
 06:45 patchwatch  ─┘                                  └──────────────┘              └───────────────────┘
       └──► HTML reports on .98 + email to mcropsey@gmail.com (Gmail SMTP, app password)
```

| Agent | Schedule | What it does | Manual run (on .98) |
|---|---|---|---|
| secnews-agent | daily 06:00 | Cybersecurity news briefing: 9 security RSS feeds + new CISA KEV entries, ranked and summarised | `secnews` |
| labwatch-agent | daily 06:15 | Lab health briefing (GREEN/YELLOW/RED). Snapshot of Prometheus/Loki/Alertmanager, then **its own PromQL/LogQL tool calls** to investigate | `labwatch` |
| cvewatch-agent | daily 06:30 | Matches CVEs newly published on NVD + KEV against the software inventory; **emails only if the lab is affected** | `cvewatch` |
| patchwatch-agent | daily 06:45 | Patch plan: pending updates, Rocky security advisories + CVEs, reboot-needed hosts, broken repos, container images with newer builds. **Reports only; never installs.** | `patchwatch` |
| labinventory | daily 05:30 | (no LLM) SSH inventory of all 11 managed hosts: packages, updates, advisories, containers, k8s images → `/opt/labagents/data/inventory/latest.json` | `labinventory` |
| alertwatch-agent | on alert + daily 07:00 | **Event-driven** triage of Alertmanager alerts (reuses labwatch's Prom/Loki tools); always-on webhook receiver on `:9435`, bounded so it won't fight the interactive GPU | `alertwatch` |
| patchrun-agent | on demand | Applies patchwatch's OS **security** updates, **approval-gated** (token tied to the plan), dry-run by default, never reboots | `patchrun --approve <token>` |
| weekrollup-agent | Fri 06:55 | Weekly digest across all agents **+ a quality check** that flags reports contradicting the data | `weekrollup` |
| agentdemo-agent | on demand | **Demo:** a safe agent vs a prompt-injected ("hijacked") agent driving the same crAPI MCP tools via LiteLLM; shows the cross-account/bulk access pattern a compromised agent produces | `agentdemo --scripted` |
| llmredteam-agent | Sun 06:50 | Safety/guardrail **eval** of the LiteLLM gateway: OWASP-LLM-style probes, judged pass/fail | `llmredteam` |

(servicemap-agent, daily 05:40, is listed under the service-map doc; the five agents from 2026-10-19 above are
documented in `mikes-agents/` with per-agent READMEs and `TALKING-POINTS.md`.)

- Files on .98: `/opt/secnews/` and `/opt/labagents/` (code, root-only env files with keys + Gmail app password,
  `data/reports/<agent>/latest.html`), wrappers in `/usr/local/bin/`, units + timers in `/etc/systemd/system/`.
- **LiteLLM:** each agent has its own virtual key restricted to `qwen3.8-27b`, 1 request in flight, 30 rpm,
  linked by `agent_id` to its entry on the LiteLLM **Agents** page. As of 2026-10-19 there are **13 registered
  agent identities**: the originals (`secnews-agent`, `labwatch-agent`, `cvewatch-agent`, `patchwatch-agent`,
  `servicemap-agent`) plus `alertwatch-agent`, `weekrollup-agent`, `patchrun-agent`, `agentdemo-baseline`,
  `agentdemo-anomaly`, `llmredteam-probe`, `llmredteam-judge` (agentdemo and llmredteam each use two keys).
- **Guardrail:** LiteLLM's default-on `basic-safety-filter` (content filter, created 2026-10-03) blocks normal
  security vocabulary ("attack"). Every agent key carries `metadata.opted_out_global_guardrails:
  ["basic-safety-filter"]` **except `llmredteam-probe`**, which keeps the guardrail on because it is the system
  under test; the filter still applies to every other key.
- GPU use: the morning agents total ~8 min, all before 07:00. The 2026-10-19 additions keep the rule —
  llmredteam (Sun) and weekrollup (Fri) run before 07:00, alertwatch is event-driven but bounded (criticals-only
  during 08:00-22:00), and agentdemo/patchrun are run by hand.

### Agent Lab (retired)

The Agent Lab traffic generator (7 personas on .100/.85/.75/.76, team `agent-lab`, routes `agentlab-main` /
`agentlab-main-patient`, 2026-09-29) is **no longer running**: no `agentlab` containers or services on any host,
no agentlab routes, keys or registry entries in LiteLLM (config backup `config.yaml.bak-pre-agentlab-removal-20261005`
on .101). The `~/agent-lab` directories are still on .101, .100, .85, rk1 and rk2; code + docs remain in
`github.com/mcropsey/agent-lab`.

---

## Observability / Monitoring Topology

Installed 2026-09-18 (metrics) and 2026-09-19 (logs); coverage extended to all 13 hosts since. Full runbook:
`~/MONITORING_SETUP.md` on rasp5; helper scripts in `~/monitoring/`.

```
                         ┌──────────────────────────────────────────┐
                         │  .98  /opt/monitoring  (Docker Compose,   │
   metrics  ──scrape──►  │  Prometheus :9090 ──► Alertmanager :9093  │
   (pull)                │        ▲ remote-write (log-derived series)│
   logs     ──push────►  │  Loki :3100  ──ruler──► Alertmanager      │
   (Alloy)               │  Grafana :3000 ◄── queries both           │
                         │  cAdvisor :8081 (local container metrics) │
                         └──────────────────────────────────────────┘
  node_exporter :9100 → all 12 hosts (.85 .98–.105 rk1–rk3)      Alloy → Loki: all 13 hosts
  cAdvisor      :8081 → .98 .100 .101                             (journal + auditd; docker on .98 .100 .85)
  podman-exp    :9882 → .100 .101 .102 .104
  litellm       :4000/metrics → .100
```
Prometheus: 25 active targets (the `litellm` gateway job added 2026-10-19), all **up**.

**Notes**
- Grafana dashboard folders on .98 (since 2026-12-03, **all hand-maintained JSON** in `/opt/monitoring/grafana/dashboards`,
  one directory = one folder, backups in `/opt/monitoring/grafana/backups/`): Fleet Overview (incl. *Monitoring + Agents Host
  (.98)*), **Infra Host (.100)** (tunnel / Kong / LiteLLM / Jenkins tiles + Docker & Podman containers), **Vulnerable Apps (.101)**
  (cAdvisor-based; uid `crapi-stack-101` kept; DVGA %-of-768 MB-cap tile), **MCP + Sensor Host (.102)**, Logs, **Raspberry Pis**
  (CPU temps of rasp5 + rk1–rk3), Agent Lab, Lab Service Map, LiteLLM, Windows Host (.221).
  The *Fleet Overview* role column comes from the Prometheus `role` labels in `prometheus.yml` (node job).
- `gen_dashboards.py` is **retired** (renamed `*.retired-20261203` on .98 and rasp5, see `RETIRED-gen_dashboards.md`): it
  regenerated the 2026-09 set (k3s, crAPI-on-Podman) and its deploy step wiped the hand-made folders.
  The retired *Agent Lab: AI agent traffic via LiteLLM* dashboard (`/d/agent-lab`) was removed 2026-10-19; don't
  re-run `~/agent-lab/grafana/install.sh` (it would bring it back). JSON kept in `/opt/monitoring/grafana/dashboards-retired/`.
- The provider has `disableDeletion: true`, so deleting a dashboard's JSON file does **not** remove it from Grafana; also
  delete it via the API (`DELETE /api/dashboards/uid/<uid>`, admin auth).
- Prometheus config is a mounted **directory** (`prometheus/config/`); reload with `curl -XPOST localhost:9090/-/reload`.
- Alertmanager now routes firing alerts to the **alertwatch-agent** webhook receiver on `.98:9435` (mikes-agents),
  which triages them with the LLM and emails a note (changed 2026-10-19; the old `null`-receiver config is backed
  up at `/opt/monitoring/alertmanager/config/alertmanager.yml.bak-pre-alertwatch-20261019`). v0.34.1 has no
  lifecycle reload, so the container is restarted after editing.
- The Grafana admin password in `/opt/monitoring/.env` no longer works (changed in the UI since install).
- Firewalls: .98/.101/.102 use firewalld rich rules (**never** `firewall-cmd --reload` there);
  .99/.100 use nft table `inet monitoring_acl` via `monitoring-acl.service`.
- Loki :3100 on .98 accepts pushes only from lab hosts (.75–.78, .85, .99–.105; firewalld rich rules).
- 2026-10-13: port 9440/tcp (servicemap-web) added on .98 with `firewall-cmd --permanent --add-port` **and a
  `--reload`** (before this note was read). Checked afterwards: Docker published ports (vnotes :8000), container
  egress, Grafana/Prometheus/Loki all fine. Next time use `--add-port` without `--permanent`+reload (runtime) plus
  `--permanent` separately.

---

## Host Summary

| IP | Hostname | Role | OS | RAM (total / avail) | Disk used | Uptime |
|----|----------|------|----|-----|-----------|--------|
| .85 | rasp5 | **cropseyit.com web origin** (Apache) + Twingate + admin box | Ubuntu 24.04.5 (RPi 5) | 7.7 / 5.2 Gi | 16 / 117 G | 16h |
| .98 | hv-rocky-linux-1 | **Observability hub** + **lab agents (mikes-agents)** + MCP session host | Rocky 9.8 | 7.5 / 4.9 Gi | 19 / 70 G | 4d |
| .99 | hv-rocky-linux-2 | **Idle** — no workloads (2026-12-03) | Rocky 9.8 | 3.6 / 1.5 Gi | 15 / 70 G | 4d |
| .100 | hv-rocky-linux-3 | **Infrastructure:** Cloudflare tunnel + Kong + Jenkins CI + **LiteLLM AI gateway** + searxng | Rocky 9.8 | 7.5 / 4.9 Gi | 15 / 70 G | 12h |
| .101 | hv-rocky-linux-4 | **Vulnerable test API apps** (Docker; safe to power off) | Rocky 9.8 | 3.6 / 1.2 Gi | 19 / 70 G | 4d |
| .102 | hv-rocky-linux-5 | Noname sensor + MCP servers + AI sim | Rocky 9.8 | 3.6 / 2.1 Gi | 19 / 70 G | 4d |
| .103 | hv-rocky-linux-6 | RHCSA practice workstation (**off** since 2026-11-16) | Rocky 10.2 | 3.6 / 2.6 Gi | 6.5 / 70 G | 4d |
| .104 | hv-rocky-linux-7 | RHCSA practice workstation (**off** since 2026-11-16) | Rocky 10.2 | 3.6 / 2.5 Gi | 11 / 70 G | 4d |
| .105 | utility.lab.example.com | RHCSA utility server: dnf repos + NFS (**off** since 2026-11-16) | Rocky 10.2 | 3.6 / 2.6 Gi | 17 / 70 G | 4d |
| .91 | ubuntu-1 | General purpose (new) | Ubuntu 24.04.5 (Hyper-V) | 3.8 / 3.3 Gi | 3.6 / 38 G | 4h |
| .92 | ubuntu-2 | General purpose (new) | Ubuntu 24.04.5 (Hyper-V) | 3.8 / 3.3 Gi | 3.6 / 38 G | 3h |
| .93 | ubuntu-3 | General purpose (new) | Ubuntu 24.04.5 (Hyper-V) | 3.8 / 3.3 Gi | 3.6 / 38 G | 2h |
| .75 | rk1 | microk8s node | Ubuntu 24.04.4 (RPi 5) | 7.8 / 6.5 Gi | 8.6 / 58 G | 4d |
| .76 | rk2 | microk8s node | Ubuntu 24.04.4 (RPi 5) | 7.8 / 6.4 Gi | 8.7 / 58 G | 4d |
| .77 | rk3 | microk8s worker node (joined 2026-12-03; was rk4 @ .78) | Ubuntu 24.04.4 (RPi 5) | 7.8 / 7.3 Gi | 4.0 / 58 G | <1h |

Rocky VMs: Hyper-V on an Intel i9-9900K @ 3.60 GHz. Raspberry Pis: Pi 5 Model B, aarch64.
⚠ RAM on .99 (was 6.0 Gi) and .101 (was 8.1 Gi) now reports 3.6 Gi — cause not verified (Hyper-V dynamic
memory or a VM resize). .101 is tight with LiteLLM added; keep new workloads off it.
RAM/disk/uptime columns are from 2026-09-29 (ubuntu-1..3: 2026-10-30); every Rocky host reboots on 2026-10-07 22:05+ after patching.

---

## .85 — rasp5

**Role:** **Web origin for cropseyit.com / cropseyconsulting.com / cropseyitsolutions.com** (Apache, docroot `/var/www/html`;
reached through the Cloudflare tunnel connector on .100, not via Kong) + Twingate connector + admin box (Claude Code,
opencode, monitoring runbook `~/MONITORING_SETUP.md`, `~/monitoring/`). **Not** part of any Kubernetes cluster — the only
cluster is microk8s on rk1 + rk2. Superseded September docs moved to `~/archive/lab-docs-2026-09/` (2026-12-03).

| Service / container | Description | Status |
|---------|-------------|--------|
| `twingate-jade-limpet` (Docker) | Twingate connector (remote access) | Up (healthy) |
| `node_exporter.service` | :9100, scraped by Prometheus on .98 | Running |
| `alloy.service` | journal + docker logs → Loki | Running |
| `glances.service` / `atop` / `cups` | local monitoring, accounting, printing | Running |

- Docker Compose CLI plugin v5.5.1 installed per-user (`~/.docker/cli-plugins`) for the Agent Lab (2026-09-29; Agent Lab since retired).
- SSH mesh hub: passwordless to .98–.102 and rk1–rk3 with `~/.ssh/id_ed25519`; **.103–.105 still reject this key**
  (they accept the key on .101).

---

## .98 — hv-rocky-linux-1

**Role:** Observability hub (Grafana/Prometheus/Loki/Alertmanager) + **lab agents (mikes-agents)** + MCP session host

| Container (Docker) | Image | Ports |
|------|-------|-------|
| `grafana` | `grafana/grafana:13.2.9` | :3000 (host net) |
| `prometheus` | `prom/prometheus:v3.14.0` | :9090 (host net) |
| `alertmanager` | `prom/alertmanager:v0.34.1` | :9093 (host net) |
| `loki` | `grafana/loki:3.7.8` | :3100 (host net) |
| `cadvisor` | `ghcr.io/google/cadvisor:v0.60.6` | :8081 (host net) |
| `vnotes` | `vnotes:latest` | **Stopped 2026-12-03, restart=no** — app moved to .101 (kept for rollback) |
| `vulnnotes` | `vulnnotes:latest` | **Exited 13 days ago** (old copy of the VulnNotes app; safe to remove) |

Systemd: `docker`, `containerd`, `node_exporter`, `alloy`. (`mcp-heartbeat` / `mcp-sweep` and the ai-sim generator moved to .100 on 2026-12-03; units disabled here, code left in `~/mcp-heartbeat`, `~/ai-sim`; the commented ai-sim cron line is obsolete.)

**MCP server `servicemap`** (added 2026-12-24): `/opt/labagents/app/servicemap_mcp.py`, read-only, stdio, **no port and no service**. MCP clients start it over SSH for the length of a session (`claude mcp add --scope user servicemap -- ssh -o BatchMode=yes 192.168.1.98 python3 /opt/labagents/app/servicemap_mcp.py`; registered on the Mac). Tools: `lab_hosts`, `find_components`, `dependencies`, `exposure`, `ssh_trust`, `vulnerable_exposed`, `security_changes`. It reads servicemap's daily output, so it lives here with the data rather than on .102 with the network MCP servers. See [mikes-agents/servicemap-agent](https://github.com/mcropsey/mikes-agents/tree/main/servicemap-agent).

**Lab agents** (rootful **podman**, started by systemd timers; see *AI Gateway & Lab Agents* above):

| Timer → service | Image / command | Data |
|---|---|---|
| `labinventory.timer` 05:30 | `/opt/labagents/app/labinventory.py` on the host as mcropsey (SSH + `sudo -n` to all managed hosts) | `/opt/labagents/data/inventory/` |
| `secnews.timer` 06:00 | `localhost/secnews` | `/opt/secnews/data/reports/` |
| `labwatch.timer` 06:15 · `cvewatch.timer` 06:30 · `patchwatch.timer` 06:45 | `localhost/labagents` (`python -m labagents.<agent>`, `--network host`) | `/opt/labagents/data/reports/<agent>/` |

Secrets: `/opt/secnews/secnews.env`, `/opt/labagents/labagents.env` (root, 600: LiteLLM keys, Gmail app password).
Git clones here: `~/mikes-agents`, `~/cropsey-lab` (`~/vnotes` is the old VNotes deploy dir, now unused). ⚠ **Pushes from .98 fail since 2026-11-21:** `~/.git-credentials` is empty, so servicemap's daily commits stay local (14 were relayed to GitHub on 2026-12-03). Needs a new credential — see the 2026-12-03 change log entry.
.98 has passwordless SSH + `sudo -n` to .99–.105, rasp5, rk1, rk2 (used by labinventory and the reboot run).

| URL | What |
|-----|------|
| http://192.168.1.98:3000 | Grafana |
| http://192.168.1.98:9090 | Prometheus |
| http://192.168.1.98:9093 | Alertmanager |
| http://192.168.1.98:3100 | Loki API (query via Grafana) |
| http://192.168.1.98:8081 | cAdvisor |

/etc/hosts pins every Kong hostname (crapi, mail, juice, vampi, dvga, notes, jenkins `.cropseyit.com`) to **192.168.1.100** so generator traffic never goes through Cloudflare.

---

## .99 — hv-rocky-linux-2

**Role:** **Idle since 2026-12-03** — no workloads; only node_exporter + Alloy (Prometheus `role: "idle (no workloads)"`).
All container and Kubernetes software was **removed** on 2026-12-03 (k3s via its uninstaller, ~6.9 GB freed; Podman/buildah
stack; cloudflared + tunnel token; nothing was running at the time). The tunnel connector now runs on .100.
Archive of the old cluster state / kubeconfig / sidecar manifests: `.98:~/migration-20261203/99-k3s-home-archive.tgz`.
Firewall: nft `inet monitoring_acl`.

---

## .100 — hv-rocky-linux-3

**Role:** **Infrastructure box** — **Cloudflare tunnel connector** (`cloudflared` 2026.12.0, moved from .99 on 2026-12-03; tunnel `mcropsey`, dashboard-managed, `--token-file /etc/cloudflared/token`, systemd `cloudflared.service`, repo `cloudflared-stable`), Kong API gateway (front door for every lab app, global Noname plugin), Jenkins CI,
**LiteLLM AI gateway** and searxng (both moved here from .101 on 2026-12-03). Keep this host up.

| Container | Runtime | Image | Ports |
|------|---------|-------|-------|
| `kong` + `kong-db` | Podman (rootful) | `localhost/kong-noname:3.9.4-5.0.1-src5` (global `nonamesecurity` plugin → mikec-lab engine directly, not via the .102 sensor), `postgres:16` | 0.0.0.0:80→8000, :8001 admin |
| `litellm` + `litellm-db` | Podman quadlets | `ghcr.io/berriai/litellm:v1.108.11`, `postgres:16.15` | :4000 |
| `searxng` | Podman **quadlet** (`/etc/containers/systemd/searxng.container` → `searxng.service`, `Restart=always`, healthcheck `/healthz`, kill-tested 2026-12-03) | `searxng/searxng:latest` (volume `searxng`) | **:8088** (Jenkins owns :8080); `SEARXNG_URL` in opencode `~/.config/opencode/config.json` on the Mac, .85, .98–.102, rk1, rk2, rk3, ubuntu-1 (.92/.93/.103–.105 were off — update them when powered on) |
| `jenkins` | Docker | `myjenkins-noname:2.568.3-jdk21` | :8080, :50000 |
| `jenkins-docker` | Docker | `docker:dind` | :2376 (TLS) |
| `cadvisor` | Docker | `ghcr.io/google/cadvisor:v0.60.6` | :8081 |

**Traffic generators (moved from .98 on 2026-12-03, clients here → servers on .102):**

| systemd unit | Code | Target | Notes |
|---|---|---|---|
| `ai-sim-traffic.service` | `~/ai-sim/generate_traffic.py --rounds 0 --delay 1` (stdlib) | ai-sim LLM :8011 + GenAI :8012 on .102 | log `~/ai-sim/traffic.log`, `/etc/logrotate.d/ai-sim-traffic` (200M ×3) |
| `mcp-heartbeat.service` | `~/mcp-heartbeat/mcp_heartbeat.py --loop --interval 45 --reinit-every 20` | crapi-mcp :8009 on .102 | long-lived MCP session for Noname |
| `mcp-sweep.service` | `~/mcp-heartbeat/crapi_sweep.py --loop --interval 60 --mode reads --reinit-every 15` | crapi-mcp :8009 on .102 | crapi-mcp → crAPI on .101, so it errors while .101 is off |

All `Restart=always`/`on-failure`, enabled at boot, visible in node_exporter (`unit-include`) and as tiles on *Infra Host (.100)*.

**Tunnel routes (2026-12-03):** crapi / mail / jenkins / notes / vampi / dvga / juice `.cropseyit.com` → Kong http://192.168.1.100:80;
litellm.cropseyit.com → http://192.168.1.100:4000 (direct); apex + www of cropseyit.com / cropseyconsulting.com / cropseyitsolutions.com → .85:80 (direct).

**Kong routes (2026-12-03)** — exactly the tunnel's Kong hostnames, all services enabled:

| Host | Service | Upstream |
|---|---|---|
| crapi.cropseyit.com | crapi-app | 192.168.1.101:8888 |
| mail.cropseyit.com | crapi-mail | 192.168.1.101:8025 |
| juice.cropseyit.com | juice-shop | 192.168.1.101:3000 |
| vampi.cropseyit.com | vampi | 192.168.1.101:5000 |
| dvga.cropseyit.com | dvga | 192.168.1.101:5013 |
| notes.cropseyit.com | notes | 192.168.1.101:8000 |
| jenkins.cropseyit.com | jenkins | 192.168.1.100:8080 |

crAPI/mail moved back from `*.cropseyitsolutions.com` (those names never resolved) to `*.cropseyit.com`. Removed:
`juice-nomon`, `vampi-k3-root`, `vampi-k8-root` and the `k8s` service (→ microk8s .75). Rate limiting stays off for
crapi-app/crapi-mail (since 11-23), on for the rest. Pre-change export: `~/migration-20261203/` (services, routes,
plugins JSON + `kong-db.pgdump`). When .101 is powered off, its routes return 502 while Jenkins/LiteLLM keep working.

Systemd: `docker`, `containerd`, `node_exporter`, `prometheus-podman-exporter` (:9882), `alloy`, `litellm*.service`
(quadlets in `/etc/containers/systemd/`), `litellm-backup.timer` (02:30, `/opt/litellm/backup.sh`), `podman-restart`.
URLs: Jenkins http://192.168.1.100:8080 (`/blue`; public https://jenkins.cropseyit.com), Kong proxy :80, Kong admin :8001,
LiteLLM :4000/ui, searxng :8088, cAdvisor :8081. Firewall: nft `inet monitoring_acl`.
`jenkins` restart policy `unless-stopped` (since 2026-10-07). Jenkins image plugins (as of 2026-09-19): blueocean,
docker-workflow, github, github-branch-source, pipeline-model-definition, credentials-binding, plain-credentials, git,
workflow-aggregator; JDK21 + Docker CLI. Job `vnotes` deploys to **.101** (Jenkinsfile `DEPLOY_HOST`, since 2026-12-03).

### LiteLLM details (on .100)


| Item | Value |
|------|-------|
| Container | `litellm` — `ghcr.io/berriai/litellm:v1.108.11`, rootful Podman quadlet (`litellm.service`), `0.0.0.0:4000→4000` |
| Config | `/opt/litellm/config.yaml` (bind-mounted read-only; edit then `sudo systemctl restart litellm`). Backups `config.yaml.bak*` alongside |
| Secrets | master key / DB URL / UI login in the container env (`/opt/litellm/litellm.env`, root-only) |
| Database | Its own Postgres container `litellm-db` (`postgres:16.15`, quadlet `litellm-db.service`, volume `litellm-db`), database `litellm` — virtual keys, teams, spend logs. **Not** shared with crAPI: crAPI's `postgresdb` holds only the `crapi` DB, so wiping crAPI does not touch LiteLLM |
| Networks | `litellm` (10.89.1.0/24, `litellm.network`; just `litellm` + `litellm-db`). Separate from crAPI's `docker_default` |
| Backend | LM Studio at `http://192.168.1.194:1234/v1` (RTX 5090) |
| UI | http://192.168.1.100:4000/ui · public https://litellm.cropseyit.com (tunnel → .100:4000, not via Kong) |

| Model name | Backend model | Notes |
|---|---|---|
| `qwen3.8-27b` | qwen/qwen3.8-27b | **Default model kept loaded in LM Studio** (~78 tok/s on the 5090) |
| `qwen3.6-35b-a3b`, `gemma-4-31b-qat`, `muse-glimmer` | — | Available, but calling them makes LM Studio load them next to qwen3.8 and pushes it partly onto CPU (~0.3 tok/s). Avoid unless you unload qwen3.8 first. |
| `nomic-embed-text` | text-embedding-nomic-embed-text-v1.5 | Embeddings |

The `agentlab-main` / `agentlab-main-patient` routes, team `agent-lab` and its keys were removed with the
Agent Lab (~2026-10-05; backup `config.yaml.bak-pre-agentlab-removal-20261005`).

As of 2026-10-07 LiteLLM runs as **quadlets** (`/etc/containers/systemd/litellm.container` → `litellm.service`,
image pinned `v1.108.11` (the 12-01 revert of .101 to its 11-17 checkpoint had silently rolled it back to v1.104.0; moved to .100 as v1.104.0 and re-upgraded there 2026-12-03 — DB dump `backups/litellm-pre-1.108.11-20261203.pgdump`, quadlet backup `litellm.container.bak-pre-1.108.11-20261203`); `litellm-db.container` → own Postgres `postgres:16.15`,
network `litellm.network`).

**Agents page:** 12 registered agents (36 virtual keys in the DB at the 2026-12-03 move) (the lab agents on .98) as of 2026-10-19 — `secnews-agent`,
`labwatch-agent`, `cvewatch-agent`, `patchwatch-agent`, `servicemap-agent`, `alertwatch-agent`,
`weekrollup-agent`, `patchrun-agent`, `agentdemo-baseline`, `agentdemo-anomaly`, `llmredteam-probe`,
`llmredteam-judge` — each linked to its own virtual key via `agent_id`; keys allow only `qwen3.8-27b`,
1 request in flight, 30 rpm. All opt out of `basic-safety-filter` except `llmredteam-probe` (system under test).
Registration script: `~/mikes-agents/litellm/register_agent.py` (runs inside the
container, so the master key never leaves it).

**Guardrail:** `basic-safety-filter` (`litellm_content_filter`, pre_call, **default on**, created 2026-10-03):
blocks the harm/violence/self-harm/child-safety/prompt-injection/exfiltration categories at medium severity.
Every lab-agent key opts out of it via key metadata `opted_out_global_guardrails` (admin-set only) **except
`llmredteam-probe`** (2026-10-19), which keeps it on so llmredteam can test the guardrail; everything else is
still filtered. The agents do no guardrailing of their own — it is all enforced here at the gateway.

**Metrics (added 2026-10-19):** LiteLLM's native Prometheus integration is on — `litellm_settings:
callbacks: ["prometheus"]` and `require_auth_for_metrics_endpoint: false` in `/opt/litellm/config.yaml`
(backup `config.yaml.bak-pre-prometheus-20261019`; restart `sudo systemctl restart litellm`). Prometheus on
.98 scrapes `192.168.1.100:4000/metrics/` (job `litellm`); `/metrics` is public but carries only aggregate
request/token/spend/latency data (no prompts or secrets) and the lab is firewalled. Grafana dashboard
**LiteLLM Gateway** (`/d/litellm-gateway`, folder *LiteLLM*) shows requests / failed-or-blocked (a guardrail
BLOCK is an HTTP 400) / tokens / spend / latency incl. guardrail overhead, all **per agent** (`api_key_alias`).
Source JSON: `mikes-agents/litellm/grafana/litellm-gateway.json`.

---

## .101 — hv-rocky-linux-4

**Role:** **Vulnerable test API apps only**, all on **Docker** (installed 2026-12-03, `userland-proxy: false` so Kong/Noname see
real client IPs). Nothing else depends on this box — it can be powered off; Kong on .100 then returns 502 for its routes.
Podman is still installed but runs nothing; the old Podman volumes (`docker_*`, `litellm-db`, `searxng`) are kept for rollback.

| Project (compose) | Containers | Host ports | Data |
|---|---|---|---|
| crAPI — `~/crAPI/deploy/docker` (project `docker`, + `docker-compose.override.yml` = restart policy) | crapi-web, crapi-identity, crapi-community, crapi-workshop, crapi-chatbot, api.mypremiumdealership.com, postgresdb, mongodb, chromadb, mailhog | 8888, 8443, 30080, 30443 (web) · 8025 (MailHog) · 5500 (chatbot) | volumes `docker_postgresql-data`, `docker_mongodb-data`, `docker_chromadb-data` (copied from Podman) |
| labapps — `/opt/labapps/compose.yml` | juice-shop, dvga (**768 MB cap, no swap**), vampi (`vulnerable=1`), cadvisor | 3000, 5013, 5000, 8081 | in-container (VAmPI: `GET /createdb` after a recreate) |
| vnotes — `~/vnotes` (deployed by Jenkins on .100 over SSH) | vnotes | 8000 | volume `vnotes_vnotes-data` (SQLite + `.jwt_secret`, copied from .98) |

Images were moved with `save | load` (no re-pull), so app versions are unchanged; don't `pull` unless you mean to upgrade.
`crapi.service` (podman-compose) is disabled; Docker restart policies bring everything back at boot.

⚠ **DVGA memory cap (2026-12-01):** DVGA's GraphQL DoS bugs are intentional; on 12-01 one query grew it
56 MB → 1.9 GB, used up the VM's RAM + swap, and hung .101 (no OOM kill, only swap thrash). The VM was reverted to the
11-17 `base` checkpoint — which also **silently dropped the cap** (found missing 2026-12-03). The cap now lives in
`/opt/labapps/compose.yml` (`mem_limit`/`memswap_limit: 768m`), so it survives recreation. Hyper-V "Shut Down" on a
thrashing guest falls back to Save → Restore, which brings back the same hung RAM image — use **Turn Off**.

Systemd: `docker`, `containerd`, `node_exporter`, `prometheus-podman-exporter`, `alloy`.
Firewall: firewalld rich rules — **never** `firewall-cmd --reload`.
VulnNotes demo users: alice/alice123, bob/bob12345, charlie/charlie1 (user), admin/admin123 (admin).

The notes below are from when .101 ran a Noname sensor (removed 2026-11-16); they still apply to .102.

⚠ **Noname sensor repo** (`/etc/yum.repos.d/noname-registry.repo`, `[Noname-Artifactory]` on Google Artifact
Registry, credential embedded in the URL) fails since ~2026-10 (repomd.xml can't be downloaded, likely an expired
or rotated credential). Set `skip_if_unavailable=1` on 2026-10-07 so plain `dnf` keeps working (backup
`/root/noname-registry.repo.bak-20261007`). **Working again by 2026-10-30:** that day's `dnf update` upgraded
`noname-sensor-ebpf-rhel9` 3.3-62 → **3.3-64** from it. Same on .102.

⚠ **Noname sensor upgrades disable the sensor (vendor RPM bug) — auto-fixed since 2026-10-30.** On an upgrade dnf runs
the new package's `%post` (enable + start, install the hourly updater cron) and *then* the old package's `%postun`.
Noname's `%postun` always runs `systemctl stop` + `disable` and deletes `/etc/cron.d/noname_security_sensor_cron_policy`,
with no `if [ $1 -eq 0 ]` (real uninstall) guard. So every upgrade or reinstall left the sensor off. The 10-30
3.3-64 upgrade did exactly that on .101 and .102; 3.3-64 has the same scriptlet. Fix, on both hosts:
`python3-dnf-plugin-post-transaction-actions` (BaseOS) + `/etc/dnf/plugins/post-transaction-actions.d/noname-sensor.action`
(`noname-sensor-ebpf-rhel9:in:/usr/local/sbin/noname-sensor-reenable`). After the whole transaction, the script puts the
cron job back and runs `systemctl enable --now noname-sensor`. It covers manual `dnf update`, patchrun and the sensor's
own hourly `sensor_updater.sh` (it calls `yum`); a bare `rpm -U` would bypass it. Check it fired:
`journalctl -t noname-sensor-reenable`. Tested with `dnf reinstall noname-sensor-ebpf-rhel9` on both hosts.

---

## .102 — hv-rocky-linux-5

**Role:** Noname Sensor (mikec-lab) + MCP servers + AI simulator

| Service | Port |
|---------|------|
| `crapi-mcp.service` (crAPI MCP, Streamable HTTP) | 8009 |
| `ai-sim.service` (LLM + GenAI API simulator) | 8011 / 8012 |
| `vampi-mcp` (Podman container) | 5000 |
| `noname-sensor`, `node_exporter`, `prometheus-podman-exporter`, `alloy` | — / 9100 / 9882 |

Services live under `/opt/{crapi-mcp,ai-sim}` with their own `.venv`. firewalld rich rules — never `--reload`.
Noname sensor repo: same `[Noname-Artifactory]` repo as .101, same `skip_if_unavailable=1` setting (2026-10-07).
Same upgrade bug and same auto re-enable dnf hook as .101 (see the ⚠ note there).
Sensor: `noname-sensor-ebpf-rhel9-3.3-65`, engine `https://mikec-lab.nonamesec.com/engine` (source index 1), set up by the
user 2026-11-16 19:07 (was michaelc-lab). `noname-mcp` (:8013) was decommissioned 2026-11-16; backup `/root/noname-mcp-decom-20261116.tgz`.

---

## .75 / .76 — rk1, rk2 (Raspberry Pi 5)

**Role:** 2-node **microk8s v1.29.15** cluster

| microk8s workload | Status |
|---|---|
| `pulseboard/pulseboard` (1 pod, 2 containers: apache + app) | Running |
| `ingress/nginx-ingress-microk8s-controller` (per node) | Running |
| kube-system: calico, coredns, hostpath-provisioner, metrics-server | Running |

Add-ons: dns, ha-cluster, helm/helm3, hostpath-storage, ingress, metrics-server, storage.
The Agent Lab `agentlab.service` is gone (retired); `~/agent-lab` + `.venv` remain on both nodes.
`node_exporter` + `alloy` running (log shipping TODO from 09-19 is done).

## .77 — rk3 (Raspberry Pi 5, microk8s worker)

**Role:** third microk8s worker node, joined the rk1/rk2 cluster 2026-12-03 (`--worker`, via `microk8s add-node`/`microk8s join`). This is the Pi formerly called rk4 at .78 — renamed (`hostnamectl set-hostname rk3`, `preserve_hostname: true` in cloud-init so it sticks across reboots) and readdressed to .77 by the owner's own DHCP lease change, then rebooted. Runs `node_exporter`, `alloy`, and now `microk8s` (kubelet/containerd) like rk1/rk2. The .78/rk4 identity is retired.

---

## .103 / .104 / .105 — RHCSA RHEL10 practice lab (Rocky 10.2)

> **Powered off since 2026-11-16 ~20:20.** The Hyper-V host (OFFICE-PC .221, 64 GB) can't run every VM at once, so
> this set and ubuntu-1..3 take turns. Shut down cleanly with `Stop-VM`. Alertmanager silence `b86e87fa…`
> (`host=~hv-rocky-linux-6|hv-rocky-linux-7|utility`, 30 days) — **expire it when they come back**. The service
> map carries their last-good entries forward (20:13 snapshot) so they don't show as removed.

| Host | Role | Notable |
|---|---|---|
| .103 hv-rocky-linux-6 | practice workstation | GNOME (gdm), Cockpit :9090, CUPS |
| .104 hv-rocky-linux-7 | practice workstation | GNOME, Cockpit :9090, `prometheus-podman-exporter` :9882 |
| .105 utility.lab.example.com | utility server | httpd :80 serving dnf repos (`/rhel10/` BaseOS + AppStream, flatpak); NFS exports `/home/guests`, `/exports/docs`, `/exports/data` to 192.168.1.0/24 |

All three: `node_exporter` + `alloy` running and scraped/shipped to .98. No containers.

## .91 / .92 / .93 — ubuntu-1, ubuntu-2, ubuntu-3 (new 2026-10-30)

> **Running again since 2026-11-16 ~20:20** (swapped in for .103–.105). Booted clean, no failed units. Currently
> **no k3s and no containers** (Docker up, `docker ps -a` empty): the user rebuilds these from scratch to test the
> Kong / k3s install guides, so an empty box is expected. Their old silence `80729e19…` was expired.

**Role:** general-purpose Ubuntu 24.04 VMs on the Hyper-V host (OFFICE-PC, .221), stored under `D:\Virtual Machines`.
Gen2, 2 vCPU, 4 GB static RAM, 40 GB disk, built from the Ubuntu cloud image with a cloud-init seed (cloud-init now disabled).

> **The Hyper-V host itself (OFFICE-PC, .221, Windows 11 Pro)** is reached over SSH as the Microsoft account
> email `mwcropsey@outlook.com` (OpenSSH Server's Windows auth, not a local username) - distinct from the plain
> `mcropsey` login used for the guest VMs below. Passwordless key access set up 2026-12-03: lab `id_ed25519.pub`
> installed into `C:\ProgramData\ssh\administrators_authorized_keys` (ACL restricted to SYSTEM + Administrators,
> required for admin-account pubkey auth on Windows OpenSSH). Guests confirmed via `Get-VM`: `hv-rocky-linux-1..8`
> (`.98`-`.102` + 3 powered-off spares) and `ubuntu-1..3` (`.91`-`.93`).
Static IP, gateway .1, DNS 1.1.1.1 / 8.8.8.8.

| Item | Detail |
|---|---|
| Login | `mcropsey`, same SSH keys as the other hosts, NOPASSWD sudo, SSH password auth on (like the Rocky hosts) |
| Containers | Docker 29.1.3 (`docker.io`) + Compose v2 2.40.3; `mcropsey` in the `docker` group; container logs ship to Loki (`job="docker"`) |
| Dev tools | Claude Code + opencode with the same config as .98 (Claude login is per box); Node 22 for the MCPs; git commit/push over HTTPS like .98 |
| Monitoring | `node_exporter` :9100 + `alloy` (journald, auditd, docker) → .98; Prometheus `node` targets `host: ubuntu-1..3` |

On the service map since 2026-10-30.

---

## Noname capture points (as of 2026-11-16)

| Host | Type | Tenant | Status |
|------|------|--------|--------|
| .102 | eBPF host sensor `noname-sensor-ebpf-rhel9-3.3-65` | mikec-lab | **running** (sees MCP :8009, ai-sim :8011/:8012, vampi-mcp :5000) |
| .100 | Kong `nonamesecurity` plugin 5.0.1 (global) | mikec-lab | **running** |
| .101 | eBPF host sensor | michaelc-lab | **removed** 2026-11-16, backup `/root/noname-sensor-decom-20261116.tgz` |
| .99 | k3s sidecar `noname-sensor:3.3.60` in `vampi/vampi` + SA/RBAC/pull secret | michaelc-lab | **removed** 2026-11-16, backup `/root/noname-k8s-sensor-decom-20261116.yaml` |
| .91 | Kong `nonamesecurity` plugin | — | none: host rebuilt, no Kong or containers (checked 2026-11-16 20:3x; .92/.93 clean too) |

Backups are root-only (they hold the sensor key / registry pull secret). The yum repo file and the dnf re-enable hook
are still on .101, so a reinstall there turns itself on. Not reachable for checking: .103–.105 (powered off), .77, .194, Mac .188.
Not captured anywhere: opencode → LM Studio on .194:1234 (direct, no sensor on .98 or .194), and LiteLLM/crAPI on .101.

## Change Log

| Date | Host | Change |
|------|------|--------|
| 2026-12-24 | .98 | **Grafana 13.2.2 → 13.2.9** (CVE-2026-142621, SQL Expressions RCE; backup `/opt/monitoring/grafana-data-20261224-1544-pre-13.2.9.tgz`). **mikes-agents:** cvewatch matches vendor product names via a cached model resolver and no longer dismisses CVEs with incomplete version lists; servicemap gains a private security view (LAN-only `security.html`, never published) and the stdio **servicemap MCP server**; labinventory records Prometheus-down hosts as offline. |
| 2026-12-03 | .75/.76/.77 | **VAmPI removed from the microk8s cluster, replaced by PulseBoard.** `kubectl delete namespace vampi` (nginx ingress controller preserved). PulseBoard: intentionally-vulnerable lab dashboard (BFLA on `POST /api/v1/theme` - client-side-only admin gate, no server check; stored XSS via unescaped banner `innerHTML`), fancy Prometheus-backed host-metrics view. Two-container pod: Apache httpd **2.4.70** built from source (`--enable-proxy --enable-proxy-http --enable-http2 --enable-rewrite --with-mpm=event`, HTTP/2 over cleartext via `Protocols h2c`) reverse-proxies `/api/` + `/health` to a Flask/gunicorn container over `127.0.0.1` (gunicorn now loopback-only, `127.0.0.1:5000`); gunicorn's probes are `exec`, not `httpGet`, since kubelet's httpGet probes hit the Pod IP from outside the netns and can't reach a loopback-bound service. Images built once on rk1, pushed to the cluster-wide microk8s registry (`localhost:32000`, resolved the same way on every node). Default-backend Ingress, NodePort 30090, confirmed serving on rk1/rk2/rk3. Source + README staged for GitHub at `mcropsey/pulseboard` via the `.85` relay - repo creation itself is blocked by the permission system pending the user running `gh repo create` directly. |
| 2026-12-03 | .221 (OFFICE-PC) | **ubuntu-2/ubuntu-3 accidentally deleted, recovered.** User was deleting Hyper-V checkpoints and apparently deleted the VMs themselves: `.vmcx` config gone from `D:\Virtual Machines\ubuntu-2\` and `\ubuntu-3\`, but the `.vhdx` disks survived untouched (plain disks, not `.avhdx` - no checkpoint was mid-merge). Recreated both via `New-VM` against the existing disks, matching sibling `ubuntu-1`'s config as a template (Gen2, 2 vCPU, 4 GB static RAM, `ExternalVSwitch`, Secure Boot on w/ `MicrosoftUEFICertificateAuthority`). Both back up, `Running`/healthy heartbeat, original disk data intact. Also added passwordless SSH key access to the OFFICE-PC host itself (see `.91/.92/.93` section). |
| 2026-12-03 | .77 (rk3) | **rk4 renamed to rk3, joined microk8s cluster as worker.** Box was reserved/spare at .78 as rk4; owner moved its DHCP lease to .77 and rebooted. Hostname fixed with `hostnamectl set-hostname rk3` + `/etc/hosts` + `preserve_hostname: true` (cloud-init `manage_etc_hosts` would've reverted it otherwise) since the rename hadn't actually taken effect at the OS level. Installed `microk8s` (snap, `1.29/stable`, matching rk1/rk2's v1.29.15), cleared a stale dqlite membership record for .77 on rk1 (`microk8s remove-node --force`), then joined with `--worker`. Cluster now 3 nodes, all Ready; pulseboard/vampi untouched. Prometheus `role` label and target updated (.78→.77), Grafana `Raspberry Pis` + `Logs` dashboards and `lab-inventory.md`/`common.py` updated rk4→rk3; alloy restarted to pick up the new hostname. |
| 2026-12-03 | .98 → .100, all opencode boxes | **AI/MCP traffic generators moved to .100** (`ai-sim-traffic`, `mcp-heartbeat`, `mcp-sweep` as systemd units; .102 now sees only .100 + the user's laptop .188 on :8009/:8011/:8012); stopped/disabled on .98. **searxng → quadlet** with healthcheck (auto-restart verified). **opencode** `SEARXNG_URL` → `http://192.168.1.100:8088` on the Mac, .98–.102, rk1, rk2, rk4, ubuntu-1 (backups `config.json.bak-20261203-searxng`). **Git:** .98 has no GitHub credential; rasp5 `~/bin/lab-git-relay` (ff-only, lab SSH → GitHub SSH) publishes .98's commits; `servicemap_publish.sh` push is best-effort (unit no longer fails). |
| 2026-12-03 | .99 .98 .85 .100 .101 | **k3s removed + Grafana roles refreshed.** .99: `k3s-uninstall.sh`, removed podman/buildah/netavark/crun/conmon/container-selinux/k3s-selinux/cloudflared (+ token, repo, update timer) and `k3s-pods.alloy`; was running nothing but node_exporter + Alloy. node_exporter units on .98–.102 no longer mention k3s. Prometheus: k3s jobs and scraper token/CA deleted; `role` labels fixed (.85 web origin, .98–.102 new roles, RHCSA VMs, rk4 spare). Grafana: *Vulnerable Apps (.101)* rebuilt on cAdvisor (the Podman one was empty after the move), *Infra Host (.100)* with tunnel/Kong/LiteLLM/Jenkins tiles, .98/.102/Logs texts fixed, k3s dashboard + 5 old folders deleted, *Raspberry Pi Cluster* → *Raspberry Pis*; `gen_dashboards.py` retired. Alloy: **.101 had lost the 11-24 secret-redaction stage in the 12-01 revert** — restored; `docker.alloy` added on .101 and all `docker.alloy` now go through `loki.process.redact`. rasp5: k3s sections cut from `MONITORING_SETUP.md` (banner added), September docs archived. |
| 2026-12-03 | .99 → .100 | **Cloudflare tunnel connector moved to .100.** Installed `cloudflared` 2026.12.0 (repo's only version; .99 ran 2026.10.6) with the same token + unit, confirmed both connectors registered, then stopped/disabled .99's. All 12 public hostnames 200 via the single .100 connector. .99 is now idle (Prometheus `role: idle`). |
| 2026-12-03 | .100 | **LiteLLM re-upgraded v1.104.0 → v1.108.11** (after the move). Pre-upgrade `pg_dump` + `backup.sh` run, quadlet `Image=` bumped, migrations applied on start; 36 keys / 12 agents intact, agent completion + Prometheus scrape verified. |
| 2026-12-03 | .98–.102 | **Lab re-purposed.** .101 → vulnerable test API apps on **Docker** (crAPI with its volumes, Juice Shop, DVGA w/ 768 MB cap restored, VAmPI from k3s, VNotes + DB from .98); images moved via save/load. **LiteLLM** (quadlets, `/opt/litellm`, DB volume: 36 keys / 12 agents) and **searxng** (now :8088) → .100; agents' `LITELLM_URL` → .100:4000, opencode on .85 → searxng .100:8088. **Kong stays on .100**: backends repointed to .101, all services enabled, crapi/mail back to `*.cropseyit.com`, unused routes (juice-nomon, vampi-k3, vampi-k8 + `k8s` service) removed. **k3s on .99 retired** (cloudflared kept). .98: `/etc/hosts` pins fixed to the real `*.cropseyit.com` names (generators had been resolving juice/vampi/dvga via Cloudflare), crapi generator config renamed, Prometheus: litellm → .100, cadvisor + .101, k3s jobs commented. Jenkinsfile `DEPLOY_HOST` → .101 (vnotes `0c6cd00`); `LAB_HOSTS` + LiteLLM docs in mikes-agents. Found: `.git-credentials` on .98 empty since 11-21 → servicemap pushes failing; backlog relayed, credential still to be restored. Backups: `~/migration-20261203/` on .98/.100/.101. |
| 2026-11-30 | .101 | **crAPI reset to a clean DB:** `podman-compose down -v` (containers, `docker_*` volumes, `docker_default` network), fresh `:latest` pulls, restarted via `crapi.service`; only the 7 seeded users remain. LiteLLM untouched. Corrected the LiteLLM section: own `litellm-db` Postgres + `litellm` network (not shared with crAPI), image `v1.108.11`. |
| 2026-11-16 | .91–.93 .103–.105 | **VM swap for host RAM.** Clean shutdown of hv-rocky-linux-6/7/8 (.103–.105); started ubuntu-1..3 (.91–.93). Expired the ubuntu silence, added 30-day silence `b86e87fa…` for .103–.105. Service map republished with .91–.93 live and .103–.105 carried forward; `noname-mcp` cleared from .102 (`reset-failed`) and dropped from the map. |
| 2026-11-16 | .99 .101 .102 | **Noname sensors reset for re-creation.** .102 sensor moved by the user to tenant mikec-lab (19:07). Removed the old michaelc-lab sensors: the eBPF RPM on .101 and the VAmPI sidecar + SA/ClusterRole/binding/pull secret on .99 (VAmPI now 1/1, :30500 → 200). The .102 sensor was removed by mistake at 19:50 and reinstalled with its own config at 19:56. Also: `noname-mcp` decommissioned on .102; MCP heartbeat/sweep on .98 got `--reinit-every` so a restarted sensor sees a fresh MCP handshake. |
| 2026-10-30 | .101 .102 | **noname-sensor found disabled** after the 08:38 `dnf update -y` (3.3-62 → 3.3-64): the old package's `%postun` stops and disables the sensor and deletes its updater cron, even on upgrades. Re-enabled, cron restored, and a dnf `post-transaction-actions` hook (`/usr/local/sbin/noname-sensor-reenable`) added so future upgrades re-enable it automatically. Tested with `dnf reinstall` on both hosts. |
| 2026-10-30 | .91 .92 .93 .98 | **New Ubuntu 24.04 VMs ubuntu-1..3** (.91–.93) on the Hyper-V host: Docker + compose, Claude Code + opencode (config same as .98), git push. Added to Prometheus/Loki/Grafana (firewalld Loki rule per host on .98), `LAB_HOSTS` and `labinventory/hosts.conf` in mikes-agents, and the service map. .103–.105 are powered off for now (not enough RAM on the Hyper-V host); the map keeps their last good inventory. |
| 2026-10-19 | .101 .98 | **LiteLLM guardrail + traffic monitoring.** Turned on LiteLLM's native Prometheus metrics (`callbacks: ["prometheus"]`, `require_auth_for_metrics_endpoint: false`; config backed up, gateway restarted). Prometheus on .98 now scrapes `192.168.1.101:4000/metrics/` (job `litellm`). New Grafana dashboard *LiteLLM Gateway* (`/d/litellm-gateway`, folder *LiteLLM*): per-agent requests / blocked (400) / tokens / spend / latency incl. guardrail overhead. The guardrail itself is unchanged (LiteLLM `basic-safety-filter`); this just makes it observable. `llmredteam-probe` key kept the guardrail on (not opted out) so llmredteam tests it. |
| 2026-10-19 | .98 .101 | **mikes-agents: five new agents.** alertwatch (event-driven Alertmanager triage, always-on receiver `:9435`, bounded for the GPU), patchrun (approval-gated OS security patching, dry-run default, never reboots), weekrollup (Fri digest + agent quality check), agentdemo (safe-vs-hijacked AI-agent demo driving the crAPI MCP tools on `.102` via a new stdlib MCP client), llmredteam (OWASP-LLM guardrail eval, Sun). Seven new LiteLLM agent identities registered on .101 (all opt out of `basic-safety-filter` except `llmredteam-probe`). **Alertmanager** receiver switched from `null` to the alertwatch webhook (old config backed up). New Grafana dashboard *Agent Lab · Agents II* (`/d/agent-lab-ii`). Docs + `TALKING-POINTS.md` in `mikes-agents` (commit `f8b1b84`). Kept independent of the Noname sensor on purpose. |
| 2026-10-19 | .98 | **Grafana:** removed the stale *Agent Lab: AI agent traffic via LiteLLM* dashboard (`/d/agent-lab`; no `agent-lab` log lines in Loki since the ~10-05 retirement). File moved to `/opt/monitoring/grafana/dashboards-retired/agent-lab.json.retired-20261019` and dashboard deleted via the API (`disableDeletion: true` keeps it otherwise). *Agent Lab* folder now holds only *Daily Reports*. |
| 2026-10-13 | .98 | **Grafana fix:** *Fleet Overview* per-host rows used `host="$host"`; Grafana regex-escapes multi-value variables, so `utility.lab.example.com` (the only host name with dots) matched nothing and its row was blank. Now `host=~"$host"` in the live dashboard and in `gen_dashboards.py` (.98 `/opt/monitoring/grafana/src/` and rasp5 `~/monitoring/`). The live JSON has hand edits the generator lacks, so it was edited in place, not regenerated. |
| 2026-10-13 | .98 | **Grafana:** new folder *Lab Service Map* (`/d/lab-service-map`); *Agent Lab · Daily Reports* gains servicemap panels, a *Full reports* panel and links from every report log to its HTML report. Prometheus job `servicemap` (`localhost:9440`, 5m, `honor_labels`). **agenthub** (opencode, report exporter :9430) now also covers servicemap. `servicemap-web` serves `/reports/` for all agents (read-only bind mounts; `/opt/secnews` stays root-only). |
| 2026-10-16 | .98 | **patchwatch** now runs daily at 06:45 (was Mondays only). |
| 2026-10-13 | rasp5 | cropseyit.com page: footer link *Lab Agent Reports (LAN only)* → `http://192.168.1.98:9440/reports/` (repo `cropseyit-site`, deployed to `/var/www/html`). |
| 2026-10-13 | .98 | **servicemap-agent** added (mikes-agents): daily 05:40 SSH inventory of every host Grafana monitors (systemd/user units, timers, cron, podman rootless+root, docker, k3s/microk8s, ad-hoc scripts, sockets), labelled by qwen3.8 via its own LiteLLM key; page served by `servicemap-web.service` on **:9440** (firewalld port opened), published to [`service-map/`](service-map/) here. rk3/rk4 (reserved) skipped. |
| 2026-10-13 | .101 | LiteLLM: key + Agents-page entry `servicemap-agent` (qwen3.8-27b only, guardrail opt-out like the other agents). |
| 2026-10-07 | .98–.105 | **Security updates** (`dnf update --security`, unreachable repos skipped): ~365 package installs/upgrades on 8 hosts (logs on .98 count 26–91 per host): new kernels, ghostscript, sudo, openssh, freerdp (Critical, .104), expat, libxml2, curl, nodejs, vim, podman, rsyslog. No security updates left. **Reboots scheduled 22:05** one host at a time (.103 → .104 → .105 → .102 → .100 → .99 → .101 → .98) by `~/patching/lab-reboots.sh` on .98; it stops if a host or its containers don't come back. Log: `~/patching/2026-10-07/reboots.log`. |
| 2026-10-07 | rasp5, rk1, rk2 | **Security updates** (`-security` pocket): `sudo` on all three, `poppler` on rasp5. No reboot needed. |
| 2026-10-07 | .101 .102 | `Noname-Artifactory` dnf repo set `skip_if_unavailable=1` (repo credential appears expired). |
| 2026-10-07 | .100 | `jenkins` container restart policy → `unless-stopped`. |
| 2026-10-07 | .98 | **Lab agents deployed** (mikes-agents): secnews (06:00), labwatch (06:15), cvewatch (06:30), patchwatch (Mon 06:45), labinventory (05:30). Podman images `localhost/secnews`, `localhost/labagents`; `/opt/secnews`, `/opt/labagents`. Repo `github.com/mcropsey/mikes-agents`. |
| 2026-10-07 | .101 | LiteLLM: 4 agent keys + Agents-page entries for the lab agents (qwen3.8-27b only); keys opted out of `basic-safety-filter`. |
| ~2026-10-05 | .100 .85 .75 .76 .101 | **Agent Lab retired**: containers/services gone, LiteLLM agentlab routes, team, keys and agents removed. LiteLLM moved to quadlets with its own Postgres (`litellm-db`) and a pinned image (v1.104.0, ~10-06). |
| 2026-09-29 | .101 | **LiteLLM documented** (not in the 09-19 doc; container last started 2026-09-29 14:38): :4000, Postgres-backed, LM Studio backend on .194. Added `agentlab-main` + `agentlab-main-patient` routes, fallback and pre-call checks (additive, backed up). Team `agent-lab` + 9 virtual keys. `chromium-headless` installed. |
| 2026-09-29 | .100 .85 .75 .76 | **Agent Lab deployed**: `agentlab` container on .100 (triage, sre, chaos) and .85 (analyst, news); `agentlab.service` on rk1 (conversation) and rk2 (reviewer). Docker Compose plugin added per-user on .85; `python3-venv` on rk1/rk2. |
| 2026-09-29 | .101 | Agent Lab documentation added: `~/agent-lab/docs/MANUAL-SETUP.md` (manual rebuild) and `BUILD-NOTES.md` (build log). |
| 2026-09-29 | .101 | 7 personas registered on LiteLLM's **Agents** page; each key linked via `agent_id` for per-agent spend. |
| 2026-09-29 | .98 | Grafana folder **Agent Lab** (`/d/agent-lab`) added. Noted: *Raspberry Pi Cluster* folder isn't produced by `gen_dashboards.py`. |
| 2026-09-29 | all | Monitoring now covers all 13 hosts (node_exporter + Alloy); podman-exporter also on .104. rk1–rk4 and .103–.105 documented. |
| 2026-09-29 | .99 .101 | Reported RAM down to 3.6 Gi (was 6.0 / 8.1 Gi); cause not verified. |
| 2026-09-19 | all | Full live re-verification via SSH; doc scope expanded to include rasp5 (.85). |
| 2026-09-19 | .85 | node_exporter v1.12.1, Alloy, glances, atop added; Twingate connector. |
| 2026-09-19 | .98 | Observability hub deployed (Grafana, Prometheus, Alertmanager, Loki, cAdvisor under `/opt/monitoring`). |
| 2026-09-19 | .99–.102 | Workloads inventoried; node_exporter, podman-exporter and Alloy added. |
| 2026-09-18 | .98–.102 | Metrics monitoring installed. |
| 2026-08-22 | .98 / .100 | Docker CE installed; VulnNotes API (.98) and Jenkins stack (.100) deployed. |
