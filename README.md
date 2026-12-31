# Awesome-System-Monitoring-Diagnostics

## Top System Monitoring & Diagnostics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Host Metrics, Infrastructure Health & Self-Hosted Monitoring Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **System Monitoring & Diagnostics**. These tools monitor servers, virtual machines, containers, and network devices—collecting CPU, memory, disk, network, and hardware health metrics—so operators can detect capacity issues, troubleshoot performance degradation, and maintain uptime across hybrid estates.

**Examples** include Datadog, New Relic, Dynatrace, Elastic Stack, SolarWinds, PRTG, Zabbix, Nagios, LogicMonitor, Site24x7, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the collection and platform layers**. **Zabbix** is the most complete all-in-one open-source monitoring platform—agents, SNMP, IPMI, discovery, built-in dashboards, and native OpenTelemetry APM arriving in Zabbix 8.0 LTS [citation:7]. **Nagios Core** remains the veteran check-based engine with thousands of community plugins [citation:8]. **Netdata** provides per-second real-time host visibility with minimal configuration [citation:11]. **LibreNMS** specializes in SNMP-first network device monitoring [citation:11]. The gap versus SaaS is **managed scale and AI-assisted operations**—Dynatrace's Davis AI, Datadog's Watchdog, and New Relic's AIOps provide automated root-cause analysis and incident response that open-source platforms approximate but do not fully replicate.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog](https://www.datadoghq.com/)**  
  **Host-based infrastructure monitoring with two billing plans**—**High Watermark Plan (HWMP)** bills on the 99th percentile of hourly host counts, excluding the top 1% to reduce spike impact; **Hybrid Monthly/Hourly Plan (MHP)** commits to a monthly minimum with hourly billing above [citation:2]. **What counts**: hosts (physical/virtual OS instances), containers (billed per fractional container-hour, sampled every 5 minutes), custom metrics (unique metric name + host ID + tags), devices (physical sensors), and AWS Fargate tasks [citation:2]. **Best for**: cloud-native teams wanting granular host/container billing with broad integration coverage.

- **[New Relic](https://newrelic.com/)**  
  **Usage-based pricing with no per-host charges**—**100 GB/month free ingest** and unlimited basic users [citation:3][citation:14]. **Data pricing**: **$0.40/GB** (Original) or **$0.60/GB** (Data Plus) beyond free tier [citation:3]. **User pricing**: Basic **$0**; Core **$49/user**; Full platform **$99–$349/user** depending on edition [citation:3]. **Pro and Enterprise** can choose full consumption pricing with no user licenses [citation:3][citation:14]. **Best for**: enterprises standardizing on OpenTelemetry wanting cross-cloud infrastructure visibility with predictable ingest costs—no per-host math [citation:14].

- **[Dynatrace](https://www.dynatrace.com/)**  
  **Commitment-based platform pricing with host-level granularity**—**Infrastructure Monitoring at $0.04/hour for any size host** (includes process, disk, memory, and network analysis; 4.4M custom metric data points included) [citation:4][citation:15]. **Foundation & Discovery at $0.01/hour** covers basic host health, topology detection, and filesystem/OS services monitoring [citation:4][citation:15]. **Full-Stack Monitoring at $0.01 per memory-GiB-hour** adds APM, root-cause analysis, code-level profiling, and Kubernetes Platform Monitoring [citation:4]. **Containers**: **$0.002/hour per pod** [citation:4][citation:15]. **Best for**: enterprises wanting infrastructure observability integrated with full-stack APM under a single annual commitment.

- **[Elastic Stack](https://www.elastic.co/)**  
  **Unified monitoring and diagnostics across logs, metrics, traces, and security**—**Stack Monitoring** covers full-stack monitoring including Beats and Logstash, multi-stack monitoring, configurable retention policies, Kibana alerting, and automatic stack issue alerts [citation:1][citation:12]. **AutoOps via Cloud Connect** brings real-time root cause analysis and resolution steps to self-managed clusters [citation:1]. **Anomaly detection**: single and multi-metric, population/entity analysis, log message categorization, rare analysis, root cause indicators, and time-series forecasting [citation:1]. **AIOps**: explains log rate spikes, log pattern analysis, and search stack monitoring [citation:1]. **Best for**: Elastic-centric teams wanting monitoring integrated with their existing Elasticsearch deployment—accepting that full capability requires the commercial Elastic Stack subscriptions.

- **[SolarWinds](https://www.solarwinds.com/)**  
  **Node-based licensing with extensive network monitoring modules**—**Observability Self-Hosted Advanced A25** (up to 25 nodes) listed at **$5,965.99** for 1-year subscription . **Modules**: NPM (Network Performance Monitor), SAM (Server & Application Monitor), UDT (User Device Tracker), SRM (Storage Resource Monitor), WPM (Web Performance Monitor) . **Best for**: organizations wanting node-based licensing with broad monitoring module coverage—accepting that each module is licensed separately.

- **[PRTG (Paessler)](https://www.paessler.com/)**  
  **Flat, sensor-based licensing**—every license includes all features: alerting, network monitoring, and OT sensors [citation:6]. **Pricing**: **PRTG 500 at $200/month** (paid annually), **PRTG 1000 at $358/month**, **PRTG 2500 at $742/month**, **PRTG 5000 at $1,300/month**, **PRTG 10000 at $1,642/month** [citation:6]. **Sensor model**: a sensor is one specific thing monitored (switch port, server CPU load, website response time); most devices need 5–10 sensors [citation:6]. **Best for**: teams wanting predictable pricing independent of data volume or search activity—accepting that adding devices requires sizing up sensor count.

- **[LogicMonitor](https://www.logicmonitor.com/)**  
  **Hybrid Unit (HU) licensing across three packages**—**On-prem resource**: 1 resource = 1 HU; **Cloud IaaS**: 1 instance = 1 HU (plus 10 monitored non-compute resources); **Cloud PaaS**: 7 resources = 1 HU; **Kubernetes**: **7 pods = 1 HU** (pods, not nodes); **Wireless APs**: 5 APs = 1 HU; **OpenTelemetry metrics**: 100 GB = 1 HU; **Cloud cost analysis**: $6,000 in analyzed costs = 1 HU [citation:9]. **Best for**: organizations wanting flexible hybrid resource units across on-prem, cloud, and Kubernetes—accepting that HU calculation requires careful resource inventory.

- **[Site24x7](https://www.site24x7.com/)**  
  **Website uptime and infrastructure monitoring**—**Web Uptime at $9/month** (paid annually, $10 monthly): 25 basic monitors, 1-minute poll frequency, 120+ locations, 1 GB logs, 10M RUM pageviews, 20 status pages, 50 SMS/voice credits . **Pro at $39/month**: adds server/network/APM monitoring . **Enterprise at $225/month** (paid annually) . **Add-ons**: additional monitors, logs, network interfaces, NetFlow interfaces, and RUM pageviews priced separately . **Best for**: SMBs and MSPs wanting website uptime plus infrastructure monitoring in one platform—accepting that server monitoring consumes two basic monitors per server .

## Open-Source GitHub Projects

- **[Zabbix](https://github.com/zabbix/zabbix)**  
  **All-in-one open-source monitoring platform**—**AGPLv3 since version 7.0**, no feature held back for a paid edition [citation:11]. **Zabbix 8.0 LTS** (November 2026) adds **native OpenTelemetry APM support**—collects and analyzes metrics, logs, and traces via OTLP stored in a **ClickHouse history backend** [citation:7]. **New Telemetry query item type** enables collection of specific OpenTelemetry traces, metrics, and logs with filtering based on OTel data fields [citation:7]. **ClickHouse benefits**: column-based storage for faster queries, horizontal scaling with sharding, proven support for millions of values per second [citation:7]. **Collection**: agents (push/pull), SNMP, JMX, IPMI, ODBC, agentless checks [citation:11]. **Best for**: traditional IT fleets—servers, network devices, VMs—needing first-class SNMP, IPMI, and template-driven configuration in one platform, now with native APM via OpenTelemetry.

- **[Nagios Core](https://github.com/NagiosEnterprises/nagioscore)**  
  **Veteran open-source monitoring system**—**100% free under GPL v2**, downloaded millions of times since 2002 [citation:8]. **Coverage**: servers (Linux, Windows, Unix) monitoring CPU, memory, disk, processes; network devices (switches, routers, firewalls, load balancers); websites/applications (uptime, response time, content verification); services (DNS, DHCP, FTP, SSH, email, databases); custom metrics via thousands of community plugins [citation:8]. **Requirements**: 2+ CPU cores, 2GB+ RAM, 20GB+ disk, Linux OS with Apache/Nginx and PHP 7.0+ [citation:8]. **Critical limitation**: configuration is **text-based config files**—no web GUI, no wizards, no professional support [citation:8]. **Nagios XI** (commercial) adds web-based GUI, automated wizards, advanced dashboards, professional reports, and professional support [citation:8]. **Best for**: technical teams comfortable with CLI wanting complete control and no licensing costs—accepting manual configuration and community-only support.

- **[Netdata](https://github.com/netdata/netdata)**  
  **Real-time infrastructure monitoring with per-second granularity**—auto-discovers services and generates dashboards without configuration [citation:11]. **Strengths**: per-second dashboards make short-lived CPU, disk, memory, and process behavior easier to see than coarse polling intervals [citation:11]. **Best for**: operators needing immediate, high-resolution host visibility during incidents or wanting a low-configuration layer alongside an existing monitoring estate—positioned as a real-time layer that complements broader platforms rather than replacing every alerting and retention system [citation:11].

- **[LibreNMS](https://github.com/librenms/librenms)**  
  **SNMP-first network device monitoring**—combines device discovery, inventory, polling, and network-focused dashboards [citation:11]. **Best for**: organizations where switches, routers, firewalls, wireless controllers, and other SNMP-capable devices are the center of the monitoring problem—accepting operational limits around polling capacity, database growth, SNMP reliability, and credential management [citation:11].

### Additional Strong Open-Source Options

- **Prometheus + Grafana** — Metrics-first monitoring stack for Kubernetes and cloud-native environments—Prometheus scrapes HTTP endpoints, Grafana visualizes; longer retention and global querying may require Thanos, Mimir, or VictoriaMetrics [citation:11]. **Best for**: Kubernetes and microservices environments where dynamic workloads change constantly—accepting that visualization requires Grafana and HA requires additional components.
- **VictoriaMetrics** — High-performance time-series database—can serve as a long-term storage backend for Prometheus [citation:11]. **Best for**: teams needing Prometheus compatibility with lower storage overhead.
- **Checkmk** — Nagios-compatible engine with automatic discovery—vendor positions Community edition for small infrastructures up to about 100 hosts [citation:11]. **Best for**: small teams wanting automatic service discovery without full enterprise monitoring overhead.

**Frameworks for building custom systems**: For **all-in-one infrastructure monitoring with first-class SNMP/IPMI and native OpenTelemetry APM**, **Zabbix 8.0 LTS** provides agents, templates, discovery, HA, and ClickHouse-backed OTLP storage [citation:7][citation:11]. For **cloud-native Kubernetes and microservices**, **Prometheus + Grafana** delivers pull-based metrics with PromQL—paired with **VictoriaMetrics** for long-term retention [citation:11]. For **per-second real-time host visibility with zero configuration**, **Netdata** auto-generates dashboards [citation:11]. For **SNMP-first network device monitoring**, **LibreNMS** combines discovery, inventory, and polling [citation:11]. For **legacy Nagios plugin investments**, **Nagios Core** remains the classic check-based engine—accepting text-based configuration and community-only support [citation:8]. **No open-source project matches Dynatrace's Davis AI root-cause analysis**, **Datadog's Watchdog**, or **New Relic's AIOps**—those are commercial AI capabilities [citation:3][citation:4].

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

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

**Made for infrastructure engineers, SREs, and IT operations teams evaluating system monitoring and diagnostics infrastructure.**  
Let's make monitoring choices more open, workload-aware, and honestly scoped.
