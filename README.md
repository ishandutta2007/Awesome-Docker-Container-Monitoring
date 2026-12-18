# Awesome-Docker-Container-Monitoring

## Top Docker Container Monitoring Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Real-Time Container Resource Metrics, Container Log Aggregation, Docker Management UIs, Terminal TUIs & eBPF Runtime Observability*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Docker Container Monitoring**. These tools collect per-container CPU, memory, block I/O, and network telemetry via cgroups and Docker APIs, aggregate stdout/stderr container logs, track container lifecycle events and OOMKills, visualize container topologies, and provide real-time alerts across standalone Docker hosts, Docker Swarm, and containerized cloud environments.



**Examples** include Datadog Docker Monitoring, Portainer, cAdvisor (Grafana Cloud), Sysdig, New Relic, Dynatrace, Sematext, LogicMonitor, Site24x7, and SolarWinds (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, lightweight container metric exporters, real-time web log viewers, Docker management dashboards, terminal UIs (`ctop`, `lazydocker`), and zero-instrumentation eBPF monitors — ideal for DevOps engineers, SREs, sysadmins, and self-hosters.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[cAdvisor (Container Advisor - Google)](https://github.com)**  

  Industry-standard open-source daemon that collects, aggregates, processes, and exports real-time CPU, memory, filesystem, and network usage statistics for running Docker containers.



- **[Portainer Community Edition (CE)](https://github.com)**  

  Flagship open-source web UI for managing and monitoring Docker, Docker Swarm, and Kubernetes environments—offering live container stats, console access, log viewers, and Compose stack management.



- **[Dozzle](https://github.com)**  

  Lightweight, zero-configuration, real-time web-based Docker log viewer built in Go and Vue featuring live regex search, split-screen multi-container tailing, and basic CPU/memory stats.



- **[Beszel](https://github.com)**  

  Modern, ultra-lightweight self-hosted server and Docker container monitoring hub with historical CPU, memory, disk, network, and per-container resource charts and alerts.



- **[Netdata](https://github.com)**  

  High-resolution, zero-configuration open-source monitoring agent providing per-second cgroup metrics, eBPF container network tracking, and automated anomaly detection out of the box.



- **[Prometheus + Grafana](https://github.com)**  

  Canonical open-source time-series metrics and visualization stack widely paired with `cAdvisor` and `node_exporter` to monitor multi-host Docker fleets and trigger Alertmanager notifications.



- **[Grafana Loki & Grafana Alloy](https://github.com)**  

  Horizontally scalable open-source log aggregation system and telemetry collector for tailing, indexing labels, and querying Docker container logs alongside Prometheus metrics.



- **[ctop](https://github.com)**  

  Top-like command-line interface for real-time container metrics providing a concise, single-screen overview of CPU, memory, network I/O, and status across all Docker containers.



- **[lazydocker](https://github.com)**  

  Intuitive Terminal User Interface (TUI) for Docker and Docker Compose written in Go enabling instant container metric graphs, live log streaming, layer inspection, and one-key restarts.



- **[Dockge](https://github.com)**  

  Sleek, self-hosted reactive web UI focused on managing and monitoring `docker-compose.yaml` stacks with real-time container status, interactive terminal access, and live logs.



- **[Uptime Kuma](https://github.com)**  

  Popular self-hosted monitoring dashboard featuring native Docker daemon integration to monitor container healthchecks, running states, and send alerts across 90+ notification channels.



- **[Coroot](https://github.com)**  

  Open-source eBPF-powered observability platform that automatically discovers containerized services, monitors CPU/memory/OOM events, and maps container-to-container network latency.



- **[Glances](https://github.com)**  

  Cross-platform open-source system monitoring tool written in Python with built-in Docker API support to display container CPU, memory, I/O, and network rates via CLI, web UI, or REST API.



- **[Watchtower](https://github.com)**  

  Lightweight open-source container lifecycle monitor that watches running Docker containers for base image updates and automatically pulls and restarts them with notifications.



- **[Diun (Docker Image Update Notifier)](https://github.com)**  

  Open-source CLI and daemon that monitors running Docker containers and registries for new image digests and sends proactive notifications without auto-restarting production workloads.



- **[Telegraf (InfluxData Docker Input Plugin)](https://github.com)**  

  Plugin-driven open-source server agent featuring a native `inputs.docker` plugin to collect container metrics, swarm stats, and daemon health into InfluxDB, Prometheus, or Kafka.



- **[Vector (Datadog)](https://github.com)**  

  Ultra-fast, memory-safe open-source observability pipeline written in Rust with native `docker_logs` and `host_metrics` sources for parsing and routing container telemetry.



- **[Fluent Bit](https://github.com)**  

  CNCF graduated, super-fast, lightweight log and metrics processor built in C widely used as a Docker logging driver/collector to forward container logs with minimal RAM footprint.



- **[Falco](https://github.com)**  

  CNCF cloud-native runtime security and monitoring engine using eBPF to detect anomalous container behavior, unexpected shell spawns, and unauthorized file access in real time.



- **[Yacht](https://github.com)**  

  Open-source web interface for managing Docker containers and templates with real-time per-container CPU and memory resource monitoring graphs.



### Additional Strong Open-Source Options



- **[Sysdig Open Source (`draios/sysdig`)](https://github.com)** — Foundational open-source system-level exploration and container troubleshooting tool capturing live syscalls, file I/O, and network activity (`csysdig`).

- **[Dry](https://github.com)** — Terminal application to manage and monitor Docker hosts and Docker Swarm clusters, displaying container stats, networks, volumes, and logs.

- **[Komodo (formerly Monitor)](https://github.com)** — Modern open-source build and deployment system written in Rust for monitoring server/container stats, managing Compose stacks, and alerting.

- **[Zabbix (Docker Agent 2 Plugin)](https://github.com)** — Enterprise open-source monitoring platform featuring native Docker Engine monitoring templates for container states, images, and resource limits.
