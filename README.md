# PLC-Based Analog Valve Control and Tank Level Monitoring

## Project Overview
This project is an Industrial Automation exam practical developed using Ladder Diagram (LD) programming with a Schneider Electric Modicon M221 PLC in Schneider EcoStruxure Machine Expert - Basic.

The program demonstrates start/stop logic, analog input monitoring, level-threshold comparisons, timer-based logic, indicator outputs, valve-related outputs, agitator control logic, and analog output monitoring in a software simulation.

## Platform
- PLC: Schneider Electric Modicon M221 (TM221CE24R)
- Software: Schneider EcoStruxure Machine Expert - Basic
- Programming language: Ladder Diagram (LD)
- Analog input shown: `%IW1.0`
- Analog output shown: `%QW1.0`
- Project type: Exam practical / software simulation

## Program Highlights
- Start/Stop push-button logic with a latched ON-light
- Analog input value monitoring
- Level threshold comparison logic
- Low-level and high-level indication
- Level 50 and Level 100 logic
- TON timer
- Outputs labelled V1, V2, V3, and Agitator
- Analog output monitoring

## Simulation Evidence
The screenshots show analog input test values of 0, 21, 54, and 100. In the displayed snapshots, the analog output `%QW1.0` is 0 for the first three values and 25 for the value 100.

## Important Note
This project was completed as a software-based exam practical. It was not commissioned on a physical PLC, tank, or industrial valve installation.
