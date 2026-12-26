<p align="center"><img src="https://raw.githubusercontent.com/mamun01eee/mamun01eee/main/assets/banner.svg" width="100%" alt="Abdullah Al Mamun: Power Sector and Industrial Electrical"/></p>

# Star-Delta Starter

### Motor starting with reduced current, power and control circuits

By [Abdullah Al Mamun](https://github.com/mamun01eee), Meherpur, Bangladesh. Live interactive diagrams: [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

## Overview

Star-delta starting for three-phase motors: the motor starts in star to limit starting current, then changes over to delta for full running torque. This repository documents the star-delta starter in full, with the DOL starter as the related direct-on-line reference.

## FIG. 11: Star-Delta Starter

![Star-Delta Starter diagram](diagrams/fig-11-star-delta-starter.svg)

Start in star to cut starting current, run in delta for full torque. KM1 feeds U1/V1/W1 through the overload; KM3 feeds U2/V2/W2 with correct phase rotation (L1→W2, L2→U2, L3→V2); KM2 bridges U2/V2/W2 for star. Star and delta are never joined on a common bus.

### Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| KM1 Main | LINE CONTACTOR | Closes first and stays closed; overload in the line, set to motor full-load current. |
| KM2 Star | START | Bridges U2-V2-W2; each winding sees 1/√3 voltage, starting current about one-third. |
| KM3 Delta | RUN | Feeds U2/V2/W2 with phase rotation preserved so the motor keeps turning the same way. |
| Timer KT + Interlocks | NC INTERLOCKS | KT timed contacts change over star to delta; KM3/KM2 NC interlocks stop both closing together: a dead short. |
| Motor | SIX TERMINALS | U1 V1 W1 top, U2 V2 W2 bottom: both ends of every winding brought out. |

### Sequence and checks

- **Star start:** KM1 + KM2 close; rotor speed ramps up (bar above the control ladder).
- **Dead time:** KM2 opens, brief pause, then KM3 closes: watch STAR lamp, gap, then Δ lamp.
- **Delta run:** full voltage, full torque. STOP drops KM1 and resets the timer for the next start.
- **Overload:** in the line here, so set to full-load current; if placed inside the delta loop it would be set to 0.58 × FLC: placement decides the setting.

## FIG. 14: DOL Motor Starter

![DOL Motor Starter diagram](diagrams/fig-14-dol-motor-starter.svg)

Direct-on-line starting: full voltage to the motor through one contactor, with the real control ladder below: control fuse, STOP normally-closed, START normally-open with seal-in auxiliary in parallel, overload normally-closed, then the coil to neutral.

### Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Supply | 3-PHASE | Power circuit supply through the MCCB. |
| MCCB | SHORT-CIRCUIT | Protects the starter and cable against short-circuit. |
| Contactor KM | MAIN + AUX CONTACTS | Main contacts carry motor current; the auxiliary contact seals the coil in. |
| Overload Relay | SET TO FLC | Dial set to motor full-load current; its NC contact drops the coil on trip. |
| Motor | U · V · W | Runs when KM closes; run lamp steady, trip lamp blinks only on trip. |
| Control Ladder | L → FUSE → STOP → START → OL → COIL → N | Every control wire ends on a terminal; seal-in aux is in parallel with START only. |

### Sequence and checks

- **Press START:** coil energises, main contacts close, aux contact seals in after the button is released.
- **Press STOP or trip:** STOP NC, overload NC, or supply loss all break the coil circuit.
- **Set the overload:** to nameplate full-load current; check rotation and current on first run.

## Related

- All 30 electrical projects: https://github.com/mamun01eee/electrical-projects
- Live portfolio: https://mamun01eee.github.io/abdullah-al-mamun-portfolio/
- GitHub profile: https://github.com/mamun01eee
- LinkedIn: https://www.linkedin.com/in/abdullah-al-mamun-842561458
- Email: mamun01eee@gmail.com
