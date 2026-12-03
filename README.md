<div align="center">

![Cozmo Controller Banner](docs/images/banner.svg)

# 🎮 Cozmo Controller

### Real-Time Python Joystick & Gamepad Teleoperation Interface for the Anki Cozmo Robot

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PyCozmo](https://img.shields.io/badge/SDK-PyCozmo-38BDF8?style=for-the-badge)](https://github.com/zayfod/pycozmo)
[![Pygame](https://img.shields.io/badge/Input-Pygame%20Joystick-EC4899?style=for-the-badge)](https://www.pygame.org/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-10B981?style=for-the-badge)](LICENSE)

[Overview](#-overview) • [Flowchart](#-control-architecture) • [Installation](#-installation) • [Usage](#-usage--configuration) • [Author](#-author--license)

</div>

---

## 🎯 Overview

**Cozmo Controller** lets you drive and control an **Anki Cozmo** robot directly from your computer using any standard USB or Bluetooth gamepad/joystick — no mobile app required!

### Key Features
- **Interactive Pygame Control Panel**: On-screen buttons to connect to Cozmo's Wi-Fi access point (`pywifi`), initialize the `pycozmo` client, and quit cleanly.
- **Smooth Analog Control with Deadbands**: Configurable deadbands and speed limits for **wheel drive** (`max_wheel_speed = 150.0`), **head tilt** (`max_head_speed = 3.0`), and **forklift arm** (`max_lift_speed = 2.0`).

---

## 🗺️ Control Architecture

```mermaid
flowchart LR
    PAD["🎮 USB / Bluetooth<br/>Gamepad / Joystick"] -->|"Axes & Buttons"| PG["🐍 Pygame Loop<br/>(cozmo.py + Deadband Filter)"]
    PG -->|"pywifi"| WIFI["📶 Cozmo Wi-Fi AP<br/>(Cozmo_XXXXXX)"]
    PG -->|"pycozmo Commands"| COZ["🤖 Anki Cozmo Robot<br/>Wheels • Head • Lift"]
```

---

## 🚀 Installation

```bash
git clone https://github.com/momar82/cozmo-controller.git
cd cozmo-controller
pip install -r requirements.txt
```
*(Core packages: `pygame`, `pycozmo`, `pywifi`.)*

---

## ⚙️ Usage & Configuration

1. Open `cozmo.py` and enter your own Cozmo robot's Wi-Fi SSID and passcode (shown on Cozmo's face when you raise/lower its lift on the charger):
   ```python
   ssid_Cozmo = 'Cozmo_XXXXXX'         # Replace with your Cozmo Wi-Fi SSID
   pw_Cozmo   = 'XXXXXX-XXXXXXX-XX'    # Replace with your Cozmo Wi-Fi password
   ```
2. Connect a joystick/gamepad to your computer and power on Cozmo.
3. Run the controller:
   ```bash
   python3 cozmo.py
   ```
4. Click **Connect Wifi** → **Connect Cozmo** in the Pygame window, then drive Cozmo with your joystick!

---

## 👤 Author & License

- **Author**: **Dr. Mohammed Salameh** — GitHub [@momar82](https://github.com/momar82) · 📧 `m.omar82@gmail.com`
- **License**: Released under the [GNU General Public License v3.0 (GPL-3.0)](LICENSE).
