# arduino-bluetooth-robotic-car
Bluetooth-controlled robotic car built with Arduino UNO, L298N motor driver, and HC-05 module.
# Arduino Bluetooth Robotic Car 🚗

A wireless Bluetooth-controlled robotic vehicle built using **Arduino UNO**, an **L298N dual H-bridge motor driver**, and an **HC-05 Bluetooth module**. Controlled in real time via a smartphone Bluetooth RC controller app.

![Arduino Bluetooth Robotic Car](car.jpg)

---

## 🛠️ Hardware Components
- **Microcontroller:** Arduino UNO
- **Motor Driver:** L298N Dual H-Bridge Module
- **Wireless Module:** HC-05 Bluetooth Module
- **Actuators:** BO Geared DC Motors with Wheels
- **Chassis & Power:** 2WD/4WD Acrylic Chassis, Li-ion Battery Pack, Jumper Wires

---

## 🔌 Pin Connections

| Component | Pin | Arduino UNO Pin |
| :--- | :--- | :--- |
| **L298N** | IN1 | D8 |
| **L298N** | IN2 | D9 |
| **L298N** | IN3 | D10 |
| **L298N** | IN4 | D11 |
| **HC-05** | TX | RX (D0) |
| **HC-05** | RX | TX (D1) |
| **HC-05** | VCC / GND | 5V / GND |

> **Note:** Disconnect the HC-05 `TX`/`RX` pins while uploading `bluetooth_car.ino` to the Arduino UNO, then reconnect them afterward.

---

## 🎮 Control Commands
- `F` — Move Forward
- `B` — Move Backward
- `L` — Turn Left
- `R` — Turn Right
- `S` — Stop

---

## 📌 Project Note
*This prototype was later dismantled to reuse the Arduino UNO and modules for newer embedded builds.*
