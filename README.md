# IEEE 14-Bus Power Flow & Voltage Compensation

A steady-state voltage study of the IEEE 14-bus network in PowerWorld Simulator: base-case power flow, loss of the Bus 2 – Bus 5 line, and a shunt-capacitor solution that restores every bus voltage to the 0.94 – 1.06 p.u. range.

![PowerWorld](https://img.shields.io/badge/PowerWorld-Simulator-blue)
![Power Systems](https://img.shields.io/badge/Power%20Systems-Voltage%20Compensation-orange)
![IEEE 14-Bus](https://img.shields.io/badge/Test%20System-IEEE%2014--Bus-lightgrey)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Project

**Author:** Thato Maelane, BEngTech Electrical Engineering, Tshwane University of Technology, South Africa

**Course:** Power Systems (PWS307B), final-year project

**Graduate Attributes assessed:** GA 7 (Sustainability and Impact of Engineering Activity) and GA 9 (Independent Learning Ability)

**Tools:** PowerWorld Simulator, Newton–Raphson power-flow cross-check, IEEE literature and standards

## Overview

The IEEE 14-bus system has three generators, eleven loads, fifteen transmission lines and five transformers, on a 100 MVA base. This project asks three questions:

1. Are all bus voltages within 0.94 – 1.06 p.u. under normal operation?
2. What happens when the line between Bus 2 and Bus 5 is lost (an N-1 contingency)?
3. What is the most cost-effective compensation that brings every bus back into limits?

## Highlights

- **Base case:** 13 of 14 buses comply. Bus 14 sits at **0.93955 p.u.**, just below the limit.
- **After the Bus 2 – Bus 5 outage:** six buses (9 to 14) fall below 0.94 p.u. and Bus 14 drops to **0.90982 p.u.**
- **Solution:** a **10 MVAr switched shunt capacitor bank (2 × 5 MVAr) at the 11 kV Bus 14**.
- **Result:** the lowest bus voltage rises to **0.95239 p.u.**, there are **no violations**, and real-power loss falls by 0.73 MW.
- **Why Bus 14:** it needs the least capacitance of every location tested (9.40 MVAr for a 0.95 p.u. target, against 13 to 17 MVAr elsewhere).

## Problem Statement

After the outage the network loses its parallel supply path to Bus 5, which feeds the whole 11 kV system through the 5–6 transformer. Generators 2 and 3 are already at their reactive-power limits, so no more voltage support is available from generation. Voltages across Buses 9 to 14 collapse below the permitted minimum and the system needs reactive support close to the load.

The solution must:
- keep every bus within 0.94 – 1.06 p.u. with line 2–5 out of service;
- leave generators, loads and network configuration unchanged;
- not cause over-voltage during normal operation;
- minimise cost and be practical to protect, operate and maintain.

## Tasks

| Task | Description | Output |
|---|---|---|
| 1 | Build the IEEE 14-bus network in PowerWorld | Bus, line and transformer input data |
| 2 | Base-case power flow | Bus, line and transformer results; voltage profile |
| 3 | Bus 2 – Bus 5 line outage | Post-outage results and comparison with the base case |
| 4 | Voltage compensation | Method selection, location, sizing, compensated results |

## Network and Assumptions

| Item | Value |
|---|---|
| Base power | 100 MVA, 50 Hz |
| Voltage levels | 138 kV (Buses 1–5), 11 kV (Buses 6, 7, 9–14), 0.4 kV (Bus 8) |
| Total load | 259.3 MW |
| Voltage limits | 0.94 – 1.06 p.u. |
| Transformer taps | 0.978 (4–7), 0.969 (4–9), 0.932 (5–6), 1.000 (7–8, 7–9) |

| Generator | Type | Voltage set point | Real power | Reactive limits |
|---|---|---|---|---|
| Bus 1 | Slack | 1.060 p.u. | balances system | 0 to 10 MVAr (listed) |
| Bus 2 | PV | 1.045 p.u. | 40 MW | −42 to 50 MVAr |
| Bus 3 | PV | 1.010 p.u. | 0 MW | 0 to 40 MVAr |

Other assumptions: constant-power loads, no shunt compensation in the original network, and line charging split equally between the two line ends. The slack generator's reactive output was left unrestricted (see *Generator Check* below).

## Results

### Three cases

| Indicator | Base case | Line 2–5 out | Line 2–5 out + 10 MVAr at Bus 14 |
|---|---|---|---|
| Lowest bus voltage (p.u.) | 0.93955 (Bus 14) | 0.90982 (Bus 14) | 0.95239 (Bus 10) |
| Buses below 0.94 p.u. | 1 | 6 | **0** |
| Slack real power (MW) | 233.70 | 235.46 | 234.73 |
| Total real-power loss (MW) | 14.40 | 16.16 | 15.43 |
| Slack reactive power (MVAr) | 21.31 | 33.38 | 20.40 |

### Bus voltages (p.u.)

| Bus | Base case | Outage | Outage + 10 MVAr at Bus 14 |
|---|---|---|---|
| 1 | 1.06000 | 1.06000 | 1.06000 |
| 2 | 1.03240 | 1.03445 | 1.03865 |
| 3 | 0.99656 | 0.98555 | 0.99445 |
| 4 | 0.97931 | 0.95655 | 0.96926 |
| 5 | 0.98445 | 0.95519 | 0.96777 |
| 6 | 0.98558 | 0.95428 | 0.97952 |
| 7 | 0.97154 | 0.94547 | 0.96735 |
| 8 | 0.97154 | 0.94547 | 0.96735 |
| 9 | 0.95731 | **0.93001** | 0.95645 |
| 10 | 0.95413 | **0.92592** | 0.95239 |
| 11 | 0.96584 | **0.93605** | 0.96202 |
| 12 | 0.96837 | **0.93680** | 0.96458 |
| 13 | 0.96210 | **0.93075** | 0.96045 |
| 14 | **0.93955** | **0.90982** | 0.95301 |

Bold values are outside the 0.94 – 1.06 p.u. range.

## Why a Shunt Capacitor?

| Approach | Verdict |
|---|---|
| Switched shunt capacitor bank | **Selected.** Lowest cost per MVAr, simple, modular, cuts losses. |
| SVC / STATCOM | Technically suitable, but more complex and costly than needed for a steady-state shortfall of about 0.03 p.u. |
| Transformer tap change | Not effective: needs a tap of about 0.85, outside the normal range, and draws reactive power from the 138 kV side. |
| Generator set-point / condenser | Not effective: Generators 2 and 3 are already at their reactive limits. |
| Parallel line | Outside scope: the network must stay unchanged. |
| Load shedding | Last resort: customers lose supply. |

## Location

The smallest capacitor that clears every violation was found for each 11 kV bus by solving the post-outage power flow repeatedly (bisection on the MVAr value).

| Capacitor at | MVAr for V ≥ 0.94 p.u. | MVAr for V ≥ 0.95 p.u. | Size vs Bus 14 |
|---|---|---|---|
| **Bus 14** | **7.12** | **9.40** | 100 % |
| Bus 13 | 9.96 | 13.13 | 140 % |
| Bus 12 | 10.47 | 13.77 | 147 % |
| Bus 9 | 11.08 | 14.62 | 156 % |
| Bus 10 | 11.11 | 14.65 | 156 % |
| Bus 11 | 11.15 | 14.69 | 156 % |
| Bus 7 | 13.15 | 17.35 | 185 % |

**Checked in PowerWorld with the same 10 MVAr capacitor at each bus (line 2–5 open):**

| 10 MVAr at | Lowest voltage (p.u.) | Buses below 0.94 |
|---|---|---|
| **Bus 14** | **0.95239** | **0** |
| Bus 13 | 0.94014 | 0 (only just) |
| Bus 12 | 0.93916 | 1 |
| Bus 11 | 0.93727 | 1 |
| Bus 10 | 0.93714 | 1 |
| Bus 9 | 0.93700 | 1 |
| Bus 7 | 0.93261 | 1 |

Only a capacitor at Bus 14 clears every violation with a real margin. An optimisation over all combinations of banks on the 11 kV buses also put the entire capacitance at Bus 14.

## Sizing (Bus 14)

1. Voltage rise needed at Bus 14: ΔV = 0.94 − 0.90982 = **0.03018 p.u.**
2. Sensitivity of Bus 14 voltage to its own capacitor: **0.00413 p.u. per MVAr**
3. First-order size: 0.03018 / 0.00413 ≈ **7.3 MVAr** (exact power-flow solution: **7.12 MVAr**)
4. Design margin for a 0.95 p.u. minimum: **9.40 MVAr**
5. Standard size: **10 MVAr = 2 × 5 MVAr stages**. Delivered output at the solved voltage: 10 × 0.95301² = **9.08 MVAr**

Bank ratings at 11 kV: Xc = 12.1 Ω, C ≈ 263 µF per phase (star equivalent), rated current ≈ 525 A, Bc = 0.1 p.u. on 100 MVA.

## Operation

- **Two stages:** Stage 1 (5 MVAr) is enough in the base case (lowest voltage 0.95959 p.u.). After the outage both stages are needed.
- **Light load:** a fixed bank is not acceptable. At about 50 % load, Stage 1 alone pushes Bus 6 to 1.067 p.u. and the full 10 MVAr to 1.076 p.u., above the 1.06 p.u. limit, so both stages must switch out.
- **Harmonics:** the estimated parallel-resonance order is about 5.2, close to the 5th harmonic. A harmonic study and possibly a detuned bank are needed before installation.
- **Protection and safety:** fusing and unbalance protection, discharge devices and an 11 kV arc-flash study.

## Generator Check

| Generator | After compensation (line 2–5 open) | Mvar limit | Status |
|---|---|---|---|
| Gen 1 (slack) | 234.73 MW, 20.40 MVAr | 0 to 10 | **Above the listed maximum** |
| Gen 2 | 40.00 MW, 50.00 MVAr | −42 to 50 | At its limit, not over |
| Gen 3 | 0.00 MW, 40.00 MVAr | 0 to 40 | At its limit, not over |

Generators 2 and 3 are at their reactive limits and cannot support the voltage any further. Generator 1 was above its listed 10 MVAr limit before compensation too (21.31 MVAr in the base case, 33.38 MVAr after the outage). The 10 MVAr bank reduces its output by 12.98 MVAr but does not bring it within the limit. The slack-bus reactive limit was treated as not enforced.

*Additional check (not in the report):* in PowerWorld, a 17.8 MVAr bank at Bus 14 brings Generator 1 to about 9.9 MVAr with the lowest bus voltage at 0.974 p.u. and no bus above 1.06 p.u. [Only keep this paragraph if your saved run still gives these values.]

## Engineering Impacts

- **Society:** steadier voltage means fewer equipment failures and interruptions for homes and small businesses on the 11 kV network, and lower losses. It is a mitigation, not a replacement for restoring the line.
- **Health and safety:** the bank stays charged after disconnection, so discharge devices, earthing, lock-out and an arc-flash study to IEEE 1584 are required.
- **Environment:** passive equipment with no operating emissions, normally installed inside an existing substation. PCB-free capacitors and end-of-life disposal must be specified.
- **People and communities:** a planned outage is needed to connect the bank, with community consultation and local labour where possible.

## Real-World Context

- A US utility with two 16.8 MVAr banks at a 161/69 kV substation studied three more for voltage support, and found harmonic resonance that needed a frequency scan first (Electrotek case study).
- Eskom tendered a 150 MVAr shunt capacitor bank at 275 kV, with harmonic filters, at its Ararat substation.

## Repository Structure

```
IEEE14-Power-Flow-Voltage-Compensation/
│
├── README.md
│
├── report/
│   └── PWS307B_Power_Flow_Voltage_Compensation_Report.pdf
│
└── powerworld/
    ├── IEEE14_Network.pwb        (PowerWorld case)
    └── IEEE14_Network.pwd        (one-line diagram)
```

## Getting Started

**Requirements:** PowerWorld Simulator [version]. The free demonstration edition handles networks up to 13 buses, so a full 14-bus case needs a licensed or educational version.

1. Keep the `.pwb` and `.pwd` files in the same folder and open the `.pwb` in PowerWorld Simulator.
2. Open the `.pwd` one-line diagram if it does not load automatically.
3. The saved case state is [describe: e.g. line 2–5 open with the 10 MVAr shunt at Bus 14].
4. Click **Single Solution** (in Run Mode) two or three times until the generator MW and Mvar stop changing.

**To reproduce each case:**

| Case | Setup |
|---|---|
| Base | All lines closed, no shunt |
| Outage | Open the line between Bus 2 and Bus 5 |
| Compensated | Outage case plus a switched shunt of 10 MVAr nominal at Bus 14 |

## Limitations

- Steady-state analysis with constant-power loads at one loading level; only the outage of line 2–5 was studied.
- Harmonics, switching transients, short-circuit levels and detailed costs were not analysed.
- The cost argument is based on MVAr and voltage class, not on supplier prices. Quotations are needed to confirm that a shunt capacitor is cheaper than an SVC or STATCOM.
- The slack generator's reactive limit is exceeded in all three cases.

## Skills Demonstrated

- Power-flow modelling and analysis in PowerWorld Simulator
- N-1 contingency analysis
- Reactive-power and voltage-control design (capacitor sizing and placement)
- Engineering impact assessment (safety, environment, society)
- Technical report writing with IEEE-style referencing

## Key References

1. P. K. Iyambo and R. Tzoneva, "Transient stability analysis of the IEEE 14-bus electric power system," *Proc. AFRICON 2007*, pp. 1–9.
2. W. F. Tinney and C. E. Hart, "Power flow solution by Newton's method," *IEEE Trans. Power App. Syst.*, vol. PAS-86, no. 11, pp. 1449–1460, 1967.
3. P. Kundur *et al.*, "Definition and classification of power system stability," *IEEE Trans. Power Syst.*, vol. 19, no. 3, pp. 1387–1401, 2004.
4. M. E. Baran and F. F. Wu, "Optimal capacitor placement on radial distribution systems," *IEEE Trans. Power Del.*, vol. 4, no. 1, pp. 725–734, 1989.
5. *IEEE Guide for the Application of Shunt Power Capacitors*, IEEE Std 1036-2020.
6. *IEEE Guide for Performing Arc-Flash Hazard Calculations*, IEEE Std 1584-2018.

The full reference list is in the report.

## Academic Note

This is coursework submitted for the Power Systems (PWS307B) module at Tshwane University of Technology. It is shared for reference and learning only. Please do not copy it for assessed work.

## Author

**Thato Maelane**

BEngTech Electrical Engineering student, Tshwane University of Technology, South Africa

GitHub: https://github.com/thatomaelane
