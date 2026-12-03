# PLC-Based Analog Valve Control and Tank Level Monitoring

## Project Overview

This project is an Industrial Automation exam practical developed using Ladder Diagram (LD) programming with a Schneider Electric Modicon M221 PLC.

The project demonstrates analog input monitoring, level-based control logic, valve operation, indicator control, timer-based automation, and analog output monitoring through software simulation.

## Software and Tools Used

- **PLC:** Schneider Electric Modicon M221 (TM221CE24R)
- **Software:** Schneider EcoStruxure Machine Expert – Basic
- **Programming Language:** Ladder Diagram (LD)
- **Analog Input:** `%IW1.0`
- **Analog Output:** `%QW1.0`
- **Project Type:** PLC Programming and Simulation

## Ladder Logic Program

### Rungs 0–2

![Ladder Logic Rungs 0-2](01_Ladder_Logic_Rungs_0_to_2.webp)

### Rungs 3–6

![Ladder Logic Rungs 3-6](02_Ladder_Logic_Rungs_3_to_6.webp)

### Rungs 7–10

![Ladder Logic Rungs 7-10](03_Ladder_Logic_Rungs_7_to_10.webp)

## Simulation Results

### Analog Input: 0

![Analog Input 0](04_Simulation_Analog_Input_0.webp)

### Analog Input: 21

![Analog Input 21](05_Simulation_Analog_Input_21.webp)

### Analog Input: 54

![Analog Input 54](06_Simulation_Analog_Input_54.webp)

### Analog Input: 100

![Analog Input 100](07_Simulation_Analog_Input_100.webp)

## Key Features

- Start and Stop push-button control
- Analog input monitoring
- Level threshold comparison
- Low-level and high-level indication
- Level 50 and Level 100 logic
- TON timer implementation
- Valve output control (V1, V2 and V3)
- Agitator control logic
- Analog output monitoring

## Simulation Testing

The program was tested with different analog input values:

| Analog Input | Analog Output |
|---:|---:|
| 0 | 0 |
| 21 | 0 |
| 54 | 0 |
| 100 | 25 |

## Project Information

- **Category:** Industrial Automation
- **Application:** Analog Valve Control and Tank Level Monitoring
- **Programming:** PLC Ladder Logic
- **Implementation:** Software Simulation
- **Purpose:** Industrial Automation Examination Practical

**Note:** This project was completed as a software-based practical examination. No physical PLC or industrial tank installation was used.
