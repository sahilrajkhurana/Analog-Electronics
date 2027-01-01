# Analog Electronics

<div align="center">

### Circuit Design • Simulation • Hardware Implementation

**Sahil Raj | Electronic Systems | IIT Madras**

![Domain](https://img.shields.io/badge/Domain-Analog_Electronics-0078D4?style=for-the-badge)
![LTspice](https://img.shields.io/badge/Simulation-LTspice-A50000?style=for-the-badge)
![Hardware](https://img.shields.io/badge/Hardware-Implementation-238636?style=for-the-badge)
![Institution](https://img.shields.io/badge/Institution-IIT_Madras-8B0000?style=for-the-badge)
![Instrumentation](https://img.shields.io/badge/Instrumentation-ADALM1000-6E40C9?style=for-the-badge)
![Projects](https://img.shields.io/badge/Projects-03-FF9800?style=for-the-badge)

*From analytical circuit design to experimental validation.*

[Project Portfolio](#project-portfolio) •
[System Architecture](#integrated-system-architecture) •
[Technical Skills](#technical-skills) •
[Author](#author)

</div>

---

## Overview

This repository presents a collection of analog electronics
projects developed as part of my Electronic Systems studies
at the Indian Institute of Technology Madras.

The projects explore analog circuit design, mathematical
modelling, signal processing, switching electronics,
hardware prototyping and experimental characterization.

The primary objective is to bridge theoretical concepts
with practical electronic system implementation through
a systematic engineering methodology.

The current portfolio demonstrates the progressive
development of a Class-D amplifier architecture,
beginning with waveform generation, followed by
differential pulse-width modulation and transistor-based
power-stage integration.

---

## Project Portfolio

| No. | Project | Key Concepts | Documentation |
|:---:|---|---|---|
| 01 | Ramp Waveform Generator | Op-Amp Integrator, Schmitt Trigger, Relaxation Oscillator | [View Project](./01-Ramp-Waveform-Generator/) |
| 02 | Differential Converter & PWM Modulator | Differential Signals, PWM, RC Filtering | [View Project](./02-Differential-Converter-and-PWM-Modulator/) |
| 03 | H-Bridge Driver & Class-D Amplifier | BJT Switching, CMOS Drivers, Power Electronics, System Integration | [View Project](./03-H-Bridge-Driver-and-Class-D-Amplifier/) |

Additional projects will be added as the portfolio develops.

---

## Featured Projects

### 01 — Op-Amp-Based Ramp Waveform Generator

![OpAmp](https://img.shields.io/badge/Op--Amp-Integrator-0078D4)
![Feedback](https://img.shields.io/badge/Feedback-Schmitt_Trigger-6E40C9)
![Oscillator](https://img.shields.io/badge/Circuit-Relaxation_Oscillator-238636)

Design and implementation of an analog relaxation
oscillator using an operational amplifier integrator
and a comparator-based Schmitt trigger.

The project investigates capacitor charging and
discharging, comparator hysteresis, oscillation
frequency and triangular waveform generation.

**Technical Highlights**

- MCP6004 operational amplifier.
- LM339N comparator.
- Mathematical frequency and amplitude analysis.
- LTspice transient simulation.
- Breadboard implementation.
- ADALM1000 waveform acquisition.

| Nominal Design Parameter | Theoretical Value |
|---|---:|
| Supply Voltage | 5 V |
| Oscillation Frequency | 5 kHz |
| Ramp Amplitude | 1 Vpp |
| Oscillation Period | 200 µs |

[Explore Complete Project](./01-Ramp-Waveform-Generator/)

---

### 02 — Differential Converter & PWM Modulator

![PWM](https://img.shields.io/badge/Modulation-PWM-FF9800)
![Differential](https://img.shields.io/badge/Signal-Differential-0078D4)
![Filtering](https://img.shields.io/badge/Filtering-RC_Low_Pass-238636)

Design and implementation of a single-ended to
differential signal converter integrated with
a comparator-based pulse-width modulator.

The circuit converts analog input information
into differential PWM signals using the triangular
carrier generated in Project 01.

**Technical Highlights**

- Single-ended to differential signal conversion.
- Unity-gain inverting amplifier.
- Common-mode voltage referencing.
- Comparator-based PWM generation.
- Duty-cycle analysis.
- RC signal reconstruction principles.
- Experimental waveform characterization.

[Explore Complete Project](./02-Differential-Converter-and-PWM-Modulator/)

---

### 03 — H-Bridge Driver & Class-D Amplifier

![ClassD](https://img.shields.io/badge/Amplifier-Class_D-FF9800)
![BJT](https://img.shields.io/badge/Switching-BJT-0078D4)
![CMOS](https://img.shields.io/badge/Driver-CMOS-6E40C9)
![Integration](https://img.shields.io/badge/System-Integrated-238636)

Design and integration of a complementary
BJT-based H-bridge switching stage for a
Class-D amplifier architecture.

The project combines the waveform generator
and differential PWM modulator with CMOS
driver buffers, non-overlapping switching
logic and transistor-based power stages.

**Technical Highlights**

- Complementary 2N2222 and 2N2907 transistors.
- CD4069 CMOS inverter buffers.
- H-bridge switching architecture.
- Transistor base-drive analysis.
- Non-overlapping switching principles.
- Resistive-inductive load modelling.
- Modular hardware integration.
- ADALM1000 experimental waveform acquisition.

[Explore Complete Project](./03-H-Bridge-Driver-and-Class-D-Amplifier/)

---

## Integrated System Architecture

The first three projects form successive stages
of a PWM-controlled Class-D amplifier architecture.

```mermaid
flowchart TD
    A["Analog Input Signal"] --> C["02 — Differential PWM Modulator"]
    B["01 — Ramp Waveform Generator"] --> C
    C --> D["Non-Overlapping Switching Logic"]
    D --> E["CMOS Driver Buffers"]
    E --> F["03 — BJT H-Bridge Driver"]
    F --> G["Resistive-Inductive Load"]

    style A fill:#37474F,color:#fff
    style B fill:#1565C0,color:#fff
    style C fill:#6A1B9A,color:#fff
    style D fill:#E65100,color:#fff
    style E fill:#455A64,color:#fff
    style F fill:#2E7D32,color:#fff
    style G fill:#37474F,color:#fff
```

| Development Stage | Engineering Function |
|---|---|
| Waveform Generation | Triangular carrier generation |
| Signal Conditioning | Differential analog signal conversion |
| Modulation | Analog-to-PWM conversion |
| Switching Control | Non-overlapping switching logic |
| Driver Circuit | Transistor base-drive control |
| Power Stage | Differential load-voltage generation |

This modular approach demonstrates the integration
of individual analog circuit blocks into a larger
electronic system.

---

## Engineering Methodology

```mermaid
flowchart LR
    A["Mathematical Analysis"] --> B["Circuit Design"]
    B --> C["LTspice Simulation"]
    C --> D["Hardware Prototyping"]
    D --> E["Experimental Measurements"]
    E --> F["Performance Evaluation"]

    style A fill:#1565C0,color:#fff
    style B fill:#6A1B9A,color:#fff
    style C fill:#B71C1C,color:#fff
    style D fill:#E65100,color:#fff
    style E fill:#00796B,color:#fff
    style F fill:#2E7D32,color:#fff
```

Each project follows a structured development
process involving theoretical analysis, circuit
simulation, physical implementation and
experimental evaluation.

---

## Technical Skills

### Analog Circuit Design

- Operational amplifier circuits
- Comparator and hysteresis circuits
- Positive and negative feedback
- RC integration networks
- Relaxation oscillators
- Differential signal processing
- Analog signal conditioning
- RC low-pass filtering

### Switching Electronics

- Pulse-width modulation
- Duty-cycle analysis
- Complementary BJT switching
- CMOS logic and inverter buffers
- H-bridge and half-bridge architectures
- Class-D amplifier fundamentals
- Resistive-inductive load modelling

### Simulation and Experimental Engineering

- Mathematical circuit modelling
- LTspice transient simulation
- Breadboard hardware prototyping
- Electronic instrumentation
- Waveform acquisition and analysis
- Experimental characterization
- Modular system integration
- Technical engineering documentation

---

## Tools and Technologies

| Tool | Application |
|---|---|
| LTspice | Circuit simulation and transient analysis |
| ADALM1000 | Signal generation and waveform acquisition |
| Pixelpulse | Experimental waveform visualization |
| Digital Multimeter | Component and electrical measurements |
| Breadboard | Hardware prototyping |
| LaTeX | Mathematical documentation |
| Mermaid | System architecture visualization |
| GitHub | Version control and engineering documentation |

---

## Key Electronic Components

| Component | Application |
|---|---|
| MCP6004 | Operational amplifier circuits |
| LM339N | Comparator and PWM generation |
| CD4069 | CMOS inverter and driver buffering |
| 2N2222 | NPN transistor switching |
| 2N2907 | PNP transistor switching |
| Resistors | Feedback, biasing and current control |
| Capacitors | Integration, coupling and filtering |
| Inductors | Electrical load modelling |

---

## Repository Organization

```text
Analog-Electronics/
│
├── README.md
│
├── 01-Ramp-Waveform-Generator/
│
├── 02-Differential-Converter-and-PWM-Modulator/
│
└── 03-H-Bridge-Driver-and-Class-D-Amplifier/
```

Each project contains its own technical documentation,
original experimental report and LTspice simulation
source, where available.

Circuit schematics, hardware photographs and
experimental waveform captures are included
in the corresponding project reports.

---

## Engineering Applications

The circuit principles explored in this repository
are relevant to:

- Analog and mixed-signal electronic systems
- Audio signal processing
- Class-D audio amplifiers
- Switching power electronics
- Waveform generation systems
- PWM-based control systems
- Embedded hardware interfaces
- Electronic instrumentation
- Motor and actuator driver circuits

---

## Future Development

The portfolio will continue to expand through
additional analog electronics projects and
experimental investigations.

Potential areas of further development include:

- Advanced operational amplifier circuits.
- Active and passive filter design.
- Frequency-domain circuit analysis.
- Quantitative experimental characterization.
- Component tolerance and sensitivity analysis.
- Switching efficiency and power-loss measurements.
- Harmonic distortion analysis.
- PCB design and hardware optimization.
- Reproducible simulation models.

---

## Academic Context

These projects were developed as part of my
undergraduate studies in Electronic Systems
at the Indian Institute of Technology Madras.

The work emphasizes practical circuit design,
analytical reasoning, hardware implementation
and experimental engineering.

Original experimental documentation is preserved
to maintain the authenticity and traceability
of the development process.

Theoretical predictions, simulation results and
experimental observations are distinguished
within individual project documentation.

---

## Author

**Sahil Raj**

Electronic Systems  
Indian Institute of Technology Madras, India

**Research and Technical Interests**

- Analog and Mixed-Signal Electronics
- Embedded Systems
- Electronic Hardware Design
- Signal Processing
- Power Electronics
- Electronic System Development

---

<div align="center">

### From Theory to Functional Electronic Systems

**Design • Simulate • Implement • Integrate • Validate**

![Made with Engineering](https://img.shields.io/badge/Built_with-Engineering-0078D4?style=flat-square)
![Learning](https://img.shields.io/badge/Focus-Continuous_Learning-238636?style=flat-square)

</div>
