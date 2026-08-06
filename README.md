# 👶📡 Real-Time Child Monitoring System | ESP32, Sound Sensor & GPS

An **ESP32-based embedded IoT system** for real-time child safety monitoring. The system detects abnormal sounds (like crying or distress) using a sound sensor and continuously tracks the child's real-time location using GPS, enabling caregivers to respond quickly to potential safety concerns.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [System Architecture](#-system-architecture)
- [Hardware Components](#-hardware-components)
- [Circuit Diagram & Pin Connections](#-circuit-diagram--pin-connections)
- [Software & Libraries](#-software--libraries)
- [Working Principle](#-working-principle)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Results](#-results)
- [Applications](#-applications)
- [Future Scope](#-future-scope)
- [IEEE Publication](#-ieee-publication)
- [Team / Authors](#-team--authors)
- [License](#-license)

---

## 🔎 Overview

Child safety is a growing concern for parents and caregivers, especially in public or unattended settings. This project proposes a low-cost, real-time monitoring solution built around the **ESP32 microcontroller**, combining:

- A **sound sensor module** to detect abnormal or distress sounds (e.g., loud crying, screaming).
- A **GPS module** to continuously track the child's geographic location.
- **IoT connectivity** (Wi-Fi) to transmit sensor data and alerts to a cloud dashboard, mobile app, or messaging service in real time.

The system aims to give parents/guardians immediate awareness of both the child's emotional/physical state (via sound) and physical location, enabling faster intervention in emergencies.

---

## ✨ Features

- 🔊 **Abnormal Sound Detection** — Threshold-based detection of loud/distress sounds via a sound sensor module.
- 📍 **Real-Time GPS Tracking** — Continuous latitude/longitude tracking using a GPS module (e.g., NEO-6M).
- 🌐 **IoT Connectivity** — Sends data to the cloud (e.g., Blynk / Firebase / ThingSpeak) over Wi-Fi via ESP32.
- 🚨 **Instant Alerts** — Notifications/alerts triggered when abnormal sound is detected.
- 🗺️ **Live Location Dashboard** — View child's location on a map interface.
- 🔋 **Compact & Low-Power Design** — Suitable for wearable or portable enclosures.
- 💰 **Low-Cost Implementation** — Built entirely from affordable, widely available components.

---

## 🏗️ System Architecture

```
 ┌───────────────┐        ┌────────────────┐        ┌─────────────────────┐
 │  Sound Sensor  │──────▶│                │        │                      │
 └───────────────┘        │                │        │   Cloud / IoT Platform│
                           │     ESP32      │──WiFi─▶│  (Firebase/Blynk/    │
 ┌───────────────┐        │  (Processing)  │        │   ThingSpeak, etc.)   │
 │  GPS Module    │──────▶│                │        │                      │
 └───────────────┘        └────────────────┘        └──────────┬───────────┘
                                                                 │
                                                                 ▼
                                                     ┌───────────────────────┐
                                                     │  Mobile App / Web      │
                                                     │  Dashboard (Parent/    │
                                                     │  Guardian Alerts + Map)│
                                                     └───────────────────────┘
```

---

## 🔧 Hardware Components

| Component | Purpose | Notes |
|---|---|---|
| **ESP32 Dev Board** | Main microcontroller with built-in Wi-Fi/BT | e.g., ESP32-WROOM-32 |
| **Sound Sensor Module** | Detects ambient sound intensity / abnormal sounds | e.g., KY-038 / LM393-based module |
| **GPS Module** | Real-time location tracking | e.g., NEO-6M / NEO-M8N |
| **Power Supply** | Portable power source | Li-Po battery + charging module (e.g., TP4056) |
| **Buzzer/LED** *(optional)* | Local alert indicator | For on-device alerts |
| **Jumper Wires & Breadboard / PCB** | Circuit connections | — |
| **Enclosure** *(optional)* | Wearable/portable casing | 3D printed or off-the-shelf |



---

## 🔌 Pin Connections
### Example Pin Mapping (update to match your actual wiring)

**Sound Sensor → ESP32**
| Sensor Pin | ESP32 Pin |
|---|---|
| VCC | 3.3V |
| GND | GND |
| AO / DO | GPIO 34 (ADC) |

**GPS Module (NEO-6M) → ESP32**
| GPS Pin | ESP32 Pin |
|---|---|
| VCC | 3.3V / 5V |
| GND | GND |
| TX | GPIO 16 (RX2) |
| RX | GPIO 17 (TX2) |

**Buzzer (optional) → ESP32**
| Buzzer Pin | ESP32 Pin |
|---|---|
| + | GPIO 4 |
| − | GND |

---

## 💻 Software & Libraries

- **IDE:** Arduino IDE / PlatformIO
- **Board Package:** ESP32 by Espressif Systems

**Libraries used** 
```
- WiFi.h              // ESP32 Wi-Fi connectivity
- TinyGPS++.h         // GPS data parsing
- HardwareSerial.h    // Serial communication with GPS module
- Firebase_ESP_Client.h  // (if using Firebase for cloud storage)
- ArduinoJson.h       // (if formatting JSON payloads)
```

**Cloud/IoT Platform:
- Firebase Realtime Database
- Blynk IoT
- ThingSpeak
- Custom REST API / MQTT broker

---

## ⚙️ Working Principle

1. **Initialization** — ESP32 boots up, initializes the sound sensor and GPS module, and connects to Wi-Fi.
2. **Sound Monitoring** — The sound sensor continuously samples ambient audio levels. If the sound intensity crosses a predefined threshold (indicating crying, screaming, or distress), the system flags it as an **abnormal event**.
3. **GPS Location Fetch** — The GPS module continuously acquires the current latitude and longitude coordinates via NMEA sentences, parsed using a GPS library (e.g., TinyGPS++).
4. **Data Transmission** — On each cycle (or when an abnormal sound is detected), the ESP32 packages sensor data (sound status + GPS coordinates + timestamp) and transmits it to the cloud platform over Wi-Fi.
5. **Alert Generation** — If an abnormal sound event is detected, an alert/notification is pushed to the parent's dashboard or mobile app, along with the child's current location.
6. **Dashboard Visualization** — Parents/guardians can view real-time location on a map and receive push notifications for sound alerts.

---

## 🚀 Getting Started

### Prerequisites
- Arduino IDE (with ESP32 board support installed) or PlatformIO
- USB cable for programming ESP32
- Wi-Fi network credentials
- Cloud platform account (Firebase/Blynk/ThingSpeak) if using cloud alerts

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# 2. Open the .ino file in Arduino IDE
#    File -> Open -> src/child_monitoring_system.ino

# 3. Install required libraries via Library Manager:
#    - TinyGPS++
#    - Firebase ESP Client (or Blynk / ThingSpeak library)

# 4. Update Wi-Fi credentials and API keys in config.h / secrets.h

# 5. Select Board: "ESP32 Dev Module" and correct COM port

# 6. Upload the code to your ESP32
```

### Configuration
Create a `secrets.h` (and add it to `.gitignore` — **never commit real credentials**):
```cpp
#define WIFI_SSID "your_wifi_name"
#define WIFI_PASSWORD "your_wifi_password"
#define FIREBASE_HOST "your_firebase_host"
#define FIREBASE_AUTH "your_firebase_auth_key"
#define SOUND_THRESHOLD 600   // adjust based on calibration
```

---

## 📁 Project Structure

```
child-monitoring-system/
│
├── src/
│   └── child_monitoring_system.ino     # Main ESP32 firmware
│
├── include/
│   └── secrets_template.h              # Template for credentials (do NOT commit real secrets.h)
│
├── assets/
│   ├── circuit_diagram.png
│   ├── system_architecture.png
│   └── ieee_paper.pdf                  # Your published paper (if allowed to share)
│
├── docs/
│   └── project_report.pdf
│
├── .gitignore
├── LICENSE
└── README.md
```

---

## 📊 Results

- Sound detection accuracy: 95 under test conditions
- GPS location update interval: **6 seconds**, average accuracy **100 meters**
- Alert delivery latency: **< 10 seconds** from event to notification



---

## 🎯 Applications

- Child safety monitoring in public places, schools, or daycare centers
- Elderly or patient monitoring (adaptable use case)
- Pet tracking
- Wearable safety devices for outdoor activities

---

## 🔮 Future Scope

- Integration of **AI-based sound classification** (distinguishing crying vs. laughing vs. background noise) using ML models (e.g., TinyML on ESP32)
- **Geofencing** with automatic alerts when the child leaves a safe zone
- **Heart-rate/temperature sensors** for additional health monitoring
- Migration to **LTE-M/NB-IoT** for connectivity without relying on Wi-Fi
- Dedicated **mobile application** with push notifications and historical tracking

---


