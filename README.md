# ESP32 Digital Oscilloscope

<img width="1176" height="732" alt="image" src="https://github.com/user-attachments/assets/7c5555b4-7b2c-4b1b-9a08-a403c3d9107a" />


A DIY, low-cost, and highly capable digital oscilloscope powered by an ESP32 microcontroller and a 2.4" ILI9341 SPI TFT display. This standalone pocket oscilloscope provides real-time signal visualization with a custom 4-button UI, allowing you to auto-scale waveforms, adjust voltage/time divisions, and apply digital filters on the fly.

## 🌟 Acknowledgements & Inspiration
This project is built upon the shoulders of giants. It is deeply inspired by and takes form from various open-source oscilloscope projects and publicly available data within the DIY electronics community. Huge thanks to the open-source contributors who have made high-speed ESP32 ADC/I2S sampling accessible and the creators of the highly optimized display libraries.

## 📂 Project Documentation
To keep things clean, the documentation is split into specific files:

*   **[How It Works (Working Principles)](HOW_IT_WORKS.md)** - Explanations and diagrams of how the ESP32 captures and renders signals.
*   **[Wiring Connections](Wiring_Connections.md)** - Pinout tables and connection guides for the TFT display and keypad.
*   **[Hardware Images](Hardware_Images/description.md)** - Photos of the perfboard prototype and breadboard setup.

## 🛠️ Features
- **Real-Time Rendering:** High-speed waveform plotting directly to an ILI9341 display using off-screen sprites to prevent flickering.
- **Auto-Scaling:** Automatically adjusts the voltage scale to fit the incoming signal.
- **Custom UI:** A fast, responsive on-screen menu controlled via a 4-button keypad.
- **Digital Filtering:** Apply pixel or data filters to smooth out noisy signals.

## 🚀 Getting Started
1. Clone this repository.
2. Wire up your ESP32 according to the [Wiring_Connections.md](Wiring_Connections.md).
3. Open the folder in VS Code (with the PlatformIO extension) or open `ESP32_Oscilloscope/ESP32_Oscilloscope.ino` in the Arduino IDE.
4. Flash the code to your ESP32.

## 📄 License
This project is licensed under the [Apache License 2.0](LICENSE) - see the included LICENSE file for details.
