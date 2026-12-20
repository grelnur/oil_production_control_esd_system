# Process Control and ESD System for a Mini Oil Production Facility

AutoCAD Electrical 2027 final project — Elnur Gadirli, Baku Higher Oil School, Process Automation Engineering, Group PAE 22.1.

The project is a complete drawing set for the process control and emergency shutdown (ESD) system of a small oil production facility: a wellhead with surface and subsurface safety valves, a three-phase separator, a flare system, an export pump with fiscal metering, and a chemical injection package. Every symbol is inserted from the AutoCAD Electrical libraries, the parametric PLC module tool or two custom symbols built for the project, so all devices appear in the generated reports.

## Drawing set

| Sheet | Drawing | Content |
|---|---|---|
| 01 | `01_COVER` | Cover sheet with the PLC I/O address list, component list and bill of materials (AutoCAD Electrical reports) |
| 02 | `02_PID_SEP` | P&ID – wellhead, inlet ESD valve, separator V-100, flare and instruments |
| 03 | `03_PID_EXP` | P&ID – export pump P-101, fiscal metering, chemical injection |
| 04 | `04_HYD_WHCP` | Hydraulic schematic – wellhead control panel WHCP-01 |
| 05 | `05_PNEU_ACT` | Pneumatic schematic – ESD, blowdown and shutdown valve actuators |
| 06 | `06_ELEC_PWR` | Electrical – P-101 star-delta starter, power and control circuits |
| 07 | `07_ELEC_CTRL` | Electrical – DOL feeders, control transformer, 24 V DC supply, ESD trip circuit |
| 08 | `08_PLC_IN` | PLC inputs – Siemens S7-1200 SM 1221 DI16 and SM 1231 AI8 |
| 09 | `09_PLC_OUT` | PLC outputs – Siemens S7-1200 SM 1232 AQ4 and SM 1222 DQ8 |

## Repository contents

- `drawings/` – the AutoCAD Electrical project (`Elnur_Gadirli_final.wdp`) and the nine drawings. Open the `.wdp` in the Project Manager to load the whole set.
- `custom_symbols/` – the two symbols created for the project: `HXT1_2W_XMTR` (two-wire 4–20 mA transmitter) and `HIP1_POSITIONER` (I/P valve positioner).
- `reports/` – reports exported to Excel: bill of materials, component lists (electrical, P&ID, hydraulic, pneumatic) and the PLC I/O list.
- `docs/` – the project report (Word) and the presentation (PowerPoint).
- `pictures/` – images of each sheet.

## Design highlights

- Fail-safe ESD logic: the ESD relay is energised when the plant is healthy, and a trip removes electrical, hydraulic or pneumatic energy to drive every valve to its safe position.
- 2-out-of-3 voting on separator pressure (PT-105A/B/C) for the high-high pressure trip.
- Manufacturer and catalog numbers for the electrical devices taken from the AutoCAD Electrical catalog database, so the generated bill of materials lists real, orderable parts.

![Cover sheet](pictures/01_COVER.png)
