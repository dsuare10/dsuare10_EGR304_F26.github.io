---
title: Bill of Materials
tags:
- BOM
- Components
---

# Bill of Materials

## Overview

The Bill of Materials (BOM) lists every electrical and electromechanical component on my subsystem's final PCB, plus the off-board motor and power supply. Quantities, values, and reference designators match the final KiCad schematic and PCB. Every component is listed, including parts taken from the Peralta 109 lab inventory, which are shown with a unit cost of "On Hand." The parts bought specifically for this subsystem are summarized in [Components Requiring Purchase](#components-requiring-purchase).

## Bill of Materials

| **Part Name/Description** | **Qty** | **Unit Cost** | **Total Cost** | **Manufacturer** | **Manufacturer # / Value** | **Vendor Link** | **Datasheet Link** | **Schematic Reference Designators** |
|:---|:---:|:---:|:---:|:---|:---|:---|:---|:---|
| 12 V, 50 RPM DC Gearmotor | 1 | $11.90 | $11.90 | DFRobot | FIT0492-A | [DigiKey](https://www.digikey.com/en/products/detail/dfrobot/FIT0492-A/7087165) | [Datasheet](https://media.digikey.com/pdf/Data%20Sheets/DFRobot%20PDFs/FIT0492-A_Web.pdf) | M2 |
| 12 V, 5 A, 60 W AC/DC Power Supply | 1 | $19.40 | $19.40 | MEAN WELL | GST60A12-P1J | [DigiKey](https://www.digikey.com/en/products/detail/mean-well-usa-inc/GST60A12-P1J/7703712) | [Datasheet](https://www.meanwell.com/Upload/PDF/GST60A/GST60A-SPEC.PDF) | External (connects to J1) |
| Reflective IR Sensor | 1 | $4.61 | $4.61 | TT Electronics/Optek | OPB732 | [DigiKey](https://www.digikey.com/en/products/detail/tt-electronics-optek-technology/OPB732/1637069) | Datasheet on DigiKey page | U3 |
| PIC18F57Q43 Curiosity Nano Development Board | 1 | On Hand | $0.00 | Microchip Technology | EV40C78A (PIC18F57Q43 Curiosity Nano) | Peralta 109 | [Datasheet](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/DataSheets/PIC18F27-47-57Q43-Data-Sheet-40002147.pdf) | PIC18F57Q43_CuriosityNano_DS1 |
| H-Bridge Motor Driver | 1 | On Hand | $0.00 | Fairchild Semiconductor (onsemi) | FAN8011N | Peralta 109 | Lab-provided datasheet | FAN8011N_DS2 |
| Quad Rail-to-Rail Operational Amplifier, 14-DIP | 1 | On Hand | $0.00 | Microchip Technology | MCP6004-I/P | [DigiKey](https://www.digikey.com/en/products/detail/microchip-technology/MCP6004-I-P/523060) | [Datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/MCP6001-1R-1U-2-4-1-MHz-Low-Power-Op-Amp-DS20001733L.pdf) | U1 |
| 5 V, 1.5 A Linear Voltage Regulator, TO-220 | 1 | On Hand | $0.00 | STMicroelectronics | L7805CV | [DigiKey](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805CV/585964) | [Datasheet](https://www.st.com/resource/en/datasheet/l78.pdf) | U2 |
| DC Barrel Jack with Switch | 1 | On Hand | $0.00 | CUI Devices | PJ-102AH | Peralta 109 | N/A | J1 |
| PCB Fuse Holder | 1 | On Hand | $0.00 | Keystone Electronics | 4628 | Peralta 109 | N/A | F1 (holder) |
| 1 A Fuse | 1 | On Hand | $0.00 | Generic | 1 A | Peralta 109 | N/A | F1 |
| 8-Pin Header Connector, 2.54 mm | 2 | On Hand | $0.00 | Generic | Conn_01x08 | Peralta 109 | N/A | J2, J4 |
| Red LED | 1 | On Hand | $0.00 | Generic | Red LED | Peralta 109 | N/A | D1 |
| Pushbutton Switch | 2 | On Hand | $0.00 | Generic | SW_DPST | Peralta 109 | N/A | SW2, SW3 |
| 10 kΩ Potentiometer | 1 | On Hand | $0.00 | Generic | 10 kΩ | Peralta 109 | N/A | RV1 |
| 220 kΩ Resistor, 1/4 W | 2 | On Hand | $0.00 | Generic | 220 kΩ, 1/4 W | Peralta 109 | N/A | R4, R7 |
| 100 kΩ Resistor, 1/4 W | 2 | On Hand | $0.00 | Generic | 100 kΩ, 1/4 W | Peralta 109 | N/A | R1, R8 |
| 10 kΩ Resistor, 1/4 W | 2 | On Hand | $0.00 | Generic | 10 kΩ, 1/4 W | Peralta 109 | N/A | R2, R3 |
| 4 kΩ Resistor, 1/4 W | 1 | On Hand | $0.00 | Generic | 4 kΩ, 1/4 W | Peralta 109 | N/A | R9 |
| 1 kΩ Resistor, 1/4 W | 3 | On Hand | $0.00 | Generic | 1 kΩ, 1/4 W | Peralta 109 | N/A | R5, R6, R10 |
| 220 Ω Resistor, 1/4 W | 1 | On Hand | $0.00 | Generic | 220 Ω, 1/4 W | Peralta 109 | N/A | R11 |
| 0.33 µF Capacitor, 25 V | 1 | On Hand | $0.00 | Generic | 0.33 µF, 25 V | Peralta 109 | N/A | C4 |
| 0.1 µF Capacitor, 25 V | 2 | On Hand | $0.00 | Generic | 0.1 µF, 25 V | Peralta 109 | N/A | C1, C2 |
| 0.1 µF Capacitor, 10 V | 2 | On Hand | $0.00 | Generic | 0.1 µF, 10 V | Peralta 109 | N/A | C3, C5 |
| PCB Test Point | 6 | On Hand | $0.00 | Generic | TestPoint, THT 2.0 mm | Peralta 109 | N/A | TP1, TP2, TP3, TP4, TP5, TP6 |
| **Total** | | | **$35.91** | | | | | |

## Components Requiring Purchase

Most components came from the Peralta 109 lab inventory. The following components were purchased for the subsystem:

| **Part Name/Description** | **Qty** | **Unit Cost** | **Total Cost** | **Manufacturer** | **Manufacturer #** | **Vendor Link** |
|:---|:---:|:---:|:---:|:---|:---|:---|
| 12 V, 50 RPM DC Gearmotor | 1 | $11.90 | $11.90 | DFRobot | FIT0492-A | [DigiKey](https://www.digikey.com/en/products/detail/dfrobot/FIT0492-A/7087165) |
| 12 V, 5 A, 60 W AC/DC Power Supply | 1 | $19.40 | $19.40 | MEAN WELL | GST60A12-P1J | [DigiKey](https://www.digikey.com/en/products/detail/mean-well-usa-inc/GST60A12-P1J/7703712) |
| Reflective IR Sensor | 1 | $4.61 | $4.61 | TT Electronics/Optek | OPB732 | [DigiKey](https://www.digikey.com/en/products/detail/tt-electronics-optek-technology/OPB732/1637069) |
| **Total Purchase Cost** | **3** | | **$35.91** | | | |

The total purchase cost of **$35.91** is within the team's $60 per-subsystem budget.
