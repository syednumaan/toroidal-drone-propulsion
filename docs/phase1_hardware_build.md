# Phase 1: Hardware Scoping, Frame Assembly & Troubleshooting Log

This document records the hardware selection, assembly steps, compatibility issues, and lessons learned during **Phase 1** of the **7-inch Mark4 toroidal propeller** project.

## 1. Locked-In Design Targets
- **Estimated All-Up Weight (AUW):** ~750–800 g (0.75–0.80 kg)
- **Propeller Diameter ($D$):** 7.0" (177.8 mm)
- **Target Hover Thrust ($T_{\text{hover}}$):** ~2.0 N (~200 gf) per rotor
- **Design Max Thrust ($T_{\max}$):** $\ge 5.0\text{ N}$ (~510 gf) per rotor
- **Operating RPM Window (3S / 11.1 V, 1300KV):** ~5,000–10,000 RPM loaded (ANSYS sweep at 5,000 / 7,000 / 9,000 RPM)
- **Core Rule:** All comparisons against commercial 7" baselines (e.g., APC 7×4E / Gemfan 7042 2-blade; HQProp 7×4×3 / Gemfan 7040 3-blade) are performed **at equal thrust**, not equal RPM or throttle.

## 2. Core Hardware List
| Component | Specification | Status / Notes |
| :--- | :--- | :--- |
| **Frame** | Mark4 7" 295 mm 3K Carbon Fiber (5 mm arms) | Stiff chassis for cleaner acoustic/vibration data |
| **Flight Stack** | SpeedyBee F405 V5 (STM32F405, ICM-42688-P IMU, 16 MB Blackbox) + OX32 55A 4-in-1 ESC | Supports 3S–6S, Bidirectional DShot, Bluetooth tuning |
| **Motors (×4)** | D2830-8 1300KV (12N14P, 3.175 mm smooth shaft, 16×19 mm mount) | Fixed-wing motor; requires collet management |
| **Battery** | ABSD 3S 2200 mAh LiPo (11.1 V nominal) | Verify C-rating (notes said 80C; listing showed 30C / 66 A continuous) |
| **Radio Link** | RadioMaster Pocket + 2.4 GHz ELRS Receiver | Requires 2× 18650 cells; receiver wires to UART2 |
| **Charger** | iMAX B6 DC Charger | Needs external 12–15 V, 5 A (60 W) DC PSU |
| **Thrust Stand** | 5 kg load cell + HX711 amplifier + Arduino/ESP32 | CSV logging for steady-state hover averaging |

## 3. Assembly Notes & Problems Encountered

### Problem 1: Loose Press Nuts & Missing Chamfer on Bottom Plate
- **Issue:** The Mark4 7" kit arrived without press nuts pre-installed in the carbon fiber (they were loose in the hardware bag). Only the **top plate** was chamfered/countersunk, while the **bottom plate** was flat on both sides.
- **Solution:**
  - Identified the press-nut holes by CNC drill diameter (**~4.0–4.2 mm** wide holes for press nuts vs. **~3.1–3.2 mm** standard pass-through screw holes). Never force a press nut into a 3.1 mm hole.
  - Followed the **opposite-side rule**: the screw enters from the bottom/underside, and the press nut seats on the opposite (inside/top) face so tightening pulls the flange *into* the carbon rather than pulling it out.
  - Seated the press nuts using the **bolt-pull method** (long M3 screw + rigid spare aluminum standoff/metal washer) instead of hammering, which can delaminate the carbon weave.
- **Mark4 7" Bottom-to-Top Stack-Up:**
  1. Small arm-clamping cleat plate (bottom-most)
  2. 4× 5 mm carbon arms
  3. Main bottom plate (30.5×30.5 mm center stack holes + standoff mounts)
  4. Top plate (chamfered side facing up, secured with 8× M3×8 mm countersunk screws)

### Problem 2: Curvy/Soft Washers from FC Accessory Bag
- **Issue:** Unsure whether the washers included in the SpeedyBee F405 V5 bag could be used to seat the frame's press nuts.
- **Solution:** Those are soft **M3 black silicone washers** meant for vibration-isolating the flight controller stack on the 30.5×30.5 mm bolts—**not** for pressing metal nuts into carbon fiber (silicone squishes/tears under clamping load, and wavy metal spring washers can gouge the weave). Used a spare **rigid aluminum standoff** from the frame kit to pull the press nuts flush instead.

### Problem 3: Fixed-Wing Motors (D2830-8) on a Quadcopter Frame
- **Issue:** The D2830-8 motors were already purchased, but they are airplane motors with a **16×19 mm** bolt pattern (awkward on Mark4's 16×16 / 19×19 mm slots) and **smooth 3.175 mm shafts** using friction-fit aluminum bullet collets instead of M5 threaded shafts + nyloc nuts.
- **Risks Identified:**
  - *Acoustic/Vibration:* Collet axial runout (wobble) injects 1P/2P harmonics into frame and mic data.
  - *Safety:* Right-hand-threaded bullet collets can spin loose on two opposite motors under sudden active braking (Damped Light).
- **Mitigations Applied:**
  - Mounted with **M3×8 mm** screws + blue threadlocker (checked clearance from copper windings).
  - Slid collets as close to the motor bell as possible (~1–2 mm gap) to minimize wobble.
  - Planned a **runout check** to reserve the straightest motor + collet pair for the Phase 5 static thrust stand.
  - Softening active braking ("Damped Light") in OX32 ESC settings and applying blue threadlocker on collet cone threads for Phase 6 flights.
  - *Next Step:* Measure exact **collet shank outer diameter** with digital calipers (~5.86–6.0 mm typical) to lock the CAD hub bore in Phase 2.

### Problem 4: Motor-to-FC Wiring & High-Current 3-Pin Connectors
- **Issue:** Initially looked for a 3-pin connector to wire the motors straight to the flight controller.
- **Correction:** Motors wire to the **OX32 55A 4-in-1 ESC** pads (`M1–M4`), not the FC. The FC connects to the ESC via the included 10-pin SH1.0 cable.
- **Connector Choice:** Avoid thin JST/Dupont connectors (1–3 A rating—will melt under ~28–34 A peak draw). Use **Amass MR30** (polarized 3-pin, 30 A continuous / 40 A burst) or **3.5 mm gold bullet connectors** (60 A headroom + heat shrink) on short 16–18 AWG ESC pigtails for easy motor swaps onto the Phase 5 thrust stand.

### Problem 5: Motor Encoders vs. RPM Telemetry
- **Issue:** Checked whether the D2830-8 motors have built-in encoders.
- **Resolution:** They are standard 3-wire **sensorless** brushless outrunners (no internal encoders/Hall sensors). Exact mechanical RPM is tracked instead via **Bidirectional DShot** in Betaflight/OX32 (`Motor Poles = 14`), plus an optional non-contact optical/laser tachometer on the Phase 5 bench stand. (External magnetic encoders like AS5600 are only needed for active phase-control synchrophasing.)

## 4. Flight Controller Upgrade Notes (SpeedyBee F405 V5 vs. Previous F450 Setup)
- **Layout:** Integrated 55A 4-in-1 ESC + FC via single 10-pin cable (replaces separate PDB + 4 arm ESCs).
- **IMU:** Upgraded from I2C `MPU6050` to SPI **`ICM-42688-P`** on a dedicated low-noise LDO—gives much cleaner vibration spectra for rotor harmonic comparisons.
- **Protocol:** Digital **DShot300/600 + Bidirectional DShot** (no manual PWM throttle-range calibration required; live RPM telemetry built in).
- **Logging:** Onboard **16 MB Blackbox flash** configured at 1–2 kHz with `GYRO_SCALED` debug mode for raw vibration + RPM logging.
- **Interface:** Built-in ESP32 Bluetooth (SpeedyBee App) + USB-C running Betaflight 4.5.2 (supports INAV/ArduPilot later).

## 5. Remaining Small Items Before Phase 2/5
- [ ] Caliper measurement of D2830-8 collet shank OD
- [ ] 2× 18650 batteries (RadioMaster Pocket) & 12–15 V / 5 A DC power supply (iMAX B6)
- [ ] Commercial 7" baseline propellers (2-blade & 3-blade)
- [ ] HX711 amplifier + Arduino/ESP32 + calibration weight for load cell
```[cite: 1]

---

Once you commit this file, you'll have a clean record of Phase 1 on GitHub. Do you want me to draft **`hardware/bom.csv`** or **`docs/literature_review.md`** next so you can upload those the same way?
