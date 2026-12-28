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

> **Power Note for Physical Builds:** While the simulation schematic and parts list specify a `9V` DC supply, standard `7473`/`7408` TTL ICs are rated for **5V DC** (`74HC` variants typically up to `6V`). Use a regulated **5V supply** (e.g., via an `LM7805` or bench supply) and series resistors on each LED when building on a real breadboard.

---

## Circuit Diagram & Simulation

### Interactive Circuit & Signal Flow Diagram
```mermaid
flowchart LR
    subgraph PWR["Power Supply"]
        V1["V1: 9V DC (5V regulated recommended for TTL)"]
    end

    subgraph CLK["Clock Generator (U4: NE555 Astable)"]
        R3["R3: 470 Ohm"]
        R4["R4: 470 kOhm"]
        C4["C4: 1.5 uF"]
        U4["NE555 Timer<br/>Pin 3: Output (Q)<br/>Pin 4, 8: VCC | Pin 1: GND<br/>Pin 2, 6: TR/TH | Pin 7: DC"]
    end

    subgraph SEQ["2-Bit Ripple Counter (7473 Dual JK Flip-Flop)"]
        U2A["U2:A (7473)<br/>J(14), K(3), R(2) = HIGH<br/>CLK(1) to Q(12): 1Q"]
        U2B["U2:B (7473)<br/>J(7), K(10), R(6) = HIGH<br/>CLK(5) to Q(9): 2Q | Q'(8): 2Q'"]
    end

    subgraph DEC["Yellow Decoder (7408 AND Gates)"]
        U3A["U3:A (7408)<br/>Pin 1: 2Q' | Pin 2: 1Q<br/>Pin 3: 2Q' AND 1Q"]
        U3B["U3:B (7408)<br/>Pin 4: 1Q | Pin 5: 2Q<br/>Pin 6: 2Q AND 1Q"]
    end

    subgraph R12["Roads 1 and 2 LEDs"]
        G12["Green: D8, D14 (2Q')"]
        Y12["Yellow: D7, D16 (2Q' AND 1Q)"]
        Red12["Red: D11, D13 (2Q)"]
    end

    subgraph R34["Roads 3 and 4 LEDs"]
        Red34["Red: D10, D12 (2Q')"]
        G34["Green: D6, D9 (2Q)"]
        Y34["Yellow: D15, D17 (2Q AND 1Q)"]
    end

    V1 --> U4
    V1 --> R3
    R3 --> U4
    R3 --> R4
    R4 --> C4
    R4 --> U4
    C4 --> U4

    U4 -- "CLK (~1.02 Hz)" --> U2A
    U2A -- "1Q (Pin 12)" --> U2B
    U2A -- "1Q (Pin 12)" --> U3A
    U2A -- "1Q (Pin 12)" --> U3B

    U2B -- "2Q' (Pin 8)" --> U3A
    U2B -- "2Q' (Pin 8)" --> G12
    U2B -- "2Q' (Pin 8)" --> Red34

    U2B -- "2Q (Pin 9)" --> U3B
    U2B -- "2Q (Pin 9)" --> Red12
    U2B -- "2Q (Pin 9)" --> G34

    U3A -- "Pin 3" --> Y12
    U3B -- "Pin 6" --> Y34

    classDef redLed fill:#ffdddd,stroke:#d32f2f,color:#000
    classDef yellowLed fill:#fff4cc,stroke:#f9a825,color:#000
    classDef greenLed fill:#ddffdd,stroke:#2e7d32,color:#000
    class Red12,Red34 redLed
    class Y12,Y34 yellowLed
    class G12,G34 greenLed
```

### State Transition Cycle
```mermaid
stateDiagram-v2
    [*] --> S00
    S00: Step 1 (00) - Roads 1 and 2 Green, Roads 3 and 4 Red
    S01: Step 2 (01) - Roads 1 and 2 Green + Yellow, Roads 3 and 4 Red
    S10: Step 3 (10) - Roads 1 and 2 Red, Roads 3 and 4 Green
    S11: Step 4 (11) - Roads 1 and 2 Red, Roads 3 and 4 Green + Yellow
    S00 --> S01: Clock Pulse 1
    S01 --> S10: Clock Pulse 2
    S10 --> S11: Clock Pulse 3
    S11 --> S00: Clock Pulse 4 (Recycles)
```

### Pin-to-Pin Wiring Reference

| IC / Component | Pin | Connects To | Notes |
| :--- | :--- | :--- | :--- |
| **`NE555` (`U4`)** | `1 (GND)` | `GND` | Common ground |
| | `2 (TR)`, `6 (TH)` | `R4` bottom, `C4` top | Timing node (`TR` tied to `TH`) |
| | `3 (Q)` | `U2:A` Pin `1 (CLK)` | Clock pulse output |
| | `4 (R)`, `8 (VCC)` | `VCC` | Reset disabled (active-low tied HIGH) |
| | `5 (CV)` | Unconnected | Optional `0.01 µF` capacitor to `GND` |
| | `7 (DC)` | `R3` bottom & `R4` top | Discharge junction |
| **`7473` (`U2:A`)** | `1 (CLK)` | `U4` Pin `3 (Q)` | Falling-edge clock input |
| | `2 (R)`, `3 (K)`, `14 (J)` | `VCC` | Toggle mode (`J = K = 1`), reset disabled |
| | `12 (Q)` | `U2:B` Pin `5`, `U3:A` Pin `2`, `U3:B` Pin `4` | LSB output (`1Q`) |
| | `13 (Q')` | Unconnected | Unused complement |
| **`7473` (`U2:B`)** | `5 (CLK)` | `U2:A` Pin `12 (1Q)` | Ripple clock input |
| | `6 (R)`, `7 (J)`, `10 (K)` | `VCC` | Toggle mode (`J = K = 1`), reset disabled |
| | `9 (Q)` | `U3:B` Pin `5`, `D11`, `D13`, `D6`, `D9` | MSB output (`2Q`) |
| | `8 (Q')` | `U3:A` Pin `1`, `D8`, `D14`, `D10`, `D12` | Complement (`2Q'`) |
| **`7408` (`U3:A`)** | `1`, `2` | `U2:B` Pin `8 (2Q')`, `U2:A` Pin `12 (1Q)` | Inputs for `2Q' · 1Q` |
| | `3 (OUT)` | `D7`, `D16` (anodes) | Roads 1 & 2 Yellow |
| **`7408` (`U3:B`)** | `4`, `5` | `U2:A` Pin `12 (1Q)`, `U2:B` Pin `9 (2Q)` | Inputs for `2Q · 1Q` |
| | `6 (OUT)` | `D15`, `D17` (anodes) | Roads 3 & 4 Yellow |
| **LEDs (`D6`–`D17`)** | Cathodes (`-`) | `GND` | Add `220–330 Ω` series resistors on real builds |

> **Hardware IC Power Pins (hidden in Proteus):** On physical 14-pin DIP packages, connect `7473` / `74HC73` Pin **`4`** → `VCC` and Pin **`11`** → `GND`; connect `7408` / `74HC08` Pin **`14`** → `VCC` and Pin **`7`** → `GND`.

---

## Working Principle

1. **Clock Generation (`NE555` Astable Mode):**  
   The `NE555` timer generates continuous rectangular clock pulses feeding the JK flip-flop stage. The timing period is controlled by `R3`, `R4`, and `C4`:
   ```text
   T ≈ 0.693 × (R3 + 2 × R4) × C4
   f = 1 / T
   ```
   - With schematic values (`R3 = 470 Ω`, `R4 = 470 kΩ`, `C4 = 1.5 µF`): `T ≈ 0.98 s` (`f ≈ 1.02 Hz`, ~50% duty cycle)
   - With parts-list capacitor (`C4 = 1 µF`): `T ≈ 0.65 s` (`f ≈ 1.53 Hz`, ~50% duty cycle)

2. **2-Bit Sequential State Counter (`7473` Dual JK Flip-Flop):**  
   The dual JK flip-flop (`U2:A`, `U2:B`) cycles through four distinct 2-bit binary states (`2Q 1Q`): `00 → 01 → 10 → 11 → 00`, repeating continuously.

3. **Combinational Output Decoding (`7408` AND Gates):**  
   Complementary outputs from `2Q` drive the **Red** and **Green** LED pairs directly, while two AND gates (`U3:A`, `U3:B`) decode the **Yellow** transition signals:
   - **Roads 1 & 2 Green** and **Roads 3 & 4 Red:** `2Q'`
   - **Roads 1 & 2 Red** and **Roads 3 & 4 Green:** `2Q`
   - **Roads 1 & 2 Yellow (`U3:A`):** `2Q' · 1Q`
   - **Roads 3 & 4 Yellow (`U3:B`):** `2Q · 1Q`

---

## 4-Step Signal Cycle

| Step | State (`2Q 1Q`) | Roads 1 & 2 | Roads 3 & 4 | Description |
| :---: | :---: | :---: | :---: | :--- |
| **Step 1** | `00` | Green | Red | Traffic flows on Roads 1 & 2; Roads 3 & 4 stop. |
| **Step 2** | `01` | Green + Yellow | Red | Caution transition on Roads 1 & 2 to slow vehicles before switching to Red. |
| **Step 3** | `10` | Red | Green | Roads 1 & 2 stop; traffic flows on Roads 3 & 4. |
| **Step 4** | `11` | Red | Green + Yellow | Caution transition on Roads 3 & 4 before recycling back to Step 1 (`00`). |

---

## Complete Truth Table

| Clock Pulse | `2Q` | `1Q` | `LED1` | `LED2` | `LED3` | `LED4` | `LED5` | `LED6` | `LED7` | `LED8` | `LED9` | `LED10` | `LED11` | `LED12` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Initially** | `0` | `0` | `1` | `1` | `0` | `0` | `0` | `1` | `0` | `0` | `0` | `0` | `0` | `1` |
| **1** | `0` | `1` | `1` | `1` | `0` | `0` | `0` | `1` | `1` | `1` | `0` | `0` | `0` | `1` |
| **2** | `1` | `0` | `0` | `0` | `1` | `1` | `1` | `0` | `0` | `0` | `0` | `1` | `0` | `0` |
| **3** | `1` | `1` | `0` | `0` | `1` | `1` | `1` | `0` | `0` | `0` | `1` | `1` | `1` | `0` |
| **4 (recycles)** | `0` | `0` | `1` | `1` | `0` | `0` | `0` | `1` | `0` | `0` | `0` | `0` | `0` | `1` |

### LED Functional & Schematic Mapping

| Output Signal | Boolean Expression | Truth Table LEDs | Schematic Designators |
| :--- | :---: | :--- | :--- |
| Roads 3 & 4 — **Red** | `2Q'` | `LED1`, `LED2` | `D10`, `D12` |
| Roads 1 & 2 — **Green** | `2Q'` | `LED6`, `LED12` | `D8`, `D14` |
| Roads 1 & 2 — **Yellow** | `2Q' · 1Q` | `LED7`, `LED8` | `D7`, `D16` |
| Roads 1 & 2 — **Red** | `2Q` | `LED3`, `LED4` | `D11`, `D13` |
| Roads 3 & 4 — **Green** | `2Q` | `LED5`, `LED10` | `D6`, `D9` |
| Roads 3 & 4 — **Yellow** | `2Q · 1Q` | `LED9`, `LED11` | `D15`, `D17` |

---

## How to Run the Simulation

### In Proteus
1. Place `NE555`, `7473` (dual JK flip-flop), `7408` (AND gates), `R3 = 470 Ω`, `R4 = 470 kΩ`, `C4 = 1.5 µF`, and 12 LEDs arranged across four directions.
2. Wire the circuit following the **Circuit Diagram** and **Pin-to-Pin Wiring Reference** table above.
3. Click **Play** to observe the repeating 4-step intersection sequence.

### In Tinkercad Circuits
1. Assemble the breadboard layout using the `555`, `74HC73`, and `74HC08` ICs with 12 LEDs and current-limiting resistors.
2. Set the DC power supply to `5V` (safe for real logic ICs) and click **Start Simulation**.
3. Adjust capacitor `C4` or resistor `R4` to speed up or slow down the switching interval.

---

## Applications

- **Urban & Suburban 4-Way Intersections:** Assigns mutually exclusive, timed right-of-way slots to opposing pairs of lanes to reduce collisions and smooth traffic flow without requiring a microcontroller.
- **Industrial Yards & Warehouse Junctions:** Coordinates forklift, delivery truck, and internal vehicle lanes at busy blind intersections inside factories or logistics hubs.
- **Campus, Residential & Hospital Zones:** Low-cost automated traffic calming for private road junctions and controlled-access entry points.
- **Temporary Construction & Detour Control:** Portable, battery-powered signaling setup for short-term roadworks where full traffic controllers are unavailable.
- **Digital Electronics Education:** Practical hardware demonstration of `NE555` astable clock generation, JK flip-flop ripple counting, and combinational AND-gate decoding.

---

## Future Improvements

- **Separate Green and Yellow Phases:** Update Green decoding from `2Q'` / `2Q` to `2Q' · 1Q'` and `2Q · 1Q'` so Green turns off cleanly during the Yellow caution phase.
- **All-Red Clearance Interval:** Add a brief all-red buffer between opposing phases to lower collision risk from vehicles clearing the intersection late.
- **Realistic Asymmetric Timing:** Tune the `NE555` RC network or migrate to a decade counter (e.g., `CD4017`) so Green phases last significantly longer than Yellow warning intervals (e.g., 30 s Green vs. 3–5 s Yellow).
- **Regulated 5V Power & LED Protection:** Add an `LM7805` voltage regulator (with decoupling capacitors) for safe operation from a `9V` supply, plus `220–330 Ω` series resistors on each LED to protect both LEDs and IC output pins.
- **Pedestrian Crossing & Countdown Timer:** Integrate push-button request logic and BCD-to-7-segment displays (`7447`/`4511`) to show remaining crossing or wait times.
- **Adaptive Density & Emergency Override:** Pair with IR or ultrasonic lane sensors for dynamic signal timing and a manual/RFID override switch to clear lanes for ambulances or fire trucks.
- **PCB & Weatherproof Enclosure:** Move from breadboard prototyping to a compact custom PCB with solar/battery backup for outdoor deployment.

---
