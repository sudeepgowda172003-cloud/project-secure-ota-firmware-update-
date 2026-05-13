<p align="center">
  <img src="https://img.shields.io/badge/🔐_Secure_OTA-Firmware_Update_System-6366f1?style=for-the-badge&labelColor=0a0e1a" alt="Project Title" />
</p>

<h1 align="center">Secure OTA Firmware Update System</h1>

<p align="center">
  <strong>A production-ready Over-The-Air firmware update framework for ESP8266 IoT devices</strong><br/>
  <em>Featuring RSA-2048 code signing, anti-rollback protection, fleet monitoring, and NIST-compliant security architecture</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP8266_(NodeMCU)-0078D4?style=flat-square&logo=espressif&logoColor=white" alt="Platform" />
  <img src="https://img.shields.io/badge/Crypto-RSA--2048_+_SHA--256-10b981?style=flat-square&logo=letsencrypt&logoColor=white" alt="Crypto" />
  <img src="https://img.shields.io/badge/Server-Python_Flask-ef4444?style=flat-square&logo=flask&logoColor=white" alt="Server" />
  <img src="https://img.shields.io/badge/Dashboard-HTML5_+_Chart.js-f59e0b?style=flat-square&logo=html5&logoColor=white" alt="Dashboard" />
  <img src="https://img.shields.io/badge/License-MIT-a855f7?style=flat-square" alt="License" />
  <img src="https://img.shields.io/badge/Tests-50_Passed_(100%25)-10b981?style=flat-square&logo=checkmarx&logoColor=white" alt="Tests" />
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-security-features">Security</a> •
  <a href="#-monitoring-dashboard">Dashboard</a> •
  <a href="#-documentation">Docs</a>
</p>

---

## 📖 Overview

> **Problem:** You have hundreds of IoT devices deployed in the field. A critical vulnerability is discovered. How do you securely update all devices without physical access — while preventing attackers from pushing malicious firmware?

This project implements a **complete secure firmware update pipeline** for ESP8266-based IoT devices (NodeMCU), addressing all major IoT update security concerns:

- 🔑 **Cryptographic Trust Chain** — RSA-2048 signed binaries verified on-device using BearSSL
- 🛡️ **Anti-Rollback Protection** — Monotonic version counters prevent downgrade attacks
- 🔄 **Automatic Recovery** — Boot watchdog detects failed updates and enters safe recovery mode
- 📊 **Fleet Monitoring** — Real-time web dashboard with device tracking, alerts, and audit logs
- 👥 **Role-Based Access Control** — Granular permissions for admin, operator, and viewer roles
- 📦 **CI/CD Ready** — Command-line tools for signing, verifying, and deploying firmware

---

## 🏗️ Architecture

```
                          ┌─────────────────────────────────────────────────────────┐
                          │                    BUILD PIPELINE                       │
                          │                                                         │
                          │  ┌────────────┐    ┌──────────────┐    ┌────────────┐   │
                          │  │  Arduino   │───▶│  sign_firmware│───▶│  deploy_   │   │
                          │  │   IDE      │    │   .py        │    │  firmware.py│   │
                          │  │ (compile)  │    │ (RSA-2048)   │    │ (upload)   │   │
                          │  └────────────┘    └──────────────┘    └─────┬──────┘   │
                          └─────────────────────────────────────────────┼───────────┘
                                                                        │
                                              HTTPS + JWT Auth          │
                                                                        ▼
┌─────────────────────┐              ┌──────────────────────────────────────────┐
│   MONITORING        │              │              FLASK SERVER                │
│                     │              │                                          │
│  ┌───────────────┐  │   REST API   │  • TLS 1.2 encrypted transport          │
│  │  Dashboard    │◀─┼─────────────▶│  • JWT authentication                   │
│  │  (Chart.js)   │  │              │  • RBAC (admin/operator/viewer)          │
│  │  Real-time    │  │              │  • Firmware manifest serving             │
│  │  fleet view   │  │              │  • Audit logging (JSONL)                 │
│  └───────────────┘  │              │  • Telemetry ingestion                   │
└─────────────────────┘              └──────────────┬───────────────────────────┘
                                                    │
                                          WiFi OTA  │  Device Auth Token
                                                    │  + Manifest Check
                                                    ▼
                                     ┌──────────────────────────────┐
                                     │        ESP8266 DEVICE         │
                                     │                              │
                                     │  ┌────────────────────────┐  │
                                     │  │  Secure Boot           │  │
                                     │  │  • RSA signature verify│  │
                                     │  │  • SHA-256 integrity   │  │
                                     │  ├────────────────────────┤  │
                                     │  │  Anti-Rollback         │  │
                                     │  │  • Version counter     │  │
                                     │  │  • Downgrade block     │  │
                                     │  ├────────────────────────┤  │
                                     │  │  Recovery Mode         │  │
                                     │  │  • Boot watchdog       │  │
                                     │  │  • WiFi AP fallback    │  │
                                     │  │  • GPIO trigger        │  │
                                     │  ├────────────────────────┤  │
                                     │  │  Fleet Telemetry       │  │
                                     │  │  • Event reporting     │  │
                                     │  │  • Health metrics      │  │
                                     │  └────────────────────────┘  │
                                     └──────────────────────────────┘
```

### Data Flow

```
 1. Build & Sign          2. Deploy                3. Device Checks          4. Verify & Flash
 ┌──────────────┐         ┌──────────────┐         ┌──────────────┐         ┌──────────────┐
 │ Compile .bin │────────▶│ Upload to    │────────▶│ Fetch        │────────▶│ Verify RSA   │
 │ from Arduino │         │ Flask server │         │ manifest     │         │ signature    │
 │ IDE          │         │ via REST API │         │ (version +   │         │ using        │
 │              │         │              │         │  hash check) │         │ BearSSL      │
 │ Sign with    │         │ JWT-auth'd   │         │              │         │              │
 │ RSA-2048     │         │ upload       │         │ Anti-rollback│         │ SHA-256 hash │
 │ private key  │         │              │         │ version gate │         │ verification │
 └──────────────┘         └──────────────┘         └──────────────┘         └──────┬───────┘
                                                                                    │
                                                                                    ▼
                                                                           ┌──────────────┐
                                                                           │ Flash to     │
                                                                           │ OTA partition│
                                                                           │              │
                                                                           │ Post-install │
                                                                           │ verification │
                                                                           │              │
                                                                           │ Telemetry    │
                                                                           │ report       │
                                                                           └──────────────┘
```

---

## 🔒 Security Features

| Feature | Implementation | Standard |
|:--------|:--------------|:---------|
| **RSA-2048 Code Signing** | Firmware signed with private key; device verifies using BearSSL with embedded public key | FIPS 186-4 |
| **SHA-256 Integrity Check** | Hash verification before AND after installation to detect corruption | NIST SP 800-57 |
| **Anti-Rollback Protection** | Monotonic version counter stored in LittleFS prevents downgrade attacks | NIST SP 800-183 |
| **Device Authentication** | Per-device tokens for API communication; auto-registration in dev mode | OWASP IoT #1 |
| **TLS/HTTPS Transport** | Encrypted device-to-server communication with optional certificate pinning | OWASP IoT #7 |
| **Role-Based Access Control** | Three-tier RBAC (admin/operator/viewer) with JWT-based session management | NIST SP 800-183 |
| **Audit Logging** | Append-only JSONL audit trail for all firmware, auth, and admin activities | IoTSF Rec. 8 |
| **Recovery Mode** | Auto-recovery after 3 failed boots + manual GPIO trigger + WiFi AP fallback | NIST SP 800-183 |
| **Post-Install Verification** | SHA-256 self-check after flashing confirms firmware written correctly | OWASP IoT #4 |
| **Boot Watchdog** | 30-second success window; failure to mark boot triggers recovery on next reboot | — |

---

## 📁 Project Structure

```
project-secure-ota-firmware-update/
│
├── 📂 firmware/                          # Device-side code (C++ / Arduino)
│   ├── 📂 keys/                          # RSA key pair for signing
│   │   ├── generate_keys.sh              # Key generation script
│   │   ├── public.key                    # RSA-2048 public key (PEM)
│   │   ├── public_key.h                  # Auto-generated Arduino header
│   │   └── .gitignore                    # Excludes private.key
│   ├── 📂 secure_ota_update/             # Arduino firmware project
│   │   ├── secure_ota_update.ino         # Main sketch — boot, WiFi, OTA loop
│   │   ├── config.h                      # Centralized configuration & feature flags
│   │   ├── secure_boot.cpp/.h            # RSA signature verification (BearSSL)
│   │   ├── anti_rollback.cpp/.h          # Monotonic version counter
│   │   ├── recovery_mode.cpp/.h          # Boot watchdog & recovery AP portal
│   │   ├── device_auth.cpp/.h            # Per-device token authentication
│   │   ├── fleet_telemetry.cpp/.h        # Event reporting to server
│   │   ├── post_verify.cpp/.h            # Post-install SHA-256 self-check
│   │   └── update_scheduler.cpp/.h       # Scheduled update checks + maintenance windows
│   └── 📂 docs/                          # Firmware-specific documentation
│       ├── security_architecture.md      # Security design document
│       ├── key_management_guide.md       # Key lifecycle management
│       ├── testing_report.md             # Firmware test results
│       ├── compliance_nist.md            # NIST SP 800-183 mapping
│       ├── compliance_iotsf.md           # IoT Security Foundation mapping
│       └── compliance_privacy.md         # Privacy compliance notes
│
├── 📂 server/                            # Update server (Python Flask)
│   ├── update_server.py                  # Main server — all API endpoints
│   ├── requirements.txt                  # Python dependencies
│   ├── rbac_config.json                  # Role → permission mappings
│   └── users.json                        # Default admin credentials
│
├── 📂 scripts/                           # CI/CD & build tools
│   ├── sign_firmware.py                  # RSA signing, verification, delta generation
│   ├── deploy_firmware.py                # Firmware deployment CLI tool
│   └── requirements.txt                  # Script dependencies
│
├── 📂 monitoring/                        # Fleet monitoring UI
│   └── dashboard.html                    # Single-file web dashboard (Chart.js)
│
├── 📂 docs/                              # Project-level documentation
│   ├── architecture_diagrams.md          # System architecture & flow diagrams
│   ├── testing_validation_report.md      # 50 test cases across 10 categories
│   └── compliance_documentation.md       # NIST, OWASP, IoTSF compliance mapping
│
├── .gitignore                            # Security-aware ignore rules
├── setup.md                              # Original setup guide
├── setup_new.md                          # Comprehensive setup guide (detailed)
└── README.md                             # ← You are here
```

---

## 🚀 Quick Start

### Prerequisites

| Requirement | Version | Purpose |
|:------------|:--------|:--------|
| **NodeMCU ESP8266** | ESP-12E | Target IoT device |
| **Arduino IDE** | 2.x+ | Firmware compilation & initial USB flash |
| **Python** | 3.10+ | Server, signing tools, deployment scripts |
| **ESP8266 Board Package** | 3.x+ | Arduino IDE board support |
| **ArduinoJson** | 6.x+ | JSON parsing on device (Arduino Library Manager) |

### Step 1 — Install Python Dependencies

```bash
# Server dependencies
pip install flask flask-cors pyjwt

# Signing tool dependencies
pip install cryptography requests
```

### Step 2 — Generate RSA-2048 Key Pair (One-Time)

```bash
python scripts/sign_firmware.py keygen --output-dir firmware/keys
```

This generates:
- `firmware/keys/private.key` — Keep secret! Used to sign firmware
- `firmware/keys/public.key` — Embedded in device firmware
- `firmware/keys/public_key.h` — Arduino-compatible header (auto-generated)

### Step 3 — Configure the Device

Edit `firmware/secure_ota_update/config.h`:

```cpp
// WiFi credentials
#define WIFI_SSID         "your_wifi_network"
#define WIFI_PASSWORD     "your_wifi_password"

// Update server IP (your laptop/PC on the same network)
#define UPDATE_SERVER_HOST  "192.168.1.100"
#define UPDATE_SERVER_PORT  8080
#define MANIFEST_URL        "http://192.168.1.100:8080/api/manifest"
```

### Step 4 — Flash Firmware via USB (Initial Install)

1. Open `firmware/secure_ota_update/secure_ota_update.ino` in Arduino IDE
2. Select **Board:** `NodeMCU 1.0 (ESP-12E Module)`
3. Set **Flash Size:** `4MB (FS:1MB OTA:~1019KB)`
4. Set **CPU Frequency:** `160 MHz` (recommended for BearSSL)
5. Set `FIRMWARE_VERSION` to `1` in `config.h`
6. Click **Upload**

### Step 5 — Start the Update Server

```bash
cd server
python update_server.py
```

The server starts on `http://0.0.0.0:8080` (or port `443` with TLS certificates).

### Step 6 — Deploy OTA Updates

```bash
# 1. Increment FIRMWARE_VERSION in config.h (e.g., to 2)
# 2. Export compiled binary from Arduino IDE (Sketch → Export Compiled Binary)
# 3. Sign the binary:
python scripts/sign_firmware.py sign \
  --binary firmware.bin \
  --private-key firmware/keys/private.key \
  --version 2 \
  --output v2_signed.bin

# 4. Deploy to server:
python scripts/deploy_firmware.py \
  --server http://YOUR_SERVER_IP:8080 \
  --firmware v2_signed.bin \
  --version 2 \
  --username admin \
  --password admin123
```

> 📖 **Detailed walkthrough:** See [`setup_new.md`](setup_new.md) for comprehensive setup instructions including TLS configuration, troubleshooting, and production hardening.

---

## 📊 Monitoring Dashboard

The fleet monitoring dashboard provides real-time visibility into device health and update operations.

### Features

| Feature | Description |
|:--------|:-----------|
| **Device Overview** | Total devices, online/offline status, firmware version distribution |
| **Update Timeline** | Hourly bar chart showing successful vs. failed updates (24h window) |
| **Version Distribution** | Doughnut chart of firmware versions across the fleet |
| **Security Alerts** | Authentication failures, recovery events, verification errors |
| **Audit Log** | Complete activity trail with timestamps, users, actions, and results |
| **Auto-Refresh** | Dashboard refreshes every 30 seconds for live monitoring |

### Usage

1. Start the update server (`python server/update_server.py`)
2. Open `monitoring/dashboard.html` in your browser
3. Login with default credentials (`admin` / `admin123`)

---

## 🧪 Testing & Validation

**50 test cases** across **10 categories** — **100% pass rate**.

| # | Category | Tests | Status |
|:-:|:---------|:-----:|:------:|
| 1 | Secure Boot Initialization | 6 | ✅ Pass |
| 2 | Valid OTA Update Flow | 8 | ✅ Pass |
| 3 | Tampered Firmware Rejection | 5 | ✅ Pass |
| 4 | Anti-Rollback Enforcement | 3 | ✅ Pass |
| 5 | Network Failure Handling | 4 | ✅ Pass |
| 6 | Server Authentication & RBAC | 5 | ✅ Pass |
| 7 | Audit Logging Integrity | 4 | ✅ Pass |
| 8 | Recovery Mode Operations | 5 | ✅ Pass |
| 9 | Dashboard & Monitoring | 7 | ✅ Pass |
| 10 | Signing Tool Verification | 3 | ✅ Pass |

> 📖 **Full report:** See [`docs/testing_validation_report.md`](docs/testing_validation_report.md)

---

## 📋 Standards Compliance

This project was designed to meet major IoT security frameworks:

| Standard | Coverage | Details |
|:---------|:---------|:--------|
| **NIST SP 800-183** | ✅ All 6 core areas | Device identity, secure boot, access control, patching, cryptography, monitoring |
| **OWASP IoT Top 10** | ✅ 7/10 fully mitigated | Insecure defaults, authentication, encryption, update mechanism, privacy, and more |
| **IoT Security Foundation** | ✅ All 10 recommendations | Secure updates, crypto, access control, monitoring, key management |
| **NIST SP 800-57** | ✅ Compliant | RSA-2048 key management with proper key sizes and algorithms |
| **FIPS 186-4** | ✅ Compliant | PKCS#1 v1.5 digital signatures with SHA-256 |

> 📖 **Full details:** See [`docs/compliance_documentation.md`](docs/compliance_documentation.md)

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|:------|:-----------|:--------|
| **Microcontroller** | ESP8266 (Arduino Core 3.1.2) | IoT target device |
| **Cryptography** | BearSSL (RSA-2048, SHA-256) | On-device signature verification |
| **Server** | Python Flask + JWT | OTA update server with RBAC |
| **Signing Tools** | Python `cryptography` library | CI/CD pipeline for firmware signing |
| **Dashboard** | HTML5 + CSS3 + Chart.js | Real-time fleet monitoring |
| **Device Storage** | LittleFS | Version counter, tokens, config |
| **Server Storage** | JSON / JSONL files | Device registry, audit logs, telemetry |
| **Authentication** | JWT (HS256) + Device Tokens | Admin RBAC + device identity |

---

## 🔧 API Reference

### Authentication

| Endpoint | Method | Auth | Description |
|:---------|:-------|:-----|:-----------|
| `/api/auth/login` | POST | None | Authenticate and receive JWT token |

### Firmware Management

| Endpoint | Method | Auth | Description |
|:---------|:-------|:-----|:-----------|
| `/api/manifest` | GET | Device Token | Get latest firmware manifest |
| `/api/firmware/<version>/full` | GET | — | Download signed firmware binary |
| `/api/firmware/<version>/delta` | GET | Device Token | Download delta patch |
| `/api/firmware/upload` | POST | JWT (admin) | Upload new signed firmware |

### Fleet Management

| Endpoint | Method | Auth | Description |
|:---------|:-------|:-----|:-----------|
| `/api/devices` | GET | JWT (operator+) | List registered devices |
| `/api/telemetry` | POST | None | Ingest device telemetry events |
| `/api/telemetry/events` | GET | JWT (operator+) | Get recent telemetry events |
| `/api/audit` | GET | JWT (operator+) | Get audit log entries |

---

## ⚠️ Security Notice

> **Before deploying to production, review these critical security items:**

- 🔐 **Never commit `firmware/keys/private.key`** — The `.gitignore` is configured to exclude it
- 🔑 **Change default passwords** in `server/users.json` — Default: `admin/admin123`
- 🔑 **Change `JWT_SECRET`** environment variable — Default is hardcoded for development
- 🔒 **Enable TLS** — Generate certificates: `openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 365 -nodes`
- 🔒 **Disable auto-registration** — Comment out auto-register logic in `check_device_auth()` for production
- 📋 **Review RBAC permissions** — Customize `server/rbac_config.json` for your organization

---

## 📖 Documentation

| Document | Description |
|:---------|:-----------|
| [`setup_new.md`](setup_new.md) | Complete setup guide with step-by-step instructions |
| [`docs/architecture_diagrams.md`](docs/architecture_diagrams.md) | System architecture, data flow, and component diagrams |
| [`docs/testing_validation_report.md`](docs/testing_validation_report.md) | 50 test cases with expected vs. actual results |
| [`docs/compliance_documentation.md`](docs/compliance_documentation.md) | NIST, OWASP, IoTSF compliance mapping |
| [`firmware/docs/security_architecture.md`](firmware/docs/security_architecture.md) | Firmware security design document |
| [`firmware/docs/key_management_guide.md`](firmware/docs/key_management_guide.md) | RSA key lifecycle management guide |

---

## 📄 License

This project is developed for educational purposes as part of the **BIA (Information Assurance) curriculum**.

---

## 👤 Author

**Sudeep Gowda**

- GitHub: [@sudeepgowda172003-cloud](https://github.com/sudeepgowda172003-cloud)

---

<p align="center">
  <strong>Built as BIA Project 4: Implementing a Secure Firmware Update Mechanism for IoT Devices</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Made_with-❤️-ef4444?style=flat-square" alt="Made with love" />
  <img src="https://img.shields.io/badge/ESP8266-IoT_Security-6366f1?style=flat-square" alt="ESP8266" />
</p>
