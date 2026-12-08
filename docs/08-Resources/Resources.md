---
title: Resources
---

# Resources

This page collects the final source files for my subsystem.

## Firmware (MPLAB X Project)

The final firmware runs on the PIC18F57Q43 Curiosity Nano and was written in C with MPLAB X IDE, the XC8 compiler, and MCC Melody. It:

* Reads the OPB732 IR sensor through the ADC on RA0, averaging 16 samples per measurement, with on/off thresholds and hysteresis
* Sends the IR state to Zainan's photoresistor board over UART3 (RF0 TX, 9600 8N1): **'N'** = object near, **'F'** = object far
* Receives motor commands from Zainan's board on UART3 (RF1 RX): **'1'** = run the motor, **'0'** = stop it
* Drives the FAN8011N H-bridge through RB0 (forward) and RB3 (reverse), and never sets both high
* Stops the motor automatically if no valid command arrives for 0.5 s
* Shows the motor state on the red LED (RF2) and the IR state on the Curiosity Nano's LED0 (RF3)
* Includes a calibration mode that prints live sensor readings for setting the thresholds

**Download:** [Complete MPLAB X project (ZIP)](MPLABX_Project.zip)

## CAD Files

No 3D-printed parts were designed for my subsystem, so there are no CAD files for this section.

## Hardware Design Files

* [KiCad project (ZIP)](../04-Schematic/Individual-Subsystem-Schematic-Design.zip)
* [Schematic (PDF)](../04-Schematic/Final_IR_Sensor.pdf)
* [Power budget (Excel)](../05-Power-Budget/PowerBudget%20%281%29.xlsx)
* [Block diagram source (draw.io, ZIP)](../01-Block-Diagram/Individual_Block_Diagram.zip)
