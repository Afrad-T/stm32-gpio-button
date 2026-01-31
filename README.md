# STM32 GPIO Button Control – Nucleo-F401RE

This project demonstrates GPIO input and output on an STM32 Nucleo-F401RE using STM32CubeIDE and the HAL library.

A user button (PC13) is read using GPIO polling, and an external LED connected to PA5 is turned on while the button is pressed. The project highlights active-low inputs, board pin vs MCU pin mapping, and basic embedded firmware structure.

## Hardware
- STM32 Nucleo-F401RE
- External LED + 220Ω resistor
- Breadboard and jumper wires

## GPIO Mapping
- PC13 → User Button (input, active-low)
- PA5 (Arduino D13) → LED (output)
- GND → LED cathode

## What this demonstrates
- GPIO input and output configuration
- Reading digital inputs using HAL
- Active-low button logic
- Hardware–software integration
- Version control with Git and GitHub
