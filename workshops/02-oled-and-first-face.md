# Workshop 02 — OLED and Loki's First Face

## Goal

Connect a small OLED display to the ESP32 and make Loki visible on the screen.

## Hardware

- ESP32 development board
- 0.96-inch 128×64 SSD1306 I²C OLED module
- Jumper wires

## Wiring that worked

| OLED pin | ESP32 connection |
|---|---|
| GND | GND |
| VCC / VDD | 3V3 |
| SCL / SCK | GPIO 22 |
| SDA | GPIO 21 |

The display was tested at I²C address `0x3C`.

## Software

The sketch used `Wire.h`, `Adafruit_GFX.h`, and `Adafruit_SSD1306.h`.

The display was initialized as 128×64 pixels. The first test displayed “LOKI” and “System Online!”. A later experiment drew a simple eye and added blinking animation.

## Troubleshooting

The OLED initially stayed black during one wiring attempt. The ESP32 still showed power, but the display did not initialize as expected. Several breadboard and jumper-wire arrangements were explored.

Returning to the previously working direct female-to-female connections restored the display. This confirmed that the ESP32, OLED module, I²C address, libraries, and test sketch could work together.

## Lessons learned

- A known-working direct connection is useful as a baseline when breadboard wiring becomes confusing.
- On a standard solderless breadboard, the five holes in each numbered half-row are connected; the center trench separates the two sides.
- The OLED was powered from 3V3 and GND in this working setup.
- Change one thing at a time and test before adding more components.

## Next step

Run an I²C scanner to independently detect the display and record the result before adding more devices.
