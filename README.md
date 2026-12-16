# Modular 2.1 Digital Audio Platform (ESP32)

This project is a **2.1** audio circuit board built around an **ESP32-WROVER-E**, designed to offer great hardware and software **flexibility** to meet various integration and usage needs.

---

## Flexibility at the Heart of the Design

This board does not impose a fixed configuration but offers modular, configurable blocks that can easily adapt to different uses and environments:

- **Smart Power Supply:** Thanks to USB-C Power Delivery negotiation (`STUSB4500`), the module automatically adapts to the available power supply (`5 V` to `20 V`), simplifying integration with standard chargers or power adapters.
- **Adaptation to Any Speaker:** The output power is adjustable to accommodate different types of speakers (satellites or subwoofers) and protect the speakers based on the listening environment.
- **Versatile Audio Input:** The system supports both wired sources (jack input) and wireless Bluetooth streaming, giving you flexibility in your daily use.
- **Digital Processing & User Interface:** Once the signal has been digitized, the architecture allows for flexible and scalable adjustments, accessible directly from the human-machine interface (rotary encoder, button, and TFT screen).

---
## Repository Organization

The repository is structured to separate hardware, software, and documentation, making it easy to locate each component of the project:

* **[KiCad PCBs](hardware/)**: KiCad source files (schematic, routing, footprints), bill of materials (BOM), and manufacturing files (Gerber files / drill files).
* **[Documentation & Visuals](docs/)**: photos of the PCB, visual renderings, technical notes, and supplementary schematics.


![Aperçu du PCB](docs/PCB_3D.png)
