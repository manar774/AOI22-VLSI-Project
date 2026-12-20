# AOI22 CMOS Gate: Schematic, Layout, DRC, LVS and Post-Layout Simulation

Course project for **ECE 424: VLSI Technology** (Fall 2026)
Ain Shams University, Faculty of Engineering, iCHEP COMM Program

- **Student:** Manar Saber Abdelrahim (22P0125)
- **Supervised by:** Prof. Sameh Ibrahim, Eng. Omar Ragab

The full report is in [`docs/AOI22_Report.pdf`](docs/AOI22_Report.pdf).

## Overview

The project gives a symbolic (stick) layout of a CMOS gate. The work was:

1. Extract the transistor schematic from the symbolic layout.
2. Size the transistors with Wp/Wn = 2.
3. Draw the schematic and the layout in Cadence Virtuoso.
4. Pass DRC and LVS with Mentor Calibre.
5. Bonus: extract the parasitics and compare pre-layout and post-layout simulation.

The gate is a 2-2 AND-OR-INVERT gate (AOI22):

```
Q = NOT( A·B + C·D )
```

- **Pull-down:** A and B NMOS in series, in parallel with C and D NMOS in series.
- **Pull-up:** C and D PMOS in parallel (VDD to node X), in series with A and B PMOS in parallel (X to Q).

## Tools and process

| Item | Used |
|---|---|
| Design kit | TSMC 65 nm (`tsmcN65`), 1P7M |
| Schematic and layout | Cadence Virtuoso IC617 (Layout XL) |
| DRC / LVS / PEX | Mentor Calibre v2014.1 (nmDRC, nmLVS, xRC) |
| Simulation | Cadence Spectre (ADE L), models `crn65gplus_2d5_lk_v1d0.scs`, section `tt` |

## Transistor sizes

| Device | Cell | W | L | Fingers |
|---|---|---|---|---|
| NMOS (4) | `nch` | 0.6 µm | 60 nm | 1 |
| PMOS (4) | `pch` | 1.2 µm | 60 nm | 1 |

Each conducting path has two transistors in series, so each transistor is twice the width of a minimum inverter (Wn = 0.3 µm, Wp = 0.6 µm). This gives the same worst-case drive and keeps Wp/Wn = 2.

## Results

| Check | Result |
|---|---|
| DRC | 0 results (1516 rule checks; chip-level density, seal-ring, ESD and floating-gate checks turned off for a stand-alone cell) |
| LVS | CORRECT (7 ports, 10 nets, 4 NMOS + 4 PMOS, 0 unmatched) |
| PEX | 430 parasitic elements (188 R, 242 C) |
| Functional test | Output matches the truth table for all 16 input combinations, pre-layout and post-layout |

Delay test (A switching, B = 1, C = 1, D = 0, VDD = 1.0 V, 10 fF load, typical corner):

| Quantity | Pre-layout | Post-layout | Change |
|---|---|---|---|
| tpHL | 32.28 ps | 36.00 ps | +11.5% |
| tpLH | 38.53 ps | 44.72 ps | +16.1% |
| tf (90–10%) | 57.96 ps | 61.69 ps | +6.4% |
| tr (10–90%) | 75.47 ps | 85.04 ps | +12.7% |

## Repository structure

```
.
├── README.md
├── cds.lib                      Cadence library definition (VLSI_PROJECT only)
├── docs/
│   └── AOI22_Report.pdf         Full project report
├── VLSI_PROJECT/                Cadence library
│   ├── AOI22/                   schematic, symbol, layout, calibre (extracted) views
│   ├── AOI22_tb/                delay test bench (schematic + config)
│   └── AOI22_tb_func/           functional test bench, all 16 input combinations
└── reports/                     verification outputs
    ├── AOI22.drc.summary        DRC summary (0 results)
    ├── AOI22.drc.results        DRC results database
    ├── AOI22.lvs.report         LVS report (CORRECT)
    ├── AOI22.lvs.report.ext     LVS extraction report
    ├── AOI22.sp                 layout netlist from LVS
    ├── AOI22.src.net            schematic netlist
    ├── AOI22.pex.netlist        extracted netlist with parasitics
    ├── AOI22.pex.report         PEX report (capacitance per net)
    └── AOI22.gds                layout in GDSII
```

## How to open

1. Copy `VLSI_PROJECT` next to your Cadence working directory.
2. Add `DEFINE VLSI_PROJECT ./VLSI_PROJECT` to your `cds.lib`.
3. The TSMC 65 nm library (`tsmcN65`) must also be defined in `cds.lib`. It is **not** included here, because the PDK is licensed.
4. Start Virtuoso and open `VLSI_PROJECT / AOI22 / layout` or `schematic`.
5. For simulation, open `AOI22_tb / config` or `AOI22_tb_func / config` and launch ADE L. In the Hierarchy Editor, set AOI22 to `schematic` for pre-layout or `calibre` for post-layout.
