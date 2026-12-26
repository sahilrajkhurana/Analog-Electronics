# Single-Ended to Differential Converter & PWM Modulator

<div align="center">

### Analog Signal Processing | Pulse-Width Modulation

**Sahil Raj · Electronic Systems · IIT Madras**

![Analog](https://img.shields.io/badge/Domain-Analog_Electronics-0078D4?style=for-the-badge)
![PWM](https://img.shields.io/badge/Modulation-PWM-FF9800?style=for-the-badge)
![LTspice](https://img.shields.io/badge/Simulation-LTspice-A50000?style=for-the-badge)
![Hardware](https://img.shields.io/badge/Hardware-Implemented-238636?style=for-the-badge)
![ADALM1000](https://img.shields.io/badge/Instrumentation-ADALM1000-6E40C9?style=for-the-badge)

*Differential signal conversion, pulse-width modulation
and analog signal reconstruction.*

[Project Report](./Report%281%29.pdf) •
[LTspice Source](./LT%20Spice%281%29.asc) •
[Analog Electronics Portfolio](../)

</div>

---

## Project Overview

This project focuses on the design, analysis and
implementation of a single-ended to differential
signal converter integrated with a pulse-width
modulation (PWM) circuit.

The system converts an analog input into two
differential signals with opposite AC polarities.
These signals are compared against a triangular
carrier waveform to generate two PWM outputs.

The project combines mathematical modelling,
LTspice simulation, hardware prototyping and
experimental waveform analysis.

It extends the ramp waveform generation
principles explored in the previous project.

[Previous Project — Ramp Waveform Generator](../01-Ramp-Waveform-Generator/)

---

## Design Objectives

- Convert a single-ended analog signal into
  differential signals.
- Generate equal-amplitude, phase-inverted
  AC signal components.
- Implement comparator-based PWM modulation.
- Analyze the relationship between input
  amplitude and PWM duty cycle.
- Investigate differential PWM signal behaviour.
- Explore analog signal reconstruction using
  RC low-pass filtering.
- Evaluate circuit operation through simulation
  and experimental measurements.

---

## System Architecture

```mermaid
flowchart TD
    A["Analog Input"] --> B["AC Coupling"]
    B --> C["Differential Signal Converter"]
    C --> D["Positive Signal"]
    C --> E["Negative Signal"]
    F["Triangular Carrier"] --> G["Comparator 1"]
    F --> H["Comparator 2"]
    D --> G
    E --> H
    G --> I["PWM Positive"]
    H --> J["PWM Negative"]
    I --> K["Differential PWM"]
    J --> K
    K --> L["RC Low-Pass Filtering"]
    L --> M["Analog Signal Reconstruction"]
```

The system integrates analog signal conditioning,
comparator-based modulation and low-pass filtering
into a signal processing architecture.

---

## Working Principle

### 1. Single-Ended to Differential Conversion

The input sinusoidal signal is AC-coupled and
referenced to a common-mode voltage.

An operational amplifier generates an inverted
version of the input signal, producing two
signals with opposite AC polarities.

### 2. Pulse-Width Modulation

The differential signals are individually compared
with a triangular carrier waveform.

The comparator output switches according to the
instantaneous relationship between the input
signal and the carrier voltage.

The resulting PWM duty cycles vary with the
amplitude of the analog input.

### 3. Differential PWM

The two PWM signals represent opposite variations
in duty cycle around the nominal midpoint.

Their differential average contains information
about the original analog input.

### 4. Analog Signal Reconstruction

RC low-pass filtering suppresses high-frequency
switching components while retaining the
low-frequency analog signal.

---

## Mathematical Analysis

### Differential Signal Generation

For a unity-gain differential converter:

$$
V_{in+} = V_{CM} + v_{in}
$$

$$
V_{in-} = V_{CM} - v_{in}
$$

The differential voltage is:

$$
V_{diff} = V_{in+} - V_{in-}
$$

Therefore:

$$
V_{diff} = 2v_{in}
$$

The AC components have a phase difference of:

$$
\phi = 180^\circ
$$

### Operational Amplifier Gain

The inverting amplifier gain is:

$$
A_v = -\frac{R_2}{R_1}
$$

For equal resistor values:

$$
R_1 = R_2 = 100\,k\Omega
$$

$$
A_v = -1
$$

### PWM Duty Cycle

For an ideal symmetric carrier and operation
within the linear modulation range:

$$
D_p = \frac{1}{2} + Kv_{in}
$$

$$
D_n = \frac{1}{2} - Kv_{in}
$$

The differential duty-cycle relationship is:

$$
D_p - D_n = 2Kv_{in}
$$

For ideal PWM output levels of zero and VDD:

$$
V_{avg,diff} = V_{DD}(D_p-D_n)
$$

Hence:

$$
V_{avg,diff} = 2KV_{DD}v_{in}
$$

Here, K represents the carrier-dependent
modulation sensitivity.

### RC Low-Pass Filter

The cutoff frequency of a first-order RC filter is:

$$
f_c = \frac{1}{2\pi RC}
$$

The filter should preserve the input signal
frequency while attenuating the PWM carrier
and its switching harmonics.

---

## Circuit Specifications

| Parameter | Value |
|---|---:|
| Nominal Supply Voltage | 5 V |
| R1 | 100 kΩ |
| R2 | 100 kΩ |
| Input Coupling Capacitor | 1 µF |
| Pull-up Resistors | 1 kΩ |
| Inverting Amplifier Gain | -1 V/V |
| Simulation Input Frequency | 312.5 Hz |
| Simulation Input Amplitude | 0.5 V peak |
| Transient Simulation Duration | 10 ms |
| Differential AC Phase Difference | 180° |

The simulation parameters are taken from the
uploaded LTspice schematic.

---

## LTspice Simulation

The circuit was simulated using LTspice to
investigate differential signal conversion
and PWM generation.

The simulation incorporates:

- AC-coupled sinusoidal input.
- Unity-gain inverting amplifier.
- Differential signal paths.
- Triangular carrier input.
- Two comparator-function stages.
- PWM output nodes.

| Signal | Description |
|---|---|
| Vsin | Sinusoidal input |
| VCM | Common-mode reference |
| Vpulse | Carrier input |
| Vpwmp | Positive PWM output |
| Vpwmn | Negative PWM output |

The circuit schematic and PWM simulation
results are documented on pages 6 and 9
of the project report.

[View LTspice Schematic](./LT%20Spice%281%29.asc)

[View Simulation Documentation](./Report%281%29.pdf#page=6)

---

## Hardware Implementation

The circuit was physically implemented using
breadboard-based electronic components.

The hardware development involved:

- Operational amplifier signal conditioning.
- Differential signal generation.
- Comparator-based PWM modulation.
- Carrier waveform interfacing.
- Pull-up resistor configuration.
- ADALM1000 waveform acquisition.

The implementation builds upon the ramp
waveform generator developed in Project 01.

Hardware photographs are documented on
page 8 of the experimental report.

[View Hardware Implementation](./Report%281%29.pdf#page=8)

---

## Experimental Results

The experimental setup was evaluated using
ADALM1000 instrumentation.

The recorded waveform captures include:

| Signal | Observation |
|---|---|
| Sinusoidal Input | Analog reference waveform |
| PWM Positive | Input-dependent duty cycle |
| PWM Negative | Opposite duty-cycle variation |
| Differential Signals | Opposite AC polarities |

The experimental report also describes
analog signal recovery through RC filtering.

The waveform captures provide qualitative
evidence of PWM generation. Numerical
reconstruction error and measured gain
are not separately tabulated in the report.

[View Experimental Waveforms](./Report%281%29.pdf#page=7)

---

## Engineering Methodology

```mermaid
flowchart LR
    A["Mathematical Analysis"] --> B["Circuit Design"]
    B --> C["LTspice Simulation"]
    C --> D["Hardware Implementation"]
    D --> E["Waveform Acquisition"]
    E --> F["Performance Evaluation"]
```

---

## Technical Skills Demonstrated

- Analog signal processing
- Differential circuit design
- Operational amplifier applications
- Common-mode voltage referencing
- Comparator-based modulation
- Pulse-width modulation
- Duty-cycle analysis
- RC low-pass filtering
- LTspice transient simulation
- Breadboard prototyping
- Electronic instrumentation
- Experimental waveform analysis

---

## Engineering Applications

The principles explored in this project are
relevant to several electronic system applications:

- Class-D audio amplifier architectures
- Switching power amplifiers
- Differential signal processing
- Analog-to-PWM conversion
- Mixed-signal electronic systems
- PWM-based motor control
- Signal reconstruction circuits

---

## Reproducibility and Technical Notes

The original LTspice schematic and experimental
report are preserved without modification.

The simulation uses UniversalOpAmp2 models
for the operational amplifier and comparator
functions.

The schematic references a hierarchical
block named Exp1, associated with the
previous waveform generator experiment.

The corresponding hierarchical schematic
and symbol files are required to reproduce
the complete simulation.

The uploaded schematic does not include
an explicit RC reconstruction filter stage.

The reconstruction stage is discussed in
the experimental report, but further
quantitative characterization is required.

---

## Future Improvements

- Restore all hierarchical LTspice dependencies.
- Implement and document the complete RC filter.
- Measure differential gain and phase error.
- Characterize PWM duty-cycle linearity.
- Evaluate reconstructed signal distortion.
- Perform frequency-domain and FFT analysis.
- Investigate switching ripple and carrier leakage.
- Explore integration into a Class-D amplifier.

---

## Project Files

| File | Description |
|---|---|
| [Report(1).pdf](./Report%281%29.pdf) | Mathematical derivations, simulation results, hardware photographs and experimental documentation |
| [LT Spice(1).asc](./LT%20Spice%281%29.asc) | Original LTspice circuit schematic |
| README.md | Technical project documentation |

---

## Conclusion

This project demonstrates the integration of
differential signal conversion and pulse-width
modulation within an analog electronic system.

Through analytical modelling, circuit simulation
and physical implementation, the experiment
provides practical insight into signal
conditioning, modulation and waveform analysis.

The architecture establishes a foundation for
further exploration of switching amplifiers
and mixed-signal electronic systems.

---

## Author

**Sahil Raj**

Electronic Systems  
Indian Institute of Technology Madras, India

Developed as part of undergraduate Analog
Electronics laboratory coursework.

---

<div align="center">

**Design • Simulate • Implement • Validate**

[Previous Project](../01-Ramp-Waveform-Generator/) •
[Back to Analog Electronics Portfolio](../)

</div>
