# Analog PID Position Controller for a DC Motor

A closed-loop position controller built entirely from analog electronics: TL084 op-amps for the P, I and D actions, and a TIP3055/TIP2955 push-pull stage to drive the motor.

*Analog Control Project, Department of Electronics and Communications Engineering, Faculty of Engineering, Helwan University.*

<p align="center">
  <img src="img/PCB.jpeg" alt="PCB implementation with gear motor and potentiometers" width="600">
</p>

## Overview

A DC motor keeps rotating for as long as voltage is applied, so a fixed drive voltage cannot stop it at a chosen angle. This project closes the loop: it compares the measured position with the desired one and drives the motor according to the error. Each of the P, I and D actions has its own op-amp stage and potentiometer, so each can be adjusted independently.

## Presentation video

<p align="center">
  <a href="https://www.youtube.com/watch?v=fCvR1gx-w2c">
    <img src="https://img.youtube.com/vi/fCvR1gx-w2c/hqdefault.jpg" alt="Watch the project presentation on YouTube" width="480">
  </a>
  <br>
  <a href="https://www.youtube.com/watch?v=fCvR1gx-w2c">▶ Watch the presentation on YouTube</a>
</p>

## How it works

A reference potentiometer sets the target position, and a second potentiometer coupled to the motor shaft measures the actual position.

```
Vref ──► Subtractor ──► P, I, D ──► Summer ──► Push-pull driver ──► Motor
              ▲                                                       │
              └────────── Buffer ◄── Feedback potentiometer ◄─────────┘
```

The error is `Ve = Vref - Vfb`. Its sign sets the direction of rotation, and its size shows how far the motor is from the target.

- **Buffer:** a voltage follower that stops the subtractor from loading the feedback potentiometer.
- **Proportional:** reacts to the present error.
- **Integral:** reacts to the accumulated error and helps reduce steady-state error. R2 limits the DC gain to reduce drift.
- **Derivative:** reacts to the rate of change of the error and adds damping. R4 limits the high-frequency gain.
- **Summer:** combines the three outputs.
- **Push-pull driver:** supplies the motor current in both directions.

## Circuit

| Stage | Schematic |
|---|---|
| Feedback buffer | <img src="img/Buffer.png" width="380"> |
| Error subtractor | <img src="img/Subtracor.png" width="380"> |
| Proportional | <img src="img/Proportionall.png" width="380"> |
| Integrator | <img src="img/Integrator.png" width="380"> |
| Differentiator | <img src="img/Diffrentiator.png" width="380"> |
| Power amplifier | <img src="img/Power%20Amp.png" width="380"> |
| Motor and feedback | <img src="img/Motor.png" width="380"> |
| Power supplies | <img src="img/Power.png" width="200"> |

## Main components

Values as used in the Proteus schematics above.

| Part | Value |
|---|---|
| Op-amps | TL084, ±12 V |
| Output transistors | TIP3055 (NPN), TIP2955 (PNP), ±12 V |
| P, I, D potentiometers | 100 kΩ |
| Reference / feedback potentiometers | 10 kΩ / 100 kΩ |
| Proportional input (R1) | 10 kΩ |
| Integrator (R3, R2, C4) | 10 kΩ, 1 MΩ, 2.2 µF |
| Differentiator (R4, C6) | 200 Ω, 2.2 µF |
| Subtractor and summer resistors | 10 kΩ |
| Driver base resistor (R15) | 470 Ω |
| Supply capacitors (C1, C5) | 470 µF |

## Controller gains

The ideal transfer function, including the summing amplifier:

```
VPID(s)    R9 P      R9        R2                    R9     D C6 s
------- = ------- + ---- * ------------------------- + ---- * -----------
 Ve(s)     R6 R1     R5    (R3 + I)(1 + s R2 C4)      R7     1 + s R4 C6
```

Calculated from the schematic values:

| Gain | Range | Adjusted by |
|---|---|---|
| Kp | 0 to 10 | P |
| Ki | about 4.1 to 45 s⁻¹ | I (lower resistance gives higher gain) |
| Kd | 0 to 0.22 s | D |

## Results

Step response from a model simulation (time axis shown in 2x slow motion).

<p align="center">
  <img src="img/Compare.png" alt="Comparison of P, PD, PI and PID step responses" width="650">
</p>

| Controller | Overshoot | Steady-state error |
|---|---|---|
| P | 26% | 0.05 V |
| PD | 7% | 0.05 V |
| PI | 38% | 0.02 V |
| PID | 17% | 0.02 V |

PD gives the least overshoot, while adding integral action reduces the steady-state error.

<details>
<summary>Individual response plots</summary>

| P | PD |
|---|---|
| <img src="img/P-controller.png" width="400"> | <img src="img/PD-controller.png" width="400"> |

| PI | PID |
|---|---|
| <img src="img/PI-controller.png" width="400"> | <img src="img/PID-controller.png" width="400"> |

</details>

## Breadboard prototype

<p align="center">
  <img src="img/Breadboard.jpeg" alt="Breadboard prototype" width="600">
</p>

## Design notes and limitations

- The driver has no base biasing, so it has a crossover dead zone: small control signals may not move the motor.
- The driver is outside the op-amp feedback loop, so only the overall position loop can reduce that dead zone.
- The reference potentiometer is not buffered, so the subtractor input loads it slightly.
- The derivative stage can amplify high-frequency noise.
- The feedback polarity must be negative. If it is reversed, the motor will not settle at the target.
- The measurable position is limited to the mechanical travel of the feedback potentiometer.

## Repository structure

| Folder | Contents |
|---|---|
| [`Report/`](Report/) | Project report (PDF) |
| [`simulation/`](simulation/) | Proteus projects |
| [`pcb/`](pcb/) | Proteus PCB layout project |
| [`img/`](img/) | Schematics, plots and photos |

## Team

- Abdelrahman Youssef
- Mohamed Elaaser
- Ahmed Raed
- Aly Hamdy
- Yasmin Samir
- Asmaa Abuzeid
- Menna Megahed
- Malak Khaled
- Mohamed Atef
- Diaa Salah-Elden

## License

| Content | License |
|---|---|
| Hardware design files (`pcb/`, `simulation/` and the schematics in `img/`) | [CERN-OHL-P v2](LICENSE-HARDWARE) |
| Everything else, including the report, photos and plots | [MIT](LICENSE) |

Copyright (c) 2027 the team members listed above.

## Getting started

1. Clone the repository: `git clone https://github.com/alyhamdy879/PID-Controller.git`
2. Open `simulation/positioncontrol report.pdsprj` in Proteus.
3. Run the simulation and adjust the P, I and D potentiometers.

