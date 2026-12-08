---
title: PCB Design
---

# PCB Design

## Overview

My subsystem's PCB is a two-layer, through-hole board designed in KiCad from the [final schematic](../04-Schematic/schematic.md). The PIC18F57Q43 Curiosity Nano plugs into the center of the board. The power input, fuse, regulator, and motor driver sit along the top, the IR sensor signal-conditioning circuit is on the right, and the user buttons, status LED, and ribbon-cable connector run along the bottom edge. All parts are through-hole so the board could be hand-soldered and parts could be replaced during testing.

## PCB Layout (KiCad)

| Front Copper (F.Cu) | Back Copper (B.Cu) |
|:---:|:---:|
| ![KiCad front copper layer](ECAD_Front.png) | ![KiCad back copper layer](ECAD_Back.png) |

**Figure 1:** KiCad layout of the front (left) and back (right) copper layers.

**Layout decisions**

* **Signal routing on the front, ground on the back.** Almost all signal traces are on the front layer, and the back layer is a nearly solid ground pour. This gives every part a short, low-noise return path, which matters for the small analog signal from the IR sensor.
* **0.762 mm (30 mil) traces.** All signal and power traces are 0.762 mm wide. This is comfortably wide for the 12 V motor current and easy to manufacture and inspect.
* **Grouped by function.** Power parts (J1, F1, U2) are together at the top, the motor driver (FAN8011N) and motor header (M2) are on the left, and the op-amp (U1), potentiometer (RV1), and IR sensor (U3) are grouped on the right to keep the analog traces short.
* **Test points.** Six test points (TP1–TP6) give probe access to 12 V, 5 V, ground, the sensor output, and the two motor control signals.
* **Thermal reliefs.** Pads connected to the ground pour use thermal-relief spokes so they are easier to solder by hand.

## Bare PCB (Before Assembly)

| Front | Back |
|:---:|:---:|
| ![Bare PCB, front](PCB_Bare_Front.jpg) | ![Bare PCB, back](PCB_Bare_Back.jpg) |

**Figure 2:** The manufactured PCB before soldering, front (left) and back (right).

## Assembled PCB (After Soldering and Testing)

| Front | Back |
|:---:|:---:|
| ![Assembled PCB, front](PCB_Finished_Front.jpg) | ![Assembled PCB, back](PCB_Finished_Back.jpg) |

**Figure 3:** The finished PCB after soldering and testing, front (left) and back (right).

In testing, the assembled board detected objects with the IR sensor, drove the motor reliably through the FAN8011N H-bridge, and sent its IR state to Zainan's board over UART. The test points made it possible to probe the supply rails, the sensor output, and the motor control signals while debugging. Improvements for a second revision are described on the [Hardware V2.0](../07-Hardware-V2/Hardware-V2.md) page.

## Design Files

* [PCB layout (PDF)](PCB_Layout.pdf)
* [KiCad project, schematic and PCB (ZIP)](../04-Schematic/Individual-Subsystem-Schematic-Design.zip)
* [Gerber and drill files submitted for manufacturing (ZIP)](PCB_Gerbers.zip)
