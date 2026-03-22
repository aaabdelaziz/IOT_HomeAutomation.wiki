<head></head><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">🏠 IoT Home Automation — Project Wiki</h1><blockquote style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><p>Control your home lamps and devices from anywhere using an ESP32 embedded controller and a cross-platform mobile application.</p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Table of Contents</h2><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li><a href="#1-project-overview">Project Overview</a></li><li><a href="#2-system-architecture">System Architecture</a></li><li><a href="#3-hardware--esp32-embedded-controller">Hardware — ESP32 Embedded Controller</a></li><li><a href="#4-communication-protocols">Communication Protocols</a></li><li><a href="#5-backend--broker-infrastructure">Backend / Broker Infrastructure</a></li><li><a href="#6-mobile-application">Mobile Application</a></li><li><a href="#7-security">Security</a></li><li><a href="#8-getting-started">Getting Started</a></li><li><a href="#9-repository-structure">Repository Structure</a></li><li><a href="#10-roadmap">Roadmap</a></li><li><a href="#11-contributing">Contributing</a></li><li><a href="#12-license">License</a></li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">1. Project Overview</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><strong>SmartHome Lamp Controller</strong><span class="Apple-converted-space"> </span>is an open-source IoT project that lets you control lights and smart devices in your home using:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li>An<span class="Apple-converted-space"> </span><strong>ESP32 microcontroller</strong><span class="Apple-converted-space"> </span>connected to lamp relays or smart dimmers</li><li>A<span class="Apple-converted-space"> </span><strong>mobile application</strong><span class="Apple-converted-space"> </span>(iOS &amp; Android) for real-time control and scheduling</li><li>A<span class="Apple-converted-space"> </span><strong>cloud/local broker</strong><span class="Apple-converted-space"> </span>for reliable message delivery</li></ul><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Goals</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li>Individual and group lamp control (on/off, brightness)</li><li>Real-time status feedback from devices</li><li>Scheduling and automation rules</li><li>Local-first operation (works without internet)</li><li>Secure remote access via cloud fallback</li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">2. System Architecture</h2><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><code>┌─────────────────────────────────────────────────────────────┐
│                        MOBILE APP                           │
│           (Flutter / React Native — iOS &amp; Android)          │
└────────────────────┬────────────────────────────────────────┘
                     │  MQTT over TLS / WebSocket
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                   MQTT BROKER (Mosquitto / EMQX)            │
│              Local (Raspberry Pi) or Cloud (AWS / HiveMQ)   │
└────────────────────┬────────────────────────────────────────┘
                     │  MQTT (Wi-Fi)
                     ▼
┌─────────────────────────────────────────────────────────────┐
│              ESP32 FIRMWARE (Arduino / ESP-IDF)              │
│       GPIO → Relay Module → Lamp / Dimmer Circuit           │
└─────────────────────────────────────────────────────────────┘
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Component Summary</h3>
Layer | Technology | Role
-- | -- | --
Mobile App | Flutter or React Native | User interface & control
Broker | Mosquitto / EMQX / HiveMQ | Message routing
Embedded | ESP32 + Relay | Physical lamp control
Protocol | MQTT + mDNS + OTA | Communication & updates
Auth | TLS + JWT / OAuth2 | Security

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">11. Contributing</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Contributions are welcome! Please read<span class="Apple-converted-space"> </span><a href="CONTRIBUTING.md">CONTRIBUTING.md</a><span class="Apple-converted-space"> </span>and open an issue before submitting a pull request.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><strong>Areas where help is needed:</strong></p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li>ESP-IDF native port of the firmware</li><li>iOS and Android UI polish</li><li>Home Assistant YAML examples</li><li>CI/CD pipeline (PlatformIO + GitHub Actions)</li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">12. License</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">This project is licensed under the<span class="Apple-converted-space"> </span><strong>MIT License</strong><span class="Apple-converted-space"> </span>— see<span class="Apple-converted-space"> </span><a href="LICENSE">LICENSE</a><span class="Apple-converted-space"> </span>for details.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><em>Last updated: March 2026 | Maintained by the SmartHome community</em></p># 🏠 IoT Home Automation — Project Wiki

> Control your home lamps and devices from anywhere using an ESP32 embedded controller and a cross-platform mobile application.

---

## Table of Contents

1. [[Project Overview](https://github.com/aaabdelaziz/IOT_HomeAutomation/wiki/_new#1-project-overview)](#1-project-overview)
2. [[System Architecture](https://github.com/aaabdelaziz/IOT_HomeAutomation/wiki/_new#2-system-architecture)](#2-system-architecture)
3. [[Hardware — ESP32 Embedded Controller](https://github.com/aaabdelaziz/IOT_HomeAutomation/wiki/_new#3-hardware--esp32-embedded-controller)](#3-hardware--esp32-embedded-controller)
4. [[Communication Protocols](https://github.com/aaabdelaziz/IOT_HomeAutomation/wiki/_new#4-communication-protocols)](#4-communication-protocols)
5. [[Backend / Broker Infrastructure](https://github.com/aaabdelaziz/IOT_HomeAutomation/wiki/_new#5-backend--broker-infrastructure)](#5-backend--broker-infrastructure)
6. [[Mobile Application](https://github.com/aaabdelaziz/IOT_HomeAutomation/wiki/_new#6-mobile-application)](#6-mobile-application)
7. [[Security](https://github.com/aaabdelaziz/IOT_HomeAutomation/wiki/_new#7-security)](#7-security)
8. [[Getting Started](https://github.com/aaabdelaziz/IOT_HomeAutomation/wiki/_new#8-getting-started)](#8-getting-started)
9. [[Repository Structure](https://github.com/aaabdelaziz/IOT_HomeAutomation/wiki/_new#9-repository-structure)](#9-repository-structure)
10. [[Roadmap](https://github.com/aaabdelaziz/IOT_HomeAutomation/wiki/_new#10-roadmap)](#10-roadmap)
11. [[Contributing](https://github.com/aaabdelaziz/IOT_HomeAutomation/wiki/_new#11-contributing)](#11-contributing)
12. [[License](https://github.com/aaabdelaziz/IOT_HomeAutomation/wiki/_new#12-license)](#12-license)

---

## 1. Project Overview

**SmartHome Lamp Controller** is an open-source IoT project that lets you control lights and smart devices in your home using:

- An **ESP32 microcontroller** connected to lamp relays or smart dimmers
- A **mobile application** (iOS & Android) for real-time control and scheduling
- A **cloud/local broker** for reliable message delivery

### Goals

- Individual and group lamp control (on/off, brightness)
- Real-time status feedback from devices
- Scheduling and automation rules
- Local-first operation (works without internet)
- Secure remote access via cloud fallback

---

## 2. System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        MOBILE APP                           │
│           (Flutter / React Native — iOS & Android)          │
└────────────────────┬────────────────────────────────────────┘
                     │  MQTT over TLS / WebSocket
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                   MQTT BROKER (Mosquitto / EMQX)            │
│              Local (Raspberry Pi) or Cloud (AWS / HiveMQ)   │
└────────────────────┬────────────────────────────────────────┘
                     │  MQTT (Wi-Fi)
                     ▼
┌─────────────────────────────────────────────────────────────┐
│              ESP32 FIRMWARE (Arduino / ESP-IDF)              │
│       GPIO → Relay Module → Lamp / Dimmer Circuit           │
└─────────────────────────────────────────────────────────────┘
```

### Component Summary

| Layer | Technology | Role |
|-------|-----------|------|
| Mobile App | Flutter or React Native | User interface & control |
| Broker | Mosquitto / EMQX / HiveMQ | Message routing |
| Embedded | ESP32 + Relay | Physical lamp control |
| Protocol | MQTT + mDNS + OTA | Communication & updates |
| Auth | TLS + JWT / OAuth2 | Security |

---

## 3. Hardware — ESP32 Embedded Controller

### Recommended Hardware

| Component | Example Part | Notes |
|-----------|-------------|-------|
| Microcontroller | ESP32-DevKitC or ESP32-S3 | Built-in Wi-Fi + Bluetooth |
| Relay Module | 4-channel 5V relay board | Controls mains-voltage lamps |
| Dimmer (optional) | RobotDyn AC Dimmer | PWM-based brightness control |
| Power Supply | HLK-PM01 5V/3W | Mains to 3.3V/5V |
| Status LED | WS2812B NeoPixel | Visual feedback |

### GPIO Pin Mapping (Example — 4 Lamps)

| GPIO | Function |
|------|---------|
| GPIO 26 | Relay 1 — Lamp A |
| GPIO 27 | Relay 2 — Lamp B |
| GPIO 14 | Relay 3 — Lamp C |
| GPIO 12 | Relay 4 — Lamp D |
| GPIO 2 | Onboard status LED |
| GPIO 4 | Button (manual override) |

### Firmware Stack

- **Language:** C++ (Arduino framework) or C (ESP-IDF)
- **Libraries:**
  - `PubSubClient` — MQTT client
  - `ArduinoJson` — JSON payload parsing
  - `WiFiManager` — Wi-Fi provisioning (captive portal)
  - `ArduinoOTA` — Over-the-air firmware updates
  - `ESPmDNS` — Local device discovery

### Firmware Features

- Auto-reconnect to Wi-Fi and MQTT broker
- Retain last lamp state across reboots (NVS flash storage)
- Manual physical button fallback (toggle without app)
- Heartbeat / Last Will Testament (LWT) for online/offline detection
- OTA firmware update support

---

## 4. Communication Protocols

### Primary Protocol: MQTT

MQTT (Message Queuing Telemetry Transport) is the core protocol for this project due to its lightweight footprint, publish/subscribe model, and excellent support on embedded devices.

| Property | Value |
|---------|-------|
| Port | 1883 (plain) / 8883 (TLS) |
| QoS Level | QoS 1 (at least once) for commands |
| Retain | `true` for state topics |
| Keep-Alive | 60 seconds |

#### Topic Structure

```
home/{room}/{device_id}/command      ← App → ESP32 (command)
home/{room}/{device_id}/state        ← ESP32 → App (status)
home/{room}/{device_id}/status       ← ESP32 LWT (online/offline)
home/+/+/state                       ← Subscribe all states
```

#### Example Payloads

**Command (App → ESP32):**
```json
{
  "action": "set",
  "state": "ON",
  "brightness": 80
}
```

**State (ESP32 → App):**
```json
{
  "state": "ON",
  "brightness": 80,
  "uptime": 3600,
  "rssi": -62
}
```

### Secondary Protocol: mDNS / DNS-SD

Used for **automatic local discovery** of ESP32 devices on the home network without needing to know their IP addresses.

- ESP32 advertises itself as `_mqtt._tcp.local`
- Mobile app discovers devices automatically on the same LAN

### OTA Protocol: HTTP / HTTPS

Firmware updates are delivered via:
- **ArduinoOTA** — push updates from Arduino IDE over LAN
- **HTTP OTA** — ESP32 polls an update server for new firmware binaries

### Optional: BLE (Bluetooth Low Energy)

Used **only for initial provisioning** (first-time Wi-Fi setup):

- Mobile app connects to ESP32 via BLE
- Sends SSID + password securely
- ESP32 switches to Wi-Fi+MQTT mode after provisioning

### Protocol Decision Summary

| Use Case | Protocol | Why |
|---------|---------|-----|
| Lamp control commands | MQTT | Low latency, pub/sub |
| State feedback | MQTT retained | Always current state |
| Local discovery | mDNS | Zero-config networking |
| Firmware updates | HTTP OTA | Simple, reliable |
| Initial Wi-Fi setup | BLE | Secure, no IP needed |
| Remote access fallback | MQTT over TLS (cloud) | Works outside LAN |

---

## 5. Backend / Broker Infrastructure

### Option A — Local Broker (Recommended for Privacy)

Run Mosquitto on a Raspberry Pi or home server:

```bash
# Install Mosquitto on Raspberry Pi / Ubuntu
sudo apt update && sudo apt install -y mosquitto mosquitto-clients

# Enable with authentication
sudo systemctl enable mosquitto
```

**Mosquitto config (`/etc/mosquitto/mosquitto.conf`):**
```
listener 1883 localhost
listener 8883
cafile /etc/mosquitto/certs/ca.crt
certfile /etc/mosquitto/certs/server.crt
keyfile /etc/mosquitto/certs/server.key
require_certificate false
allow_anonymous false
password_file /etc/mosquitto/passwd
```

### Option B — Cloud Broker

For remote access outside the home network:

| Service | Free Tier | Notes |
|---------|----------|-------|
| **HiveMQ Cloud** | 100 devices | Easy setup, managed TLS |
| **EMQX Cloud** | 1M messages/month | Feature-rich |
| **AWS IoT Core** | 500K messages/month | Enterprise-grade |
| **Mosquitto on VPS** | Self-hosted | Full control |

### Home Assistant Integration (Optional)

This project is compatible with **Home Assistant** via its native MQTT integration — allowing dashboard creation, automations, and voice control (Alexa / Google Home) with no additional code.

---

## 6. Mobile Application

### Technology Choice

| Option | Pros | Cons |
|--------|-----|-----|
| **Flutter** ✅ Recommended | Single codebase, fast UI, great MQTT libs | Dart learning curve |
| React Native | JS/TS familiar, large ecosystem | Bridge overhead |
| Native (Swift/Kotlin) | Best performance | Two codebases |

### Key Screens

1. **Dashboard** — Grid of all rooms and lamps with on/off toggles and brightness sliders
2. **Room View** — Grouped control of all lamps in a room
3. **Device Detail** — Individual lamp settings, schedule, diagnostics
4. **Schedules** — Create time-based on/off rules
5. **Settings** — Broker connection, account, notifications

### Flutter Recommended Libraries

```yaml
dependencies:
  mqtt_client: ^10.0.0       # MQTT connection
  provider: ^6.0.0           # State management
  flutter_local_notifications: ^16.0.0  # Push alerts
  shared_preferences: ^2.0.0  # Local config storage
  multicast_dns: ^0.3.2      # mDNS device discovery
```

### App Connection Flow

```
App Start
   │
   ├─→ Scan mDNS for local broker
   │        │
   │   Found? ─YES─→ Connect to local MQTT broker
   │        │
   │        NO
   │        │
   └────────→ Connect to cloud MQTT broker (fallback)
                  │
              Subscribe to home/+/+/state
                  │
              Render live lamp states
```

---

## 7. Security

### Checklist

- [ ] Enable TLS (port 8883) on MQTT broker — never use plain 1883 over the internet
- [ ] Use username/password authentication on the broker
- [ ] Store credentials in ESP32 NVS (not hardcoded in firmware)
- [ ] Use Wi-Fi WPA2/WPA3 on the home network
- [ ] Implement BLE pairing confirmation for provisioning
- [ ] Enable HTTPS for OTA update server
- [ ] Use JWT tokens for mobile app authentication
- [ ] Restrict MQTT topic ACLs per device (ESP32 can only publish its own state)

### MQTT ACL Example

```
# Device can only publish its own state, subscribe to its own commands
user esp32_lamp_001
topic write home/living_room/lamp_001/state
topic read  home/living_room/lamp_001/command

# Mobile app can read all states, write all commands
user mobile_app
topic readwrite home/#
```

---

## 8. Getting Started

### Prerequisites

- ESP32 development board
- Arduino IDE 2.x or PlatformIO (VS Code)
- MQTT broker (local or cloud)
- Flutter SDK 3.x (for mobile app)

### 1. Flash ESP32 Firmware

```bash
# Clone the repo
git clone https://github.com/your-org/iot-home-automation.git
cd iot-home-automation/firmware

# Open in Arduino IDE or PlatformIO
# Edit config.h with your Wi-Fi and broker details
# Flash to ESP32
```

### 2. Configure `config.h`

```cpp
#define WIFI_SSID       "YourSSID"
#define WIFI_PASSWORD   "YourPassword"
#define MQTT_HOST       "192.168.1.100"   // Local broker IP
#define MQTT_PORT       8883
#define MQTT_USER       "esp32_lamp_001"
#define MQTT_PASS       "your_password"
#define DEVICE_ID       "lamp_001"
#define ROOM            "living_room"
```

### 3. Start Local MQTT Broker

```bash
# On Raspberry Pi / Linux
sudo systemctl start mosquitto

# Test with CLI
mosquitto_sub -h localhost -t "home/#" -v
mosquitto_pub -h localhost -t "home/living_room/lamp_001/command" \
  -m '{"action":"set","state":"ON"}'
```

### 4. Run Mobile App

```bash
cd iot-home-automation/mobile
flutter pub get
flutter run
```

---

## 9. Repository Structure

```
iot-home-automation/
├── firmware/                  # ESP32 Arduino/ESP-IDF code
│   ├── src/
│   │   ├── main.cpp
│   │   ├── mqtt_handler.cpp
│   │   ├── lamp_control.cpp
│   │   └── ota_updater.cpp
│   ├── include/
│   │   └── config.h
│   └── platformio.ini
│
├── mobile/                    # Flutter mobile application
│   ├── lib/
│   │   ├── main.dart
│   │   ├── screens/
│   │   ├── widgets/
│   │   ├── services/          # MQTT, discovery, storage
│   │   └── models/
│   └── pubspec.yaml
│
├── broker/                    # Broker configuration
│   ├── mosquitto.conf
│   ├── docker-compose.yml     # Run Mosquitto in Docker
│   └── acl.conf
│
├── docs/                      # Additional documentation
│   ├── hardware-wiring.md
│   ├── api-reference.md
│   └── troubleshooting.md
│
└── README.md
```

---

## 10. Roadmap

| Milestone | Features | Status |
|-----------|---------|--------|
| v0.1 | ESP32 relay control via MQTT | 🔲 Planned |
| v0.2 | Flutter app — basic on/off | 🔲 Planned |
| v0.3 | TLS security + authentication | 🔲 Planned |
| v0.4 | Dimmer / brightness control | 🔲 Planned |
| v0.5 | Scheduling (time-based rules) | 🔲 Planned |
| v0.6 | Home Assistant integration | 🔲 Planned |
| v1.0 | Stable release | 🔲 Planned |

---

## 11. Contributing

Contributions are welcome! Please read [[CONTRIBUTING.md](https://github.com/aaabdelaziz/IOT_HomeAutomation/wiki/CONTRIBUTING.md)](CONTRIBUTING.md) and open an issue before submitting a pull request.

**Areas where help is needed:**
- ESP-IDF native port of the firmware
- iOS and Android UI polish
- Home Assistant YAML examples
- CI/CD pipeline (PlatformIO + GitHub Actions)

---

## 12. License

This project is licensed under the **MIT License** — see [[LICENSE](https://github.com/aaabdelaziz/IOT_HomeAutomation/wiki/LICENSE)](LICENSE) for details.

---

*Last updated: March 2026 | Maintained by the SmartHome community*