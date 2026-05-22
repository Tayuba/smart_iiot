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

```
# Documentation Map

The Documentation for the various module can be found below:

## Setup

- [Workspace Setup](docs/setup/AMT_workspace_setup.md)

## Architecture

- [System Architecture](docs/architecture/AMT_system_architecture.md)

## Hardware

- [Hardware Overview](docs/hardware/AMT_hardware_overview.md)

## Firmware

- [STM32F446RE Main Controller](docs/firmware/AMT_stm32_f446re_main_controller.md)
- [nRF52840 BLE Bridge](docs/firmware/AMT_nrf52840_ble_bridge.md)

## Protocols

- [Modbus RTU](docs/protocols/AMT_modbus_rtu.md)
- [Classic CAN](docs/protocols/AMT_classic_can.md)
- [BLE Protocol](docs/protocols/AMT_ble_protocol.md)

## Gateway

- [Raspberry Pi Gateway](docs/gateway/AMT_raspberry_pi_gateway.md)

## HMI

- [Qt/QML Dashboard](docs/hmi/AMT_qt_qml_dashboard.md)

## Data Logging

- [InfluxDB and Grafana](docs/grafana/AMT_influxdb_grafana.md)

## Firmware Update

- [Firmware Update Over Air](docs/ota/AMT_firmware_update_over_air.md)

## Testing

- [Test Plan](docs/testing/AMT_test_plan.md)

## Troubleshooting

- [Common Issues](docs/troubleshooting/AMT_common_issues.md)