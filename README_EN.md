🌐 **Idioma / Language:** [🇧🇷 Português](./README.md) | 🇺🇸 English

# PGSwifi — Monitoring Server

This repository provides a Docker Compose stack for a monitoring server using:
- Eclipse Mosquitto (MQTT broker)
- Telegraf (metrics collector, reads MQTT and writes to InfluxDB)
- InfluxDB 2.x (time-series database)
- Grafana (visualization)

Goal: provide a reusable server template for monitoring **TBi PGS Plus** devices.

---

### 📚 Technical Documentation, Architecture & Device Setup
* 👉 **[Service and Server Architecture](./docs/en/ARCHITECTURE.md)**: Solution topology, TCP/IP model, PGS Plus Wi-Fi/MQTT radio specs, and JSON payload format.
* 👉 **[PGS & App Configuration (ConfigApp2)](./docs/en/PGS_APP_CONFIGURATION.md)**: Step-by-step guide to enable AP Mode on the PGS, configure profiles in the Android app, read display diagnostics, and use the RFID module.
* 👉 **[Licensing](./docs/en/LICENSING.md)**: Details on Open Source licenses (Mosquitto, Telegraf, InfluxDB, Grafana) and commercial usage terms.
* 👉 **[System & Infrastructure Requirements (IT)](./docs/en/REQUIREMENTS_AND_INFRASTRUCTURE.md)**: Hardware sizing, firewall ports, NTP time sync, disk growth, and backup strategy.

---

## How to Deploy the Server

### Quick Start — Assumes you have a server with Docker and Docker Compose installed.

1) Clone the repository

On Windows (PowerShell):
```powershell
git clone <REPO-URL>
cd pgswifi
```

On Linux/macOS:
```bash
git clone <REPO-URL>
cd pgswifi
```

2) Prerequisites
- Docker and Docker Compose installed and running
- Permissions to run containers (docker user or root)

3) Prepare environment variables
- Copy the example file and edit sensitive values:

On Windows (PowerShell):
```powershell
copy .env.example .env
# open .env in an editor and replace change_me_* values with secure passwords/tokens
```

On Linux/macOS:
```bash
cp .env.example .env
# open .env in an editor and replace change_me_* values with secure passwords/tokens
```

4) Generate configuration files (templates)
- On Windows, use the provided script to generate `configs/telegraf.conf` and `grafana/provisioning/datasources/influxdb.yml` from templates:

```powershell
.\scripts\render-templates.ps1
```

On Linux/macOS, generate with `envsubst`:

```bash
envsubst < configs/telegraf.conf.tpl > configs/telegraf.conf
envsubst < grafana/provisioning/datasources/influxdb.yml.tpl > grafana/provisioning/datasources/influxdb.yml
```
(If needed, install `gettext` to get `envsubst` on some distros, e.g., `sudo apt install gettext`.)

5) Start the stack

```powershell
docker compose down
docker compose up -d
```

6) Verify services are up
- InfluxDB: open http://localhost:8086
- Grafana: open http://localhost:3000
- Mosquitto: port `1883`

7) Grafana dashboards and logo
- This repository already includes the `grafana/` folder with data, dashboards, and assets. The `grafana/public/grafana_icon.svg` file is mounted into the container and used as the logo when applicable.
- If you prefer replacing the logo or adding dashboards manually, place files in `grafana/public` or `grafana/provisioning/dashboards/` as needed.

8) Backup and persistence
- Data persists in `grafana/data`, `influxdb/data`, and `mosquitto/data`.

---

### First-Time Setup Tips

1. **Create data directories (if they do not exist):**
   ```sh
   mkdir -p grafana/data influxdb/data mosquitto/data
   ```

2. **Ensure ports `1883` (MQTT), `8086` (InfluxDB), and `3000` (Grafana) are available:**
   - Linux: `sudo lsof -i :1883 -i :8086 -i :3000`
   - Windows: `netstat -ano | findstr ":1883"`

3. **(Linux) Install `envsubst` if needed:**
   ```sh
   sudo apt update && sudo apt install gettext
   ```

4. **Pull the latest images before starting:**
   ```sh
   docker compose pull
   ```

5. **If you forget a token/password:**
   - Generate a new hash with `mosquitto_passwd` and update `configs/mosquitto.passwd`.
   - For InfluxDB, generate a new token via the web/admin UI.

6. **If an error occurs, check logs for all services:**
   ```sh
   docker compose logs --tail=50 mosquitto telegraf influxdb grafana
   ```

7. **Manual service healthcheck:**
   - Mosquitto: `docker exec -it mosquitto mosquitto_sub -h localhost -p 1883 -t '#' -u <user> -P <password>`
   - InfluxDB: open http://localhost:8086
   - Grafana: open http://localhost:3000

8. **Firewall:**
   - Make sure the required ports are open on the server firewall.

---

## Troubleshooting

### Mosquitto: Password File Permissions
The `configs/mosquitto.passwd` file **must be protected** for Mosquitto to accept authentication. If you see warnings such as:

```
Warning: File .../mosquitto.passwd has world readable permissions. Future versions will refuse to load this file.
Warning: File .../mosquitto.passwd owner is not root. Future versions will refuse to load this file.
```

Fix with:

```sh
chmod 0700 configs/mosquitto.passwd
chown root:root configs/mosquitto.passwd
```

If running via Docker Compose, you may need to run these commands on the host and restart the container:

```sh
docker compose restart mosquitto
```

### Generate or Update an MQTT User Password
The `mosquitto_passwd` utility is required to create or update users in the password file. If not installed on your system:

**Debian/Ubuntu:**
```sh
apt update
apt install mosquitto
# (the utility is included in the main package, not mosquitto-clients)
```

To add or update the `telegraf` user:
```sh
mosquitto_passwd -b configs/mosquitto.passwd telegraf YOUR_PASSWORD
```
This keeps other users intact.

### Telegraf: "not Authorized" Error on MQTT
If Telegraf shows:

```
Error running agent: starting input inputs.mqtt_consumer: not Authorized
```

Verify:
- The username and password in `.env` match the hash in `configs/mosquitto.passwd`
- The password file has the proper permissions (see above)
- Mosquitto was restarted after updating the file

### Telegraf: DNS or Connection Error
If you see:

```
network Error : dial tcp: lookup mosquitto on 127.0.0.11:53: server misbehaving
```

This is usually temporary (container startup order). Telegraf will automatically retry connecting.

### Quick MQTT Debug Checklist
- [ ] Telegraf username and password match between `.env` and `configs/mosquitto.passwd`
- [ ] `configs/mosquitto.passwd` permissions fixed (`chmod 0700`, `chown root:root`)
- [ ] Mosquitto restarted after changing passwords
- [ ] Telegraf restarted after changing configs
- [ ] Use `docker compose logs mosquitto` and `docker compose logs telegraf` to investigate
