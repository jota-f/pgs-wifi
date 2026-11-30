🌐 **Idioma / Language:** [🇧🇷 Português](../pt/REQUISITOS_E_INFRAESTRUTURA.md) | 🇺🇸 English

# System and Infrastructure Requirements (PGS Plus)

This document describes the hardware, network, security, and infrastructure requirements needed for the deployment and safe operation of the **TBi PGS Plus** monitoring server.

---

## 1. Hardware Sizing

For typical deployments (dozens to hundreds of sensors), the monitoring stack is highly optimized and uses minimal resources.

### Minimum Requirements (Production)
* **Processor (CPU):** 1 vCPU / Core
* **RAM:** 2 GB
* **Storage:** 20 GB to 50 GB SSD or NVMe
* **Operating System:** Debian / Ubuntu (Recommended), Windows Server, CentOS, RHEL, or macOS
* **Runtime Environment:** Docker Engine v20.10+ and Docker Compose v2.x+

> [!IMPORTANT]
> **Why is an SSD mandatory?** Time-series databases such as InfluxDB perform continuous write and read streams. Conventional mechanical drives (HDDs) can suffer severe I/O bottlenecks over time.

### Recommended Requirements (Expansion or High Availability)
If you have hundreds of sensors or high concurrent access to Grafana:
* **Processor (CPU):** 2 vCPUs or more
* **RAM:** 4 GB or more

---

## 2. Time Synchronization (NTP) — Mandatory

Because **InfluxDB** is a time-series database, all records rely on high-precision timestamps. Therefore, **both the server and the measurement sensors must be synchronized via NTP** (either using public internet servers or a local NTP server on the internal network).

### NTP Requirements:
1. **Sensors and Equipment:** Must be synchronized via NTP to ensure metrics are collected and sent with accurate timestamps.
2. **Host Server:** The operating system running the Docker containers must also have an NTP service enabled (such as `chrony` or `systemd-timesyncd` on Linux, or Windows Time service).
3. **Recommended reference servers:**
   * *Public NTP (if internet access is available):* `a.ntp.br`, `b.ntp.br`, `pool.ntp.org`.
   * *Internal NTP (for isolated/offline local networks):* IP address of the local NTP server provided by the client's IT team.

---

## 3. Network and Port Requirements (Firewall)

The Docker containers run on an isolated network but expose specific ports to the host. The client's network/firewall team must allow traffic on the following ports:

| Service | Default Port | Protocol | Source | Destination | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Mosquitto** | `1883` | TCP | Sensors / Collectors | Server | MQTT Communication (unencrypted) |
| **Mosquitto (TLS)** | `8883` | TCP | Sensors / Collectors | Server | Secure MQTT Communication (encrypted) |
| **Grafana** | `3000` | TCP | User Workstations | Server | Web dashboard interface access |
| **InfluxDB** | `8086` | TCP | Telegraf / External integrations | Server | Database API (optional for external consumption) |

---

## 4. Disk Growth Estimate (Storage)

InfluxDB uses advanced data compression algorithms. An average consumption estimate for **20 sensors** sending metrics every 10 seconds is:

* **Data points generated per year:** ~63 million writes.
* **Database disk usage:** Less than **1.5 GB to 2 GB per year**.
* **Policy recommendation:** A dedicated **30 GB** partition for the Docker data directory ensures years of operation without needing disk expansion.

---

## 5. Internet Dependency (Connectivity)

The monitoring stack is designed to run **100% offline (on-premise / isolated local network)**.

* **Initial Download:** Internet access is only required once to pull the Docker images (`docker compose pull`) and sync dependencies during installation.
* **Production Operation:** Fully local. The server does not send any data outside the client's internal network unless third-party integrations are configured (such as alert emails or Teams/Telegram notifications via Grafana).

---

## 6. Persistence and Backup Policy

To ensure configuration data and metric history are not lost in case of host failure or container restarts, all critical data folders are mapped to local directories on the server (host volumes).

Critical backup data is located at the root of the project folder:
* `./grafana/data` — Contains user accounts, dashboards, and Grafana settings.
* `./influxdb/data` — Contains the entire history of stored metrics.
* `./mosquitto/data` — MQTT broker queue persistence files.
* `./configs` — Authentication settings and Telegraf/Mosquitto parameters.

> [!TIP]
> **Backup Strategy:** The client's IT team can run daily backups of the entire project root folder on the host server, or use native tools such as `influx backup` automated via cron.
