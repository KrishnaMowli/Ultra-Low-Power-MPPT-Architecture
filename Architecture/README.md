# Adaptive Step-Size TVCB-MPPT Architecture

The proposed architecture is a fully analog **Time-to-Voltage Converter Based Maximum Power Point Tracking (TVCB-MPPT)** system designed for **ultra-low-power photovoltaic energy harvesting** in battery-less Internet of Things (IoT) applications.

Unlike conventional MPPT controllers that rely on digital computation or power-hungry microcontrollers, this work performs maximum power point tracking entirely in the analog domain, resulting in extremely low power consumption, fast convergence, and high tracking efficiency.

---

# Complete System Architecture

<p align="center">
<img src="MPP_Complete_Architecture.png" width="95%">
</p>

---

# Architecture Overview

The proposed controller consists of several analog functional blocks that work together to continuously extract maximum power from the photovoltaic source.

The overall signal flow is

```text
PV Cell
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
Hill Climbing Decision Generator
   │
   ▼
Adaptive Step-Size Generator
   │
   ▼
PWM Generator
   │
   ▼
Boost Converter Switch
```

Each MPPT cycle compares the present operating point with the previous one and automatically adjusts the converter duty cycle until the maximum power point is reached.

---

# Functional Building Blocks

## 1. Boost Converter

The DC–DC boost converter transfers energy from the photovoltaic source to the load while operating in **Discontinuous Conduction Mode (DCM)**. The converter duty cycle determines the effective input impedance seen by the PV panel and therefore controls the operating point on the power-voltage curve.

---

## 2. Time-to-Voltage Converter (TVC)

Instead of digitally calculating power, the proposed architecture measures the PMOS conduction interval (t₂) and converts it into an equivalent analog voltage.

This analog representation enables extremely fast comparison between consecutive switching cycles without requiring ADCs or digital processing.

---

## 3. Dynamic Comparator

The comparator evaluates the previous and present TVC outputs to determine whether the operating point has moved closer to or farther from the maximum power point.

Its output forms the decision signal for the hill-climbing algorithm.

---

## 4. Hill-Climbing Decision Generator

This block implements the hardware realization of the Perturb-and-Observe (P&O) algorithm.

Depending on the comparator output, the controller either increases or decreases the PWM control voltage, thereby moving the operating point toward the maximum power point.

---

## 5. Adaptive Step-Size Generator

The primary contribution of this work is the introduction of an adaptive perturbation mechanism.

A dedicated oscillation detection circuit continuously monitors the controller behavior near the maximum power point.

When repeated charge-discharge cycles indicate convergence around the optimum operating point, the perturbation magnitude is automatically reduced.

This adaptive strategy significantly minimizes steady-state oscillations while preserving rapid convergence during transient conditions.

---

## 6. PWM Generator

The PWM generator converts the analog control voltage into a switching signal for the boost converter.

A high-linearity sawtooth waveform is compared against the control voltage to produce the appropriate duty cycle required for maximum power extraction.

---

# Design Highlights

- Fully Analog MPPT Architecture
- UMC 45 nm CMOS Technology
- Cadence Virtuoso Implementation
- Discontinuous Conduction Mode (DCM)
- Adaptive Variable Step-Size Control
- Ultra-Fast 440 μs Online Tracking
- 99.97% Maximum Tracking Efficiency
- Reduced Steady-State Oscillation
- Suitable for Battery-less IoT Energy Harvesting

---

# Key Innovation

Conventional fixed-step MPPT controllers suffer from a fundamental trade-off:

- Large perturbation steps provide fast convergence but introduce steady-state oscillations.
- Small perturbation steps reduce oscillations but significantly increase convergence time.

The proposed architecture overcomes this limitation by dynamically adjusting the perturbation step size according to the operating condition.

This enables rapid convergence during startup while maintaining exceptionally high steady-state tracking accuracy near the maximum power point.

---

This architecture forms the foundation for all simulations and performance analyses presented throughout this repository.