🌐 **Idioma / Language:** [🇧🇷 Português](../pt/LICENCIAMENTO.md) | 🇺🇸 English

# Software Licensing (PGS Plus)

This document details the licensing of the **TBi PGS Plus** monitoring stack to address audits and validations from client/partner IT and Legal teams.

---

## 1. Software Licensing (Open Source vs. Commercial)

The entire standard stack provided in this repository consists of well-established market software configured to use **Open Source (OSS)** editions, allowing commercial use without licensing fees or royalties.

| Service | Role | License Used | Terms of Use / Notes |
| :--- | :--- | :--- | :--- |
| **Eclipse Mosquitto** | MQTT Broker (messaging) | [EPL-2.0](https://www.eclipse.org/legal/epl-2.0/) / [EDL-1.0](https://www.eclipse.org/org/documents/edl-1.0.php) | **Free for commercial use.** Open source and extremely lightweight. |
| **Telegraf** | Metrics collector and forwarder | [MIT](https://github.com/influxdata/telegraf/blob/master/LICENSE) | **Free for commercial use.** No royalties, no distribution restrictions. |
| **InfluxDB** | Time-series database (TSDB) | [MIT](https://github.com/influxdata/influxdb/blob/master/LICENSE) (OSS Edition) | **Free for commercial use.** <br> *Note:* Only *Enterprise* or *InfluxDB 3 Clustered* editions carry licensing costs. The version used in this stack (OSS v2) is free. |
| **Grafana** | Metrics visualizer and alerting | [AGPLv3](https://github.com/grafana/grafana/blob/main/LICENSE) (Grafana OSS) | **Free for commercial use.** <br> *Note:* Grafana OSS (Open Source Software) meets all dashboard and alerting requirements of the solution without requiring a commercial Enterprise license. |

---

## 2. Distribution and Modification Terms for OSS Software

The licenses applied to the third-party software (Mosquitto, Telegraf, InfluxDB, Grafana) described above allow clients/companies to:
* **Use internally** with no licensing fees or royalty payments.
* **Run on local servers (on-premise) or cloud** independently.
* **Modify and customize** database and collector configuration files.

---

## 3. Intellectual Property and Commercial Restrictions of the Repository (PGS Plus)

Although the underlying services use open-source licenses, the integration files, orchestration, and custom configurations created specifically for the PGS Plus solution in this repository are protected under the intellectual property rights of the solution developer.

### Repository Terms of Use:
* **Permitted (Internal Use):** Partner companies and end clients are granted the right to clone, deploy, and use the configurations in this repository for internal monitoring of their own PGS Plus sensors.
* **Prohibited (Commercial Sale and Redistribution):** The **sale, sublicensing, commercial redistribution, packaging, or resale** of this repository, its compiled configurations, automation scripts, or custom dashboards to third parties is strictly **prohibited** without prior written authorization from the copyright holder.
* **Resale Control:** Only officially authorized partners and distributors are licensed to commercialize solutions based on the configurations and orchestrations provided in this repository.
