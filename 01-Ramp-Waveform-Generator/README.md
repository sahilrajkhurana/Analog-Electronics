# Op-Amp Based Ramp Waveform Generator

<div align="center">

### Analog Circuit Design | Relaxation Oscillator

**Sahil Raj · Electronic Systems · IIT Madras**

![Analog](https://img.shields.io/badge/Domain-Analog_Electronics-0078D4?style=for-the-badge)
![LTspice](https://img.shields.io/badge/Simulation-LTspice-A50000?style=for-the-badge)
![Hardware](https://img.shields.io/badge/Hardware-Breadboard-238636?style=for-the-badge)
![ADALM1000](https://img.shields.io/badge/Instrumentation-ADALM1000-6E40C9?style=for-the-badge)

*Design, mathematical analysis, simulation and experimental
implementation of an analog waveform generator.*

[Project Report](./Report.pdf) •
[LTspice Source](./LT%20Spice.asc) •
[Analog Electronics Portfolio](../)

</div>

---

## Project Overview

This project explores the design and implementation of an
analog relaxation oscillator using an operational amplifier
integrator and a comparator-based Schmitt trigger.

The circuit generates a periodic triangular waveform through
the controlled charging and discharging of a capacitor,
while the comparator produces a switching waveform.

The project combines analytical circuit modelling, LTspice
simulation, breadboard prototyping and experimental
measurements using ADALM1000 instrumentation.

---

## Design Objectives

- Design an op-amp-based ramp waveform generator.
- Derive analytical expressions for waveform amplitude
  and oscillation frequency.
- Understand comparator hysteresis and positive feedback.
- Simulate circuit behaviour using LTspice.
- Implement the circuit using physical electronic components.
- Observe and evaluate experimentally generated waveforms.
- Investigate the influence of resistor and capacitor values
  on oscillation characteristics.

---

## System Architecture

```mermaid
flowchart LR
    A["Schmitt Trigger"] -->|Square Wave| B["Op-Amp Integrator"]
    B -->|Triangular Wave| A
    A --> C["Switching Output"]
    B --> D["Ramp Output"]
    C --> E["ADALM1000"]
    D --> E
```

The Schmitt trigger and integrator form a closed-loop
feedback system capable of generating continuous
oscillations without an external periodic input.

---

## Working Principle

### Op-Amp Integrator

The integrator converts the comparator's switching output
into a linearly increasing or decreasing voltage.

The charging and discharging rates of the capacitor
determine the slope of the generated waveform.

### Schmitt Trigger

The comparator uses positive feedback to establish upper
and lower switching thresholds.

When the integrator output reaches either threshold,
the comparator changes its output state, reversing
the direction of integration.

### Continuous Oscillation

The repeated switching and integration process generates:

- A switching waveform at the comparator output.
- A triangular waveform at the integrator output.

---

## Mathematical Analysis

For an ideal circuit with a midpoint reference voltage:

$$
V_{CM} = \frac{V_{DD}}{2}
$$

The peak-to-peak amplitude of the ramp waveform is:

$$
V_{pp} = 2\left(\frac{R_2}{R_3}\right)V_{CM}
$$

The oscillation period is:

$$
T_{osc} = \frac{4R_1R_2C_1}{R_3}
$$

Therefore, the oscillation frequency is:

$$
f_{osc} = \frac{R_3}{4R_1R_2C_1}
$$

These expressions assume ideal comparator switching,
symmetric output levels and negligible propagation delay.

---

## Hardware Components

| Component | Specification | Function |
|---|---|---|
| Operational Amplifier | MCP6004 | Active integrator |
| Comparator | LM339N | Schmitt trigger |
| R1 | 25 kΩ | Integration resistor |
| R2 | 1 kΩ | Threshold network |
| R3 | 5 kΩ | Positive feedback |
| C1 | 10 nF | Integration capacitor |
| Pull-up Resistor | 1 kΩ | Comparator output |
| Supply Voltage | 5 V | Circuit supply |
| ADALM1000 | Active Learning Module | Waveform acquisition |
| Digital Multimeter | DMM | Resistance measurement |
| Breadboard | Prototyping platform | Circuit implementation |

Component values are based on the report schematic
and documented hardware measurements.

---

## Theoretical Performance

Using the nominal circuit parameters:

| Parameter | Theoretical Value |
|---|---:|
| Supply Voltage | 5 V |
| Reference Voltage | 2.5 V |
| Ramp Amplitude | 1 V peak-to-peak |
| Oscillation Frequency | 5 kHz |
| Oscillation Period | 200 µs |
| Lower Switching Threshold | 2 V |
| Upper Switching Threshold | 3 V |

These values represent ideal analytical predictions,
not independently verified experimental measurements.

---

## LTspice Simulation

The circuit was simulated using LTspice to investigate
its transient response and oscillation characteristics.

The simulation documented in the report uses the
AD8648 operational amplifier model and LM339 comparator.

The recorded simulation results demonstrate:

- Periodic switching at the comparator output.
- Triangular waveform generation at the integrator output.
- Repeated capacitor charging and discharging.
- Feedback-controlled oscillation.

**Simulation documentation:** Pages 4–5 of the report.

[View Simulation File](./LT%20Spice.asc)

---

## Hardware Implementation

The circuit was physically implemented on a breadboard
using the MCP6004 operational amplifier and LM339N
comparator.

The hardware implementation involved:

- Operational amplifier and comparator interfacing.
- RC integration network assembly.
- Positive feedback configuration.
- Comparator pull-up resistor implementation.
- Component verification using a digital multimeter.
- Waveform acquisition using ADALM1000.

Hardware photographs and component measurements
are available on pages 6–11 of the project report.

[View Hardware Documentation](./Report.pdf#page=6)

---

## Experimental Results

The implemented circuit was connected to ADALM1000
for experimental waveform acquisition.

| Measurement Channel | Signal |
|---|---|
| Channel A | LM339N comparator output |
| Channel B | MCP6004 integrator output |

The recorded experimental waveforms demonstrate
periodic oscillatory behaviour and triangular
waveform generation.

The experimental waveform capture is available
on page 12 of the project report.

[View Experimental Waveforms](./Report.pdf#page=12)

---

## Engineering Methodology

```mermaid
flowchart TD
    A["Mathematical Modelling"] --> B["Circuit Design"]
    B --> C["LTspice Simulation"]
    C --> D["Hardware Prototyping"]
    D --> E["Component Verification"]
    E --> F["Waveform Acquisition"]
    F --> G["Experimental Evaluation"]
```

---

## Technical Skills Demonstrated

- Analog circuit analysis and design
- Operational amplifier applications
- Comparator and hysteresis circuits
- Positive and negative feedback
- Relaxation oscillator design
- RC integration networks
- LTspice transient simulation
- Hardware prototyping
- Electronic instrumentation
- Experimental characterization
- Technical documentation

---

## Reproducibility and Technical Notes

The original report and LTspice source file are
preserved without modification.

The archived LTspice file contains different resistor
values from the schematic documented in the report.
It also appears to lack the comparator symbol.

The simulation source therefore requires verification
and restoration before the documented simulation can
be reproduced reliably.

A quantitative comparison of theoretical, simulated
and measured frequency and amplitude remains an
opportunity for further characterization.

---

## Future Improvements

- Perform quantitative frequency and amplitude measurements.
- Compare theoretical, simulated and experimental results.
- Investigate component tolerance effects.
- Study comparator propagation delay and output saturation.
- Perform parametric analysis of the RC network.
- Evaluate temperature-dependent frequency stability.
- Develop a PCB-based implementation.

---

## Project Files

| File | Description |
|---|---|
| [Report.pdf](./Report.pdf) | Mathematical derivations, simulation results, hardware photographs and experimental documentation |
| [LT Spice.asc](./LT%20Spice.asc) | Original LTspice circuit source |
| README.md | Project overview and technical documentation |

---

## Conclusion

This project demonstrates the operating principle of
an analog relaxation oscillator through mathematical
analysis, circuit simulation and physical implementation.

It provides practical experience in operational amplifier
circuits, comparator hysteresis, feedback systems,
waveform generation and electronic instrumentation.

---

## Author

**Sahil Raj**

Electronic Systems  
Indian Institute of Technology Madras, India

Developed as part of undergraduate Analog Electronics
laboratory coursework.

---

<div align="center">

**Design • Simulate • Implement • Validate**

[Back to Analog Electronics Portfolio](../)

</div>
