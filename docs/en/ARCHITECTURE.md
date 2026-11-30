🌐 **Idioma / Language:** [🇧🇷 Português](../pt/ARQUITETURA.md) | 🇺🇸 English

# Service and Server Architecture — TBi PGS Plus

> [!NOTE]
> This document consolidates the technical specifications from `Arquitetura de serviços e servidor para Tbi PGS Plus-beta2.pdf`, aligning service versions with the stack configured in [`docker-compose.yml`](../../docker-compose.yml).

---

## 1. Introduction

The system described in this document represents a baseline architecture for collecting, storing, and visualizing metrics in IoT environments, using widely adopted components: **MQTT (Eclipse Mosquitto)**, **Telegraf**, **InfluxDB**, and **Grafana**.

While this structure covers standard operation, additional configurations are strongly recommended to ensure security, scalability, and resilience in production or high-impact environments. Extra layers — such as encryption (TLS), clustering, proactive monitoring, and backup policies — are essential to align the system with engineering and security best practices. We recommend involving DevOps and SecOps specialists to adapt the solution according to data criticality, regulatory requirements, and growth expectations.

---

## 2. Architecture Overview

### 2.1 Monitoring Solution Flow

```mermaid
flowchart LR
    subgraph PGS["TBi PGS Plus"]
        S["Sensor / Device"]
    end

    subgraph SRV["Server"]
        M["MQTT Broker<br/>(Mosquitto)"]
        T["Metrics Collector<br/>(Telegraf)"]
        I[("Time-Series DB<br/>(InfluxDB)")]
        G["Metrics Visualizer<br/>(Grafana)"]
    end

    S -- "MQTT (Publish)" --> M
    M -- "MQTT (Subscribe)" --> T
    T -- "Write" --> I
    G -- "Read" --> I
```

### 2.2 TCP/IP Model Applied to MQTT

| Layer | Protocol / Standard | Specification | Role |
| :--- | :--- | :--- | :--- |
| **Application** | MQTT | MQTT 3.1.1 | Data |
| **Transport** | TCP | TCP Socket | Routing / Reliable transport |
| **Network** | IP | IPv4 | Addressing |
| **Interface** | Wi-Fi | IEEE 802.11 | Physical medium |

---

## 3. TBi PGS Plus — Hardware, Network, and MQTT Protocol

### 3.1 Radio Hardware Specifications

| Parameter | Specification |
| :--- | :--- |
| **Protocols** | Wi-Fi 802.11 b / 802.11 g / 802.11 n (up to 150 Mbps) |
| **Aggregation** | A-MPDU, A-MSDU |
| **Guard Interval** | 0.4 µs |
| **Frequency Range** | 2.412 GHz to 2.484 GHz (2.4 GHz) |
| **MAC Protections** | RTS, CTS, Immediate Block ACK |
| **MAC Security** | CCMP (CBC-MAC), TKIP (MIC, RC4), WAPI (SMS4), WEP (RC4), CRC |

### 3.2 Network Specifications

| Parameter | Specification |
| :--- | :--- |
| **Security** | WPA, WPA2 |
| **Internet Protocol** | IPv4 |
| **Services** | HTTP (AP Mode setup), MQTT (telemetry) |
| **Operating Modes** | AP (Access Point), STA (Station) |

### 3.3 MQTT Application Specifications

| Parameter | Specification |
| :--- | :--- |
| **Version** | 3.1.1 |
| **Protocol** | MQTT over TCP |
| **QoS** | Level 2 |
| **Ports** | 1 to 65535 (default in this server: `1883`) |
| **Message Format** | JSON, maximum **512 bytes** |

### 3.4 Message Payload (JSON)

```json
{
  "data": 00000000000,
  "setpoint": 000,
  "acc": 000000,
  "pressao": 00.0,
  "vazao": 00,
  "gastype": 0,
  "err": 0
}
```

### 3.5 Variable Dictionary

| Variable | Description |
| :--- | :--- |
| `data` | Timestamp in UNIX TIME format |
| `vazao` | Instantaneous flow rate in l/min |
| `pressao` | Instantaneous pressure in BAR |
| `setpoint` | Target adjustment value (setpoint) |
| `acc` | Accumulated gas consumption since last reset |
| `gastype` | Future use |
| `err` | Future use |

---

## 4. Server Components

Any system capable of receiving, storing, and visualizing the metrics described above can work with the TBi PGS Plus. The reference stack provided in this repository consists of the following services:

### 4.1 Minimum Requirements and Browsers
See full hardware, OS, firewall port, and disk sizing requirements in [REQUIREMENTS_AND_INFRASTRUCTURE.md](./REQUIREMENTS_AND_INFRASTRUCTURE.md).
- **Supported Operating Systems:** Debian/Ubuntu (Recommended), RPM-based Linux (CentOS, Fedora, OpenSuse, RedHat), macOS, and Windows.
- **Baseline Hardware:** Minimum 2 GB RAM and 1 CPU (features such as server-side rendering, alerting, and data source proxying require additional CPUs).
- **Supported Browsers (Grafana):** Chrome, Firefox, Safari, and Microsoft Edge.

### 4.2 MQTT Broker — Eclipse Mosquitto
Eclipse Mosquitto is an open-source message broker (EPL-2.0 / EDL-1.0 licensed) implementing MQTT versions 5.0, 3.1.1, and 3.1. It is lightweight and suitable for all devices, from low-power single-board computers to full servers.
- **Stack version (`docker-compose.yml`):** `eclipse-mosquitto:2.0` (architecture document reference: `2.0.18`).

### 4.3 Metrics Collector — Telegraf
Telegraf is a server-based agent for collecting and sending metrics and events from databases, systems, and IoT sensors. Written in Go, it compiles into a single binary with no external dependencies and minimal memory footprint.
- **Stack version (`docker-compose.yml`):** `telegraf:1.29` (architecture document reference: `1.31.3`).

### 4.4 Time-Series Database — InfluxDB
InfluxDB is a time-series database (TSDB) designed to handle high write and query loads (part of the TICK stack), ideal for timestamped data, DevOps monitoring, IoT sensors, and real-time analytics.
- **Stack version (`docker-compose.yml`):** `influxdb:2.7` (InfluxDB v2).

### 4.5 Metrics Visualizer — Grafana
Grafana is a platform for visualizing and analyzing metrics through charts and alerts, supporting a wide variety of data sources.
- **Support requirement:** For the customer to receive support and access to the provided dashboards and alarm systems, **Grafana** must be used as the metrics visualizer.
- **Stack version (`docker-compose.yml`):** `grafana/grafana:11.2.0`.

---

## 5. Disclaimer

The information contained in this document is provided **"AS IS"**, for informational and educational purposes only. The authors and contributors:

1. Make no express or implied warranties regarding the completeness, accuracy, reliability, or suitability of the configurations, architectures, or components described for any specific purpose.
2. Assume no liability for any direct, indirect, incidental, or consequential damages arising from the use, implementation, or misinterpretation of the guidance presented herein.
3. Strongly recommend that all configurations be validated, tested, and adapted by qualified professionals, considering the specifics of the deployment environment (e.g., security requirements, workloads, local regulations).
4. Note that technologies, software versions, and best practices are subject to change. The user is solely responsible for keeping the architecture up to date and compliant with current security standards.
5. Recommend specialized consulting (e.g., infrastructure engineers, cybersecurity specialists) before adopting the solution in critical or mission-critical environments.

Use of this material is at the **user's sole responsibility**. If in doubt, seek appropriate legal or technical guidance for your context.
