---
title: Welcome
tags:
- Datasheet
- Laundry Folding Device
---
<center>
<font size="6">Diego Suarez Datasheet</font><br>
as part of<br>
<font size="8">Automated Laundry Folding Device</font><br>
for<br>
<font size="5">Team 209, EGR 304, Fall 2026</font><br>
Arizona State University<br>

**Final Report Submission: December 2026**
</center>

![Individual Block Diagram](01-Block-Diagram/Individual_Block_Diagram.png)

## Introduction

This datasheet documents my individual subsystem for Team 209's Automated Laundry Folding Device. It covers the subsystem's block diagram, component selection, bill of materials, schematic, power budget, and PCB design. Together they explain what the subsystem does, why each part was chosen, and how the hardware was built and tested.

### Project Summary

Team 209 is building an automated laundry folding device for busy households. The device has a stationary central platform surrounded by three folding panels. After the user places a garment on the platform and starts a cycle, the panels fold the garment one at a time and then return to their starting positions, ready for the next garment. Each team member designed one subsystem on a PIC18F57Q43 Curiosity Nano, and the boards connect through 8-pin connectors so they can work as one system.

The full team project, including user needs, product requirements, design ideation, and the team block diagram, is documented on the [Team 209 Report Website](https://asu-egr304-2026-f-209.github.io/ASU-EGR304-2026-F-209/).

### My Contribution

My subsystem **detects the garment and drives one of the motor-operated folding panels**:

* An **OPB732 reflective IR sensor**, conditioned by an **MCP6004 op-amp** and read by the PIC's 12-bit ADC, detects when a garment is on the platform.
* A **FAN8011N H-bridge** drives a **DFRobot FIT0492-A 12 V gearmotor** forward and in reverse to fold the panel and return it to its start position.
* A two-way **UART link** with Zainan's photoresistor board: my board sends its IR detection state, and his board tells my board when to run the motor. A **red LED** shows when the motor is running.
* The board is powered by a **12 V, 5 A MEAN WELL adapter**, with an **L7805CV regulator** supplying the 5 V logic rail.

**Team 209 members:**

| Team Member | Subsystem |
|:---|:---|
| Diego Suarez | IR garment detection and DC motor folding panel |
| Kristen Giovanetto | Second DC motor folding panel |
| Zainan Zarif | Photoresistor garment detection, start/stop controls, and status LED |
| Ruben Esquer | Linear actuator folding panel |

## Navigating This Datasheet

| Section | What You Will Find |
|:---|:---|
| [Block Diagram](01-Block-Diagram/Block-Diagram.md) | How the subsystem's parts connect, and how each one supports the team's product requirements |
| [Component Selection](02-Component-Selection/Component_Selection.md) | The options compared for each major part, the final choices, and the microcontroller pinout |
| [Bill of Materials](03-BOM/BOM.md) | Every component on the board, with quantities, costs, vendors, and reference designators |
| [Schematic](04-Schematic/schematic.md) | The full circuit, a section-by-section description, and downloadable KiCad files |
| [Power Budget](05-Power-Budget/Power-Budget.md) | Current requirements on the 12 V and 5 V rails and how they shaped the design |
| [PCB Design](06-PCB-Design/PCB-Design.md) | PCB layout, photos of the built board, and manufacturing files |
| [Hardware V2.0](07-Hardware-V2/Hardware-V2.md) | What I would improve in a second version of the board, and why |
| [Resources](08-Resources/Resources.md) | Final firmware project and design source files |
