# Smart IIoT

Smart IIoT is an end-to-end industrial and embedded IoT platform intended to combine embedded firmware, industrial communication, Linux services, visualization, diagnostics, data analytics, and firmware lifecycle management in one modular system.

The project is built around an STM32F446RE acting as the central controller and integrates wired and wireless communication, local and distributed sensing, dashboard visualization, historical data logging, and remote firmware update capabilities.

The system is designed from the beginning as a modular platform. New sensors, communication modules, dashboards, control nodes, and services will be attachable later without redesigning the complete architecture.

---

# Project Vision

The objective of Smart IIoT is to build a complete embedded and industrial software stack.

The platform combines:

- Embedded firmware
- Industrial communication
- Linux gateway services
- Dashboard and HMI development
- Time-series storage
- Visualization
- Diagnostics
- Firmware lifecycle management
- Documentation
- CI/CD

---

# System Overview

```text
Building Sensors and Control Nodes
        |
        | I2C / Modbus RTU / Classic CAN
        |
STM32F446RE Main Controller
        |
        | UART
        |
nRF52840 BLE Bridge
        |
        | BLE
        |
Raspberry Pi Linux Gateway
        |
        ├── Qt/QML Dashboard
        ├── 3D Building View
        ├── InfluxDB
        ├── Grafana
        ├── OTA Manager
        └── Diagnostics and Logs