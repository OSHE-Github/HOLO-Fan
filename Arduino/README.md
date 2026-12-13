# Arduino Nano ESP32 code

## 📋 Structure
 - [HOLO_Fan_BLE_Only_Test](HOLO_Fan_BLE_Only_Test): Folder that has Arduino code only for Bluetooth testing.
 - [HOLO_Fan_NanoESP32_BLE_API](HOLO_Fan_NanoESP32_BLE_API): Folder that has Arduino code for the full function fan.
 - [Hall_switch_Sensor](Hall_switch_Sensor): Folder that has Arduino code from the documentation for the magnet sensor.
 - [Libraries](libraries): Folder that hold the library that is use in the code.
   
   | [Adafruit NeoPixel](./libraries/Adafruit_NeoPixel): Controlling LED library.
   
   | [ArduinoBLE](./libraries/ArduinoBLE): Bluetooth library.
   
   | [Arduino SpiNINA](./libraries/Arduino_SpiNINA): Support NeoPixel library.
   
 - [Strandtest](strandtest): Folder that has Arduino code for the only using the LED in the blade, *Also in the [Adafruit NeoPixel](./libraries/Adafruit_NeoPixel) library*. 

---
## 🕸️ Methodology

### 🎮 Microcontroller

The microcontroller that we picked for this project was the [Arduino Nano ESP32](https://docs.arduino.cc/tutorials/nano-esp32/cheat-sheet/). Between the option of [Raspberry Pi Pico](https://www.digikey.com/en/products/detail/raspberry-pi/SC0917/16608257) and [ESP32-C6](https://www.digikey.com/en/products/detail/espressif-systems/ESP32-C6-DEVKITC-1-N8/17728861). We went with the option of the Arduino for the already existing [POV library](https://github.com/shurik179/pov-library) and small size. The microcontroller would connect to a device sending an image to have a display on the led blades. To ensure that the images stays in one position we had a sensor connected to the microcontroller to when to start the image to keep it from circling around while displaying an image. The library that was mainly used for the micro controller was [Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel), [Arduino BLE](https://docs.arduino.cc/libraries/arduinoble/), and [Arduino SpiNINA](https://github.com/arduino-libraries/Arduino_SpiNINA). 

### 🛜 Bluetooth 

To connect the microcontroller without dismantling the fan apart to upload an image to display. We coded it to connect to any device in range as well as when the desktop application wanted to connect to the fan. Using the [Arduino BLE](https://docs.arduino.cc/libraries/arduinoble/) library to configure the Arduino Nano ESP32. Will adding a simple color coordination display on the microcontroller for when it has been connected or scanning.  

### 🧲 Hall effect Sensor

The [KY-024](https://arduinomodules.info/ky-024-linear-magnetic-hall-module/) is a linear hall sensor that measures both the strength and polarity of a magnetic field using a 49E Hall-effect sensor paired with an LM393 comparator. Its analog output gives a voltage proportional to field intensity for position sensing and RPM detection. Connected to the microcontroller to correct the displaying image on the fan and sent the RPM to the Desktop app.

