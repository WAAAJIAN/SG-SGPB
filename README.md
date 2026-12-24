# SG-SGPB — SpiderGwen Power Board

> **Part of the SpiderGwen Hexapod Project**
> Dedicated power regulation board converting a 2S LiPo battery into all servo and logic rails for the hexapod.

---

## Overview

The **SG-SGPB** (SpiderGwen Power Board) is the centralised power supply for the SpiderGwen hexapod. It accepts a 2S LiPo battery (~7.4V nominal, referred to as the "LIRON Battery") and produces five regulated rails:

- **3× motor rails** (+7V4A / +7V4B / +7V4C) — one per group of 6 ST3215-7.4V servos
- **2× logic rails** (+5V and +3.3V) — for the ESP32-S3-WROOM-1U and Raspberry Pi on the SGMB

The board connects to the **[SG-SGMB](https://github.com/WAAAJIAN/SG-SGMB)** (MotherBoard) via a 6-pin connector (J1) and draws battery power through a 2-pin connector (J2).

---

## Hardware

| Component | Part | Function |
|---|---|---|
| Motor Regulators | TPS56836 (×3) | Synchronous buck, +7.4V @ 3A each (18 servos total) |
| Logic Regulators | TPS56836 (×2) | Synchronous buck, +5V and +3.3V for SGMB logic |
| Reverse Polarity Protection | AO3401A (P-ch MOSFET, SOT-23) | Blocks reverse battery connection |
| Battery Connector | J2 — Conn_01x02 | 2S LiPo input |
| SGMB Connector | J1 — Conn_01x06 | 6-pin output to MotherBoard |

---

## Power Architecture

```
2S LiPo (~7.4V)
     │
     ▼
  AO3401A (reverse polarity)
     │
     ├──────────────────────────────────────────────────────┐
     │  Motor Regulators (TPS56836 ×3)                      │  Logic Regulators (TPS56836 ×2)
     │                                                       │
     ├──► +7V4A ─── Servo 1–6                              ├──► +5V ─── RPi + ESP32-S3
     ├──► +7V4B ─── Servo 7–12                             └──► +3V3 ── ESP32-S3 + peripherals
     └──► +7V4C ─── Servo 13–18
```

Each TPS56836 motor regulator is limited to 3A continuous. Three independent rails ensure no single regulator is overloaded by more than 6 servos (~2.7A peak per rail).

---

## Under-Voltage Lockout (EN_REG)

All regulators share a common `EN_REG` enable line driven by a resistor divider off +VBAT:

| Resistor | Value | Position |
|---|---|---|
| R8 | 13.3kΩ | Upper (VBAT → EN_REG) |
| R9 | 2.49kΩ | Lower (EN_REG → GND) |

With typical datasheet values, the outputs shut off when +VBAT falls to about **6.5V** and turn back on when it rises above about **7.4V**. This protects the 2S LiPo from over-discharge, and the gap stops the rails from cycling when the battery voltage recovers after the load is removed.

Each TPS56836 also sources current out of its EN pin: 1µA when off, and 3µA more once enabled. Five regulators share this divider, so the total is 5µA when off and 20µA when on, and the resistors must be small enough for that current not to hold EN_REG high:

```
V_start = 1.18V × (1 + R8/R9) − 5µA  × R8 ≈ 7.4V
V_stop  = 1.07V × (1 + R8/R9) − 20µA × R8 ≈ 6.5V
```

The divider draws about 0.4–0.5mA from the battery, including after the outputs shut off, so disconnect the battery for storage. The calculation is in [DESIGN_REPORT.md](DESIGN_REPORT.md); the board has not been built, so the thresholds are untested.

---

## Ground Planes

The board separates **GNDA** (analog ground) from **GND** (power ground) for noise isolation. The two ground planes are connected at a single point at the bottom copper layer (bottom plate star ground).

---

## Connectors

| Designator | Part | Signals |
|---|---|---|
| J1 | Conn_01x06 | +7.4V (servo), +5V, +3.3V, GND, GNDA, (spare) |
| J2 | Conn_01x02 | +VBAT, GND — direct 2S LiPo input |

---

## Schematic Structure

The SGPB is a single-sheet design.

| File | Contents |
|---|---|
| SG-SGPB.kicad_sch | Full schematic — all regulators, protection, connectors |

---

## Related Boards

| Board | Repo | Function |
|---|---|---|
| SG-SGMB | [WAAAJIAN/SG-SGMB](https://github.com/WAAAJIAN/SG-SGMB) | MotherBoard — ESP32-S3 motor controller and RPi interface |
| SG-RPi | — | Raspberry Pi gait controller (software) |

---

## License

MIT — see [LICENSE](../LICENSE)
