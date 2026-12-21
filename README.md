# LED Chaser PCB
<img width="592" height="720" alt="PCB 3D view" src="https://github.com/user-attachments/assets/a5804be5-c563-41d0-9669-f68da44f47f4" />

A simple LED chaser circuit designed and developed using KiCad. The PCB uses a NE555 timer and a CD4017 decade counter to create a sequential lighting effect across 10 LEDs.

## Project Overview
This project explores basic analog and digital electronics by combining a timer circuit with a decade counter. The NE555 generates continuous clock pulses, which are sent to the CD4017. The CD4017 activates its outputs sequentially, making the LEDs light up one after another.
The circuit also includes a potentiometer that allows the LED chasing speed to be adjusted.

## Features
- 10 LEDs arranged in a sequential lighting pattern.
- NE555 timer generates clock pulses.
- CD4017 decade counter controls the LED sequence.
- Adjustable chasing speed using a potentiometer.
- Custom PCB designed in KiCad.
- No microcontroller or programming required.

## Components Used
| Reference | Component | Quantity |
|---|---|---:|
| U1 | NE555P Timer IC | 1 |
| U2 | CD4017 Decade Counter | 1 |
| D1–D10 | 3mm LEDs | 10 |
| C1 | Capacitor | 1 |
| C2 | Polarized Capacitor | 1 |
| R1 | 470Ω Resistor | 1 |
| R2 | Resistor | 1 |
| RV1 | Potentiometer | 1 |
| J1 | 2-pin Connector | 1 |

## How It Works
1. The NE555 timer operates as an oscillator and continuously generates clock pulses.
2. These pulses are sent to the CD4017 decade counter.
3. The CD4017 activates its output pins one at a time.
4. Each output controls an LED, creating a chasing light effect.
5. The potentiometer changes the timer frequency, allowing the chasing speed to be adjusted.

## Estimated Project Cost
The following is an approximate component cost breakdown in Canadian dollars (CAD).

| Component | Estimated Cost |
|---|---:|
| NE555P Timer IC | $0.60 |
| CD4017 Counter IC | $0.80 |
| 10 × 3mm LEDs | $1.50 |
| Capacitors | $0.50 |
| Resistors | $0.20 |
| Potentiometer | $0.80 |
| 2-pin Connector | $0.30 |
| PCB Manufacturing | $3.00 |
| **Estimated Total** | **$7.70 CAD** |


## Tools Used
- KiCad – Schematic capture and PCB design.
- NE555 Timer – Clock pulse generation.
- CD4017 – Sequential LED control.
- PCB manufacturing – Custom circuit board fabrication.

## Project Goal
The goal was to create a functional LED chaser circuit while learning more about timer ICs, decade counters, circuit design, and PCB development.
This project demonstrates how simple integrated circuits can create interactive lighting effects without requiring a microcontroller.

## Future Improvements
- Add more lighting patterns.
- Improve the PCB layout and component placement.
- Add a power switch.
- Experiment with different LED colours.
- Explore more advanced timing and sequencing circuits.

---

**Designed and developed by Sid.**
