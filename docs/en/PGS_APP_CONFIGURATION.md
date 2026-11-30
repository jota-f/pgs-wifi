🌐 **Idioma / Language:** [🇧🇷 Português](../pt/CONFIGURACAO_PGS_APP.md) | 🇺🇸 English

# 🛠️ Configuration Manual — PGSWIFI & ConfigApp2

This manual details how to configure the **TBi PGS Plus (Predictive Gas System)** device using the **ConfigApp2** Android app (version with PGS auto-connect and UX improvements), as well as how to interpret the device display diagnostics.

---

## 📋 1. Requirements

- **Device:** PGS Plus (v2.2 or higher)
- **App:** ConfigApp2 installed on an Android smartphone
- **Hardware:** PGS Remote Control
- **Network:** Local **2.4 GHz** Wi-Fi network and configured MQTT Server (see the server setup guide in [README_EN.md](../../README_EN.md))
- **Android Permissions:**
  - Android 13+ (API 33): `NEARBY_WIFI_DEVICES`
  - Android 10–12 (API 29–32): **Location** turned on and Location permission granted
- **Note:** Android may display a **confirmation prompt** to connect to the PGS network via `WifiNetworkSpecifier`. You must confirm it.

---

## 📶 2. AP Mode: Preparing the PGS

To receive configuration, the PGS must enter **Access Point (AP) Mode**:

1. **Power off** the PGS device.
2. Connect the **Remote Control** to the PGS.
3. **Press and hold the remote control button** while powering on the PGS.
4. Wait for the configuration menu to appear on the display.
5. Select **"Reiniciar WiFi"** (Reset WiFi) and press the remote button to **confirm**.
6. The PGS will reboot and create a temporary Wi-Fi network (`pgs-unconf-xx`).

---

## 📲 3. App Configuration (ConfigApp2)

Open **ConfigApp2** and go to **Configurar PGS** (Configure PGS).

### 3.1 Managing Profiles (Create, Import, and Export)
On the list screen, you can view saved profiles:
- **Select:** tapping a profile **highlights it in the list** and shows its name at the top.
- **Create:** tap **Criar** (Create) in the bottom bar.
- **Import:** tap **Importar** (Import) to load a `.pgs` file.
- **Open / Edit / Use:** tap **Abrir** (Open) to edit the profile.

When **Creating** or **Editing** a profile, fill in:
1. **Network Details:** Enter your company's Wi-Fi **SSID** and **Password** (2.4 GHz).
2. **MQTT Broker:** IP address or hostname of your Mosquitto server.
3. **MQTT Topic:**
   - This identifies the device in the system.
   - ⚠️ **CRITICAL RULE:** Must **ALWAYS start with `/`** (e.g., `/Line_A_01`).
4. **Time Server (NTP):** Enter Host and Port (Default: `pool.ntp.org` / `123`). For isolated local networks, enter your internal NTP server IP.

### 3.2 SSID Shortcut (Wi-Fi Picker)
In the **SSID** field, tap the **Wi-Fi icon** on the right to list available networks and **auto-fill** the SSID.  
The picker displays: network name (`SSID`), **signal** strength (strong/weak), **password/open** status, and **MAC** address with a copy button.

### 3.3 Sending Configuration to the PGS
With the profile form open, tap **Enviar** (Send) on the bottom bar:

1. The app **scans for the PGS** and opens a simplified picker (`pgs-unconf-xx`, signal, password, MAC).
2. Upon selection, the app attempts to connect:
   - First **without a password** (if applicable); then it tries automatic passwords: `pgs-pass-xx` (preferred, where `xx` are the last two characters of the SSID) and `pgs-pass`.
   - If Android displays a **connection prompt**, confirm it.
3. Once connected, the app sends the configuration via HTTP to `http://192.168.4.1/config.html?...`.
   - On some firmware versions, the PGS **closes the connection** immediately after receiving the payload (`Connection: close` and short timeouts); the app already handles this as **success**.
4. The PGS reboots and connects to the production Wi-Fi network.

---

## ☁️ 4. MQTT Server

If you do not have an MQTT server running yet, follow the Docker Compose deployment guide in [README_EN.md](../../README_EN.md) and check network/hardware details in [REQUIREMENTS_AND_INFRASTRUCTURE.md](./REQUIREMENTS_AND_INFRASTRUCTURE.md).

---

## 📟 5. Display Reading & Diagnostics (PGS Plus)

### 5.1 Connection & Server Status (Top-Left Icon)
Indicates Wi-Fi state, operating mode, and MQTT server communication:

| Icon / Color | Wi-Fi Network State | Connection Diagnostics |
| :--- | :--- | :--- |
| ⚫ **(No Icon)** | Wi-Fi Off | No communication (check hardware/settings). |
| ⚪ **White** | AP Mode (Access Point) | Waiting for initial app configuration. |
| 🟢 **Green** | Connected to Local Wi-Fi | Advanced diagnostics below: |
| &nbsp;&nbsp;↳ `Green (no IP)` | Connected to Wi-Fi | ❌ Failed to obtain IP on local network (check DHCP). |
| &nbsp;&nbsp;↳ `Green (+IP)` | Network OK | ✅ Network OK. ❌ No Internet / NTP blocked (Firewall UDP 123). |
| &nbsp;&nbsp;↳ `Green (+IP +Time)` | Network + NTP OK | ✅ Internet/NTP OK. ❌ No access to PGS / MQTT Server (Firewall TCP 1883). |
| 🟢 **Green + `'M'`** | **Full Connection** | ✅ Network, NTP, and MQTT Server connected successfully. |

### 5.2 Clock & IP Address (Top-Right Corner)
- **Clock (Time):**
  - 🕒 **Visible:** Time server (NTP) connected and synchronized.
  - ❌ **Nothing:** No connection to time server.
- **IP Address:**
  - 🔢 **Numeric IP:** Configured and connected to local network.
  - ❌ **"Sem Rede" (No Network):** PGS not connected to Wi-Fi.
  - ⚫ **Nothing:** Wi-Fi turned off.

### 5.3 Instantaneous Flow, Adjustment Bar, Valve Opening, and Pressure

#### Instantaneous Flow & Adjustment Bar (Large Center)
Displays current sensor flow rate and control effort level:
- **Main Indicator (Large Digits):** Current flow rate in `l/min` (independent of control).
- **Bottom Bar (0–100% Pointer):** System control adjustment value.

**Color Coding (Operational Status):**
- ✅ **White:** Optimal operation (within ideal control and economy limits).
- ⚠️ **Yellow:** Warning (near control limits / acceptable threshold).
- 🔴 **Red:** Critical (flow rate too high or adjustment beyond maximum possible).

#### Valve Opening % (Center-Right)
- Indicates how open the control valve is.
- **Interpretation:** Allows inferring total system pressure drop and flow quality. The higher the `%`, the greater the effort required to maintain flow.

#### Gas Pressure — BAR (Bottom-Left)
Monitors gas supply pressure:
- ✅ **White:** Optimal pressure.
- ⚠️ **Yellow:** At acceptable limit.
- 🔴 **Red:** Out of bounds (too high or too low).

### 5.4 Accumulated Counters & Diagnostics Area (Bottom-Center)
Dual-purpose area alternating between production counters and error messages:

| Field | Normal Mode (Counters) | Diagnostic Mode ⚠️ |
| :--- | :--- | :--- |
| **CYCLE** | Liters consumed in the last weld/cycle. | Displays **System Messages**. |
| **TOTAL** | Liters accumulated since last power cycle. | Displays **Critical Alarms**. |

> [!NOTE]
> **NFC Indicator:** When an NFC/RFID card is present on the reader, a card icon appears on the display.

---

## 💳 6. RFID Module

1. In **ConfigApp2**, open **"Gravação/Leitura RFID"** (RFID Read/Write).
2. **Write:** Enter **Name** and **ID/Register**, tap write, and hold the card near the reader.
3. **Read:** Hold the card near the reader to read data stored in **Sector 1 / Block 4**.

---

## ❓ 7. Troubleshooting

- **Android disconnects from PGS:** tap **"Keep Connection"** on the system prompt (Android warns that the PGS network has no internet; if not confirmed, it disconnects automatically).
- **Scan does not find PGS on Android 10–12:** enable device **Location** and grant Location permission to the app.
- **App reports send failure, but PGS applied settings:** on some firmwares, the PGS closes the socket immediately after receiving the data; the app handles this (`Connection: close` with short timeouts) as **success**.
- **PGS shows "Sem Rede":** verify the production Wi-Fi SSID and password in the profile (note that the PGS only supports **2.4 GHz**).
- **MQTT `"M"` does not appear:** check the **Broker** address, ensure TCP port `1883` is open in the firewall, and verify that the **Topic starts with `/`**.
- **NTP has no time (clock missing):** UDP port **123** may be blocked by a firewall or the NTP server is unreachable.
- **App cannot find or connect to PGS:** manually connect your phone to the PGS hotspot first:
  - **Network (SSID):** `pgs-unconf-xx`
  - **Password:** may be open (no password), `pgs-pass`, or `pgs-pass-xx` (where `xx` are the last two characters of the SSID, e.g., `pgs-unconf-2a` → password `pgs-pass-2a`).
