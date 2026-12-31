![Awesome System Monitoring & Diagnostics Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🖥️ Awesome System Monitoring & Diagnostics

## Top System Monitoring, Infrastructure Observability & Server Diagnostics Ecosystem

**Curated List of SaaS Observability Platforms & Open-Source Server Monitoring GitHub Projects**  
*Focused on Host Metrics, Infrastructure Health, SNMP, OpenTelemetry & Self-Hosted Monitoring Platforms*  
**Last updated: March 2026**

This repository tracks leading **SaaS observability platforms** and **open-source system monitoring projects** for **System Monitoring & Diagnostics**. These tools monitor Linux/Windows servers, virtual machines, Kubernetes containers, and network devices—collecting CPU, memory, disk I/O, network, and hardware health metrics—so SREs and IT operations teams can detect capacity bottlenecks, troubleshoot performance degradation, and maintain high availability across hybrid cloud and on-premises estates.

**Examples** include Datadog, New Relic, Dynatrace, Elastic Stack, SolarWinds, PRTG, Zabbix, Nagios, LogicMonitor, Site24x7, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the collection and platform layers**. **Zabbix** is the most complete all-in-one open-source monitoring platform—agents, SNMP, IPMI, discovery, built-in dashboards, and native OpenTelemetry APM arriving in Zabbix 8.0 LTS [citation:7]. **Nagios Core** remains the veteran check-based engine with thousands of community plugins [citation:8]. **Netdata** provides per-second real-time host visibility with minimal configuration [citation:11]. **LibreNMS** specializes in SNMP-first network device monitoring [citation:11]. The gap versus SaaS is **managed scale and AI-assisted operations**—Dynatrace's Davis AI, Datadog's Watchdog, and New Relic's AIOps provide automated root-cause analysis and incident response that open-source platforms approximate but do not fully replicate.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## 📊 Sector Overview & Market Dynamics

The global system monitoring and IT infrastructure observability market is valued at **$25B–$35B+** annually, driven by cloud-native adoption, hybrid estates, and AI-assisted operations. The sector is **moderately fragmented**: enterprise observability is led by a few multi-billion-dollar platforms (Datadog, Dynatrace, Elastic, New Relic), while specialized, SMB, and on-premises niches support dozens of competing commercial and open-source tools.

## ☁️ SaaS/Hosted Platforms

| Platform | Company Size (Revenue / Valuation) | Pricing | Free Tier Limit | Key Capabilities & Best For |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog](https://www.datadoghq.com/)** | ~$2.7B ARR (NASDAQ: DDOG) | `$15/host/mo` (Infrastructure Pro, annual) | Up to 5 hosts, 1-day metric retention | Host-based infrastructure monitoring with HWMP (99th percentile) and MHP billing; covers hosts, containers, custom metrics, and Fargate. Best for cloud-native teams wanting granular billing and broad integrations. |
| **[Dynatrace](https://www.dynatrace.com/)** | ~$1.7B ARR (NYSE: DT) | `$0.04/host/hr` (~`$29.20/host/mo` Infrastructure) | 15-day free trial, full platform access, no CC required | Commitment-based platform pricing with host-level granularity, Davis AI root-cause analysis, and `$0.002/hr` per Kubernetes pod. Best for enterprises needing full-stack APM + infrastructure observability. |
| **[Elastic Stack](https://www.elastic.co/)** | ~$1.5B ARR (NYSE: ESTC) | `$95/mo` (Elastic Cloud Standard) | 14-day free trial on Elastic Cloud; self-managed Basic tier free forever | Unified monitoring across logs, metrics, traces, and security with Beats/Logstash, AutoOps, and AIOps anomaly detection. Best for Elastic-centric teams. |
| **[New Relic](https://newrelic.com/)** | ~$1.0B ARR ($6.5B valuation) | `$49/user/mo` (Core) or `$0.40/GB` ingest | 100 GB/mo free ingest, 1 full user, unlimited basic users | Usage-based pricing with no per-host charges; supports OpenTelemetry, cross-cloud visibility, and predictable ingest costs. Best for enterprises standardizing on OpenTelemetry. |
| **[SolarWinds](https://www.solarwinds.com/)** | ~$790M ARR (NYSE: SWI) | `$5,965.99/yr` (~`$497/mo`, A25 up to 25 nodes) | 30-day free trial, full features, no CC required | Node-based licensing with modular coverage (NPM, SAM, UDT, SRM, WPM). Best for organizations wanting node-based licensing and deep network modules. |
| **[LogicMonitor](https://www.logicmonitor.com/)** | ~$300M+ est. rev ($2.4B valuation) | `$22/resource/mo` (Infrastructure Pro) | 14-day free trial, full platform features, no CC required | Hybrid Unit (HU) licensing across on-prem, Cloud IaaS/PaaS, Kubernetes (`7 pods = 1 HU`), and OpenTelemetry metrics. Best for hybrid estates. |
| **[Site24x7](https://www.site24x7.com/)** | ~$100M+ est. rev (Zoho Corp) | `$9/mo` (Web Uptime, annual; `$39/mo` Pro) | 30-day free trial; free-forever plan with 5 monitors | Website uptime plus server, network, and APM monitoring from 120+ locations. Best for SMBs and MSPs needing all-in-one uptime and infrastructure monitoring. |
| **[PRTG (Paessler)](https://www.paessler.com/)** | ~$100M est. rev (Private) | `$200/mo` (PRTG 500, paid annually) | 30-day free trial, unlimited sensors (reverts to 100 sensors freeware) | Flat, sensor-based licensing including alerting, network, and OT sensors; independent of data volume. Best for teams wanting predictable sensor-based pricing. |

## 🛠️ Open-Source GitHub Projects

- **[Netdata](https://github.com/netdata/netdata)** [![GitHub stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  **Real-time infrastructure monitoring with per-second granularity**—auto-discovers services and generates dashboards without configuration [citation:11]. **Strengths**: per-second dashboards make short-lived CPU, disk, memory, and process behavior easier to see than coarse polling intervals [citation:11]. **Best for**: operators needing immediate, high-resolution host visibility during incidents or wanting a low-configuration layer alongside an existing monitoring estate [citation:11].

- **[Grafana](https://github.com/grafana/grafana)** [![GitHub stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  **Open-source observability and visualization platform**—queries, visualizes, and alerts on metrics, logs, and traces from Prometheus, Zabbix, InfluxDB, and dozens of data sources. **Best for**: unified dashboards and alerting across heterogeneous monitoring backends.

- **[Uptime Kuma](https://github.com/louislam/uptime-kuma)** [![GitHub stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers)  
  **Self-hosted uptime and service monitoring tool**—monitors HTTP(s), TCP, Ping, DNS, and Docker containers with a reactive UI and 90+ notification integrations. **Best for**: lightweight, self-hosted availability monitoring and status pages.

- **[Prometheus](https://github.com/prometheus/prometheus)** [![GitHub stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  **Cloud-native metrics-first monitoring engine**—scrapes HTTP endpoints with PromQL querying and Alertmanager; longer retention and global querying pair with Thanos, Mimir, or VictoriaMetrics [citation:11]. **Best for**: Kubernetes and microservices environments where dynamic workloads change constantly.

- **[Glances](https://github.com/nicolargo/glances)** [![GitHub stars](https://img.shields.io/github/stars/nicolargo/glances?style=social&color=white)](https://github.com/nicolargo/glances/stargazers)  
  **Cross-platform system monitoring tool written in Python**—provides a curses-based CLI, Web UI, and REST/XML-RPC API for CPU, memory, disk I/O, network, and container stats. **Best for**: quick single-host diagnostics and lightweight remote monitoring.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  **High-performance time-series database**—serves as a drop-in long-term storage backend for Prometheus with significantly lower RAM and disk overhead [citation:11]. **Best for**: teams needing Prometheus compatibility at scale.

- **[Beszel](https://github.com/henrygd/beszel)** [![GitHub stars](https://img.shields.io/github/stars/henrygd/beszel?style=social&color=white)](https://github.com/henrygd/beszel/stargazers)  
  **Lightweight server monitoring hub**—tracks historical CPU, memory, disk, network, and Docker container metrics with configurable alerts and OAuth/OIDC support. **Best for**: homelabs and small-to-medium server fleets wanting minimal resource overhead.

- **[Zabbix](https://github.com/zabbix/zabbix)** [![GitHub stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers)  
  **All-in-one open-source monitoring platform**—**AGPLv3 since version 7.0**, no feature held back for a paid edition [citation:11]. **Zabbix 8.0 LTS** adds **native OpenTelemetry APM support** stored in a **ClickHouse history backend** [citation:7]. **Collection**: agents (push/pull), SNMP, JMX, IPMI, ODBC, agentless checks [citation:11]. **Best for**: traditional IT fleets—servers, network devices, VMs—needing first-class SNMP, IPMI, and template-driven configuration.

- **[LibreNMS](https://github.com/librenms/librenms)** [![GitHub stars](https://img.shields.io/github/stars/librenms/librenms?style=social&color=white)](https://github.com/librenms/librenms/stargazers)  
  **SNMP-first network device monitoring**—combines device discovery, inventory, polling, and network-focused dashboards [citation:11]. **Best for**: organizations where switches, routers, firewalls, and wireless controllers are the center of the monitoring estate [citation:11].

- **[Checkmk](https://github.com/Checkmk/checkmk)** [![GitHub stars](https://img.shields.io/github/stars/Checkmk/checkmk?style=social&color=white)](https://github.com/Checkmk/checkmk/stargazers)  
  **Nagios-compatible engine with automatic discovery**—Community edition supports small-to-medium infrastructures with agent-based and SNMP checks [citation:11]. **Best for**: teams wanting automatic service discovery without full enterprise monitoring overhead.

- **[Nagios Core](https://github.com/NagiosEnterprises/nagioscore)** [![GitHub stars](https://img.shields.io/github/stars/NagiosEnterprises/nagioscore?style=social&color=white)](https://github.com/NagiosEnterprises/nagioscore/stargazers)  
  **Veteran open-source monitoring system**—**100% free under GPL v2**, downloaded millions of times since 2002 [citation:8]. **Coverage**: servers, network devices, websites, services, and custom metrics via thousands of community plugins [citation:8]. **Best for**: technical teams comfortable with CLI and text-based config files wanting complete control and zero licensing costs [citation:8].

**Frameworks for building custom systems**: For **all-in-one infrastructure monitoring with first-class SNMP/IPMI and native OpenTelemetry APM**, **Zabbix 8.0 LTS** provides agents, templates, discovery, HA, and ClickHouse-backed OTLP storage [citation:7][citation:11]. For **cloud-native Kubernetes and microservices**, **Prometheus + Grafana** delivers pull-based metrics with PromQL—paired with **VictoriaMetrics** for long-term retention [citation:11]. For **per-second real-time host visibility with zero configuration**, **Netdata** auto-generates dashboards [citation:11]. For **SNMP-first network device monitoring**, **LibreNMS** combines discovery, inventory, and polling [citation:11]. For **legacy Nagios plugin investments**, **Nagios Core** remains the classic check-based engine—accepting text-based configuration and community-only support [citation:8]. **No open-source project matches Dynatrace's Davis AI root-cause analysis**, **Datadog's Watchdog**, or **New Relic's AIOps**—those are commercial AI capabilities [citation:3][citation:4].

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Zabbix vs. Prometheus serve different environments**: **Zabbix** is an all-in-one platform—agents, SNMP, IPMI, discovery, built-in dashboards, SQL storage, native HA, and now native OpenTelemetry APM in 8.0 LTS [citation:7][citation:11]. **Prometheus** is a cloud-native metrics engine—pull-based, local TSDB, PromQL, with Grafana for visualization and Alertmanager for alerting [citation:11]. **Choose Prometheus for Kubernetes/microservices; choose Zabbix for mixed fleets, network gear, and hardware health**.
- **Nagios Core requires manual configuration**: Text-based config files, no web GUI, no wizards, no professional support [citation:8]. **Nagios XI** (commercial) adds web-based GUI, automated wizards, and professional support [citation:8]. Do not adopt Nagios Core for new deployments unless you have CLI-comfortable staff.
- **Zabbix 8.0 LTS requires ClickHouse for OTLP/APM data**: OpenTelemetry data must be stored in a ClickHouse history backend—a regular MySQL or PostgreSQL database is still required for Zabbix configuration [citation:7]. Plan your storage architecture accordingly.
- **Dynatrace infrastructure pricing is per-host-hour, not per-host**: **$0.04/hour for any size host** (Infrastructure Monitoring) and **$0.01/hour** (Foundation & Discovery)—a host running all month costs **~$29.20/month** for Infrastructure Monitoring [citation:4][citation:15]. Pods are **$0.002/hour** for Kubernetes Platform Monitoring [citation:4].
- **Datadog's HWMP excludes the top 1% of usage**: The High Watermark Plan bills on the 99th percentile of hourly host counts—excluding the top 1% to reduce spike impact [citation:2]. **MHP** commits to a monthly minimum with hourly billing above [citation:2].
- **PRTG's sensor-based pricing is independent of data volume**: A sensor is one specific thing monitored (switch port, CPU load, response time)—most devices need 5–10 sensors [citation:6]. The bill stays the same regardless of traffic volume or search activity—the only change is monitoring more devices [citation:6].
- **LogicMonitor Kubernetes counts pods, not nodes**: **7 Kubernetes pods = 1 HU**—pods, not nodes [citation:9]. **Cloud PaaS**: 7 resources = 1 HU [citation:9]. **OpenTelemetry metrics**: 100 GB = 1 HU [citation:9].
- **Site24x7 server monitoring consumes two basic monitors per server**: Each server, irrespective of CPU/RAM, consumes two basic monitors . **1,000 metrics with 500 threshold checks = 40 basic monitors**—budget accordingly .

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-System-Monitoring-Diagnostics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-System-Monitoring-Diagnostics&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome System Monitoring & Diagnostics**! If you found this curated guide helpful, please consider **starring, forking, and sharing** the repository with fellow engineers and SREs.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

**Made for infrastructure engineers, SREs, and IT operations teams evaluating system monitoring and diagnostics infrastructure.**  
Let's make monitoring choices more open, workload-aware, and honestly scoped.
