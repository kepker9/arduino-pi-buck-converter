
# Digital PI-Controlled Buck Converter

Design and implementation of an Arduino-based DC-DC buck converter with digital feedback control, MATLAB modeling, and experimental hardware validation.

![Hardware prototype](assets/hardware.jpg)

## Overview

The objective of this project was to maintain a regulated 3 V DC output under varying input voltage and load conditions.

The converter was modeled as a dynamic system, analyzed in MATLAB, and controlled using a discretized PI controller implemented on an Arduino Uno.

## Key Results

| Parameter | Result |
|---|---:|
| Reference voltage | 3 V |
| Measured regulated output | 2.96 V |
| PWM switching frequency | 31.37 kHz |
| Controller sampling frequency | 2 kHz |
| Simulated phase margin | 87.8° |
| Simulated gain margin | 12.6 dB |
| Simulated settling time | 42.3 ms |
| Experimental disturbance recovery | Approximately 50–55 ms |

## Hardware Design

The converter consists of a P-channel MOSFET, an NPN gate driver, a Schottky diode, an LC filter, and a resistive load.

A voltage divider and RC filter provide output voltage feedback to the Arduino.

![LTspice circuit schematic](LTspice/schematic.png)

### Nominal Parameters

| Parameter | Value |
|---|---:|
| Input voltage | 9 V |
| Output voltage | 3 V |
| Inductance | 1 mH |
| Capacitance | 100 µF |
| Load resistance | 51 Ω |

## Controller Design

The averaged continuous-time plant model was derived using Kirchhoff's voltage and current laws.

$$
G(s)=\frac{9\times10^7}{s^2+196.08s+10^7}
$$

The PI controller was tuned in MATLAB using root locus, frequency response, and closed-loop step response analysis.

$$
C(s)=0.0025+\frac{10}{s}
$$

Using the Tustin transformation with a sampling period of 0.5 ms, the controller was converted into a discrete-time implementation:

$$
d[k]=d[k-1]+0.005e[k]
$$

The Arduino adjusts the PWM duty cycle based on the measured output voltage error.

![Digital controller simulation](assets/digital-response.png)

## Experimental Validation

The physical prototype was evaluated under:

- Input voltage variations
- Changes in resistive load
- Rapid input voltage disturbances
- Open-loop and closed-loop operation

The feedback controller maintained an approximately constant output voltage across a range of operating conditions.

### Dynamic Disturbance Rejection

| Input voltage increase | Input voltage decrease |
|---|---|
| ![Increasing input voltage](assets/disturbance-rise.jpg) | ![Decreasing input voltage](assets/disturbance-fall.jpg) |
| 8 V → 12 V | 12 V → 8 V |
| Recovery ≈ 55 ms | Recovery ≈ 50 ms |

Recovery times are estimated from oscilloscope measurements.

## Repository Structure

- `Arduino/` — Digital PI controller and experimental testing firmware
- `MATLAB/` — Plant modeling, controller tuning, stability analysis, and discretization
- `LTspice/` — Circuit simulation
- `Experimental data/` — Hardware measurements and experimental results

## Tools and Technologies

Arduino, C++, MATLAB, Control System Toolbox, LTspice, PWM, digital control, and oscilloscope measurements.

## Author

Mykhailo Zinchuk - Brown University

Developed as a final project for ENGN 1931Y: Control Systems Engineering.
