# HEXAPOD Arduino/ESP32 Project

## Overview
This repository contains multiple Arduino/ESP32 sketches for a hexapod spider robot, including calibration, gait tests, and a BLE-controlled ESP32 controller.

## Main Sketch (Recommended)
`hexapod_esp32/hexapod_esp32.ino` is the primary controller:
- ESP32 + BLE UART control
- Two PCA9685 servo drivers (I2C `0x40` and `0x41`)
- 18 servos (6 legs x 3 joints)

## Requirements
- Arduino IDE 2.x or Arduino CLI (see `arduino_setup_instructions.md`)
- ESP32 board package installed in Arduino IDE
- Adafruit PWM Servo Driver library
- 2x PCA9685 servo driver boards (I2C `0x40`, `0x41`)
- Adequate external power supply for servos

## Run / Upload
1. Open `hexapod_esp32/hexapod_esp32.ino` in Arduino IDE.
2. Select your ESP32 board in Tools → Board.
3. Select the correct serial port in Tools → Port.
4. Click Upload.
5. (Optional) Open Serial Monitor at `115200` baud.
6. Connect to the BLE device named `HEXAPOD` (Nordic UART Service).

## Controls
- `w` forward
- `x` backward
- `a` turn left
- `d` turn right
- `s` stop and center
- `c` center
- `+` faster (lower step delay)
- `-` slower (higher step delay)
- `1` dance
- `2` wave walk
- `3` body sway

## Notes
- The sketch uses default ESP32 I2C pins via `Wire.begin()`. If your board uses different pins, update the call to `Wire.begin(SDA, SCL)`.
- If your PCA9685 boards use different I2C addresses, update the constructor addresses in `hexapod_esp32/hexapod_esp32.ino`.

## Other Sketches
Other folders contain calibration and test sketches such as `spider_test.ino`, `hexapod_walk/hexapod_walk.ino`, `hexapod_sweep/hexapod_sweep.ino`, and `i2c_scan/i2c_scan.ino`.
