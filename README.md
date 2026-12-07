# U23MTE1018-Artificial-Intelligence-MCT-423-ASSIGNMENT-2
# Multi-Switch Truth Table Control and Serial UART Communication Using Arduino (Proteus Simulation)

## Introduction

This project is a coursework assignment for Artificial Intelligence demonstrating digital input and output control and serial communication on the Arduino Uno using Proteus 8 Professional. Pressing a push button (Move, Left, Right or Stop) lights a matching pattern of LEDs according to a truth table. Part A does this on a single Arduino. Part B splits it across two Arduinos, where a transmitter sends a one-character command over UART and a receiver lights the LEDs.

## Components Used

- Arduino Uno (1 for Part A, 2 for Part B)
- 4x Pushbuttons
- 4x LEDs
- 4x 110 Ω Resistors

## Truth Table

| Command | Button | Pin 2 | Pin 3 | Pin 4 | Pin 5 |
| --- | --- | --- | --- | --- | --- |
| Move | M (pin 6) | 1 | 1 | 1 | 1 |
| Left | L (pin 7) | 0 | 1 | 0 | 1 |
| Right | R (pin 8) | 1 | 0 | 1 | 0 |
| Stop | S (pin 9) or none | 0 | 0 | 0 | 0 |

## Circuit Connections

**Part A (single Arduino)**

- Pushbuttons: Connected between Digital Pins 6, 7, 8, 9 and GND
- LEDs: Anodes connected to Digital Pins 2, 3, 4, 5 through 110 Ω resistors, cathodes to GND

**Part B (two Arduinos)**

- Transmitter: Pushbuttons on Digital Pins 6 to 9 and GND (configured with INPUT_PULLUP)
- Receiver: LEDs on Digital Pins 2 to 5 through 110 Ω resistors
- Serial link: Transmitter TX (Pin 1) to Receiver RX (Pin 0), with a common GND, at 9600 baud

## Files Included

- `part_a_single_arduino/part_a_single_arduino.ino` – Part A source code
- `part_b_uart/transmitter/transmitter.ino` – Part B transmitter code
- `part_b_uart/receiver/receiver.ino` – Part B receiver code
- `part_a_circuit.pdsprj` and `part_b_circuit.pdsprj` – Proteus circuit files
- `report/` – Full report
- `screenshots/` – Schematic and simulation pictures
