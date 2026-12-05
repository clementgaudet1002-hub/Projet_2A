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

# Plateforme Audio Numérique Modulaire 2.1 (ESP32)

Ce projet est une carte électronique audio **2.1** conçue autour d'un **ESP32-WROVER-E**, pensée pour offrir une grande **flexibilité** matérielle et logicielle selon les besoins d'intégration et d'usage.

---

## La Flexibilité au Cœur de la Conception

Cette carte n'impose pas une configuration figée, mais propose des blocs modulaires et configurables pour s'adapter facilement à différents usages et environnements :

- **Alimentation Intelligente :** Grâce à la négociation USB-C Power Delivery (`STUSB4500`), le module s'adapte automatiquement à l'alimentation disponible (`5 V` à `20 V`), simplifiant l'intégration avec des chargeurs ou blocs secteurs standards.
- **Adaptation à Tout Haut-Parleur :** La puissance délivrée est ajustable afin de s'adapter à différents types de transducteurs (satellites ou caisson de basses) et de préserver les haut-parleurs selon le contexte d'écoute.
- **Réception Audio Polyvalente :** Le système peut accueillir aussi bien une source filaire (entrée jack) qu'une diffusion sans fil en Bluetooth, laissant le choix de l'usage au quotidien.
- **Traitement Numérique & Interface Utilisateur :** Une fois le signal numérisé, l'architecture permet d'appliquer des réglages souples et évolutifs, accessibles directement depuis l'interface homme-machine (encodeur rotatif, bouton et écran TFT).

---

## Organisation du dépôt

La structure du dépôt sépare le matériel, le logiciel et la documentation afin de retrouver facilement chaque élément du projet :

* **[PCBs KiCad](hardware/)** : fichiers sources KiCad (schéma, routage, empreintes), liste des composants (BOM) et fichiers de fabrication (Gerbers / perçage).
* **[Documentation & Visuels](docs/)** : photos du PCB, rendus visuels, notes techniques et schémas complémentaires.

![Aperçu du PCB](docs/PCB_3D.png)
