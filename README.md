<div align="center">

# 6-DOF Robotic Arm

**Dual Control via Analog Joysticks & ESP8266 Web Interface**

[![Arduino Uno](https://img.shields.io/badge/Arduino-Uno-00979D?style=for-the-badge&logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![ESP8266](https://img.shields.io/badge/ESP8266-NodeMCU%20V3-E7352C?style=for-the-badge&logo=espressif&logoColor=white)](https://www.espressif.com/)
[![PlatformIO](https://img.shields.io/badge/PlatformIO-Build%20System-FF7F00?style=for-the-badge&logo=platformio&logoColor=white)](https://platformio.org/)
[![LittleFS](https://img.shields.io/badge/LittleFS-Web%20Interface-3776AB?style=for-the-badge)](https://github.com/littlefs-project/littlefs)

</div>

---

## 🎯 Overview

A personal project where I built a **6-DOF robotic arm** controlled via **joysticks** or a **web interface**. The arm combines **MG995** servos for the main joints and **MG90S** servos for the smaller joints, all powered by an external **5V 5A** power supply.

---

## 🖼️ Preview

<div align="center">
  <br>
  <img src="robotic_arm.png" width="700" />
  <br><br>
  <a href="https://youtu.be/g_gaGNtP-L8">
    <img src="https://img.shields.io/badge/Watch%20Demo-Complete%206--DOF%20Robotic%20Arm%20Build%20Process-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch Demo on YouTube" />
  </a>
</div>

---

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| **6 Degrees of Freedom** | Full **6-DOF** articulated robotic arm (`J1`–`J6`). |
| **Dual Control Modes** | Manual **joystick control** and **web interface control** via **ESP8266**. |
| **Independent Power Supply** | Dedicated external **5V 5A** power supply for stable servo operation. |
| **Web Server Interface** | Hosted via **LittleFS** to serve the HTML control page. |

---

## 🔧 Hardware

| Component | Details / Role |
| :--- | :--- |
| **Arduino Uno** | Main controller for the servos. |
| **ESP8266 (NodeMCU V3)** | Hosts the web server and communicates with the Arduino via **UART**. |
| **Servos (`J1`, `J2`, `J3`)** | **MG995** high-torque servos (main joints). |
| **Servos (`J4`, `J5`, `J6`)** | **MG90S** micro servos (smaller joints). |
| **Power Supply** | **5V 5A** external supply for all servos. |
| **Joysticks** | Two analog joysticks for manual control. |
| **LED Indicators** | Mode status indicators (**green** => joystick, **red** => web). |
| **Toggle Switch** | Switches between joystick and web control. |

---

## 💻 Software

This project uses **PlatformIO** for building and uploading the code. It contains two main components:

### 1. Arduino Code (`main.cpp`)

- Reads joystick input.
- Maps joystick values to servo angles with deadzone filtering.
- Receives servo commands from the ESP8266 via **UART**.
- Manages LEDs and mode switching.

### 2. ESP8266 Code (`main.cpp`)

- Connects to Wi-Fi and starts a web server.
- Hosts an HTML control page stored in **LittleFS**.
- Sends servo commands to the Arduino (`J1:angle` format).
