# HOLO-Fan
This project is about designing and building an open-source holographic display fan for outreach events and educational demonstration.

## Project Details
The HOLO-Fan project is

![logo](./Documents/OSHE_Logo_300PPI.png)

## Current State
- A functional motor and slip ring
- The Baldes (LEDs) performs as intended once the update is installed
- Quiet safety Enclosement
- App simulation and Image Conversion
  
## Project Structure
The repository is organized as follows:
1. **Arduino** - 
 
   Link: [Arduino](Arduino)
 
2. **PCB** -
 
   Link: [PCB](PCB)
 
3. **Release** - Download app for simulation for holofan
 
   Link: [Release](Releases)
 
4. **Step and Assembly** -

    Link: [Physical Model]( https://github.com/OSHE-Github/HOLO-Fan/tree/cce1135705a92cb83c90cb20e73367e4d95289e1/Physical%20Model)
 
6. **App** - 
 
   Link: [app](app)
 
7. **Documents** -
 
   Link: [Documents](Documents)

## Features
- Open-source hardware and frimware
- 3D-printeable frame
- 

## System 
- 

## Bill of Materials
BOM includes the  ESP32 nano board, motor, resistors, capacitor, PCBs, etc.

| | Result |  |
|---|---|
| **Speed** | ~**511 parts per hour** on average over four 23-part runs (best 527); target 500 |

[BOM](https://github.com/OSHE-Github/HOLO-Fan/blob/main/Documents/HOLOFan%20Bill%20of%20Materials.xlsx)

## Tools Used
### Software
- Arduino IDE
- KiCad
- GitHub Desktop
- 

### Hardware
- 3D printer
- Soldering iron
- Multimeter
- Power supply
- Tweezers
- 

## Assembly Overview
1. 
[Assembly Guide]()

## Next on the Project
1. Bluetooth between app and microcontroller
2. Better power distributing
3. Redesigned Frame
4. Cable Management and Black PCB Blades
5. More human factor testing

## Semester End Report
For the Enterprise Program at Michigan Tech there is a end of semester and project report for the project to summarize the progress of the project.
[Report - Fall 2026]()

## Acknowledgements
This project is supported by the Open Source Hardware Enterprise at Michigan Technological University.

## Helpful Links
- [pov-library](https://github.com/shurik179/pov-library)
- [Bluetooth Scanner](https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-Desktop)
- 
  
## References
- [Arduino Nano ESP32 User Manual](https://docs.arduino.cc/tutorials/nano-esp32/cheat-sheet/)
- [Hall sensor](https://sensorkit.joy-it.net/en/sensors/ky-024)
- [Persistence of Vision LED Staff - Auto Desk Instructable](https://www.instructables.com/Persistence-of-Vision-LED-Staff/)
- [POV Display - Raspberry Pi](https://magazine.raspberrypi.com/articles/pov-display)
- [Persistence-of-Vision Display - Northwestern](https://hades.mech.northwestern.edu/index.php/Persistence-of-Vision_Display)
- [Building a Holographic Persistence-of-Vision Display - Circuit Cellar](https://circuitcellar.com/research-design-hub/projects/building-a-holographic-persistence-of-vision-display/)
- [Build a Persistence-of-Vision LED Globe - Makezine]( https://makezine.com/projects/persistence-vision-led-globe/)
- [Github README Doc](https://github.com/banesullivan/README)

---

## ⚖️ License

Every file in this repository is covered by one of the licenses below.

### LICENSE-SOFTWARE (GNU GPL v3)
All source code, firmware, scripts, and configuration files anywhere in this repository, including `/Software` and any code in `/Archive`, are licensed under the [GNU General Public License v3.0](LICENSE-SOFTWARE).

The firmware in `/Software/Legacy-Marlin` is based on [Marlin](https://github.com/MarlinFirmware/Marlin) (© Marlin Firmware contributors, GPL v3). Our modifications to it are also released under GPL v3.

### LICENSE-HARDWARE (CERN-OHL-S v2)
All hardware design files and documentation anywhere in this repository, including `/CAD`, `/BOMs`, hardware in `/Archive`, and this README, are licensed under the [CERN Open Hardware Licence Version 2 – Strongly Reciprocal](LICENSE-HARDWARE).

### Media (CC BY-SA 4.0)
Photos, renders, and other images, including everything in `/Media`, are licensed under [Creative Commons Attribution-ShareAlike 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Any file not clearly covered above falls under CERN-OHL-S v2.

---
*Developed under the Michigan Technological University Open Source Hardware Enterprise ([oshe.io](https://oshe.io)).*

*ABET Accrediting: [Checklist](https://docs.google.com/document/d/1-QkDuOGpEgWJPd4oKlpTLiKRxF3h3C_vqpivACHvza8/edit?usp=sharing)*
