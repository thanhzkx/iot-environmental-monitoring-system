
<h1 align="center">IoT Environmental Monitoring System</h1>

<p align="center">
  Hybrid Edge–Gateway Architecture and Environmental Monitoring
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Raspberry_Pi-IoT-A22846?style=flat-square">
  <img src="https://img.shields.io/badge/ESP32-Embedded-E7352C?style=flat-square">
  <img src="https://img.shields.io/badge/Python-Programming-3776AB?style=flat-square">
  <img src="https://img.shields.io/badge/MQTT-Communication-660066?style=flat-square">
  <img src="https://img.shields.io/badge/HCMUT-Academic_Project-0055A4?style=flat-square">
</p>

## Overview

An IoT-based environmental monitoring system designed using a Hybrid Edge–Gateway architecture.

The Raspberry Pi performs local sensor acquisition and data processing while receiving distributed sensor measurements from ESP32 nodes through MQTT. Environmental data is synchronized with GitHub and visualized through a web dashboard.

## Key Features

- Temperature and humidity monitoring
- Gas and noise level estimation
- Hybrid Edge–Gateway architecture
- Distributed ESP32 sensor nodes
- MQTT-based communication
- Local LCD display
- Automated GitHub data synchronization
- Historical data visualization

## System Architecture

<p align="center">
  <img src="assets/images/system-architecture.png" width="500">
</p>

## Hardware Design

### Schematic

![Schematic](assets/images/schematic.png)

### PCB Layout

![PCB Layout](assets/images/pcb-layout.png)

## Software Design

### System Flowchart

<p align="center">
  <img src="assets/images/flowchart.png" width="400">
</p>

## Monitoring Results

| Temperature | Humidity |
| :---: | :---: |
| ![Temperature](assets/images/temperature.png) | ![Humidity](assets/images/humidity.png) |

| Gas | Noise |
| :---: | :---: |
| ![Gas](assets/images/gas.png) | ![Noise](assets/images/noise.png) |

## Hardware Components

| Component | Purpose |
| :--- | :--- |
| Raspberry Pi 3 | Edge processing and MQTT gateway |
| ESP32 | Distributed sensor node |
| DHT11 | Temperature and humidity measurement |
| MQ-2 | Gas level estimation |
| KY-037 | Sound level estimation |
| ADS1115 | Analog-to-digital conversion |
| LCD1602 | Local data display |

## Tools

| Technology | Purpose |
| :--- | :--- |
| Python | Sensor acquisition and data processing |
| MQTT | Distributed sensor communication |
| GPIO / I2C | Hardware communication |
| HTML / CSS / JavaScript | Web dashboard |
| Chart.js | Data visualization |
| JSON | Sensor data storage |
| Git / GitHub | Automated data synchronization |

## Project Files

- `hi.py` — Raspberry Pi application
- `index.html` — Web monitoring dashboard
- `data_*.json` — Local sensor measurements
- `mqtt_*.json` — Remote sensor measurements
- `assets/images/` — Hardware design and monitoring results

---

<p align="center">
  Nguyen Minh Thanh
</p>
