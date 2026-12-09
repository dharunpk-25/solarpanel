<h1 align="center">☀️ Solar Power Tracking System</h1>

<p align="center">
  <b>An Arduino-based single-axis solar tracker that follows the sun to capture more energy</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white" />
  <img src="https://img.shields.io/badge/Language-C%2B%2B-blue?style=for-the-badge&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/Domain-Renewable%20Energy-green?style=for-the-badge" />
</p>

---

## 📌 Overview
A fixed solar panel does not always face the sun. This project uses two **LDR (Light Dependent Resistor)** sensors to detect where the light is stronger, and a **servo motor** to turn the panel toward it. The panel receives more direct sunlight through the day, which improves energy collection.

## ✨ Features
- 🌞 Automatic sun tracking with two LDR sensors
- 🔄 Smooth movement in 1° steps
- 🎯 Deadband logic to prevent jitter
- 🌙 Returns to face east when it gets dark
- 📟 Live sensor and angle readings in the Serial Monitor

## 🧰 Components Used
| Component | Quantity |
|---|---|
| Arduino Uno | 1 |
| Solar Panel | 1 |
| Servo Motor | 1 |
| LDR Sensor | 2 |
| 10kΩ Resistor | 2 |
| 5V Power Supply | 1 |
| Jumper Wires | As needed |

## 🔌 Circuit Connections
| Component | Connection |
|---|---|
| East LDR | 5V → LDR → A0, with 10kΩ from A0 to GND |
| West LDR | 5V → LDR → A1, with 10kΩ from A1 to GND |
| Servo Signal | Pin 9 |
| Servo Power | External 5V (common GND with Arduino) |

## ⚙️ Working Principle
```
Sunlight → LDR Sensors → Arduino → Servo Motor → Panel Faces Brighter Side
```
1. The two LDRs sit on opposite edges of the panel.
2. The Arduino compares their readings.
3. If one side is brighter, the servo turns the panel toward it.
4. When both sides are equal, the panel stays still.

## 🚀 How to Run
1. Build the circuit as shown above.
2. Open `solar_tracker/solar_tracker.ino` in the Arduino IDE.
3. Select your board and COM port.
4. Click **Upload**.
5. Open the Serial Monitor at **9600 baud** to see live readings.

> 💡 If the panel turns away from the light, change `DIRECTION` to `-1` in the code.

## 🌍 Applications
- 🔋 Solar charging systems
- 💡 Solar street lighting
- 🌾 Agricultural solar systems
- 🏠 Small solar power systems
- 🎓 Renewable energy demonstrations

## 🔮 Future Improvements
- Dual-axis tracking (east-west and north-south)
- Battery voltage monitoring
- Wireless data logging

## 👨‍💻 Author
**DHARUN P K **
---
ECE Student | Electronics & Communication Engineering 
---
![Alt text description](https://github.com/dharunpk-25/solarpanel/blob/a5ca0ae2216a62bf261149ab69fe69733eb9633d/WhatsApp%20Image%202026-12-08%20at%206.49.32%20PM.jpeg)


<p align="center">⭐ If you like this project, give it a star! ⭐</p>
