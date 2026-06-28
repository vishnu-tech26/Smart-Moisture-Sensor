# 🌱 Smart Soil Moisture Monitoring and Irrigation System

## 📌 Project Overview
This project is a Smart Soil Moisture Monitoring and Irrigation System developed using the LPC1768 ARM Cortex-M3 microcontroller. It continuously monitors soil moisture levels, displays the moisture status on a 16x2 LCD, provides LED and buzzer alerts, and supports manual irrigation using a 4x4 keypad. The system is designed to improve water management in agriculture.

## 🚀 Features
- Real-time soil moisture monitoring
- LCD display of moisture status
- LED indication for soil condition
- Buzzer alert for dry soil
- Manual watering using keypad
- UART communication for monitoring
- Automatic moisture status detection

## 🛠 Hardware Used
- LPC1768 ARM Cortex-M3
- Soil Moisture Sensor
- 16x2 LCD
- 4x4 Matrix Keypad
- LEDs
- Buzzer
- Relay / Water Pump
- Power Supply

## 💻 Software Used
- Embedded C
- Keil uVision
- Flash Magic

## 📂 Project Structure
```
src/
docs/
images/
README.md
```

## ▶️ How It Works
1. Reads soil moisture using the sensor.
2. Converts analog value using the LPC1768 ADC.
3. Displays moisture level on the LCD.
4. Activates LEDs and buzzer when soil becomes dry.
5. Allows manual watering through the keypad.
6. Sends status through UART.

## 📸 Output
Upload:
- Block Diagram
- Circuit Diagram
- Hardware Photos
- LCD Output Screenshots

## 📖 Author
**Vishnu**
