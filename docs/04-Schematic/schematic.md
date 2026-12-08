---
title: Schematic
---

# Schematic

## Overview

This schematic is the final design of my subsystem for the Team 209 Automated Laundry Folding Device. The subsystem detects a garment with a reflective IR sensor and drives a DC gearmotor through an H-bridge to rotate one folding panel. A PIC18F57Q43 Curiosity Nano controls the board. Power comes from a 12 V barrel jack, and a linear regulator steps it down to 5 V for the logic.

![Subsystem Schematic](Screenshot%202026-11-10%20235101.png)

**Figure 1:** Final schematic of the subsystem.

## Circuit Description

**Power supply and voltage regulation.** The 12 V supply enters through barrel jack J1 and passes through the 1 A fuse F1 to the +12 V rail (test point TP1). The L7805 regulator (U2) produces the +5 V rail (TP2). C4 (0.33 µF) on its input and C5 (0.1 µF) on its output keep it stable, and R5 (1 kΩ) is a small minimum load on the output.

**Microcontroller.** The PIC18F57Q43 Curiosity Nano reads the sensor, takes the button inputs, drives the motor, and talks to the other subsystems. Pin assignments:

| Pin | Function | Connected To |
|:---|:---|:---|
| RA0 (ANA0) | ADC input | IR sensor amplifier output (TP4) |
| RB0 | Digital output (forward) | H-bridge FORWARD A (TP6) |
| RB3 | Digital output (reverse) | H-bridge REVERSE A (TP5) |
| RC4 | Digital input | Start button SW3 |
| RC5 | Digital input | Stop button SW2 |
| RF2 | Digital output | Red debugging LED D1 |
| RF0 / RF1 | UART TX / RX | Ribbon cable J2 |

**Motor driver and DC motor.** The FAN8011N H-bridge drives the FIT0492-A motor (M2) from its OUT1A and OUT2A outputs. The PIC sets the direction with digital signals on the FORWARD A and REVERSE A inputs: FORWARD high runs the motor forward, REVERSE high runs it in reverse, and both low stops it. The driver's datasheet is the Fairchild FAN8100N. The motor power pin (PVCCA) is on the 12 V rail with decoupling capacitor C2, and the logic supply (VCC) is on the 5 V rail with decoupling capacitor C1.

**IR sensor.** The OPB732 (U3) holds an IR LED and a phototransistor. The LED (U3B) is powered from 5 V through R11 (220 Ω). The phototransistor (U3A) produces a voltage that depends on how much IR light a garment reflects back. Two sections of the MCP6004 op-amp (U1) condition this signal:

* **U1A** compares the sensor signal against a reference set by the R9/R10 divider. The RV1 potentiometer adjusts sensitivity so the detection threshold can be tuned for different fabrics.
* **U1B** amplifies the signal with R1, R4, R7, and R8 setting the gain. Its output goes to ADC pin RA0 and to test point TP4.

**User inputs.** The Start (SW3) and Stop (SW2) pushbuttons connect 5 V to RC4 and RC5. The 10 kΩ pull-down resistors R3 and R2 hold each input low when its button is released.

**Status LED.** Red LED D1 on RF2, through current-limiting resistor R6 (1 kΩ), shows the system state and helps with debugging.

**Connectors.** J2 is an 8-pin ribbon-cable header carrying the UART lines (RF0/RF1), ground, and spare digital I/O to the neighboring subsystems. J4 is an 8-pin header for the Curiosity Nano's power and debug pins, with C3 as decoupling.

**Test points.** TP1–TP6 let the 12 V rail, 5 V rail, ground, sensor output, and both motor direction signals be probed during bring-up and testing.

## Resources

* [Schematic PDF](Final_IR_Sensor.pdf)
* [KiCad project (ZIP)](Individual-Subsystem-Schematic-Design.zip)
