# 4-Way Traffic Light Control System

![Simulation](https://img.shields.io/badge/Simulation-Proteus%20%7C%20Tinkercad-blue)
![Timer](https://img.shields.io/badge/Clock-NE555%20Astable%20Timer-orange)
![Logic](https://img.shields.io/badge/ICs-7473%20%26%207408%20(TTL%2FHC)-green)

A hardware-based **4-way intersection traffic light controller** designed purely with discrete digital logic ICs—no microcontroller required. A **555 timer** generates the clock signal, a **7473 Dual JK Flip-Flop** cycles through four sequential states, and **7408 AND gates** decode the yellow transition signals to coordinate 12 LEDs across four opposing road directions.

---

## Overview

As vehicle density increases, coordinated intersection signaling is essential to prevent collisions, minimize congestion, and keep traffic flowing smoothly. This project implements an automated, cyclic 4-step signal sequence for a four-way junction: opposing roads share synchronized states while alternating safely between **Green**, **Green + Yellow** (speed-reduction transition), and **Red**.

---

## Required Components

| Component | Specification / Notes | Qty |
| :--- | :--- | :---: |
| **555 Timer IC** | `NE555` (astable clock pulse generator) | 1 |
| **Dual JK Flip-Flop IC** | `7473` (Proteus / TTL) or `74HC73` (Tinkercad / CMOS) | 1 |
| **Quad 2-Input AND Gate IC** | `7408` (Proteus / TTL) or `74HC08` (Tinkercad / CMOS) | 1 |
| **LEDs** | 4 Red, 4 Yellow, 4 Green (3 per road direction) | 12 |
| **Resistors** | `R3 = 470 Ω`, `R4 = 470 kΩ` (timing); current-limiting resistors for LEDs | As needed |
| **Capacitor (`C4`)** | `1.5 µF` shown in schematic (`1 µF` listed in parts list) | 1 |
| **DC Power Supply** | `9V` shown in project docs *(see Power Note below)* | 1 |
| **Breadboard & Jumper Wires** | For prototyping and interconnection | 1 set |

> **Power Note for Physical Builds:** While the simulation schematic and parts list specify a `9V` DC supply, standard `7473`/`7408` TTL ICs are rated for **5V DC** (`74HC` variants typically up to `6V`). Use a regulated **5V supply** (e.g., via an LM7805 or bench supply) and series resistors on each LED when building on a real breadboard.

---

## Circuit Diagram & Simulation

### Proteus Schematic
![Proteus Circuit Diagram](assets/traffic_light_schematic.png)

### Tinkercad Breadboard Simulation
![Tinkercad Breadboard Simulation](assets/tinkercad_simulation.png)

---

## Working Principle

1. **Clock Generation (`NE555` Astable Mode):**  
   The `NE555` timer generates continuous rectangular clock pulses feeding the JK flip-flop stage. The timing period is controlled by `R3`, `R4`, and `C4`:
   ```text
   T ≈ 0.693 × (R3 + 2 × R4) × C4
   f = 1 / T
