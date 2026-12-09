# ATmega16A Embedded Systems Projects

A collection of embedded systems projects developed using the **ATmega16A 8-bit AVR microcontroller**, programmed in C.

This repository contains practical implementations of microcontroller-based systems, focusing on embedded C programming, peripheral configuration, timer operation, interrupts, analog-to-digital conversion, PWM generation, and hardware interfacing.

## Microcontroller

- **MCU:** ATmega16A
- **Architecture:** 8-bit AVR
- **Programming language:** Embedded C
- **Compiler:** AVR-GCC
- **Development environment:** Microchip Studio / AVR toolchain

## Projects

### 1. Fan Speed Controller Using PWM and Tachometer Feedback

A fan speed control system that uses PWM to regulate fan speed and tachometer feedback to measure rotational speed (RPM).

**Implemented features:**
- PWM generation using Timer2 Fast PWM mode.
- Analog speed reference using the ADC.
- RPM measurement using Timer1 Input Capture.
- Timer interrupts for periodic operations.
- Four-digit seven-segment display multiplexing.
- Real-time RPM calculation.

**Peripherals used:** ADC, Timer1, Timer2, GPIO and interrupts.

## Purpose

This repository serves as a technical portfolio documenting practical experience with AVR microcontrollers and embedded systems development.

New projects and improvements will be added as development progresses.
