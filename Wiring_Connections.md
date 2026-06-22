# ESP32 Oscilloscope Wiring Connections

This document details the hardware connections between the ESP32 microcontroller, the ILI9341 TFT Display, and the 4-button keypad. 

*(Note: You can add your circuit schematic and breadboard images to this document later by placing the image files in this folder and adding `![Description](image_name.png)` here.)*

---

## 1. TFT Display (ILI9341, No Touch)

The display uses the SPI bus to communicate with the ESP32. Make sure your `User_Setup.h` in the TFT_eSPI library matches these pins.

| ESP32 Pin | TFT Display Pin | Description |
| :--- | :--- | :--- |
| **3V3** | **VCC** | Power Supply (3.3V) |
| **GND** | **GND** | Ground |
| **GPIO 23** | **MOSI (SDI)** | SPI Master Out Slave In |
| **GPIO 19** | **MISO (SDO)** | SPI Master In Slave Out |
| **GPIO 18** | **SCK** | SPI Clock |
| **GPIO 15** | **CS** | Chip Select |
| **GPIO 2** | **DC** | Data / Command |
| **GPIO 4** | **RESET** | Display Reset |
| **GPIO 27** | **LED** | Backlight (Can also connect directly to 3V3 if PWM dimming is not needed) |

> [!NOTE]
> Since this project does not use the touch interface, the pins labeled `T_IRQ`, `T_DO`, `T_DIN`, `T_CS`, and `T_CLK` on the display can be left completely disconnected.

---

## 2. Keypad (4 Buttons, Active-Low)

The interface uses four push buttons wired in an **active-low** configuration. This means the buttons connect to Ground when pressed, and use a pull-up resistor to stay at 3.3V when unpressed.

**General Button Wiring:**
*   **Leg 1 of all 4 switches:** Connected directly to **GND**.
*   **Leg 2 of each switch:** Connected to its respective **ESP32 GPIO Pin** (see table below).
*   **Pull-up Resistors:** Connect a 10kΩ resistor from Leg 2 of each switch to **3V3**.

| ESP32 Pin | Button Function | Notes |
| :--- | :--- | :--- |
| **GPIO 32** | **S1 (OK)** | Select / Confirm |
| **GPIO 14** | **S2 (PLUS)** | Up / Increase *(Moved from original GPIO 15 to avoid conflict with LCD CS)* |
| **GPIO 35** | **S3 (MINUS)** | Down / Decrease |
| **GPIO 34** | **S4 (BACK)** | Return / Cancel |

> [!WARNING]  
> GPIO 34 and GPIO 35 are input-only pins on the ESP32 and **do not** have internal pull-up resistors. You **must** use external 10kΩ pull-up resistors for S3 and S4 to work correctly.

---

## 3. Analog Signal Input

*(To be added based on your specific ADC front-end circuit / Voltage Divider)*

| ESP32 Pin | Function |
| :--- | :--- |
| **GPIO 36 / VP** *(Example)* | ADC Input |
