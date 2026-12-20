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
| R19 | 374kΩ | Upper (VBAT → EN_REG) |
| R20 | 100kΩ | Lower (EN_REG → GND) |

This sets the lockout threshold at approximately **6.5V**. When +VBAT drops below this level, EN_REG falls below the regulators' enable threshold and all outputs shut off, protecting the 2S LiPo from over-discharge.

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
