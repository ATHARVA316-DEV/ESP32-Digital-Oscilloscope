# Hardware Project Images Description

This folder contains images and documentation detailing the physical hardware setup for the ESP32 Oscilloscope project. 

## Image Descriptions

Based on the provided photos, here is a breakdown of the hardware components and their layout:

### 1. Perfboard Bottom (Soldered Traces)
This image shows the underside of a custom perfboard. It displays the solder bridges and traces connecting the various pins. The layout includes common ground/VCC rails and specific signal routing to accommodate the microcontroller, buttons, and display headers.

### 2. Perfboard Top (Component Side)
This image shows the top side of the custom perfboard containing:
*   **4 Push Buttons:** Wired with red, blue, green, and yellow jumper wires, likely used for navigating the oscilloscope's on-screen menu.
*   **Resistors:** Four resistors (likely 10k pull-up or pull-down resistors) connected to the buttons to ensure stable logic levels.
*   **Female Headers:** Two long rows of black female headers, designed to socket the ESP32 development board, and possibly headers to connect the TFT display directly to the board.

### 3. Breadboard Prototype Setup
This image shows the project fully wired and running on a breadboard setup:
*   **TFT Display:** A red PCB TFT display is actively showing the oscilloscope interface (displaying menu items like "AUTOSCALE", voltage divisions, and offset).
*   **Joystick Module:** An analog joystick is connected to the breadboard, which is often used in these projects to easily pan through the waveform or navigate the menus.
*   **Microcontroller:** The ESP32 is wired to the display and controls using an array of jumper wires.

### 4. TFT Screen Captures (Collage)
This image is a collage of four different oscilloscope readings displayed on the TFT screen. They show the oscilloscope capturing an analog signal (appearing like a stepped voltage or a capacitor charge/discharge curve), demonstrating the device successfully acquiring, scaling, and plotting real-time data.

### 5. TFT Display (Back Side)
This image shows the rear PCB of the display module. It is a 2.4-inch SPI TFT display with a resolution of 240x320. Key features visible include:
*   **SPI Display Pins:** Standard SPI pins (SDI/MOSI, SDO/MISO, SCK, CS, DC, RESET) used to communicate with and draw on the screen.
*   **Touch Controller:** Pins labeled with `T_` (T_IRQ, T_DO, T_DIN, T_CS, T_CLK) and an onboard touch controller IC, indicating the screen supports touch input.
*   **SD Card Slot:** A built-in micro SD card reader.

### 6. ESP32 Development Board
This image shows the core microcontroller for the project, a standard ESP32 development board. Key components visible:
*   **ESP-WROOM-32 Module:** The Wi-Fi/Bluetooth SoC (the silver shielded box) that acts as the brains of the oscilloscope.
*   **USB-to-Serial Chip:** The SILABS CP2102 chip, which handles the USB communication so you can program it via your computer.
*   **Buttons & USB:** The standard physical `BOOT` and `EN` (Reset) buttons, alongside a micro-USB connector for power and flashing code.
*   **GPIO Pins:** The pins along the edges are clearly labeled (e.g., G34, G35, 3V3, GND) which you will use to connect the display, buttons, and the analog signal input.
