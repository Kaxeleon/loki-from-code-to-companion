# Troubleshooting Notes

## OLED stays black

**Observed:** The ESP32 powered on, but the OLED remained blank during a breadboard wiring attempt.

**What helped:** Return to the direct wiring arrangement that had previously worked. The display then worked again.

**What this taught us:** When several things change at once, it becomes difficult to identify the cause. A known-working baseline makes troubleshooting much easier.

## ESP32 board package download timeout

**Observed:** Arduino IDE reported a network read timeout while downloading the ESP32 platform package.

**Outcome:** The setup later succeeded.

**What this taught us:** Not every setup failure is caused by incorrect code or damaged hardware. Network access can also interrupt installation.

## General debugging routine

1. Stop and disconnect power before changing wires.
2. Return to the last known-working setup.
3. Check power, ground, pin labels, and connections.
4. Change only one thing.
5. Test again and record the result.
6. Keep the working sketch and wiring notes safe before experimenting further.
