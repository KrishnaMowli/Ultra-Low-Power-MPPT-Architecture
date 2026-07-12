<p align="center">
  <img src="Assets/Banner.png" alt="Adaptive Step-Size TVCB-MPPT Banner" width="100%">
</p>

---
...
# Adaptive Step-Size Time-to-Voltage Converter Based Maximum Power Point Tracking (TVCB-MPPT)

### Ultra-Low-Power Energy Harvesting Architecture for Battery-less IoT Systems using 45 nm CMOS Technology

<p align="center">

![Cadence](https://img.shields.io/badge/Cadence-Virtuoso-red)
![CMOS](https://img.shields.io/badge/Technology-45nm_CMOS-blue)
![MPPT](https://img.shields.io/badge/Tracking_Efficiency-99.97%25-success)
![Accuracy](https://img.shields.io/badge/Tracking_Accuracy-99.9985%25-brightgreen)
![IoT](https://img.shields.io/badge/Application-Battery--less_IoT-orange)
![Status](https://img.shields.io/badge/Project-Completed-success)

</p>

---

<p align="center">

**Bachelor of Technology Final Year Project**

Department of Electronics and Communication Engineering

**National Institute of Technology Tiruchirappalli**

</p>

---

<p align="center">

<img src="Architecture/MPP_Complete_Architecture.png" width="900">

</p>

---

> **An adaptive analog MPPT architecture that enhances the conventional Time-to-Voltage Converter Based Maximum Power Point Tracking (TVCB-MPPT) by introducing an adaptive perturbation mechanism capable of reducing steady-state tracking error by nearly two orders of magnitude while maintaining ultra-fast online convergence.**


## Table of Contents

- [Project Overview](#project-overview)
- [Motivation](#motivation)
- [Research Contribution](#research-contribution)
- [System Architecture](#system-architecture)
- [Circuit Block Design](#circuit-block-design)
- [Simulation Results](#simulation-results)
- [Performance Evaluation](#performance-evaluation)
- [Repository Organization](#repository-organization)
- [Documentation](#documentation)
- [Future Improvements](#future-improvements)
- [References](#references)
- [Authors](#authors)

## Project Overview

Maximum Power Point Tracking (MPPT) is an essential function in photovoltaic energy harvesting systems because the operating point of a solar cell continuously changes with irradiance, temperature, and load conditions. Efficient MPPT enables the energy harvesting front-end to continuously extract the maximum available power from the photovoltaic source.

This project presents the design and implementation of an **Adaptive Time-to-Voltage Converter Based Maximum Power Point Tracking (TVCB-MPPT)** architecture implemented in **45 nm CMOS technology** using **Cadence Virtuoso**.

Unlike conventional analog MPPT architectures that employ a fixed perturbation step, the proposed design introduces an adaptive perturbation mechanism capable of dynamically reducing the perturbation magnitude after detecting steady-state oscillations. This substantially improves tracking precision while maintaining the fast convergence characteristics of the original TVCB-MPPT architecture.

The proposed architecture targets **battery-less IoT nodes**, where every microwatt of harvested energy directly impacts system lifetime and autonomous operation.

## Motivation

The rapid growth of battery-less Internet of Things (IoT) devices has created a strong demand for highly efficient energy harvesting circuits capable of operating from extremely low input power levels. Among the available renewable energy sources, photovoltaic (PV) cells remain one of the most attractive options due to their scalability, long operational lifetime, and compatibility with low-power embedded systems.

However, the output characteristics of a photovoltaic source continuously vary with environmental conditions such as solar irradiance, temperature, and load impedance. Consequently, the operating point of the PV cell must be continuously adjusted to ensure that the maximum available power is extracted.

Maximum Power Point Tracking (MPPT) algorithms address this challenge by dynamically controlling the duty cycle of the DC-DC converter connected to the photovoltaic source.

Although numerous MPPT techniques have been proposed, many conventional implementations rely on digital signal processing, power-hungry controllers, or computationally intensive averaging techniques. These approaches increase silicon area, power consumption, and tracking latency, making them unsuitable for ultra-low-power energy harvesting applications.

The Time-to-Voltage Converter Based MPPT (TVCB-MPPT) architecture overcomes many of these limitations by directly converting the conduction time of the boost converter into an analog voltage, eliminating the need for complex digital processing while achieving extremely fast online tracking.

This project further enhances the original TVCB-MPPT architecture by introducing an adaptive perturbation mechanism that significantly improves steady-state tracking accuracy without sacrificing convergence speed, making it well suited for self-powered IoT sensor nodes.

# Research Contribution

The proposed work extends the baseline Time-to-Voltage Converter Based MPPT architecture by introducing an **Adaptive Variable Step-Size Perturbation Mechanism** that minimizes steady-state oscillations around the Maximum Power Point (MPP).

Traditional fixed-step perturbation methods continuously oscillate around the MPP after convergence. Although these oscillations are necessary to maintain tracking, they introduce a permanent tracking error that limits the achievable efficiency.

The proposed architecture detects these oscillatory conditions using a custom **Voltage-Controlled Oscillator (VCO)** based perturbation monitoring circuit. Once steady-state oscillation is detected, the perturbation pulse width is automatically reduced, allowing the controller to continue tracking with a significantly smaller duty-cycle adjustment.

This adaptive strategy provides two major advantages:

- Fast convergence during startup and transient operating conditions.
- Extremely high tracking precision after reaching the Maximum Power Point.

### Proposed Improvement

```text
Conventional TVCB-MPPT

Fixed Perturbation Step
          │
          ▼
Fast Tracking
          │
          ▼
Permanent Oscillation around MPP
          │
          ▼
Tracking Error


────────────────────────────────────────────


Proposed Adaptive TVCB-MPPT

Large Perturbation Step
          │
          ▼
Fast Tracking
          │
          ▼
Oscillation Detection
          │
          ▼
Adaptive Step Reduction
          │
          ▼
Fine Tracking
          │
          ▼
Near-Zero Steady-State Error
```

### Key Achievements

- Designed in **45 nm CMOS technology**
- Implemented entirely in **Cadence Virtuoso**
- Preserved **440 μs online tracking time**
- Improved tracking efficiency to **99.97%**
- Reduced steady-state tracking error from **0.15%** to **0.0015%**
- Achieved approximately **100× improvement in tracking accuracy** compared with the fixed-step architecture

# System Architecture

The proposed Adaptive TVCB-MPPT architecture is composed of a set of low-power analog circuit blocks that operate cooperatively to continuously extract the maximum available power from a photovoltaic (PV) energy source.

Unlike conventional digital MPPT implementations that require computationally intensive processing, the proposed architecture performs maximum power point tracking using analog signal processing. This significantly reduces power consumption while enabling fast online convergence, making it highly suitable for battery-less IoT applications.

The complete closed-loop architecture is illustrated below.

<p align="center">
<img src="Architecture/MPP_Complete_Architecture.png" width="950">
</p>

---

## System Operation

The MPPT controller operates as a closed-loop feedback system.

The conduction interval of the boost converter switch is continuously monitored and translated into an analog voltage using a Time-to-Voltage Converter (TVC). This analog representation provides information regarding whether the operating point is moving towards or away from the Maximum Power Point (MPP).

Based on this information, the controller dynamically adjusts the PWM duty cycle controlling the boost converter. Once steady-state oscillations around the MPP are detected, the adaptive perturbation circuit automatically reduces the perturbation magnitude, enabling significantly finer tracking accuracy.

The complete control sequence can be summarized as:

```text
Photovoltaic Source

        │
        ▼

Boost Converter

        │
        ▼

Time-to-Voltage Converter

        │
        ▼

Dynamic Comparator

        │
        ▼

Hill-Climbing Decision Generator

        │
        ▼

Adaptive Step-Size Generator

        │
        ▼

PWM Generator

        │
        ▼

Boost Converter Duty Cycle Update

        │
        ▼

Maximum Power Point Tracking
```

---

## Major Functional Blocks

The complete architecture consists of six primary functional modules:

| Functional Block | Purpose |
|------------------|---------|
| **Boost Converter** | Transfers energy from the photovoltaic source while operating in Discontinuous Conduction Mode (DCM). |
| **Time-to-Voltage Converter (TVC)** | Converts the PMOS conduction interval into an analog voltage representation. |
| **Dynamic Latched Comparator** | Compares consecutive conduction intervals to determine the direction of movement relative to the MPP. |
| **Hill-Climbing Decision Generator** | Implements the hardware Perturb-and-Observe (P&O) decision logic. |
| **Adaptive Step-Size Generator** | Detects steady-state oscillations and dynamically reduces the perturbation step size. |
| **PWM Generator** | Converts the analog control voltage into the switching signal for the boost converter. |

Together, these blocks implement a fully analog MPPT controller that combines fast convergence with extremely high steady-state tracking accuracy while maintaining very low power consumption.

# Circuit Block Design

The proposed Adaptive TVCB-MPPT architecture is composed of six analog functional blocks that together implement a complete closed-loop Maximum Power Point Tracking system. Each block was individually designed and verified in Cadence Virtuoso before being integrated into the complete energy harvesting front-end.

Unlike conventional digital MPPT controllers, every functional block in this work has been implemented using analog CMOS circuits, enabling extremely low power consumption while preserving high-speed operation.

---

## Boost Converter

<p align="center">
<img src="Architecture/Boost_Converter.png" width="750">
</p>

The boost converter serves as the primary power processing stage between the photovoltaic source and the load. Operating in **Discontinuous Conduction Mode (DCM)**, it efficiently transfers harvested energy while maintaining a compact silicon footprint through the use of a relatively small inductor.

The converter duty cycle is continuously adjusted by the MPPT controller to ensure operation at the photovoltaic maximum power point.

### Key Characteristics

- DCM operation
- High conversion efficiency
- Low switching losses
- Optimized for ultra-low-power energy harvesting

---

## Time-to-Voltage (T2) Comparison Block

<p align="center">
<img src="Architecture/T2_Comparision_Block.png" width="750">
</p>

The Time-to-Voltage Converter (TVC) is the core sensing element of the proposed MPPT architecture. Instead of estimating power through computationally intensive voltage-current multiplication, the circuit measures the PMOS conduction interval and converts it into an equivalent analog voltage.

Successive conduction intervals are represented by capacitor voltages corresponding to the previous and current switching cycles. A dynamically latched comparator determines whether the operating point is moving toward or away from the Maximum Power Point.

This analog comparison eliminates the need for digital averaging while enabling rapid online tracking.

### Primary Functions

- Converts conduction time into voltage
- Stores previous and current switching information
- Enables instantaneous analog comparison
- Generates tracking direction information

---

## Timing Generator

<p align="center">
<img src="Architecture/Timing_Generator.png" width="700">
</p>

The Timing Generator synchronizes every operation within the MPPT controller. It allocates dedicated time windows for capacitor precharging, system settling, comparator evaluation, perturbation generation, and PWM updating.

A carefully designed timing sequence guarantees that each functional block operates without timing conflicts while preserving deterministic controller behavior.

### Responsibilities

- MPPT cycle sequencing
- Capacitor precharge control
- Comparator triggering
- Perturbation synchronization
- PWM update scheduling

---

## Hill-Climbing Decision Generator

<p align="center">
<img src="Architecture/Hill_Climbing_Decision_Generator.png" width="700">
</p>

This block implements the hardware realization of the classical Perturb-and-Observe (P&O) algorithm.

Using the comparator output, the circuit determines whether the PWM duty cycle should increase or decrease during the subsequent switching cycle. The decision is executed entirely through analog circuitry using current mirrors and sequential logic, eliminating processor intervention.

### Functions

- Implements hardware P&O algorithm
- Determines perturbation direction
- Updates control voltage
- Drives adaptive tracking loop

---

## PWM Generator

<p align="center">
<img src="Architecture/PWM_Generator.png" width="700">
</p>

The PWM Generator converts the analog control voltage generated by the hill-climbing circuit into a variable duty-cycle switching signal for the boost converter.

A precision sawtooth waveform is compared against the control voltage to generate stable PWM pulses with minimal timing jitter.

### Features

- Analog PWM generation
- High timing accuracy
- Stable switching frequency
- Continuous duty-cycle modulation

---

## Adaptive Step-Size Perturbation Modulator

<p align="center">
<img src="Architecture/Perturbation_Modulator.png" width="700">
</p>

The Adaptive Step-Size Generator represents the principal contribution of this project.

Conventional fixed-step MPPT controllers continue oscillating around the Maximum Power Point after convergence, producing unnecessary steady-state tracking error.

The proposed circuit continuously monitors perturbation behavior using a Voltage-Controlled Oscillator (VCO) based oscillation detector. Once repetitive charge-discharge behavior is detected, the perturbation pulse width is automatically reduced by approximately two orders of magnitude.

As a result, the controller preserves fast convergence while dramatically improving steady-state tracking accuracy.

### Engineering Advantages

- Automatic oscillation detection
- Adaptive perturbation scaling
- Reduced steady-state oscillation
- Approximately 100× reduction in tracking error
- Improved overall MPPT efficiency

---

## Integrated Closed-Loop Operation

The interaction between all circuit blocks can be summarized as follows:

```text
Photovoltaic Source
        │
        ▼
Boost Converter
        │
        ▼
Time-to-Voltage Converter
        │
        ▼
Dynamic Comparator
        │
        ▼
Hill-Climbing Decision Generator
        │
        ▼
Adaptive Step-Size Generator
        │
        ▼
PWM Generator
        │
        ▼
Updated Duty Cycle
        │
        ▼
Maximum Power Point Tracking
```

The modular architecture enables each functional block to perform a dedicated task while collectively realizing a fully analog, adaptive Maximum Power Point Tracking controller suitable for ultra-low-power energy harvesting applications.


# Simulation Results

The proposed Adaptive TVCB-MPPT architecture was extensively verified through transient simulations in **Cadence Virtuoso**. Individual circuit blocks were first validated independently before evaluating the complete closed-loop MPPT controller.

The simulation campaign focused on verifying:

- Correct operation of each analog functional block.
- Stable boost converter operation under DCM.
- Accurate PWM generation.
- Reliable Time-to-Voltage conversion.
- Correct comparator operation.
- Performance of the adaptive perturbation mechanism.
- Overall MPPT efficiency and tracking accuracy.

---

# Boost Converter Analysis

The boost converter forms the primary power-processing stage of the energy harvesting front-end. Its operation was verified by observing the switching behavior of the power devices together with the inductor and diode currents.

<p align="center">
<img src="Simulation_Results/Boost_Converter_Analysis/Boost_Converter_Operation.png" width="850">
</p>

### Validation Objectives

- Stable DCM operation
- Proper PMOS/NMOS switching sequence
- Inductor current charging and discharging
- Diode conduction verification
- Energy transfer to the output capacitor

The simulated waveforms confirm that the converter operates as expected under discontinuous conduction while maintaining the desired switching sequence required for efficient MPPT operation.

---

# Time-to-Voltage (T2) Comparison Block

The Time-to-Voltage Converter is the sensing core of the proposed MPPT controller. This block converts the conduction interval of the power switch into capacitor voltages, allowing purely analog comparison between consecutive switching cycles.

<p align="center">
<img src="Simulation_Results/T2_Comparison_Block/Complete_T2_Comparison.png" width="850">
</p>

Additional transient simulations verify the internal operation of the comparison circuitry.

<p align="center">
<img src="Simulation_Results/T2_Comparison_Block/VC2_Old_Discharge.png" width="700">
</p>

<p align="center">
<img src="Simulation_Results/T2_Comparison_Block/VC2_New_Discharge.png" width="700">
</p>

<p align="center">
<img src="Simulation_Results/T2_Comparison_Block/Comparator_Output.png" width="700">
</p>

### Simulation Highlights

- Capacitor precharge operation
- Linear capacitor discharge characteristics
- Accurate time-to-voltage conversion
- Comparator switching behavior
- Correct tracking direction generation

These simulations demonstrate reliable analog comparison between successive switching cycles without requiring digital computation.

---

# PWM Generator

The PWM Generator converts the analog control voltage generated by the hill-climbing circuit into the switching signal applied to the boost converter.

<p align="center">
<img src="Simulation_Results/PWM_Generator/PWM_Waveform_Generation.png" width="800">
</p>

### Validation Objectives

- Stable PWM generation
- Duty-cycle modulation
- Constant switching frequency
- Analog control voltage translation

The waveform verifies the accurate generation of PWM signals required for closed-loop duty-cycle control.

---

# Adaptive Step-Size Operation

The adaptive perturbation mechanism represents the primary enhancement introduced in this work.

<p align="center">
<img src="Simulation_Results/Adaptive_Step_Size/Adaptive_Step_Size_Response.png" width="850">
</p>

The simulation demonstrates the transition from coarse perturbation during transient operation to fine perturbation after convergence, thereby minimizing steady-state oscillations around the Maximum Power Point.

### Key Observations

- Automatic oscillation detection
- Adaptive perturbation pulse-width modulation
- Smooth convergence
- Reduced steady-state tracking error

---

# Performance Evaluation

The proposed controller was evaluated under different photovoltaic operating conditions and compared against the original fixed-step TVCB-MPPT architecture.

### MPPT Efficiency

<p align="center">
<img src="Simulation_Results/Performance_Analysis/MPP_Efficiency_Table.png" width="700">
</p>

---

### Efficiency versus Source Resistance

<p align="center">
<img src="Simulation_Results/Performance_Analysis/Efficiency_vs_Input_Resistance_0.3V.png" width="700">
</p>

<p align="center">
<img src="Simulation_Results/Performance_Analysis/Efficiency_vs_Input_Resistance_0.5V.png" width="700">
</p>

<p align="center">
<img src="Simulation_Results/Performance_Analysis/Efficiency_vs_Input_Resistance_0.8V.png" width="700">
</p>

These simulations demonstrate consistent MPPT performance across varying source conditions.

---

### Input Voltage Characteristics

<p align="center">
<img src="Simulation_Results/Performance_Analysis/Input_Voltage_vs_Time_0.3V.png" width="700">
</p>

<p align="center">
<img src="Simulation_Results/Performance_Analysis/Input_Voltage_vs_Time_0.5V.png" width="700">
</p>

<p align="center">
<img src="Simulation_Results/Performance_Analysis/Input_Voltage_vs_Time_0.8V.png" width="700">
</p>

These plots illustrate the controller's behavior over a wide range of photovoltaic operating voltages.

---

### Performance Comparison

<p align="center">
<img src="Simulation_Results/Performance_Analysis/Performance_Comparison_Table.png" width="900">
</p>

The comparison confirms that the proposed Adaptive TVCB-MPPT architecture preserves the fast convergence characteristics of the original controller while significantly improving steady-state tracking accuracy.

---

### Step-Size Comparison

<p align="center">
<img src="Simulation_Results/Performance_Analysis/Step_Size_Error_Comparison.png" width="700">
</p>

The adaptive perturbation mechanism reduces the tracking error by approximately two orders of magnitude while maintaining nearly identical convergence speed.

---

## Simulation Summary

The complete Cadence Virtuoso simulation campaign validates both the functionality and effectiveness of the proposed Adaptive TVCB-MPPT architecture.

The results demonstrate:

- Stable analog circuit operation
- Reliable MPPT convergence
- Ultra-fast online tracking
- High tracking efficiency
- Significant reduction in steady-state tracking error
- Improved suitability for battery-less IoT energy harvesting systems


# Performance Summary

The proposed Adaptive Step-Size TVCB-MPPT architecture successfully demonstrates that analog MPPT systems can simultaneously achieve rapid convergence and extremely high steady-state tracking accuracy without introducing computationally expensive digital processing.

By incorporating an adaptive perturbation mechanism into the conventional Time-to-Voltage Converter Based MPPT architecture, the proposed design substantially reduces oscillation around the Maximum Power Point while preserving the fast online tracking characteristics of the original controller.

## Key Performance Metrics

| Parameter | Proposed Architecture |
|-----------|----------------------:|
| Technology Node | **45 nm CMOS** |
| Design Environment | **Cadence Virtuoso** |
| MPPT Algorithm | Adaptive TVCB-MPPT |
| Converter Topology | Boost Converter (DCM) |
| Switching Frequency | **71 kHz** |
| Online Tracking Time | **440 μs** |
| Tracking Efficiency | **99.97 %** |
| Tracking Accuracy | **99.9985 %** |
| Steady-State Tracking Error | **0.0015 %** |

---

# Repository Organization

```text
Ultra-Low-Power-MPPT-Architecture
│
├── README.md
│
├── Architecture/
│   ├── README.md
│   ├── System_Architecture.png
│   ├── Boost_Converter.png
│   ├── Timing_Generator.png
│   ├── T2_Comparison_Block.png
│   ├── Hill_Climbing_Decision_Generator.png
│   ├── PWM_Generator.png
│   └── Perturbation_Modulator.png
│
├── Documentation/
│   ├── README.md
│   ├── Final_Project_Report.pdf
│   └── Project_Presentation.pdf
│
├── Literature/
│   ├── README.md
│   └── Base_IEEE_Paper.pdf
│
├── Simulation_Results/
│   ├── Adaptive_Step_Size/
│   ├── Boost_Converter_Analysis/
│   ├── Performance_Analysis/
│   ├── PWM_Generator/
│   ├── T2_Comparison_Block/
│   └── README.md
│
└── Cadence_Virtuoso/
```

---

# Documentation

The repository includes complete project documentation to enable readers to understand both the theoretical foundation and practical implementation of the proposed architecture.

| Document | Description |
|----------|-------------|
| **Final_Project_Report.pdf** | Complete project report describing system architecture, circuit implementation, simulations, and performance evaluation. |
| **Project_Presentation.pdf** | Final B.Tech project presentation summarizing the motivation, methodology, simulation results, and key contributions. |

---

# Applications

The proposed architecture is suitable for a wide range of ultra-low-power energy harvesting systems, including:

- Battery-less IoT sensor nodes
- Wireless sensor networks
- Wearable electronic devices
- Biomedical implants
- Environmental monitoring systems
- Smart agriculture
- Remote autonomous sensing platforms
- Energy harvesting front-end integrated circuits

---

# Future Work

The current implementation establishes a low-power analog MPPT architecture that can be extended in several directions.

Possible future developments include:

- Full custom layout implementation and post-layout verification
- Silicon fabrication and hardware validation
- Integration with cold-start circuits
- Dynamic adaptation under rapidly changing irradiance conditions
- Multi-source energy harvesting (solar + thermoelectric + vibration)
- Machine learning assisted adaptive MPPT
- Ultra-low-power sub-threshold CMOS implementation
- ASIC integration for self-powered IoT platforms

---

# Skills Demonstrated

This project demonstrates practical experience in:

### Analog & Mixed-Signal IC Design

- Analog CMOS Circuit Design
- Low-Power VLSI Design
- Power Management IC Design
- Cadence Virtuoso

### Energy Harvesting

- Maximum Power Point Tracking (MPPT)
- DC-DC Boost Converters
- Ultra-Low-Power Systems
- Battery-less IoT

### Circuit Design

- Comparator Design
- PWM Generator Design
- Oscillator Design
- Current Mirror Design
- Analog Control Systems

### Research

- Architecture Design
- Performance Analysis
- Literature Review
- Technical Documentation
- Design Optimization

---

# References

1. A. Chakraborty and A. Maity, *A Time-to-Voltage Converter-Based MPPT With 440 μs Online Tracking Time, 99.7% Tracking Efficiency for a Battery-Less Harvesting Front-End With Cold-Startup and Over-Voltage Protection*, IEEE Transactions on Circuits and Systems I: Regular Papers, Vol. 71, No. 10, 2024.

2. Additional references used during the design and verification of the proposed architecture are available in the **Literature** directory.

---

# Authors

**Arun Karthikeyan V**  
Department of Electronics and Communication Engineering  
National Institute of Technology Tiruchirappalli

**G. V. S. S. Krishna Mowli**  
Department of Electronics and Communication Engineering  
National Institute of Technology Tiruchirappalli

**Project Guide**  
Dr. R. Parthasarathy

**Co-Guide**  
Dr. R. Murali Krishna

---

# Acknowledgements

The authors sincerely thank the Department of Electronics and Communication Engineering, National Institute of Technology Tiruchirappalli, for providing the academic guidance, laboratory facilities, and technical resources required to successfully complete this project.

Special thanks are extended to the project guide and co-guide for their valuable mentorship throughout the design, simulation, and evaluation phases of the work.

