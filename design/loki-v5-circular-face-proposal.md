# Loki V5 — Circular-Face Modular Robot Cat Concept

**Status:** Concept proposal only — no physical hardware has been built for this design yet.

The reference image supplied for this project is titled “LOKI V5 — Modular AI Desk Companion.” It presents a compact robotic cat with a circular screen face, angular ears, amber lighting, a two-axis head mount, and a tracked base.

## Face concepts

The proposal shows two expression styles:

- **A. Pixel Face (Retro):** pixel-art eyes and mouth.
- **B. Full Digital Face (Animated):** smoother, more expressive animated features.

The circular display is labelled as a 1.8-inch / 2.1-inch / 2.4-inch TFT option in the concept. The final display size and exact module have not been selected.

## Proposed movement

The head module is shown with two axes:

- Tilt / nod: approximately ±35°.
- Pan / shake: approximately ±160°.

These are proposed motion ranges from the concept illustration, not tested mechanical limits. Actual safe movement will depend on the chosen servos, mounting geometry, wiring, and software limits.

## Proposed electronics and sensors

The illustration proposes an ESP32-S3 as the main controller and labels these possible modules:

- Camera: OV2640 or OV5640.
- Time-of-flight / distance sensor: VL53L0X or VL53L1X.
- Microphone: INMP441 (I²S).
- PIR motion sensor: HC-SR501.
- Environmental sensor: BME280.
- Circular TFT display.

These are candidate parts shown in the concept, not a confirmed bill of materials. Compatibility, power needs, pin availability, and physical fit must be checked before choosing components.

## Proposed body and modularity

The design depicts:

- A removable head using magnetic and pogo-pin connections.
- Modular sensor bays.
- A tracked, skid-steer base.
- Expandability for additional sensors, speakers, and AI modules.

The tracked base and full modular assembly are aspirational features. They are not part of the current working hardware.

## Expression ideas

The concept sheet illustrates these face states:

- Idle
- Happy
- Curious
- Thinking
- Talking
- Surprised
- Alert
- Sleep
- System
- Error

## Design decision status

The circular-screen concept is currently a strong contender, based on Loki's expressed preference. It is not yet a final, locked design.

The next design review should compare the face styles, choose a realistic first prototype, and separate the minimum working build from optional future upgrades.

## Beginner-friendly build principle

Do not attempt to build the entire illustrated robot at once. Prototype in stages:

1. Display and face animation.
2. Stable power and controller wiring.
3. One sensor at a time.
4. Servo movement on a safe test mount.
5. Enclosure and modular connections.
6. Mobility only after the head and electronics are reliable.

Record every part as **proposed**, **selected**, **tested**, or **installed** so the documentation never confuses a concept render with completed hardware.
