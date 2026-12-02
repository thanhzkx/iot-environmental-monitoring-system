
<h1 align="center">IoT Environmental Monitoring System</h1>

<p align="center">
  Environmental Sensing, MQTT Communication and Web Visualization
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Raspberry_Pi-IoT-A22846?style=flat-square">
  <img src="https://img.shields.io/badge/ESP32-Embedded-E7352C?style=flat-square">
  <img src="https://img.shields.io/badge/Python-Data_Acquisition-3776AB?style=flat-square">
  <img src="https://img.shields.io/badge/MQTT-Communication-660066?style=flat-square">
  <img src="https://img.shields.io/badge/HCMUT-Academic_Project-0055A4?style=flat-square">
</p>

## Overview

An IoT-based environmental monitoring system featuring sensor data acquisition, MQTT communication, local LCD display, and web-based visualization.

The system integrates Raspberry Pi and ESP32 to monitor temperature, humidity, gas levels, and environmental noise.

## Key Features

- Temperature and humidity monitoring
- Gas and noise level estimation
- Raspberry Pi and ESP32 data integration
- MQTT-based sensor communication
- I2C sensor acquisition and LCD display
- Automated JSON data synchronization with GitHub
- Historical data visualization and date filtering
- Maximum and minimum value statistics

## System Architecture

```mermaid
flowchart LR
    S["Environmental Sensors"] --> PI["Raspberry Pi"]
    ESP["ESP32"] --> MQTT["MQTT Broker"]
    MQTT --> PI
    PI --> LCD["LCD Display"]
    PI --> JSON["JSON Data"]
    JSON --> GIT["GitHub"]
    GIT --> WEB["Web Dashboard"]
```

## Hardware Design

### Hardware Prototype

![Hardware Prototype](assets/images/hardware.png)

### Circuit Connections

![Circuit Connections](assets/images/schematic.png)

## Application Preview

### Monitoring Dashboard

![Dashboard](assets/images/dashboard.png)

### Sensor Data Visualization

| Temperature | Humidity |
| :---: | :---: |
| ![Temperature](assets/images/temperature.png) | ![Humidity](assets/images/humidity.png) |

| Gas | Noise |
| :---: | :---: |
| ![Gas](assets/images/gas.png) | ![Noise](assets/images/noise.png) |

## Hardware Components

| Component | Purpose |
| :--- | :--- |
| Raspberry Pi | Data acquisition and processing |
| ESP32 | Remote sensor node |
| DHT11 | Temperature and humidity measurement |
| MQ-2 | Gas level estimation |
| KI-037 | Noise level estimation |
| ADS1115 | Analog-to-digital conversion |
| LCD1602 | Local data display |
| PCF8574 | I2C LCD interface |

## Tools

| Technology | Purpose |
| :--- | :--- |
| Python | Sensor acquisition and processing |
| RPi.GPIO | GPIO control |
| SMBus | I2C communication |
| Paho MQTT | MQTT communication |
| HTML / CSS / JavaScript | Web dashboard |
| Chart.js | Data visualization |
| JSON | Sensor data storage |
| GitHub Pages | Static web hosting |

## Project Files

- `hi.py` — Raspberry Pi sensor acquisition and MQTT integration
- `index.html` — Environmental monitoring dashboard
- `data_*.json` — Raspberry Pi sensor data
- `mqtt_*.json` — ESP32 sensor data
- `assets/images/` — Project visuals

---

<p align="center">
  Nguyen Minh Thanh
</p>
