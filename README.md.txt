# STM32 7-Segment Display Project

This project demonstrates how to control a single-digit 7-segment LED display using an STM32 microcontroller (e.g., STM32F103C8T6). It displays digits 0–9 in a loop using GPIO pins and HAL drivers.

## 🔧 Components Used
- STM32F103C8T6 (Blue Pill)
- Common cathode 7-segment display
- Resistors (220Ω)
- STM32CubeIDE or Keil uVision

## ⚙️ How It Works
Each digit is displayed by activating the correct combination of GPIO pins that drive the individual LED segments (A to G). The code cycles through numbers 0–9 every second.

## 📂 Files
- `main.c` – Main application logic
- `README.md` – Project overview

## 🚀 To Run
1. Flash code using ST-Link or USB
2. Connect 7-segment display to GPIOA pins (PA0–PA6)
3. Power the board and observe counting 0–9
