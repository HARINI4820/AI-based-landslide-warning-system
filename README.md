# Arduino Landslide Monitoring System

An Arduino-based prototype that monitors soil moisture, rainfall, and ground tilt to identify conditions that may require a landslide watch or warning. Sensor readings are shown on an OLED display, with an LED and buzzer providing local alerts.

> **Important:** This is an educational prototype, not a certified landslide prediction or life-safety system. The threshold values must be calibrated and validated for the intended environment. Do not rely on this project for real-world emergency decisions.

## Features

- Reads soil moisture and rain sensor values.
- Measures pitch and roll using an MPU6050 accelerometer.
- Displays soil, rain, tilt, and status on a 128×64 OLED.
- Provides SAFE, WATCH, and LANDSLIDE WARNING status levels.
- Uses an LED and buzzer for local alerts.
- Prints sensor readings and status to the Serial Monitor.

## Components

- ESP32-compatible board (the sketch uses ESP32 pin numbers and `analogReadResolution(12)`)
- Soil moisture sensor
- Rain sensor module/plate
- MPU6050 accelerometer/gyroscope module
- SSD1306 128×64 I²C OLED display
- Buzzer
- LED
- Jumper wires and breadboard

## Pin Connections

| Component | ESP32 Pin |
|---|---:|
| Soil sensor analog output | GPIO 34 |
| Rain sensor analog output | GPIO 35 |
| Buzzer | GPIO 25 |
| LED | GPIO 26 |
| MPU6050 SDA | GPIO 21 |
| MPU6050 SCL | GPIO 22 |
| OLED SDA | GPIO 18 |
| OLED SCL | GPIO 19 |

The sketch uses `Wire` for the MPU6050 and `Wire1` for the OLED. Confirm that your particular ESP32 board supports the chosen `Wire1` pins and I²C setup.

## Alert Logic

- **SAFE (level 0):** No watch/warning thresholds are met.
- **WATCH (level 1):** Soil moisture is at least 40%, rain is at least 20%, or tilt is at least 5°.
- **WARNING (level 2):** Soil moisture is at least 60% *and* rain is at least 30%, or tilt reaches 10°.
- `TEST_WARNING` can be set to `true` to force the warning display during a display test.

These values are sample thresholds and should be calibrated to your sensors and use case.

## Arduino Libraries

Install these libraries through the Arduino IDE Library Manager:

- Adafruit GFX Library
- Adafruit SSD1306

The `Wire` and `math.h` libraries are included with the Arduino environment.

## Upload Instructions

1. Open `Arduino-Landslide-Monitoring-System.ino` in Arduino IDE.
2. Install the required Adafruit libraries.
3. Select the correct ESP32 board and COM/serial port.
4. Check the sensor wiring and power connections.
5. Upload the sketch.
6. Open Serial Monitor at **115200 baud**.

Keep the board still during startup calibration so the MPU6050 baseline tilt can be captured.

## Repository Structure

```text
Arduino-Landslide-Monitoring-System/
├── Arduino-Landslide-Monitoring-System.ino
└── README.md
```

## Project Purpose

This project demonstrates a basic sensor-based monitoring and alert prototype for academic learning in embedded systems and environmental monitoring.
