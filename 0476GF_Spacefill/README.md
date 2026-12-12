# Dell Precision 7560 GPU card (LS-K622P) — power architecture notes

Reverse-engineered power tree for the removable GPU card from a **Dell Precision 7560**: Compal board `GDB55 LS-K622P`, T1200 variant (Dell P/N `476CF`). Built from top markings only — no schematic or boardview yet. Items marked **(inferred)** still need confirming on the board.

The same PCB is also built as the **RTX A2000** variant (Dell P/N `G48JY`, GPU `QN20-P3-A1`). That's why the VRM is oversized for a T1200: the board is laid out for the bigger GPU.

## Board identification

| Marking | Part | Notes |
|---|---|---|
| `LS-K622P` | Compal `GDB55` GPU card, Dell Precision 7560 | Dell P/N `476CF` (T1200) / `G48JY` (RTX A2000) |
| `QN20-P1-A1`, `TW 2137A1` | NVIDIA T1200 laptop GPU (Turing, 4 GB) | `TW` = packaged in Taiwan, `2137` = 2021 week 37 |
| `PCB179.M00` | Board / revision ID | Not found in public sources |
| `D9WCW`, `IMA77` | Micron MT61K256M32JE-14:A | 8 Gb GDDR6, x32, 14 Gbps, 180-ball FBGA. `IMA77` is a lot/trace code. Expect 4 chips (4 GB). A2000 cards have been seen with Samsung/Hynix memory instead |

## Power tree

```mermaid
flowchart TD
    VIN["Input from 7560 motherboard<br/>via card connector"]
    MON["NCP45492<br/>input V/I shunt monitor"]
    VIN -.- MON

    VIN --> CORE["NVVDD core VR<br/>NCP81611 + 4× NCP303160"]
    VIN --> MEM["Memory VR (inferred)<br/>NCP81276 + 1× NCP302045"]
    VIN --> AUX["Aux bucks<br/>2× Silergy SY8386RHC"]

    CORE --> GPU["GPU core<br/>4 phases, PWM_VID"]
    MEM --> FB["GDDR6 FBVDD<br/>4× D9WCW, ~1.35 V"]
    AUX --> MISC["2 misc GPU rails<br/>set by FB dividers"]
```

## Power ICs

| Qty | Part | Function | Package |
|---|---|---|---|
| 1 | onsemi NCP81611 | 4/3/2/1-phase buck controller, PWM_VID + I2C, NVIDIA OVR4i+ | QFN40 5×5 |
| 4 | onsemi NCP303160 | Integrated driver + MOSFETs (DrMOS), 60 A avg, current monitor | PQFN-39 |
| 1 | onsemi NCP81276 | 4/3/2/1-phase buck controller, PWM_VID + I2C, NVIDIA OVR4+ | QFN40 5×5 |
| 1 | onsemi NCP302045 | Integrated driver + MOSFETs, 45 A avg, up to 2 MHz | PQFN-31 5×5 |
| 1 | onsemi NCP45492 | 4-channel bus voltage + high-side current shunt monitor, 26 V | QFN-32 4×4 |
| 2 | Silergy SY8386RHC | 6 A, 4.5–24 V in sync buck, integrated FETs. Top mark `eHxyz` (`eH` = device, `xyz` = year/week/lot) | QFN2.5×2.5-16 |

## Rails

### NVVDD — GPU core
- NCP81611 drives 4 phases, one NCP303160 per phase.
- The GPU sets the voltage over PWM_VID; the controller also talks I2C.
- Typical failure: a shorted NCP303160 (high side to switch node) or a shorted GPU.

### FBVDD — GDDR6 memory (inferred)
- NCP81276 runs single-phase (PWM2–4 unused), driving one NCP302045.
- The NCP302045 has no IMON, so current sense is most likely inductor DCR into the controller's CS pins.
- The T1200 is Turing, which has no separate MSVDD rail, so FBVDD is the most likely job for this regulator.

### Aux rails — 2× SY8386RHC
- Both are the same part; each one's output voltage is set by its FB divider, so they're interchangeable for repair.
- Pinout check: pin 1 = BS (0.1 µF to LX), pins 2–4 = IN, exposed pad = GND.
- Do **not** substitute the SY8386**B** — same package, different pinout (LDO, EN2, fixed 3.3 V).

### Input monitoring — NCP45492
- Measures input rail voltage/current through shunts for GPU power capping.
- A fault here can cause throttling or no-boot with all rails measuring fine.

## Verification checklist

- [x] Identify board: Dell Precision 7560 GPU card, `GDB55 LS-K622P`, T1200 variant
- [ ] Count memory packages (expect 4)
- [ ] Measure NCP81276 rail output powered — ~1.35 V confirms FBVDD; ~0.6–1.0 V points to a GPU rail (MSVDD)
- [ ] Continuity from NCP302045 inductor output to decoupling caps at each D9WCW (~0 Ω)
- [ ] Trace NCP81276 VSP/VSN remote-sense lines to their landing point (memory array vs under GPU)
- [ ] Measure both SY8386RHC outputs / FB dividers and label the aux rails
- [ ] Unpowered resistance-to-ground on every output; compare rails against each other
- [ ] Source a boardview/schematic: search `GDB55 LS-K622P` (Compal naming) on badcaps and repair-schematic sites
- [ ] Identify the input rail on the card connector (system rail from the 7560 motherboard)

## Fault-finding notes

- **Shorted rail:** lift the inductor. Short stays on the output side → load (memory, GPU, or caps). Short moves to the switch node → the power stage / buck.
- **D9WCW replacement:** match the `-14` speed grade. `D9WCR` is MT61K256M32JE-12:A — a different speed grade, not a drop-in unless the VBIOS runs memory at that speed. Needs a 180-ball GDDR6 stencil.

## References

- NCP303160: https://www.onsemi.com/products/power-management/integrated-driver-mosfet/ncp303160
- NCP81611: https://www.onsemi.com/products/power-management/dc-dc-power-conversion/controllers/ncp81611
- NCP302045: https://www.onsemi.com/products/power-management/integrated-driver-mosfet/ncp302045
- NCP45492: https://www.onsemi.com/products/power-management/voltage-references-supervisors/voltage-supervisors/ncp45492
- NCP81276 datasheet: https://www.scribd.com/document/694338119/NCP81276-D
- SY8386 datasheet (top mark `eHxyz`): https://www.budgetelectronica.nl/download/SY8386RHC-datasheet.pdf
- D9WCW → MT61K256M32JE-14:A: https://www.gpufix.de/en/d9wcw.html
- QN20-P1-A1 = T1200 mobile: https://www.fusionww.com/shop/product/4272414/QN20-P1-A1
- LS-K622P = Precision 7560 GPU card (476CF T1200 / G48JY A2000): https://www.ebay.co.uk/itm/404509992838
- GDB55 LS-K622P A2000 variant (QN20-P3-A1): https://www.ascendtech.com/products/dell-precision-7560-video-card-g48jy/vcltpdell0g48jy
- Precision 7560 GPU spec (T1200, 4 GB GDDR6): https://www.dell.com/support/manuals/en-us/precision-15-7560-laptop/precision_7560_specs/gpu-discrete?guid=guid-533863ff-d117-4aed-8806-66f4ce463730&lang=en-us
