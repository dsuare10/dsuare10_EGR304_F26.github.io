# Individual Block Diagram

![Individual Block Diagram](Individual_Block_Diagram.png)

**Figure 1:** Final block diagram of my subsystem for the Team 209 Automated Laundry Folding Device.

## Description

My subsystem detects a garment on the folding platform and drives one of the device's motor-operated folding panels. It is built around a Microchip PIC18F57Q43 Curiosity Nano, which reads the sensor, runs the motor, and exchanges messages with Zainan's photoresistor board over a two-way UART link.

**Power.** An external MEAN WELL GST60A12-P1J adapter supplies 12 V at up to 5 A through a barrel jack with a 1 A fuse. The 12 V rail powers the FAN8011N H-bridge and the DFRobot FIT0492-A gearmotor. An STMicroelectronics L7805CV linear regulator steps 12 V down to 5 V for the logic side: the PIC, the MCP6004 op-amp, and the OPB732 IR sensor.

**Sensing.** The OPB732 reflective IR sensor detects when a garment is on the platform. Its phototransistor output is a small analog signal, so it is amplified and buffered by the MCP6004 op-amp before reaching ADC input RA0. The PIC averages 16 ADC samples and compares the result to two thresholds with hysteresis (on at about 3.33 V, off at about 3.15 V), so the output does not flicker near the threshold. The thresholds can be adjusted for different fabrics. When the IR state changes, the board sends **'N'** (near) or **'F'** (far) to Zainan's board, which turns its indicator LED on or off. The state is also shown on the Curiosity Nano's on-board LED0 (RF3).

**Motor control.** The motor is controlled by messages from Zainan's board. When his photoresistor detects a garment, his board sends **'1'**, and my PIC drives the FAN8011N H-bridge through digital outputs RB0 and RB3 to run the motor. When it sends **'0'**, the motor stops. RB0 high runs the motor forward, RB3 high runs it in reverse, and both low stops it. The code never sets both high. The H-bridge switches the 12 V supply to the motor, so the panel can fold in one direction and return to its starting position in the other. The motor's 50 RPM gearbox keeps the panel's movement slow and controlled. As a safety feature, if no valid message arrives for 0.5 s (for example, a loose wire or Zainan's board turned off), the motor stops automatically.

**Status and communication.** The red LED on RF2 is on while the motor is running. UART3 runs at 9600 baud, 8N1: RF0 (TX) and RF1 (RX) connect through the connectors to Zainan's board, with a 1 kΩ resistor in series with each data line and a shared ground. Each board repeats its current state about every 100 ms, so a missed character is corrected on the next repeat.

## How Each Element Meets Product Requirements

Requirement numbers refer to the team's [Product Requirements](https://asu-egr304-2026-f-209.github.io/ASU-EGR304-2026-F-209/04-Product-Requirements/) page.

| Block | Function | Product Requirements Supported |
|:---|:---|:---|
| **PIC18F57Q43 Curiosity Nano** | Runs the folding logic: reads the sensor and buttons, drives the H-bridge, and talks to the other boards | **2.1** runs the fold sequence automatically; **2.2** finishes the cycle without further input; **2.4** returns the panel to its start position |
| **OPB732 IR Sensor** | Detects a garment on the platform and reports it to Zainan's board ('N'/'F') | **6.3** garment presence is checked before operation; **2.1** confirms the start condition for the sequence |
| **MCP6004 Op-Amp** | Amplifies and buffers the IR sensor signal for the ADC (RA0) | **6.3** gives reliable detection across fabric colors; **4.2** allows the threshold to be tuned for different garments |
| **FAN8011N H-Bridge** | Lets the 5 V PIC control the 12 V motor in both directions | **1.1** drives the panel to fold the garment; **2.4** reverses the motor to reset the panel |
| **Motor direction outputs (RB0, RB3)** | Select forward, reverse, or stop at the H-bridge | **2.1** start and stop the panel as part of the automatic sequence; **2.4** the reverse direction returns the panel to its start position |
| **DFRobot FIT0492-A Gearmotor** | 12 V, 50 RPM, 883 mN·m gearmotor that rotates the folding panel | **1.1** enough torque to lift the panel and garment; **5.1** commercially available part |
| **Start Button (RC4)** | Starts a folding cycle | **3.3** one input starts a cycle; **1.4** control sits outside the folding mechanism; **6.2** the user's hands stay away from moving parts |
| **Stop Button (RC5)** | Stops the motor immediately | **6.1** emergency stop |
| **Red LED (RF2)** | On while the motor is running | **3.2** shows when a cycle has started and completed |
| **UART on RF0/RF1, Connectors 1 and 2** | Two-way link with Zainan's board: sends IR state ('N'/'F'), receives motor commands ('1'/'0'), and stops the motor if the link is lost for 0.5 s | **2.1** one board's sensor triggers another board's motor, the basis of a coordinated sequence; **6.3** link-loss timeout stops the motor; **5.2** each subsystem can be disconnected and replaced on its own |
| **L7805CV 5 V Regulator** | Provides a stable 5 V logic rail from the 12 V supply | **5.1** common, commercially available part; supports reliable sensor and logic operation |
| **MEAN WELL GST60A12-P1J 12 V, 5 A Supply + 1 A Fuse** | Powers the motor rail; the fuse protects the board | **6.4** enclosed adapter keeps mains wiring away from the user; **6.3** fuse cuts power under a fault |

## Changes Since the Initial Submission

* **H-bridge:** changed from the Monolithic Power Systems MP6612 to the **FAN8011N**, which is available in the Peralta 109 lab inventory and matches the final schematic and PCB.
* **Motor:** finalized as the **DFRobot FIT0492-A**. Its 50 RPM output gives more controlled panel movement than faster options, at a lower cost.
* **Communication:** the connector lines were changed from single digital signals to **UART TX/RX** on RF0/RF1 so that all subsystems can share one message protocol.
* **Pin assignments:** updated to match the final schematic: motor direction outputs on RB0/RB3, LED on RF2, and buttons on RC4/RC5.

## Source Files

The draw.io source file for the block diagram can be downloaded [here](Individual_Block_Diagram.zip).
