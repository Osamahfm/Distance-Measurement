# Distance Measurement System

![Arduino](https://img.shields.io/badge/Arduino-UNO%20R3-blue) ![License](https://img.shields.io/badge/License-MIT-green)

An Arduino-based ultrasonic distance measurement device that displays real-time distance readings on an LCD screen. This project demonstrates IoT fundamentals and sensor integration with microcontrollers.

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Hardware Requirements](#hardware-requirements)
- [Circuit Diagram & Wiring](#circuit-diagram--wiring)
- [Installation](#installation)
- [Usage](#usage)
- [Code Structure](#code-structure)
- [Results & Output](#results--output)
- [Troubleshooting](#troubleshooting)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)

## Overview

This project creates a portable ultrasonic distance measurement device using Arduino. Instead of manually measuring distances with traditional tools, this device instantly calculates and displays distances on an LCD screen. The system is simple to build and understand, making it ideal for beginners learning about sensors and microcontrollers.

**Key Features:**
- Real-time distance measurement
- LCD display output
- Accurate ultrasonic sensing (2cm - 400cm range)
- Simple and portable design
- Easy to understand working mechanism

## How It Works

The **HC-SR04 Ultrasonic Sensor** is the core component:

1. **Trigger**: Arduino sends a 10µs pulse to the Trig pin
2. **Transmission**: Sensor emits 40kHz ultrasonic sound waves
3. **Reception**: Sound bounces off objects and returns to the Echo pin
4. **Calculation**: Time between transmission and echo determines distance

**Formula:** Distance = (Speed of Sound × Time) / 2

The Arduino calculates this automatically and displays the result on the 16x2 LCD screen in centimeters.

## Hardware Requirements

| Component | Quantity | Purpose |
|-----------|----------|---------|
| Arduino Uno R3 | 1 | Main microcontroller |
| HC-SR04 Ultrasonic Sensor | 1 | Distance measurement |
| 16x2 LCD Display | 1 | Display output |
| Breadboard | 1 | Circuit assembly |
| USB A to B Cable | 1 | Programming & power |
| Jumper Wires (M-M) | 10+ | Connections |
| Jumper Wires (M-F) | 5+ | Sensor connections |
| 10kΩ Potentiometer (optional) | 1 | LCD contrast adjustment |

## Circuit Diagram & Wiring

### HC-SR04 Ultrasonic Sensor Pinout

```
┌─────────────┐
│  HC-SR04    │
├─────────────┤
│ VCC  → +5V  │
│ GND  → GND  │
│ TRIG → D9   │ (Arduino Pin 9)
│ ECHO → D8   │ (Arduino Pin 8)
└─────────────┘
```

### 16x2 LCD Connections

```
LCD Pin → Arduino Pin
RS      → D12
EN      → D11
D4      → D5
D5      → D4
D6      → D3
D7      → D2
VSS     → GND
VCC     → +5V
```

## Installation

### 1. Hardware Setup

1. Connect the HC-SR04 sensor:
   - VCC → Arduino 5V
   - GND → Arduino GND
   - TRIG → Arduino Pin 9
   - ECHO → Arduino Pin 8

2. Connect the 16x2 LCD:
   - Follow the pinout diagram above
   - Adjust contrast using the 10kΩ potentiometer (optional)

3. Upload code to Arduino using USB cable

### 2. Software Requirements

- Arduino IDE (Download from [arduino.cc](https://www.arduino.cc))
- LiquidCrystal Library (Built-in with Arduino IDE)

## Usage

1. **Power On**: Connect Arduino to USB power or battery
2. **Observe**: LCD displays distance measurements in real-time
3. **Place Objects**: Hold objects in front of the sensor
4. **Read Distance**: View measurements updating on screen

**Expected Output:**
```
Distance: XX cm
Distance: YY cm
Distance: ZZ cm
```

## Code Structure

The project uses:
- **Ultrasonic timing calculations** to measure distance
- **LiquidCrystal library** for LCD control
- **Analog/Digital I/O** for sensor interaction

### Key Variables

- `trigPin` = 9 (Sensor trigger)
- `echoPin` = 8 (Sensor echo)
- `duration` = time for sound to return
- `distance` = calculated distance in cm

## Results & Output

- **Accuracy**: ±3% within normal range
- **Range**: 2cm to 400cm
- **Update Rate**: Measurements every ~100ms
- **Display**: Real-time updates on 16x2 LCD

## Troubleshooting

| Problem | Solution |
|---------|----------|
| LCD shows garbage text | Adjust contrast with potentiometer |
| No distance reading | Check sensor wiring (TRIG/ECHO pins) |
| Inaccurate readings | Ensure sensor faces flat surface perpendicularly |
| LCD not lighting up | Check power connections (VCC/GND) |
| Serial errors | Verify USB cable and Arduino port selection |

## Future Enhancements

- Add buzzer alert for proximity detection
- Store measurements in SD card
- Wireless data transmission (Bluetooth/WiFi)
- Mobile app integration
- Temperature compensation for accuracy
- Multiple sensors for 3D mapping

## Contributing

Contributions are welcome! Feel free to:
- Report bugs or issues
- Suggest improvements
- Share your modifications
- Improve documentation

## License

This project is licensed under the MIT License - see the LICENSE file for details.

---

**Author**: Osamahfm  
**Last Updated**: 2026-04-29  
**Status**: Active
