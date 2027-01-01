# H-Bridge Driver & Class-D Amplifier Integration

<div align="center">

### Switching Amplifiers | Power Electronics | Analog System Integration

**Sahil Raj · Electronic Systems · IIT Madras**

![Analog](https://img.shields.io/badge/Domain-Analog_Electronics-0078D4?style=for-the-badge)
![Class D](https://img.shields.io/badge/Amplifier-Class_D-FF9800?style=for-the-badge)
![LTspice](https://img.shields.io/badge/Simulation-LTspice-A50000?style=for-the-badge)
![Hardware](https://img.shields.io/badge/Hardware-Implemented-238636?style=for-the-badge)
![PWM](https://img.shields.io/badge/Control-PWM-6E40C9?style=for-the-badge)
![ADALM1000](https://img.shields.io/badge/Instrumentation-ADALM1000-455A64?style=for-the-badge)

*From analog waveform generation to transistor-based
switching amplifier integration.*

[Project Report](./Report.pdf) •
[LTspice Source](./LTspice.asc) •
[Analog Electronics Portfolio](../)

</div>

---

## Project Overview

This project focuses on the design, simulation and
hardware implementation of a complementary BJT-based
H-bridge driver for a Class-D amplifier architecture.

The system integrates a triangular waveform generator,
differential PWM modulator, CMOS inverter buffers,
non-overlapping switching logic and transistor-based
power stages.

The project builds upon previously developed analog
circuits, demonstrating the transition from individual
functional blocks to an integrated electronic system.

---

## Project Highlights

| Feature | Implementation |
|---|---|
| Amplifier Architecture | Class-D |
| Power Stage | BJT-Based H-Bridge |
| Switching Transistors | 2N2222 and 2N2907 |
| Driver Technology | CMOS Logic |
| Modulation Technique | Differential PWM |
| Nominal Supply Voltage | 5 V |
| Load Model | Resistive-Inductive |
| Simulation Environment | LTspice |
| Hardware Implementation | Breadboard |
| Instrumentation | ADALM1000 |
| Waveform Acquisition | Pixelpulse |

---

## Design Objectives

- Design a complementary transistor-based H-bridge.
- Implement NPN and PNP transistor switching stages.
- Investigate CMOS inverter-based transistor driving.
- Analyze transistor base current and saturation.
- Study non-overlapping switching signals.
- Minimize the risk of shoot-through conduction.
- Investigate resistive and inductive load behaviour.
- Integrate waveform generation and PWM modulation.
- Evaluate system behaviour through simulation
  and experimental waveform acquisition.

---

## System Architecture

```mermaid
flowchart TD
    A["Analog Input"] --> C["Differential PWM Modulator"]
    B["Triangular Waveform Generator"] --> C
    C --> D["PWM Positive"]
    C --> E["PWM Negative"]
    D --> F["Non-Overlapping Switching Logic"]
    E --> F
    F --> G["CMOS Driver Buffers"]
    G --> H["BJT H-Bridge"]
    H --> I["Resistive-Inductive Load"]

    style B fill:#1565C0,color:#fff
    style C fill:#6A1B9A,color:#fff
    style F fill:#E65100,color:#fff
    style G fill:#455A64,color:#fff
    style H fill:#2E7D32,color:#fff
    style I fill:#37474F,color:#fff
```

---

## System Integration

This project combines three major functional stages
developed through successive analog electronics
experiments.

| Stage | Function | Project |
|:---:|---|---|
| 01 | Triangular carrier generation | [Ramp Waveform Generator](../01-Ramp-Waveform-Generator/) |
| 02 | Differential PWM generation | [PWM Modulator](../02-Differential-Converter-and-PWM-Modulator/) |
| 03 | Transistor-based switching stage | H-Bridge Driver |

The modular architecture demonstrates how individual
analog circuits can be integrated into a larger
switching amplifier system.

---

## Working Principle

### 1. Triangular Waveform Generation

An operational amplifier integrator and a
comparator-based Schmitt trigger generate the
triangular carrier waveform required for PWM
modulation.

### 2. Differential PWM Modulation

The analog input is converted into differential
signals and compared against the triangular carrier.

The resulting PWM signals encode the analog input
through variations in their duty cycles.

### 3. Non-Overlapping Switching Logic

The switching logic is designed to introduce a
separation between the switching events of
complementary transistors.

This interval, commonly referred to as dead time,
helps prevent simultaneous conduction of the
high-side and low-side transistors.

### 4. CMOS Driver Stage

CMOS inverter buffers provide logic-level control
signals for the transistor switching network.

Base resistors regulate the current supplied to
the transistor base terminals.

### 5. H-Bridge Power Stage

The H-bridge consists of two complementary
transistor half-bridges.

The switching network controls the voltage
polarity applied across the connected load.

### 6. Load Modelling

A resistive-inductive load represents the electrical
characteristics of a speaker, including its winding
resistance and inductance.

---

## H-Bridge Topology

```mermaid
flowchart TD
    V["VDD — 5 V"] --> Q3["Q3 — PNP 2N2907"]
    V --> Q4["Q4 — PNP 2N2907"]
    Q3 --> A(("Node A"))
    Q4 --> B(("Node B"))
    A --- L["R-L Load"]
    L --- B
    A --> Q1["Q1 — NPN 2N2222"]
    B --> Q2["Q2 — NPN 2N2222"]
    Q1 --> G["Ground"]
    Q2 --> G

    style Q3 fill:#1565C0,color:#fff
    style Q4 fill:#1565C0,color:#fff
    style Q1 fill:#2E7D32,color:#fff
    style Q2 fill:#2E7D32,color:#fff
    style L fill:#E65100,color:#fff
```

*Conceptual representation of the complementary
BJT H-bridge architecture.*

### Ideal Switching States

| Q3 | Q1 | Q4 | Q2 | Load Condition |
|---|---|---|---|---|
| ON | OFF | OFF | ON | Positive voltage |
| OFF | ON | ON | OFF | Negative voltage |
| OFF | OFF | OFF | OFF | All switches disabled |

For an inductive load, the current cannot change
instantaneously. Appropriate current paths and
transient protection must therefore be considered
during switching transitions.

---

## Hardware Components

| Component | Specification | Application |
|---|---|---|
| NPN Transistor | 2N2222 | Low-side switching |
| PNP Transistor | 2N2907 | High-side switching |
| CMOS Inverter | CD4069 | Logic buffering |
| Base Resistors | Resistive network | Base current control |
| Load Resistors | Resistive load | Load characterization |
| Capacitors | 10 nF, 100 nF, 1 µF | Report-listed components |
| PWM Generator | Project 02 | Modulation signals |
| Ramp Generator | Project 01 | Carrier generation |
| ADALM1000 | Active Learning Module | Signal acquisition |
| Breadboard | Prototyping platform | Hardware implementation |

---

## Mathematical Analysis

### PWM Duty Cycle

The duty cycle of a PWM signal is defined as:

$$
D = \frac{T_{ON}}{T}
$$

Expressed as a percentage:

$$
D_{\mathrm{percent}} = \frac{T_{ON}}{T} \times 100
$$

### Differential Load Voltage

The instantaneous voltage across the H-bridge
load is:

$$
V_L = V_A - V_B
$$

For ideal bridge output levels of zero and VDD:

$$
V_{L,avg} = V_{DD}(D_p-D_n)
$$

### Transistor Base Current

For an ideal low-side NPN transistor driver:

$$
I_B \approx \frac{V_{drive}-V_{BE}}{R_B}
$$

The forced current gain is:

$$
\beta_{forced} = \frac{I_C}{I_B}
$$

Adequate base current is required to achieve
transistor saturation under the intended load.

### Resistive-Inductive Load

The impedance of the electrical load model is:

$$
Z_L = R+j\omega L
$$

The magnitude of the impedance is:

$$
|Z_L| = \sqrt{R^2+(\omega L)^2}
$$

The electrical time constant is:

$$
\tau = \frac{L}{R}
$$

### Amplifier Efficiency

Amplifier efficiency expressed as a percentage is:

$$
\eta = \frac{P_{out}}{P_{in}}\times100
$$

Class-D amplifier architectures aim to reduce
power dissipation by operating transistors
primarily as switching devices.

---

## LTspice Simulation

The circuit was simulated using LTspice to
investigate PWM-controlled transistor switching
and system integration.

The simulation documentation includes:

- Triangular waveform generation.
- Differential PWM modulation.
- Switching-control logic.
- Complementary transistor switching.
- H-bridge power-stage architecture.
- Resistive-inductive load modelling.
- Transient waveform analysis.

### Documented Simulation Parameters

| Parameter | Value |
|---|---:|
| Supply Voltage | 5 V |
| H-Bridge Input Frequency | 312.5 Hz |
| Input Amplitude | 0.4 V peak |
| Input DC Offset | 2.5 V |
| Base Resistors | 100 kΩ |
| Timing Capacitors | 1 nF |
| Load Resistor R1 | 16 Ω |
| Load Resistor R2 | 16 Ω |
| Load Inductance | 500 µH |
| Transient Duration | 10 ms |

These values are based on the H-bridge schematic
documented in the experimental report.

The two series load resistors provide a total
nominal resistance of 32 Ω.

### Simulation Documentation

| Circuit Stage | Documentation |
|---|---|
| Triangular Waveform Generator | [View Schematic](./Report.pdf#page=2) |
| PWM Modulator | [View Schematic](./Report.pdf#page=3) |
| H-Bridge Driver | [View Schematic](./Report.pdf#page=4) |
| PWM Waveforms | [View Results](./Report.pdf#page=5) |

[Open LTspice Source](./LTspice.asc)

---

## Hardware Implementation

The circuit was physically implemented using
breadboard-based electronic components.

Individual functional stages were assembled
before integration into the complete system.

### Stage 01 — Triangular Waveform Generator

Implementation of the operational amplifier
integrator and Schmitt trigger circuit.

[View Hardware Implementation](./Report.pdf#page=6)

### Stage 02 — PWM Modulator

Implementation of differential signal conversion
and comparator-based PWM modulation.

[View Hardware Implementation](./Report.pdf#page=7)

### Stage 03 — H-Bridge Driver

Implementation of CMOS driver circuitry and
complementary transistor switching stages.

[View Hardware Implementation](./Report.pdf#page=8)

### Stage 04 — Complete System Integration

Integration of the waveform generator, PWM
modulator and H-bridge driver with ADALM1000
instrumentation.

[View Integrated Hardware](./Report.pdf#page=9)

---

## Experimental Results

The integrated system was evaluated using
ADALM1000 and Pixelpulse waveform acquisition.

| Signal | Observation |
|---|---|
| Analog Input | Sinusoidal reference waveform |
| PWM Positive | Input-dependent switching |
| PWM Negative | Opposite duty-cycle variation |
| Integrated Hardware | Breadboard-based system integration |

The experimental report contains waveform
captures documenting PWM signal generation
within the integrated system.

[View Experimental Waveforms](./Report.pdf#page=10)

### Validation Summary

| Development Stage | Documentation |
|---|---|
| Circuit Design | Documented |
| LTspice Simulation | Documented |
| Breadboard Implementation | Documented |
| System Integration | Documented |
| PWM Waveform Acquisition | Documented |
| Quantitative Efficiency Measurement | Future Work |
| Audio Distortion Analysis | Future Work |

---

## Engineering Methodology

```mermaid
flowchart LR
    A["Circuit Analysis"] --> B["LTspice Simulation"]
    B --> C["Hardware Prototyping"]
    C --> D["System Integration"]
    D --> E["Waveform Acquisition"]
    E --> F["Performance Evaluation"]
```

---

## Technical Skills Demonstrated

- Analog electronic system design
- Complementary BJT switching circuits
- H-bridge and half-bridge architectures
- Class-D amplifier fundamentals
- CMOS logic and inverter buffering
- Differential pulse-width modulation
- Non-overlapping switching logic
- Transistor base-drive analysis
- Resistive-inductive load modelling
- LTspice transient simulation
- Breadboard hardware prototyping
- Electronic instrumentation
- Experimental waveform analysis
- Modular system integration
- Technical engineering documentation

---

## Engineering Applications

The principles explored in this project are
relevant to:

- Class-D audio amplifiers
- Switching power converters
- DC motor drivers
- H-bridge control systems
- PWM-based power electronics
- Embedded actuator interfaces
- Mixed-signal electronic systems

---

## Reproducibility and Technical Notes

The original experimental report and LTspice
source file are preserved without modification.

The documented simulation parameters should
be checked against the archived LTspice source
before reproducing the experiment.

Any hierarchical circuit blocks and external
component models must be available in the
LTspice environment.

The documented 100 kΩ base resistors require
further evaluation to determine whether adequate
base current is available for transistor
saturation under the intended load.

The experimental report documents hardware
integration and PWM waveform acquisition.

Quantitative measurements of switching efficiency,
dead time, delivered audio power and harmonic
distortion are not provided.

---

## Future Improvements

- Optimize transistor base-drive current.
- Quantify switching dead time.
- Investigate shoot-through current.
- Characterize transistor switching losses.
- Evaluate inductive switching transients.
- Implement an LC output reconstruction filter.
- Measure output power and amplifier efficiency.
- Perform FFT and harmonic distortion analysis.
- Compare BJT and MOSFET switching architectures.
- Develop a PCB-based Class-D amplifier prototype.

---

## Project Files

| File | Description |
|---|---|
| [Report.pdf](./Report.pdf) | Circuit schematics, simulation results, hardware photographs and experimental waveforms |
| [LTspice.asc](./LTspice.asc) | Original LTspice circuit schematic |
| README.md | Technical project documentation |

---

## Repository Structure

```text
03-H-Bridge-Driver-and-Class-D-Amplifier/
├── README.md
├── Report.pdf
└── LTspice.asc
```

---

## Conclusion

This project demonstrates the integration of
analog waveform generation, differential PWM
modulation and complementary transistor
switching within a Class-D amplifier architecture.

The work combines circuit analysis, simulation,
physical hardware implementation and experimental
waveform acquisition.

It provides practical insight into modular
electronic system design, switching electronics
and the development of power amplifier architectures.

---

## Author

**Sahil Raj**

Electronic Systems  
Indian Institute of Technology Madras, India

Developed as part of undergraduate Analog
Electronics laboratory coursework.

**Technical Interests:** Analog Electronics,
Embedded Systems, Hardware Design and
Electronic System Development.

---

<div align="center">

**Design • Simulate • Integrate • Validate**

[Project 01](../01-Ramp-Waveform-Generator/) •
[Project 02](../02-Differential-Converter-and-PWM-Modulator/) •
[Back to Analog Electronics Portfolio](../)

</div>
