---
title: Power Budget
---

# Power Budget

## Overview

A power budget was created to check that the power supply and voltage regulator can safely power every component in my subsystem. Each major electrical component was listed with its supply voltage and absolute maximum current. The components were grouped by power rail (12 V and 5 V) and their currents were totaled. A 25% safety margin was added to each rail. The required current on each rail was then compared with what the MEAN WELL GST60A12-P1J supply and the L7805CV regulator can provide.

![Power Budget Page 1](Screenshot%202026-12-07%20201921.png)

**Figure 1:** Power budget, page 1: major components, 12 V rail, and 5 V rail.

![Power Budget Page 2](Screenshot%202026-12-07%20201931.png)

**Figure 2:** Power budget, page 2: external power source summary.

## Summary of Results

| Power Rail | Source | Load (with 25% margin) | Source Capacity | Remaining |
|:---|:---|:---:|:---:|:---:|
| +12 V motor rail | GST60A12-P1J (12 V, 5 A) | 2,750 mA | 5,000 mA | 2,250 mA |
| +5 V logic rail | L7805CV (5 V, 1.5 A) | 188 mA | 1,500 mA | 1,312 mA |
| Total from 12 V supply | GST60A12-P1J | 2,938 mA | 5,000 mA | 2,062 mA |

## How the Power Budget Was Used

The power budget guided several design decisions:

1. **Choosing the 12 V supply.** The motor's 2.19 A stall current is the largest load in the system. With the 25% margin, the 12 V rail needs 2.75 A in the worst case. This ruled out the 3 A PEAD36B-12-B2, which would have left almost no headroom, and led to the 5 A GST60A12-P1J. The first version of this budget showed the 12 V rail was short on capacity; the final version shows **2.25 A of headroom**.
2. **Choosing the motor.** Using absolute maximum (stall) current instead of running current sized the design for the worst case: a jammed panel or a heavy garment. The FIT0492-A's 2.19 A stall current fits comfortably within the supply.
3. **Checking the 5 V regulator.** The 5 V rail needs only about 188 mA, so the L7805CV's 1.5 A rating is more than enough. Because the regulator is linear, it drops 7 V as heat: about (12 V − 5 V) × 0.188 A ≈ **1.3 W** at worst case. That is why a TO-220 package was chosen, and the regulator should be expected to run warm. A small heatsink is recommended.
4. **Checking the H-bridge.** The H-bridge must carry the motor's full current, so its output-current rating was compared against the 2.19 A stall current.

## Conclusions

* **Both rails are adequately powered.** The 12 V supply has 2.25 A of headroom over the worst-case motor load, and the 5 V regulator uses only about 13% of its rated current.
* **The 12 V supply runs everything.** One adapter supplies both rails and still has about 2.06 A left over, so no second power source is needed.
* **The fuse rating is too low.** The 1 A fuse (F1) is in series with the entire 12 V input, but the worst-case load is 2.75 A. A motor stall, or possibly the motor's startup surge, can blow the fuse. In a revised design, F1 should be a slow-blow fuse rated around 3 A: above the normal load, but below the supply's 5 A limit. This is discussed on the Hardware V2.0 page.
* **The regulator's heat is the main thermal concern.** At about 1.3 W in the worst case, the L7805CV should have a heatsink or more copper area on the PCB.

## Resources

The power budget is available as a [PDF](PowerBudget_final.pdf) and as a [Microsoft Excel spreadsheet](PowerBudget.xlsx).
