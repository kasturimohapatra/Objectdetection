# ESP32-CAM Robot Controller

ESP32-CAM based robot with **live video streaming** via WebSockets and **motor/servo control** via UDP commands.

## Features
- 📷 Camera streaming on WebSocket port **86**
- 🎮 UDP commands for movement, camera tilt, and LED
- ⚙️ DC motor + servo control using PWM
- 🛰️ Wi-Fi STA mode with optional static IP

## Hardware
- ESP32-CAM
- L298N / L293D motor driver
- 2× DC motors
- 1× Servo motor (camera tilt)
- Built-in LED (Pin 4)

## Pins
| Component      | Pin |
|----------------|-----|
| LED            | 4   |
| Servo (Pitch)  | 12  |
| Left Back      | 13  |
| Left Forward   | 15  |
| Right Back     | 14  |
| Right Forward  | 2   |

## UDP Commands
`forward`, `backward`, `left`, `right`, `stop`,  
`camup`, `camdown`, `camstill`,  
`ledon`, `ledoff`,  
`lefttrack`, `righttrack`, `fwtrack`,  
`whoami` → responds `ESP32-CAM`

## Usage
1. Set Wi-Fi SSID & password in code.
2. Upload to ESP32-CAM via Arduino IDE.
3. Connect WebSocket client to `ws://<ESP32-IP>:86` for video.
4. Send UDP commands to `<ESP32-IP>:6868` for control.
