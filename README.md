# ESP32-C3 IoT Development Board

A custom-designed IoT development board built around the **ESP32-C3-02**, featuring USB-C connectivity, Li-ion battery charging, environmental sensing, audio input, and removable storage. Designed in KiCad.

![PCB front view](Front.png)

## Project overview

This project is the complete design of a compact custom PCB for IoT applications. It integrates wireless connectivity, power management, sensors, and data storage on a single hardware platform.

## Key features

- **Microcontroller:** ESP32-C3-02 with Wi-Fi and Bluetooth Low Energy (BLE)
- **Power management:** TP4056-based single-cell Li-ion battery charging
- **USB-C:** USB connectivity and power input
- **Environmental sensing:** BME280 temperature, humidity, and atmospheric pressure sensor
- **Audio input:** onboard microphone for sound acquisition
- **Data storage:** microSD card interface and additional flash memory
- **Display interface:** I2C interface for an optional OLED display
- **Status indicators:** LEDs for power and charging status
- **Expansion:** interfaces for additional sensors and peripherals

## Hardware design

The repository contains the full KiCad design:

- Schematic files (`.kicad_sch`) for the ESP32-C3 module, sensors, and user interface
- PCB layout (`.kicad_pcb`) with component placement and routing
- 3D visualizations of the assembled board
- Gerber files and drill files for manufacturing
- Bill of materials (BOM) for component procurement

![PCB top view](TopDFM.png)

## Tools

- KiCad — schematic capture, PCB layout, routing, and 3D visualization

## Potential applications

- IoT environmental monitoring
- Portable data logging
- Wireless sensor nodes
- Embedded systems prototyping

## Project status

PCB design and 3D visualization completed. Manufacturing, assembly, and functional validation are the next steps and will be documented here as they are completed.

## Author

**Pascal Malle** — Electrical, Electronics and Telecommunications Engineering

Contact: mallepascal36@gmail.com
