# HOLO-Fan
![Project State](https://img.shields.io/badge/State-Functional_Prototype-yellow)
![Software License](https://img.shields.io/badge/Software-GNU%20GPL%20v3-blue)
![Hardware License](https://img.shields.io/badge/Hardware-CERN--OHL--S%20v2-green)
![Docs License](https://img.shields.io/badge/Docs-CC%20BY--SA%204.0-lightgrey)

This project is about designing and building an open-source holographic display fan for outreach events and educational demonstration.

---
## Project Details
The HOLO-Fan project centers on the development of an open-source holographic display utilizing Persistence of Vision (POV) technology. While commercial LED fans are available, they typically function as "closed" proprietary hardware, restricting user modification or the integration of external programming. This project provides a fully transparent, bottom-up design—encompassing both the 2D-printed structural frame and the underlying control code—allowing for universal repair, customization, and expansion.

 <img src="./Documents/Images/HoloFan.gif" width="300" height="500">
 
---
## Current State
- A functional motor and slip ring
- The Blades (LEDs) performs as intended once the update is installed
- Quiet safety Enclosement
- App simulation and Image Conversion
- Simple to disassembly when needed 

---
## Features
- Open-source hardware and firmware
- 3D-printeable frame
- Bluetooth capable
- User friendly app
- Custom PCB Blades
- Handmade slip ring

---
## 📋 Project Structure
The repository is organized as follows:
1. **[Arduino](./Arduino)** - Code for Arduino Nano with the libraries. To connect with the app and display images on the fan. 
   
2. **[Documents](./Documents)** - The Documents that can be used as a guide or checklist.
 
4. **[PCB](./PCB)** - LED blade PCB files including schematics.
 
5. **[Step and Assembly](https://github.com/OSHE-Github/HOLO-Fan/tree/891f65c71fe1a562c8a4a08d65d88c4e0fe343fd/Physical%20Model)** - Physical Model is the 3D Printable and Assembly Model files.
 
6. **[Desktop App](./Releases)** - Releases is a downloadable app for simulation for Holo-fan and uploading the image to the Fan.
 
7. **[App Code](app)** - Python code for the simulation app.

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

  <img src="./Documents/Images/IMG_7155.gif" width="300" height="500">
  
  *PCB Blade Test*

[Image Folder](./Documents/Images)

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
1. Print 3D models found in the Physical Model folder
2. Order at least 4 PCB blades found in PCBs
3. Gather the rest of the component found in the BOM
4. Add Threaded Inserts into the 3D printed models as needed
5. Cut PC/Acrylic front sheilding
6. Secure base electronics (specified in Assembly Guide document)
7. Close base enclosure and verify stand column and motor mount alignment
8. Prepare slip ring shaft and Hall Sensor
9. Assemble PCB fan blades
10. Wire and mount blades to central rotor hub
11. Install central hub cap
12. Connect slip ring to motor, rear cover, and safety enclosure

[In Depth Assembly Guide](https://github.com/OSHE-Github/HOLO-Fan/blob/main/Physical%20Model/Holo-Fan%20Assembly%20Guide.pdf)

---
## 🎮 Instruction for Use
1. Download Release and app downloads
2. Connect computer to the microcontroller via USB-C
3. Upload image through app and send to microcontroller
4. Disconnect USB-C cable from microcontroller and reattach any parts that were disconnected from the physical model to access to the microcontroller
5. Plug in wall port and turn on the rocker switch. LED blades should light up with the intended image, but not move. If they do not appear, the copper tape on the slip ring may need to be replaced.
6. Slowly ramp up the motor controller until fan speed is appropriate for use
7. When finished, ramp down the motor controller before turning on the fan to eliminate risk of overcurrent
8. Unplug from wall and store in a dry, inside environment

---
## 🚧 Next on the Project
1. Bluetooth between app and microcontroller
2. Better power distributing
3. Redesigned Frame
4. Cable Management and Black PCB Blades
5. More human factor testing
   
---
## 👥 Team

**Current team (Fall 2026):** Emma Albert, Jackson Wiles, Auston Deegan, Lindsay Stone, Alycia Greer

---
## 🤝 Acknowledgements
This project is supported by the [Open Source Hardware Enterprise](https://oshe.io/) at Michigan Technological University and Bambu Labs.

<img src="./Documents/Images/OSHE_Logo_300PPI.png" width="150" height="150"> <img src="https://cdn.shopify.com/s/files/1/0224/5205/files/Untitled_2000_x_500_px_8.png?v=1740692894" width="450" height="100">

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
- [Hall sensor](https://arduinomodules.info/ky-024-linear-magnetic-hall-module/)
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
All source code, firmware, scripts, and configuration files anywhere in this repository, including `/Arduino` and `/App`, are licensed under the [GNU General Public License v3.0](LICENSE-SOFTWARE).

### LICENSE-HARDWARE (CERN-OHL-S v2)
All hardware design files and documentation anywhere in this repository, including `/PCB`, `/Physical Model`, and this README, are licensed under the [CERN Open Hardware Licence Version 2 – Strongly Reciprocal](LICENSE-HARDWARE).

### Media (CC BY-SA 4.0)
Photos, renders, and other images, including everything in `/Document`, are licensed under [Creative Commons Attribution-ShareAlike 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Any file not clearly covered above falls under CERN-OHL-S v2.

---
*Developed under the Michigan Technological University Open Source Hardware Enterprise ([oshe.io](https://oshe.io)).*

*ABET Accrediting: [Checklist](https://docs.google.com/document/d/1-QkDuOGpEgWJPd4oKlpTLiKRxF3h3C_vqpivACHvza8/edit?usp=sharing)*


