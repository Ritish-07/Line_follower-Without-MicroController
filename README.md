# Line Follower (Line Detector): Microcontroller-Free Analog Circuit

A two-channel **optical line detector** built only from analog parts: LDR sensors, a dual comparator (U1) and PNP output stages. There is **no microcontroller and no code**. Two outputs (`OUT A`, `OUT B`) go high depending on which side of the sensor pair the dark line is under, and can drive a motor driver, relay or other logic.

**Author:** Ritish S, PES University (ECE)
**Tool:** KiCad (schematic + PCB) &nbsp;|&nbsp; **Board:** 2-layer, 1.6 mm, through-hole

---

## Table of Contents

1. [Results (images)](#1-results-images)
2. [How it works in one minute](#2-how-it-works-in-one-minute)
3. [Circuit explanation, block by block](#3-circuit-explanation-block-by-block)
4. [Truth table](#4-truth-table)
5. [Component list](#5-component-list)
6. [PCB details](#6-pcb-details)
7. [Setup and calibration](#7-setup-and-calibration)
8. [Design notes and things to verify](#8-design-notes-and-things-to-verify)
9. [Repository structure](#9-repository-structure)

---

## 1. Results (images)

All images are stored in the [`result/`](result/) folder of this repository.

### 1.1 Schematic
[![Schematic](result/schematic.png)](result/schematic.png)

### 1.2 PCB: front copper (F.Cu)
[![PCB front copper](result/pcb_front_copper.png)](result/pcb_front_copper.png)

### 1.3 PCB: back copper (B.Cu)
[![PCB back copper](result/pcb_back_copper.png)](result/pcb_back_copper.png)

### 1.4 PCB: 3D view, front
[![PCB 3D front](result/pcb_3d_front.png)](result/pcb_3d_front.png)

### 1.5 PCB: 3D view, back
[![PCB 3D back](result/pcb_3d_back.png)](result/pcb_3d_back.png)

> The back side carries the **sensing parts** (illumination LEDs and LDRs) so they face the floor. Everything else is on the front.

---

## 2. How it works in one minute

```mermaid
flowchart LR
    LED["Illumination LED"] -- light --> SURF["Floor / line"]
    SURF -- reflected light --> LDR["LDR"]
    LDR --> DIV["Voltage divider (SENSE)"]
    DIV --> CMP["Comparator U1"]
    CMP --> PNP["PNP switch"]
    PNP --> OUT["OUT + indicator LED"]
```

1. An LED shines on the surface under the board.
2. A **white surface reflects more light** onto the LDR, so its resistance is low. A **black line reflects less**, so its resistance is high.
3. The LDR sits in a **voltage divider**, so the change in resistance becomes a change in voltage (`SENSE`).
4. The circuit has **two identical sensing channels (A and B)**. The comparator **compares SENSE_A with SENSE_B**.
5. Whichever channel sees the **darker** surface wins: its PNP transistor turns on and its output goes high.

---

## 3. Circuit explanation, block by block

The schematic is split into five labelled sections.

### 01. Illumination (per channel)

| Channel | Parts | Connection |
|---|---|---|
| A | `R1`, `D1`, `C1` | `VCC → R1 → (D1 ∥ C1) → GND` |
| B | `R4`, `D2`, `C2` | `VCC → R4 → (D2 ∥ C2) → GND` |

- **`D1` / `D2` (LED):** light source that illuminates the surface so the LDR can measure reflection.
- **`R1` / `R4`:** series resistor that limits LED current, `R = (VCC − V_LED) / I_LED`.
- **`C1` / `C2` (polarised capacitor):** sits in parallel with the LED. With the series resistor it forms a small RC filter that smooths the LED supply, so ripple and noise do not flicker the light and disturb the readings. The **+ terminal goes to the VCC side**.

### 02. Sensing (per channel)

| Channel | Parts | Connection |
|---|---|---|
| A | `RV2`, `R7`, `R6` (LDR) | `VCC → RV2 → SENSE_A → R7 → R6 (LDR) → GND` |
| B | `RV1`, `R2`, `R3` (LDR) | `VCC → RV1 → SENSE_B → R2 → R3 (LDR) → GND` |

- **`R6` / `R3` (LDR):** the light sensor. More light means lower resistance.
- **`R7` / `R2`:** fixed resistor in series with the LDR. It limits the minimum resistance of the lower leg, so the voltage cannot collapse completely to 0 V on a bright surface.
- **`RV2` / `RV1` (trimmer potentiometer):** wired as a **variable resistor** (wiper tied to one end). It is the upper leg of the divider and sets the **sensitivity / threshold** of that channel.
- **`SENSE_A` / `SENSE_B`:** the divider midpoints that go to the comparator.

```
SENSE = VCC × (R_fixed + R_LDR) / (R_pot + R_fixed + R_LDR)
```

- **Dark line:** LDR resistance high, so SENSE goes **up**.
- **White surface:** LDR resistance low, so SENSE goes **down**.

### 03. Comparison

`U1` is a dual comparator/op-amp in a DIP-8 package (pins: 1 = OUT A, 2 = IN−, 3 = IN+, 4 = GND, 5 = IN+, 6 = IN−, 7 = OUT B, 8 = VCC). It is wired **cross-coupled with no feedback**:

| Section of U1 | `+` input | `−` input | Output |
|---|---|---|---|
| U1 first half (pin 1) | `SENSE_B` | `SENSE_A` | goes **low** when `SENSE_A > SENSE_B` |
| U1 second half (pin 7) | `SENSE_A` | `SENSE_B` | goes **low** when `SENSE_B > SENSE_A` |

Because the two halves compare the same two voltages in opposite directions, the outputs are **complementary**: the comparison decides "line nearer A" or "line nearer B". `U1` is powered from the single supply (pin 8 to VCC, pin 4 to GND).

### 04. Output drivers (per channel)

| Channel | Chain | Output |
|---|---|---|
| A | `U1 pin 1 → R5 → Q1 → D4 →` `OUT_A` (`R9 + D3` indicator, `J1`) | `J1` pin 1 |
| B | `U1 pin 7 → R8 → Q2 → D5 →` `OUT_B` (`R10 + D6` indicator, `J2`) | `J2` pin 1 |

- **`R5` / `R8`:** base resistor, limits the PNP base current.
- **`Q1` / `Q2` (PNP, TO-92):** a **high-side switch**. The emitter is tied to VCC and the collector feeds the output. The PNP turns **on when its base is pulled low** by the comparator, so the output rises to roughly VCC.
- **`D4` / `D5` (diode, DO-41):** in series with the output (anode at the collector, cathode at the output). It **blocks reverse current** from the connected load back into the transistor.
- **`R9` + `D3` / `R10` + `D6`:** a resistor and LED from the output to GND. This is the **status indicator**: the LED lights when that output is active.
- **`J1` / `J2` (JST-EH 2-pin):** pin 1 = output signal, pin 2 = GND. Connect these to a motor driver, relay driver or any logic input.

### 05. Switched supply

- **`J4` (JST-EH 2-pin, SUPPLY):** pin 1 = battery positive, pin 2 = battery negative / GND.
- **`SW1` (SPDT slide switch):** used as an **ON/OFF switch**. J4 pin 1 goes to one throw, the centre (common) pin feeds the **VCC** rail, and the other throw is left unconnected.
- **PWR_FLAGs:** KiCad markers that tell the electrical-rules check where power comes from. They are not physical parts.

---

## 4. Truth table

"Darker" means the channel whose LDR sees less reflected light (the line is under that sensor).

| Surface seen | SENSE voltages | `OUT_A` | `OUT_B` | Indicators |
|---|---|---|---|---|
| Line under **A** (A darker) | `SENSE_A > SENSE_B` | **HIGH** | LOW | `D3` ON |
| Line under **B** (B darker) | `SENSE_B > SENSE_A` | LOW | **HIGH** | `D6` ON |
| Both equal (e.g. both on white or both on black) | `SENSE_A ≈ SENSE_B` | undefined (depends on trim and noise) | undefined | may flicker |

The trimmers `RV1` / `RV2` are used to balance the two channels so the "equal" case behaves predictably.

---

## 5. Component list

Values are shown as `TBD` in the design files because they were not recorded. Fill in the **Value** column with the parts you actually fitted.

| Ref | Part | Value | Footprint | Role |
|---|---|---|---|---|
| R1, R4 | Resistor | _TBD_ | Axial DIN0309, 12.7 mm pitch | Illumination LED current limit |
| R2, R7 | Resistor | _TBD_ | Axial DIN0309, 12.7 mm pitch | Series resistor in LDR leg |
| R5, R8 | Resistor | _TBD_ | Axial DIN0309, 12.7 mm pitch | PNP base resistor |
| R9, R10 | Resistor | _TBD_ | Axial DIN0309, 12.7 mm pitch | Indicator LED current limit |
| R3, R6 | LDR (photoresistor) | _TBD_ | 10 × 8.5 mm, 7.6 mm pitch (back side) | Light sensors |
| RV1, RV2 | Trimmer potentiometer | _TBD_ | Runtron RM-063, horizontal | Sensitivity / threshold adjust |
| C1, C2 | Electrolytic capacitor | _TBD_ | Radial D6.3 mm, 2.5 mm pitch | LED supply smoothing |
| D1, D2 | LED 5 mm | LED | LED_D5.0mm (back side) | Surface illumination |
| D3, D6 | LED 5 mm | LED | LED_D5.0mm | Output status indicators |
| D4, D5 | Diode | _TBD_ | DO-41, 10.16 mm pitch | Output blocking diode |
| Q1, Q2 | PNP transistor | _TBD_ | TO-92 | High-side output switch |
| U1 | Dual comparator / op-amp | _unverified_ | DIP-8 | Comparison stage |
| J1, J2 | JST-EH 2-pin | OUT A / OUT B | B2B-EH-A, 2.5 mm | Output connectors |
| J4 | JST-EH 2-pin | SUPPLY | B2B-EH-A, 2.5 mm | Power input |
| SW1 | SPDT switch | SPDT | Centre-common footprint | Power ON/OFF |

**Total:** 27 components.

---

## 6. PCB details

| Item | Detail |
|---|---|
| Board size | approx. **95.4 mm × 51.2 mm** |
| Layers | 2 (F.Cu and B.Cu), thickness 1.6 mm |
| Technology | Through-hole only, **no vias** |
| Track width | 0.5 mm |
| Design rules | min clearance 0.2 mm, min track 0.2 mm |
| Net classes | `Default` (0.25 mm) and `Power` (0.5 mm, for VCC and GND) |
| Copper fill | Zones on both front and back layers |
| Top side | Power, comparator, output stages, trimmers, connectors, indicators |
| Bottom side | Illumination LEDs `D1`, `D2` and LDRs `R3`, `R6` (face the floor) |

---

## 7. Setup and calibration

1. Connect a battery to **J4** (pin 1 = +, pin 2 = −). Check the voltage against the limits of `U1`, the LEDs and the transistors first.
2. Turn **SW1** on. The illumination LEDs `D1` and `D2` should light.
3. Hold the board at the working height above a **plain white surface**. Adjust `RV1` and `RV2` until both channels respond the same way.
4. Move the sensors over the **black line**. The output on the side of the line should go high and its indicator LED (`D3` or `D6`) should light.
5. Re-trim `RV1` / `RV2` if the response is lopsided. Ambient light affects LDRs, so calibrate in the lighting where it will run.
6. Connect `J1` and `J2` to the motor driver or load.

---

## 8. Design notes and things to verify

- **Values are not recorded.** The schematic was reconstructed from the board and copper views, and its title block marks `U1` and the component values as unverified. Confirm each value on the real board before ordering or rebuilding.
- **Confirm the marking on `U1`.** The pinout matches LM358 and LM393 (both share the same DIP-8 pin functions). The output stage works cleanly with an **open-collector comparator (LM393 type)**. A standard LM358 output only swings up to about 1.5 V below VCC when high, which can leave the PNP partly on. Check the actual chip and, if needed, use a rail-to-rail part or an open-collector comparator.
- **PNP pinout:** the symbol assumes C-B-E. Check your transistor's datasheet pin order against the TO-92 footprint.
- **No hysteresis:** the comparators have no feedback, so outputs can flicker when both sensors see the same brightness.
- **Supply voltage is not specified** in the design files. Choose it within the ratings of all parts.
- **Diode drop:** `D4` / `D5` reduce the output voltage slightly (about 0.7 V for a silicon diode, less for a Schottky).

---

## 9. Repository structure

```text
.
├── README.md
├── Line_follower/
│   ├── LineDetector.kicad_pro     # KiCad project
│   ├── LineDetector.kicad_sch     # Schematic
│   └── LineDetector.kicad_pcb     # PCB layout
└── result/
    ├── schematic.png
    ├── pcb_front_copper.png
    ├── pcb_back_copper.png
    ├── pcb_3d_front.png
    └── pcb_3d_back.png
```

> **Image links:** the paths are relative (`result/...`), so they work automatically on GitHub as long as the folder name and file names match exactly (GitHub is case-sensitive).