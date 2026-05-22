# Smart IIoT

Smart IIoT is a modular embedded and Linux-based platform for building monitoring, device control, diagnostics, data logging, visualization, and firmware update.

The system uses an STM32F446RE as the main controller, external wired communication through Modbus RTU and CAN, an nRF52840 BLE, and a Raspberry Pi Linux as a gateway with Qt/QML, InfluxDB, and Grafana.

## Project Scope

- STM32F446RE main controller
- CMSIS and FreeRTOS firmware
- Sensor and control node integration
- Modbus RTU expansion bus
- CAN internal device network
- nRF52840 BLE bridge
- Raspberry Pi Linux as gateway
- Qt/QML touchscreen dashboard
- 3D building view for sensor location and alarms
- InfluxDB time series storage
- Grafana plots
- Firmware update over air

## Repository Layout

```text
smart_iiot/
├── docs/
├── firmware/
├── gateway/
├── grafana/
├── hmi/
├── scripts/
├── tests/
└── tools/