# zenith-pcb

> Repository for all KiCad projects related to the **Zenith** rocket.  
> This includes all avionics, propulsion, ground station, and auxiliary PCBs used throughout the project.

---

## Table of Contents
- [About](#about)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation / Build](#installation--build)
- [Usage](#usage)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)

---

## About

This repository centralizes all **electronic hardware designs** created in **KiCad** for the Zenith rocket program.  
Each subsystem has its own folder containing schematics, layouts and documentation.

The purpose of this repository is to:
- Keep all PCB design files version-controlled and traceable  
- Facilitate collaboration between electrical, software and systems engineers  
- Ensure consistent documentation and design review practices across all boards

---

## Project Structure
project-root/  
│  
├── avionics/           # Flight computer, telemetry, sensors  
├── propulsion/         # Engine control, valves, igniter, safety interlocks  
├── power/              # Power distribution and regulation systems  
├── ground-station/     # RF communication, interface boards  
├── common/             # Shared footprints, symbols, templates  
├── docs/               # Schematic PDFs, BOMs, wiring diagrams  
└── README.md  

> Each subsystem folder contains its own KiCad project (.kicad_pro, .kicad_sch, .kicad_pcb) and optional `README.md` with design notes.

---

## Requirements

To open, edit, or generate files from this repository, you’ll need:

- **Software:**  
  - KiCad ≥ 8.0  
  - Git ≥ 2.40  
  - (Optional) Python ≥ 3.11 for BOM or automation scripts

- **Libraries / Resources:**  
  - Shared symbol and footprint libraries in `common/`  
  - 3D models (optional) for mechanical integration  

---

## Installation / Build

1. Clone the repository:
   ```bash
   git clone https://github.com/UniversityRocketTeam/zenith-pcb.git
   cd zenith-pcb
