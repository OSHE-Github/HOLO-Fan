
# HOLO-Fan Desktop Application

The desktop application creates a still or moving image for the HOLO-Fan, previews the result, and uploads it to the fan over Bluetooth Low Energy.

## Requirements

- Python 3
- Tkinter
- Bluetooth enabled on the computer
- The `HOLO_Fan_NanoESP32_BLE_API` firmware installed on the Arduino Nano ESP32
- Python packages:

```text
opencv-python
numpy
Pillow
bleak
```

Install the dependencies:

```bash
python3 -m pip install --upgrade opencv-python numpy Pillow bleak
```

Windows users can use `py` instead of `python3`.

## Run the source application

Run it from this directory so `image.txt` is created and found in the same working directory:

```bash
cd app
python3 main.py
```

For Windows:

```powershell
cd app
py main.py
```

You can also run the prebuilt Windows executable in [Releases](../Releases/HOLO_Fan_Desktop_1-4.exe).

## Bluetooth setup

1. Power on the fan and confirm it is advertising as `Holo-Fan`.
2. Enable Bluetooth on the desktop.
3. Open the app and select **Connect to Fan**.
4. Watch the status line until it reports `Connected`.

The app uses this GATT service:

- Service: `9a6b1000-5b3f-4c21-9f31-2d4c5b7a0001`
- Control: `9a6b1001-5b3f-4c21-9f31-2d4c5b7a0001`
- Data: `9a6b1002-5b3f-4c21-9f31-2d4c5b7a0001`
- Status: `9a6b1003-5b3f-4c21-9f31-2d4c5b7a0001`

Do not rename or change these values in the desktop or firmware unless both sides are updated together.

## Use the application

1. Select **Load Image** or **New Drawing**.
2. Select **Convert Image**.
3. Enter the number of vectors and RPM.
4. Select **Convert**.
5. Use **Start Sim** to preview the conversion.
6. Select **Connect to Fan**.
7. Select **Send to Fan**.

The firmware accepts up to 360 vectors and exactly 25 LEDs per vector. The default fan settings are 25 pixels, 8 empty center positions, and 4 blades.

## Output file

Conversion writes `image.txt` in the current working directory. It contains the vector count followed by one comma-separated RGB hex row per vector:

```text
100
#FF0000,#00FF00,#0000FF,...
```

Each row must contain the number of leds in the fan in six-digit hex colors for upload.