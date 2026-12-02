
<h1 align="center">ESP32 BLE Mesh Sensor Network</h1>

<p align="center">
  Embedded Systems, Bluetooth Mesh and Wireless Sensor Communication
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ESP32-Embedded-E7352C?style=flat-square">
  <img src="https://img.shields.io/badge/ESP--IDF-Firmware-007ACC?style=flat-square">
  <img src="https://img.shields.io/badge/Bluetooth-Mesh-0082FC?style=flat-square">
  <img src="https://img.shields.io/badge/C-Programming-00599C?style=flat-square">
  <img src="https://img.shields.io/badge/HCMUT-Academic_Project-0055A4?style=flat-square">
</p>

## Overview

An ESP32-based Bluetooth Low Energy Mesh sensor network developed using the ESP-IDF framework.

The project explores wireless sensor communication, automatic device provisioning, mesh node configuration, and temperature data exchange through the BLE Mesh Sensor Model.

## Key Features

- Bluetooth Low Energy Mesh communication
- Automatic device discovery and provisioning
- PB-ADV and PB-GATT provisioning
- Configuration Client and Sensor Client models
- Application key distribution and model binding
- Sensor data retrieval and temperature decoding
- Event-driven callback processing
- Message timeout handling and retransmission

## System Architecture

```mermaid
flowchart LR
    A["ESP32 Sensor Server"]
    B["ESP32 Provisioner and Sensor Client"]
    C["Serial Monitor"]

    B -->|Provisioning and Configuration| A
    B -->|Sensor Get| A
    A -->|Sensor Status| B
    B --> C
```

## BLE Mesh Models

| Model | Purpose |
| :--- | :--- |
| Configuration Server | Local mesh configuration |
| Configuration Client | Remote node configuration |
| Sensor Client | Sensor data retrieval |
| Sensor Server | Remote sensor data interface |
| Sensor Setup Server | Remote sensor configuration |

## Provisioning Workflow

```mermaid
flowchart TD
    A[Device Discovery] --> B[UUID Matching]
    B --> C[Provisioning]
    C --> D[Composition Data Retrieval]
    D --> E[Application Key Distribution]
    E --> F[Model Binding]
    F --> G[Sensor Communication]
```

## Technical Specifications

| Parameter | Configuration |
| :--- | :--- |
| Platform | ESP32 |
| Framework | ESP-IDF |
| Protocol | Bluetooth LE Mesh |
| Provisioning Bearers | PB-ADV, PB-GATT |
| Provisioner Address | 0x0001 |
| Initial Node Address | 0x0005 |
| Message TTL | 3 |
| Programming Language | C |

## Tools

| Technology | Purpose |
| :--- | :--- |
| ESP-IDF | Embedded firmware development |
| ESP32 | Wireless mesh communication |
| BLE Mesh API | Provisioning and sensor models |
| C | Embedded programming |
| CMake | Build configuration |
| NVS | Persistent storage initialization |

## Project Files

- `firmware/client/` — BLE Mesh Provisioner and Sensor Client
- `firmware/server/` — BLE Mesh Sensor Server
- `main/` — Firmware source and component configuration
- `sdkconfig.defaults` — ESP-IDF default configuration

## Build and Flash

### Sensor Server

```bash
cd firmware/server
idf.py build
idf.py flash monitor
```

### Provisioner and Sensor Client

```bash
cd firmware/client
idf.py build
idf.py flash monitor
```

ESP-IDF must be installed and configured before building.
Select the appropriate target and serial port for each device.

## Security and Limitations

- Fixed application keys are intended for demonstration only.
- Relay functionality is disabled in the current client configuration.
- Sensor payload decoding requires further validation.
- Multi-node performance and network reliability require benchmarking.

## References

Based on Espressif ESP-IDF BLE Mesh examples.

Original source copyright and Apache-2.0 license notices are retained in the firmware.

---

<p align="center">
  Nguyen Minh Thanh
</p>
