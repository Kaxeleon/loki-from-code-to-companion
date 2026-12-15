# Workshop Timeline

This timeline is a living index. Dates and details are included where they have been established in the project notes.

## Workshop 01 — ESP32 getting started

- Set up the Arduino IDE and ESP32 development environment.
- Worked through ESP32 board installation and connection issues.
- Confirmed the board appeared on COM3 on the Windows setup.
- Successfully reached the point where the ESP32 could be programmed.

## Workshop 02 — OLED and Loki's first face

- Connected a 128×64 SSD1306 I²C OLED display.
- Used the Adafruit GFX and Adafruit SSD1306 libraries.
- Confirmed the display at I²C address `0x3C`.
- Displayed “LOKI” and “System Online!” and experimented with a simple animated eye.
- Investigated a black screen and wiring problems, then restored the known-working direct connection.

## Next experiments

- Run an I²C scanner and record the detected devices.
- Rebuild the wiring neatly on a breadboard and verify each connection.
- Explore sensors and safe servo control.
- Keep a record of each new test before combining components.
