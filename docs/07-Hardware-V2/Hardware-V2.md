---
title: Hardware V2.0
---

# Hardware V2.0

## Overview

Version 1.0 of my subsystem worked: the IR sensor detected garments, the H-bridge drove the DC motor reliably, and the board exchanged commands with Zainan's board over a two-way UART link. Analyzing the board after testing, with the component datasheets and the power budget, turned up several parts that work at the edge of, or beyond, their ratings, plus some features a second version should add. This page describes what I would change in a Version 2.0 board and why, using the final schematic below as a reference.

![Version 1.0 Schematic](../04-Schematic/Screenshot%202026-11-10%20235101.png)

**Figure 1:** Version 1.0 schematic. The changes below refer to its reference designators.

## Summary of Changes

| # | Area | Version 1.0 | Version 2.0 | Priority |
|:---:|:---|:---|:---|:---:|
| 1 | H-bridge (FAN8011N_DS2) | FAN8011N: 9 V recommended, 10.5 V max, 1.5 A peak | Driver rated for 12 V and at least 3 A | High |
| 2 | Fuse (F1) | 1 A | 2.5–3 A slow-blow | High |
| 3 | Panel position sensing | None | Limit switches or an encoder motor | High |
| 4 | 5 V regulator (U2) | L7805 linear, about 1.3 W of heat at worst case | Switching buck regulator, or a heatsink | Medium |
| 5 | Inter-board connectors (J2, J4) | Mixed pins, some unused, no defined power pins | Team-standard pinout with ground on every connector | Medium |
| 6 | Sensor-to-ADC interface (U1, RA0) | 0–5 V signal, requires the Nano to run at 5 V | Output scaled or clamped to a safe ADC range | Low |
| 7 | PCB layout and labeling | Wrong KiCad value fields, minimal labels | Corrected values, labeled pins and test points, copper heatsinking | Low |

## 1. Replace the H-Bridge With a 12 V, 3 A Driver

**Problem.** The FAN8011N (Fairchild FAN8100N datasheet) is designed for low-voltage, battery-powered motors. Its recommended motor supply (PVCC) is 1.8–9.0 V, with a 10.5 V absolute maximum, and its peak output current is 1.5 A per channel. In my design, PVCCA (pin 8) is tied directly to the +12 V rail, and the FIT0492-A motor draws up to 2.19 A when stalled. The driver therefore runs above its voltage rating at all times and would exceed its current rating if the folding panel jammed. It worked well in testing because the motor's normal running current is low, but its long-term reliability is not guaranteed.

**Change.** Replace it with a driver rated for at least 12 V and 3 A, such as the **TI DRV8876** (4.5–37 V, 3.5 A), which was my original choice on the Component Selection page. The DRV8876 is surface-mount with an exposed thermal pad, so Version 2.0 would either have the board assembled by the PCB manufacturer or use a breakout module. The control interface stays nearly the same: two logic inputs from RB0 and RB3. The DRV8876 also has a fault output (nFAULT) that could be wired to a spare PIC input, so the software can detect overcurrent or overheating.

**Why.** This removes the largest reliability risk on the board and lets the motor reach its full stall torque without damaging the driver.

## 2. Resize the Fuse

**Problem.** F1 is a 1 A fuse in series with the entire 12 V input, but the power budget shows the board can draw about 2.4 A in the worst case: 2.19 A for the motor at stall, plus about 0.04 A for the H-bridge and about 0.19 A for the 5 V rail. A stall, or the brief current surge every time the motor starts, can blow the fuse.

**Change.** Use a **2.5–3 A slow-blow (time-delay) fuse**. A slow-blow fuse rides through the short motor startup surge but still opens during a sustained fault. Its rating is above the worst-case operating current and well below the supply's 5 A limit.

**Why.** The fuse should protect the board without stopping normal operation.

## 3. Add Panel Position Sensing

**Problem.** The FIT0492-A has no encoder, and the board has no limit switches. The PIC therefore cannot tell where the folding panel is. If the motor slows under a heavy garment, or the panel is bumped, the panel can stop short or overshoot, and the system has no way to tell that it did not return to its start position (requirement 2.4).

**Change.** Add two **limit switches**, one at the folded position and one at the home position, wired to spare digital inputs with pull-down resistors like the existing buttons. Alternatively, switch to the **DFRobot FIT0186**, which has a built-in encoder, and wire its two encoder outputs to PIC pins that support interrupt-on-change so the code can count pulses.

**Why.** Position feedback makes every fold repeatable regardless of garment weight. It also lets the software detect a jammed panel and stop the motor (requirement 6.3).

## 4. Reduce Regulator Heat

**Problem.** U2 (L7805) is a linear regulator, so it turns the 7 V difference between 12 V and 5 V into heat. At the worst-case 5 V load of about 188 mA, it dissipates about 1.3 W. The TO-220 package currently has no heatsink.

**Change.** Replace U2 with a **switching buck regulator module** in a 7805-compatible pinout, which can be well over 80% efficient. Alternatively, keep the L7805 and add a clip-on heatsink or a large copper pour under its tab.

**Why.** Less heat improves reliability, and the regulator would not get hot to the touch inside an enclosed device.

## 5. Standardize the Inter-Board Connectors

**Problem.** The team block diagram shows two connectors per board, but on my schematic, J2 carries UART (RF0/RF1, pins 6–7) alongside four unused RD pins and RF2. J4 connects to the Curiosity Nano's VBUS, VOFF, and debug pins. The connector pinout was not defined as a team standard, so wiring boards together required checking each schematic.

**Change.** Agree on **one connector pinout for the whole team**, for example: pin 1 GND, pin 2 TX, pin 3 RX, pins 4–5 spare digital, pins 6–7 spare analog, pin 8 GND. Use keyed (polarized) connectors so a cable cannot be plugged in backwards, and remove the connections to the Nano's debug pins.

**Why.** A shared, keyed pinout makes integration plug-and-play and prevents wiring mistakes between subsystems.

## 6. Protect the ADC Input

**Problem.** The MCP6004 output (U1B, pin 7) can swing to the 5 V rail, and the code assumes the Curiosity Nano runs at 5 V so the ADC can read the full range. If the Nano's target voltage were left at its 3.3 V default, the sensor signal would exceed the ADC's reference, saturating the readings and stressing the RA0 pin.

**Change.** Add a resistor divider or a series resistor with a clamp diode between U1B's output and RA0, and explicitly power the Nano from the board's 5 V rail.

**Why.** The sensor reading becomes correct no matter how the Nano's supply is set.

## 7. Improve PCB Layout and Labeling

**Problem.** Several KiCad value fields are wrong: the H-bridge's value is "TestPoint," the Curiosity Nano's is "4k," and the OPB732's is "100k." This makes the BOM and schematic confusing. The test points are also not labeled with their signal names.

**Change.**

* Correct all value fields and add silkscreen labels for every test point (12V, 5V, GND, IR_OUT, FWD, REV) and every connector pin.
* Follow the motor driver datasheet's PCB guidance: add large ground copper areas under the driver's ground pins as a heatsink, and keep the motor supply and ground traces short and wide.
* Place a bulk electrolytic capacitor (for example, 100 µF) near the motor driver's supply pin to absorb motor current spikes.

**Why.** Clear labels speed up assembly and debugging, and better copper and decoupling improve thermal performance and electrical noise.

## Conclusion

Version 1.0 proved the core function of the subsystem: reflective IR detection of a garment and bidirectional motor control of a folding panel. Version 2.0 would mainly bring every component within its ratings (H-bridge, fuse, regulator) and add position feedback, so the panel folds and returns reliably under real loads. It would also standardize the connections between subsystems to make full-system integration simpler.
