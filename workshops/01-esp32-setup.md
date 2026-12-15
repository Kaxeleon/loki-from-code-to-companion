# Workshop 01 — ESP32 Setup

## Goal

Set up the ESP32 development environment and confirm that the board can be programmed.

## Environment

- Computer: Windows PC
- IDE: Arduino IDE
- Board: ESP32 development board
- Serial port observed during setup: COM3

## What happened

The ESP32 board support package initially failed to download. The reported error was a network read timeout while downloading from the package host.

The setup was retried, and the board was eventually detected and programmed successfully.

## Outcome

The ESP32 setup worked. This established the starting point for connecting Loki's display and other hardware.

## Lessons

- A failed board-package download can be a connection problem rather than a fault in the ESP32.
- Confirm the selected board and serial port before uploading.
- Keep the first test simple so that software setup can be checked independently of extra hardware.
