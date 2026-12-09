# Solar Power Tracking System

A single-axis solar tracker that turns a solar panel toward the brighter light, helping it receive more direct sunlight through the day.

## Features
- Automatic sun tracking using two LDR sensors
- Smooth movement in 1° steps
- Deadband to reduce jitter
- Returns to face east in the dark

## Components
- Arduino Uno
- Solar panel
- Servo motor
- 2 LDRs and two 10kΩ resistors
- 5V power supply and connecting wires

## Connections
| Component | Connection |
|---|---|
| East LDR | Between 5V and A0, with 10kΩ from A0 to GND |
| West LDR | Between 5V and A1, with 10kΩ from A1 to GND |
| Servo signal | Pin 9 |
| Servo power | External 5V (GND shared with Arduino) |

## Working Principle
The Arduino compares the light on the two LDRs and rotates the servo toward the brighter side. When the difference is small, the panel stays still.

## How to Run
1. Wire the circuit as shown above.
2. Open `solar_tracker.ino` in the Arduino IDE.
3. Select your board and port, then upload.
4. If the panel turns away from the light, set `DIRECTION = -1`.
## Applications
- Solar charging systems
- Solar street lighting
- Agricultural solar systems
- Renewable energy demonstrations

![Alt text](![Alt text](https://github.com/dharunpk-25/solarpanel/blob/f1cf8df87a17855141905b90b8eac437b7b8beb2/WhatsApp%20Image%202026-12-08%20at%206.49.32%20PM.jpeg)





