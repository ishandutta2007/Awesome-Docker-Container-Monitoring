![Awesome Docker Container Monitoring](assets/banner.svg)

<p align="center">
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Docker-Container-Monitoring/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Docker-Container-Monitoring?style=flat-square" alt="GitHub_Stars" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Docker-Container-Monitoring/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Docker-Container-Monitoring?style=flat-square" alt="Last Commit" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🐳 Awesome Docker Container Monitoring

> **Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects for Docker Container Monitoring, Real-Time Resource Metrics, Container Log Aggregation, Docker Management UIs, Terminal TUIs & eBPF Runtime Observability**  
> **Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Docker Container Monitoring**. These tools collect per-container CPU, memory, block I/O, and network telemetry via cgroups and Docker APIs, aggregate stdout/stderr container logs, track container lifecycle events and OOMKills, visualize container topologies, and provide real-time alerts across standalone Docker hosts, Docker Swarm, and containerized cloud environments—ideal for **DevOps engineers, SREs, sysadmins, and self-hosters**.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global container monitoring market is valued at approximately **$1.73 billion–$1.82 billion in 2026** (up from ~$1.35B–$1.41B in 2025, growing at ~21%–22.5% CAGR) within a broader **$10.5B+ observability tools sector**. Structurally, the market is **concentrated at the enterprise top**—where a handful of leaders like Datadog, Dynatrace, New Relic, and Grafana Labs capture the majority of large-enterprise spend—yet **highly fragmented overall** due to widespread adoption of open-source toolchains (Prometheus, OpenTelemetry, Grafana) and specialized eBPF, runtime security, and self-hosted point solutions.

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| --- | --- | --- | --- | --- |
| **[Datadog Container & Docker Monitoring](https://datadoghq.com)** | Cloud-native container observability platform offering real-time Live Containers maps, per-container cgroup metrics, automated log collection, APM correlation, and anomaly alerts. | $15/host/month (Infrastructure Pro, annual) | **Free forever:** up to 5 hosts, 1-day metric retention (14-day full-platform free trial) | ~$60B–$68B market cap (~$4.28B TTM revenue) |
| **[Dynatrace Container Observability](https://dynatrace.com)** | AI-powered monitoring platform automatically detecting Docker engines, mapping container-to-host dependencies, and pinpointing memory leaks or restart loops. | $7/host/month (Foundation & Discovery) / $29/host/month (Infrastructure Monitoring) | **14-day free trial** (up to 30 days via cloud marketplaces) with full platform access; no permanent free tier | ~$13B–$14.5B market cap ($2.02B FY26 revenue) |
| **[Grafana Cloud (Docker & cAdvisor Integration)](https://grafana.com)** | Managed observability stack providing turnkey Docker monitoring dashboards powered by cAdvisor, Prometheus/Mimir metrics, Grafana Alloy, and Loki container logs. | $19/month platform fee (Pro) + usage | **Free forever:** 10,000 active metric series, 50 GB logs, 50 GB traces, 14-day retention, 3 users | $9B valuation (Series E, >$600M ARR) |
| **[New Relic Docker & Infrastructure Monitoring](https://newrelic.com)** | Full-stack observability solution automatically discovering running Docker containers, tracking CPU/memory throttling, and correlating container health with application traces. | $0.40/GB data ingest + $10 first Full Platform user ($99/user/month thereafter on Standard) | **Free forever:** 100 GB/month data ingest, 1 Full Platform user, unlimited Basic users | $6.5B acquisition valuation (~$1B ARR) |
| **[SolarWinds Server & Application Monitor (SAM)](https://solarwinds.com)** | Infrastructure and application performance monitoring suite offering Docker host and container health templates, port checks, and resource utilization alerting. | $2,900 base license (node/component-based) | **30-day free trial** with full application templates and node monitoring; no permanent free tier | $4.4B acquisition valuation ($796.9M FY24 revenue) |
| **[Sysdig Monitor & Secure](https://sysdig.com)** | Deep container visibility and runtime security platform powered by kernel instrumentation and eBPF to inspect system calls, network connections, and resource bottlenecks inside containers. | $20/month est. entry (custom host/time-series quotes) | **30-day free trial** (no credit card required, ~2,000 custom metrics/host); no permanent free tier | $2.5B valuation (~$283M est. ARR) |
| **[LogicMonitor](https://logicmonitor.com)** | Hybrid infrastructure monitoring platform featuring automated Docker container discovery, dynamic resource thresholds, and predictive capacity forecasting. | $16–$19/Hybrid Unit/month (Essentials) | **15-day free trial** across environment tiers; no permanent free tier | $2.4B valuation (>$400M ARR) |
| **[Site24x7 Docker Monitoring](https://site24x7.com)** | Cloud monitoring service tracking container resource utilization, container state changes, host daemon health, and automated outage alerts. | $9–$10/month (Lite/Starter; 10 free containers per host license) | **Free forever:** up to 5 servers/websites (basic uptime); **30-day free trial** for full Docker monitoring | ~$52M est. ARR (Zoho Corp parent: $1.4B FY25 revenue) |
| **[Portainer Business Edition](https://portainer.io)** | Commercial enterprise edition of the popular container management UI adding RBAC, activity auditing, registry management, and multi-host Docker/Swarm/Kubernetes monitoring. | $1,045/year (Starter plan, up to 5 nodes) | **Free forever:** up to 3 nodes with full Business Edition features (no credit card required) | ~$4.7M est. ARR ($7.2M total funding) |
| **[Sematext Docker Agent & Cloud](https://sematext.com)** | All-in-one container monitoring and log management SaaS collecting Docker metrics, events, and structured logs from a single lightweight agent container. | $0.007/container host/hour (Standard, includes 5 containers/host) | **Free forever:** up to 3 hosts, 30-min retention (**14-day free trial** for paid plans, no credit card) | ~$2.8M est. ARR (private, acquired by Bloom Venture Partners) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Click any Stars_Badge to view the repository's stargazers.*

- **[Uptime Kuma](https://github.com/louislam/uptime-kuma)** [![GitHub_Stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers)  
  Popular self-hosted monitoring dashboard featuring native Docker daemon integration to monitor container healthchecks, running states, and send alerts across 90+ notification channels.

- **[Netdata](https://github.com/netdata/netdata)** [![GitHub_Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  High-resolution, zero-configuration open-source monitoring agent providing per-second cgroup metrics, eBPF container network tracking, and automated anomaly detection out of the box.

- **[Grafana](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Leading open-source observability and visualization platform widely paired with Prometheus, cAdvisor, and Loki to build rich Docker container dashboards and alerts.

- **[Prometheus](https://github.com/prometheus/prometheus)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  Canonical open-source time-series metrics and alerting engine widely paired with `cAdvisor` and `node_exporter` to monitor multi-host Docker fleets.

- **[lazydocker](https://github.com/jesseduffield/lazydocker)** [![GitHub_Stars](https://img.shields.io/github/stars/jesseduffield/lazydocker?style=social&color=white)](https://github.com/jesseduffield/lazydocker/stargazers)  
  Intuitive Terminal User Interface (TUI) for Docker and Docker Compose written in Go enabling instant container metric graphs, live log streaming, layer inspection, and one-key restarts.

- **[Portainer Community Edition (CE)](https://github.com/portainer/portainer)** [![GitHub_Stars](https://img.shields.io/github/stars/portainer/portainer?style=social&color=white)](https://github.com/portainer/portainer/stargazers)  
  Flagship open-source web UI for managing and monitoring Docker, Docker Swarm, and Kubernetes environments—offering live container stats, console access, log viewers, and Compose stack management.

- **[Glances](https://github.com/nicolargo/glances)** [![GitHub_Stars](https://img.shields.io/github/stars/nicolargo/glances?style=social&color=white)](https://github.com/nicolargo/glances/stargazers)  
  Cross-platform open-source system monitoring tool written in Python with built-in Docker API support to display container CPU, memory, I/O, and network rates via CLI, web UI, or REST API.

- **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  Open-source, OpenTelemetry-native observability platform offering unified container metrics, logs, and distributed tracing powered by ClickHouse.

- **[Grafana Loki](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Horizontally scalable open-source log aggregation system designed for tailing, indexing labels, and querying Docker container logs alongside Prometheus metrics.

- **[Beszel](https://github.com/henrygd/beszel)** [![GitHub_Stars](https://img.shields.io/github/stars/henrygd/beszel?style=social&color=white)](https://github.com/henrygd/beszel/stargazers)  
  Modern, ultra-lightweight self-hosted server and Docker container monitoring hub with historical CPU, memory, disk, network, and per-container resource charts and alerts.

- **[Dockge](https://github.com/louislam/dockge)** [![GitHub_Stars](https://img.shields.io/github/stars/louislam/dockge?style=social&color=white)](https://github.com/louislam/dockge/stargazers)  
  Sleek, self-hosted reactive web UI focused on managing and monitoring `docker-compose.yaml` stacks with real-time container status, interactive terminal access, and live logs.

- **[Watchtower](https://github.com/containrrr/watchtower)** [![GitHub_Stars](https://img.shields.io/github/stars/containrrr/watchtower?style=social&color=white)](https://github.com/containrrr/watchtower/stargazers)  
  Lightweight open-source container lifecycle monitor that watches running Docker containers for base image updates and automatically pulls and restarts them with notifications.

- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  Ultra-fast, memory-safe open-source observability pipeline written in Rust with native `docker_logs` and `host_metrics` sources for parsing and routing container telemetry.

- **[cAdvisor (Container Advisor - Google)](https://github.com/google/cadvisor)** [![GitHub_Stars](https://img.shields.io/github/stars/google/cadvisor?style=social&color=white)](https://github.com/google/cadvisor/stargazers)  
  Industry-standard open-source daemon that collects, aggregates, processes, and exports real-time CPU, memory, filesystem, and network usage statistics for running Docker containers.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  Fast, cost-effective open-source time-series database and monitoring solution with native `vmagent` Docker/cAdvisor scraping and PromQL compatibility.

- **[Telegraf](https://github.com/influxdata/telegraf)** [![GitHub_Stars](https://img.shields.io/github/stars/influxdata/telegraf?style=social&color=white)](https://github.com/influxdata/telegraf/stargazers)  
  Plugin-driven open-source server agent featuring a native `inputs.docker` plugin to collect container metrics, swarm stats, and daemon health into InfluxDB, Prometheus, or Kafka.

- **[ctop](https://github.com/bcicen/ctop)** [![GitHub_Stars](https://img.shields.io/github/stars/bcicen/ctop?style=social&color=white)](https://github.com/bcicen/ctop/stargazers)  
  Top-like command-line interface for real-time container metrics providing a concise, single-screen overview of CPU, memory, network I/O, and status across all Docker containers.

- **[Dozzle](https://github.com/amir20/dozzle)** [![GitHub_Stars](https://img.shields.io/github/stars/amir20/dozzle?style=social&color=white)](https://github.com/amir20/dozzle/stargazers)  
  Lightweight, zero-configuration, real-time web-based Docker log viewer built in Go and Vue featuring live regex search, split-screen multi-container tailing, and basic CPU/memory stats.

- **[Komodo](https://github.com/mbecker20/komodo)** [![GitHub_Stars](https://img.shields.io/github/stars/mbecker20/komodo?style=social&color=white)](https://github.com/mbecker20/komodo/stargazers)  
  Modern open-source build and deployment system written in Rust for monitoring server/container stats, managing Compose stacks, and alerting.

- **[Falco](https://github.com/falcosecurity/falco)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF cloud-native runtime security and monitoring engine using eBPF to detect anomalous container behavior, unexpected shell spawns, and unauthorized file access in real time.

- **[Sysdig Open Source](https://github.com/draios/sysdig)** [![GitHub_Stars](https://img.shields.io/github/stars/draios/sysdig?style=social&color=white)](https://github.com/draios/sysdig/stargazers)  
  Foundational open-source system-level exploration and container troubleshooting tool capturing live syscalls, file I/O, and network activity (`csysdig`).

- **[Fluent Bit](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  CNCF graduated, super-fast, lightweight log and metrics processor built in C widely used as a Docker logging driver/collector to forward container logs with minimal RAM footprint.

- **[Coroot](https://github.com/coroot/coroot)** [![GitHub_Stars](https://img.shields.io/github/stars/coroot/coroot?style=social&color=white)](https://github.com/coroot/coroot/stargazers)  
  Open-source eBPF-powered observability platform that automatically discovers containerized services, monitors CPU/memory/OOM events, and maps container-to-container network latency.

- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers)  
  Vendor-agnostic open-source telemetry collector with a `docker_stats` receiver for gathering container CPU, memory, block I/O, and network metrics.

- **[Zabbix](https://github.com/zabbix/zabbix)** [![GitHub_Stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers)  
  Enterprise open-source monitoring platform featuring native Docker Engine monitoring templates (Agent 2) for container states, images, and resource limits.

- **[Diun (Docker Image Update Notifier)](https://github.com/crazy-max/diun)** [![GitHub_Stars](https://img.shields.io/github/stars/crazy-max/diun?style=social&color=white)](https://github.com/crazy-max/diun/stargazers)  
  Open-source CLI and daemon that monitors running Docker containers and registries for new image digests and sends proactive notifications without auto-restarting production workloads.

- **[Process Notify Agent](https://github.com/upWatchly/process-notify-agent)** [![GitHub_Stars](https://img.shields.io/github/stars/upWatchly/process-notify-agent?style=social&color=white)](https://github.com/upWatchly/process-notify-agent/stargazers)
  Go agent that forwards Docker container starts, exits, restarts and health status changes to Telegram.

- **[Dry](https://github.com/moncho/dry)** [![GitHub_Stars](https://img.shields.io/github/stars/moncho/dry?style=social&color=white)](https://github.com/moncho/dry/stargazers)  
  Terminal application to manage and monitor Docker hosts and Docker Swarm clusters, displaying container stats, networks, volumes, and logs.

- **[Yacht](https://github.com/SelfhostedPro/Yacht)** [![GitHub_Stars](https://img.shields.io/github/stars/SelfhostedPro/Yacht?style=social&color=white)](https://github.com/SelfhostedPro/Yacht/stargazers)  
  Open-source web interface for managing Docker containers and templates with real-time per-container CPU and memory resource monitoring graphs.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Docker-Container-Monitoring&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Docker-Container-Monitoring&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome Docker Container Monitoring**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your DevOps, SRE, and self-hosting communities
- ☕ **Buy me a coffee / Sponsor** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)
