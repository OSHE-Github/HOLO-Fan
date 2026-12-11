# HOLO-Fan
![Project State](https://img.shields.io/badge/State-Functional_Prototype-yellow)
![Software License](https://img.shields.io/badge/Software-GNU%20GPL%20v3-blue)
![Hardware License](https://img.shields.io/badge/Hardware-CERN--OHL--S%20v2-green)

This project is about designing and building an open-source holographic display fan for outreach events and educational demonstration.

---
## Project Details
The HOLO-Fan project centers on the development of an open-source holographic display utilizing Persistence of Vision (POV) technology. While commercial LED fans are available, they typically function as "closed" proprietary hardware, restricting user modification or the integration of external programming. This project provides a fully transparent, bottom-up design—encompassing both the 2D-printed structural frame and the underlying control code—allowing for universal repair, customization, and expansion.


![logo](./Documents/OSHE_Logo_300PPI.png)  
<div align="center">

![HoloFan image]()
  
</div>

---
## Current State
- A functional motor and slip ring
- The Blades (LEDs) performs as intended once the update is installed
- Quiet safety Enclosement
- App simulation and Image Conversion
- Simple to disassembly when needed 

---
## Features
- Open-source hardware and frimware
- 3D-printeable frame
- Bluetooth capable
- User friendly app
- Custom PCB Blades
- Handmade slip ring

---
## 📋 Project Structure
The repository is organized as follows:
1. **Arduino** - Code for Arduino Nano with the libraries. To connect with the the app and display images on the fan. 

   Link: [Arduino](Arduino)
   
2. **Documents** - The Documents that can be used as a guide or checklist.
 
   Link: [Documents](Documents)
 
4. **PCB** - Led Blade PCB files including schenmatic.
 
   Link: [PCB](PCB)
 
5. **Step and Assembly** - 3D Printable and Assembly Model Files

    Link: [Physical Model](https://github.com/OSHE-Github/HOLO-Fan/tree/cce1135705a92cb83c90cb20e73367e4d95289e1/Physical%20Model)
 
6. **Desktop App** - Download app for simulation for Holo-fan and uploading the image to the Fan.
 
   Link: [Release](Releases)
 
7. **App Code** - Python code for the simulation app.

   Link: [app](app)

---
## 📂 Documentation 

### 💸 Bill of Materials

[BOM](https://github.com/OSHE-Github/HOLO-Fan/blob/main/Documents/HOLOFan%20Bill%20of%20Materials.xlsx) includes the  ESP32 nano board, motor, resistors, capacitor, PCBs, etc.

### 📖 Fan Schematic

[Full Schematic](https://github.com/OSHE-Github/HOLO-Fan/blob/68455e73d8496c27530d7600daafecdeadc5bc31/Documents/HOLOFanFullSchematic.pdf) includes the overview of the Holo-Fan power distribute in a pdf format.

[Blade Schematic](https://github.com/OSHE-Github/HOLO-Fan/blob/68455e73d8496c27530d7600daafecdeadc5bc31/PCB/HOLOFan%20Schematic.pdf) includes a pdf version of the PCB blades layout. 

### ✔️ Checklist

[ENT4950/60 Checklist](https://docs.google.com/document/d/12a1ihb3GrcUq2LZRfvnC2uv3_n-0K84G/edit?usp=sharing&ouid=102576282341984296101&rtpof=true&sd=true)

### 📷 Images
[]()

---
## 🛠️ Tools Used
### 💻 Software
- Arduino IDE 
- KiCad
- GitHub Desktop
- OnShape (frame design)

### 🧰 Hardware
- 3D printer
- Soldering iron
- Multimeter
- Power supply
- Tweezers
- Hot air station

---
## ⚙️ Assembly Overview
1. 
[Assembly Guide]()

---
## 🚧 Next on the Project
1. Bluetooth between app and microcontroller
2. Better power distributing
3. Redesigned Frame
4. Cable Management and Black PCB Blades
5. More human factor testing

---
## 📜 Semester End Report
For the Enterprise Program at Michigan Tech there is a end of semester and project report for the project to summarize the progress of the project.
[Report - Fall 2026]()

---
## 👥 Team

**Current team (Fall 2026):** Emma Albert, Jackson Wiles, Auston Deegan, Lindsay Stone, Alycia Greer

---
## 🤝 Acknowledgements
This project is supported by the [Open Source Hardware Enterprise](https://oshe.io/) at Michigan Technological University and Bambu Labs.

---
## Helpful Links (including Libraries)
- [pov-library](https://github.com/shurik179/pov-library)
- [Arduino - Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel)
- [Arduino - BLE](https://docs.arduino.cc/libraries/arduinoble/)
- [Arduino - SpiNINA](https://github.com/arduino-libraries/Arduino_SpiNINA)
- [Bluetooth Scanner](https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-Desktop)
- [Python - Math](https://docs.python.org/3/library/math.html)
- [Python - Time](https://docs.python.org/3/library/time.html#module-time)
- [Python - Numpy](https://numpy.org/doc/stable/user/absolute_beginners.html)
- [Python - Tkinter](https://docs.python.org/3/library/tkinter.html)
- [Python - Python Imaging Library](https://pillow.readthedocs.io/en/stable/handbook/tutorial.html)
- [Python - OS](https://docs.python.org/3/library/os.html)
- [Python - Sys](https://docs.python.org/3/library/sys.html#module-sys)
- [Python - Cv2](https://pypi.org/project/opencv-python/#user-content-documentation-for-opencv-python)
- [Python - Asyncio](https://docs.python.org/3/library/asyncio.html#module-asyncio)
- [Python - Concurrent](https://docs.python.org/3/library/concurrency.html)
- [Python - Pathlib](https://docs.python.org/3/library/pathlib.html#module-pathlib)
- [Python - Queue](https://docs.python.org/3/library/queue.html#module-queue)
- [Python - Re](https://docs.python.org/3/library/re.html#module-re)
- [Python - Threading](https://docs.python.org/3/library/threading.html)
- [Python - bleak](https://bleak.readthedocs.io/en/latest/usage.html)
---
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
