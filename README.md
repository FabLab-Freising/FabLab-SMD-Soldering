# FabLab SMD Soldering Challenge

[![License: CERN-OHL-S-2.0](https://img.shields.io/badge/License-CERN--OHL--S--2.0-blue)](https://ohwr.org/cern_ohl_s_v2.txt)
[![Upload to - AISLER](https://img.shields.io/badge/Upload_to_-AISLER-ff8000)](https://aisler.net/p/new?url=https://raw.githubusercontent.com/FabLab-Freising/FabLab-SMD-Soldering/refs/heads/main/FabLab-SMD-Soldering.kicad_pcb&ref=github)

A PCB designed for SMD soldering workshops with a competitive twist. Participants solder components of decreasing size — from the beginner-friendly 1206 package all the way down to the tiny 01005 — and score a point for every LED that lights up.

Designed by Max from [FabLab Freising / Bastelbude Freising e.V.](https://fablab.team)

![PCB front](FabLab-SMD-Soldering-front.png)
![PCB back](FabLab-SMD-Soldering-back.png)

## How It Works

The board features two identical circuits, each consisting of a CD4017 decade counter, a push button, and six LEDs in progressively smaller SMD packages:

**1206 → 0805 → 0603 → 0402 → 0201 → 01005**

Each press of a push button advances the corresponding CD4017 to the next output, lighting up the next LED in the sequence. Every lit LED scores one point.

There is also a **training corner** with extra resistor pads for practicing before soldering the scored components.

## Workshop Flow

1. Write your name on the board
2. Follow the arrows on the PCB — they mark the recommended assembly order
3. Start with the larger packages and work your way down
4. When done soldering, apply **5 V** to the labeled test pads (+5V, GND)
5. Press the push buttons to cycle through the LEDs
6. Count your points — every lit LED = 1 point

## Bill of Materials

| Component | Package | Quantity | Notes |
|-----------|---------|----------|-------|
| LED | 1206 | 2 | |
| LED | 0805 | 2 | |
| LED | 0603 | 2 | |
| LED | 0402 | 2 | |
| LED | 0201 | 2 | |
| LED | 01005 | 2 | |
| Resistor (series) | 1206 to 01005 | 24 | Value depends on your LEDs |
| Resistor 10K (pull-down) | 1206 | 2 | |
| CD4017 | SOP-16 | 1 | Decade counter |
| CD4017 | TSSOP-16 | 1 | Decade counter |
| Push button | PTS645 | 2 | Tactile switch |

### Choosing Series Resistor Values

The series resistor values depend on the LEDs you use. Calculate them with:

**R = (V_supply - V_f) / I_f**

| Variable | Meaning | Typical value |
|----------|---------|---------------|
| V_supply | Supply voltage | 5 V |
| V_f | LED forward voltage | 1.8–3.3 V (depends on color) |
| I_f | Desired LED current | 5–20 mA |

For example, a red LED (V_f = 2.0 V) at 10 mA: R = (5 V - 2.0 V) / 0.01 A = **300 R** (use the nearest standard value, e.g. 330 R).

## Design Files

This project was created with [KiCad](https://www.kicad.org/). All source files (schematic, PCB layout, BOM) are included in this repository.

## License

This project is licensed under the [CERN Open Hardware Licence Version 2 — Strongly Reciprocal (CERN-OHL-S-2.0)](https://ohwr.org/cern_ohl_s_v2.txt).
