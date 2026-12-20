# SG-SGPB Design Status Report

**Project:** SpiderGwen Power Board (SG-SGPB)
**Tool:** KiCad 10.0
**Last updated:** 2026-12-20
**Status:** Schematic and 2-layer PCB layout complete. DRC clean. Not fabricated (project discontinued).

---

## Overview

The SG-SGPB takes a 2S Li-ion battery and produces every rail the SpiderGwen hexapod needs: three servo rails (six ST3215 servos each) and the 5 V and 3.3 V logic rails. It feeds the SG-SGMB motherboard through a 6-pin header (J1).

---

## Board Summary

| Item | Value |
|---|---|
| Size | 56 × 65 mm |
| Layers | 2 (F.Cu, B.Cu) |
| Footprints | 67 (19 BOM lines) |
| Vias / track segments | 24 / 340 |
| Outputs | Gerbers + drill (`SGPB-GER.zip`), BOM, schematic and PCB PDFs, STEP model |

---

## Regulators

Five TPS56836 synchronous buck converters, all fed from +VBAT. Output voltages below follow from each feedback divider and the TPS56836's 0.6 V feedback reference.

| Ref | Rail | Feedback divider | Output | Inductor |
|---|---|---|---|---|
| U1 | +3V3 | 45.3 kΩ / 10 kΩ | 3.32 V | 2.2 µH (L1) |
| U2 | +5V | 73.2 kΩ / 10 kΩ | 4.99 V | 3.3 µH (L2) |
| U3 / U4 / U5 | +7V4A / +7V4B / +7V4C | 113 kΩ / 10 kΩ | 7.38 V | 4.7 µH (L3–L5) |

Each servo rail feeds six servos, so no single regulator carries the whole servo load.

---

## Protection

- **Reverse polarity:** AO3401A P-MOSFET (Q1) between the battery connector (J2) and +VBAT.
- **Undervoltage lockout:** all five regulators share one enable line (EN_REG) set by a 374 kΩ / 100 kΩ divider from +VBAT, so every rail shuts off together when the battery runs low. The design target is about 6.5 V; confirm against the TPS56836 EN threshold in the datasheet.

---

## Connectors

| Ref | Pins |
|---|---|
| J1 (to SG-SGMB) | 1 +3V3, 2 +5V, 3 +7V4A, 4 +7V4B, 5 +7V4C, 6 GND |
| J2 (battery) | 1 GND, 2 battery + (through Q1 to +VBAT) |

---

## Verification

Checked with `kicad-cli` (KiCad 10.0.2) on 2026-12-20:

| Check | Result |
|---|---|
| DRC (clearance, copper, unrouted nets) | 0 violations, 0 unconnected items |
| DRC: schematic ↔ PCB parity | 0 issues |
| ERC | 0 errors; 1 warning (GND and GNDA merged, see below) |

### Changes on 2026-12-20

- Added PWR_FLAG symbols on +VBAT, GND, +3V3, +5V and +7V4A/B/C so ERC knows where power enters. The PCB is unchanged.
- Regenerated the schematic PDF.

---

## Open Items

- **Servo rail headroom.** The servo rails are bucked to 7.38 V from a 2S pack that runs from 8.4 V down to about 6.4 V. Below roughly 7.5 V the bucks can no longer regulate, so the servo rails will follow the battery down for much of each discharge. Options: run the servos directly from the battery through a fuse, or lower the servo rail setpoint.
- **GND vs GNDA.** The README describes separate power and analog grounds joined at one point. In the schematic, GNDA symbols share items with GND, so KiCad merges them into a single GND net. Decide whether a separate analog ground is wanted; otherwise replace the GNDA symbols with GND.
- **Not fabricated or tested.** The project was discontinued before boards were ordered.
