# Wiring Notes

## Verified OLED connection

The following direct wiring was tested successfully with the ESP32 and SSD1306 OLED:

| OLED | ESP32 |
|---|---|
| GND | GND |
| VCC / VDD | 3V3 |
| SCL / SCK | GPIO 22 |
| SDA | GPIO 21 |

- Display resolution: 128×64
- I²C address used by the test: `0x3C`

## Breadboard reminder

On a typical solderless breadboard:

- Each group of five holes on one side of the center trench is connected internally.
- The five-hole group on the other side is separate.
- The center trench separates the two halves.
- Side power rails are separate from the main terminal rows and may be split along their length.

Do not assume every breadboard has identical rail connections. Check the board layout or test continuity.

## Power reminder

The working OLED test used the ESP32 3V3 pin and GND. Do not substitute VIN for 3V3 without checking the exact board and module specifications.

## Safe testing habit

Disconnect USB power before changing wiring. Check VCC and GND carefully before reconnecting power. If a circuit behaves unexpectedly, return to the last known-working arrangement and test one change at a time.
