# ATmega16A Fan Speed Controller

## Overview

An embedded fan speed controller developed using the **ATmega16A microcontroller**. The system uses PWM to control fan speed and a tachometer signal to measure the actual rotational speed (RPM).

The measured RPM is displayed on a four-digit seven-segment display, while the fan speed is adjusted through an analog input read by the microcontroller's ADC.

## Features

- PWM-based fan speed control using Timer2.
- Analog speed reference using the 10-bit ADC.
- Fan RPM measurement using Timer1 Input Capture.
- Interrupt-driven four-digit seven-segment display multiplexing.
- Real-time RPM calculation from tachometer pulses.

## Hardware

- Microcontroller: ATmega16A
- Clock frequency: 14.7456 MHz
- Fan control: Timer2 Fast PWM
- Speed measurement: Tachometer feedback
- Display: Four-digit common-cathode seven-segment display
- Analog input: ADC4

## Peripheral Configuration

| Peripheral | Function |
|---|---|
| ADC | Reads analog speed reference |
| Timer2 | Generates PWM signal |
| Timer1 Input Capture | Measures tachometer pulse intervals |
| Timer1 Compare Match | Controls display multiplexing |
| GPIO | Controls seven-segment display |

## Pin Configuration

| Microcontroller pin | Function |
|---|---|
| PA0–PA3 | Seven-segment digit selection |
| PB0–PB7 | Seven-segment segments |
| PA4 / ADC4 | Analog speed reference |
| PD6 / ICP1 | Fan tachometer input |
| PD7 / OC2 | PWM output |

## RPM Calculation

The fan tachometer generates two pulses per revolution.

The time interval between consecutive tachometer pulses is used to calculate rotational speed:

RPM = 60 / (2 × T)

Where T is the measured pulse period in seconds.

## Software

- Programming language: C
- Platform: AVR
- Target: ATmega16A
- Clock: 14.7456 MHz

