# How It Works: ESP32 Digital Oscilloscope

This document explains the internal workings of the oscilloscope, from signal acquisition to screen rendering.

## 1. Signal Acquisition (ADC & I2S)
The ESP32 has a built-in Analog-to-Digital Converter (ADC), but reading it via a standard loop is often too slow for a fluid oscilloscope. 
To achieve high-speed sampling, this project leverages the ESP32's **I2S (Inter-IC Sound) peripheral** in "ADC mode." This allows the ESP32 to continuously sample the analog pin in the background using Direct Memory Access (DMA), filling up large buffers of data without interrupting the main CPU.

*(Placeholder for ADC/I2S Flow Diagram - Add your diagram image here later)*
`![ADC I2S Diagram](Hardware_Images/diagram_adc.png)`

## 2. Data Processing & Auto-Scaling
Once a buffer of data is captured, the `data_analysis.ino` routines process it:
1.  **Min/Max Detection:** It finds the peak-to-peak voltage limits.
2.  **Frequency Calculation:** It attempts to find zero-crossings to estimate the frequency of the signal.
3.  **Scaling:** Based on the current Voltage Division (e.g., 825mV/div), it mathematically maps the raw 12-bit ADC values (0-4095) into pixel coordinates.

## 3. TFT Rendering
The `screen.ino` file handles the visual output.
To prevent screen flickering, the project uses a technique called **Sprites** (or off-screen buffering). 
*   Instead of drawing the background grid and the new waveform directly to the screen (which causes a visible wiping effect), it draws everything into a chunk of RAM first.
*   Once the entire frame is drawn in memory, it pushes the complete frame to the ILI9341 display in one swift SPI transaction.

*(Placeholder for Rendering Logic Diagram - Add your diagram image here later)*
`![Rendering Diagram](Hardware_Images/diagram_render.png)`

## 4. User Interface
The UI is driven by a 4-button keypad. It allows the user to cycle through menus (Time Division, Voltage Division, Trigger, Filters) and increment/decrement values. The `options_handler.ino` keeps track of the current state and updates the UI overlay accordingly.
