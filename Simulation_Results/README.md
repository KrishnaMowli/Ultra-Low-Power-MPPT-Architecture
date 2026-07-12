# Simulation Results

This directory contains the Cadence Virtuoso transient simulation results used to validate the functionality and performance of the proposed **Adaptive Step-Size Time-to-Voltage Converter Based Maximum Power Point Tracking (TVCB-MPPT)** architecture.

The simulations were performed at both the **circuit-block level** and the **complete system level** to verify functional correctness, timing behavior, converter operation, and tracking performance.

---

# Simulation Overview

The validation process is divided into five major categories:

| Module | Purpose |
|---------|---------|
| **Boost Converter** | Verifies energy transfer and converter operation in DCM. |
| **T₂ Comparison Block** | Validates Time-to-Voltage conversion and comparator functionality. |
| **PWM Generator** | Demonstrates PWM generation and duty-cycle modulation. |
| **MPPT Tracking** | Shows adaptive tracking behavior and perturbation response. |
| **Performance Analysis** | Evaluates tracking efficiency, accuracy, and overall controller performance. |

---

# 1. Boost Converter Analysis

<p align="center">
<img src="Boost_Converter_Analysis/Boost_Converter_Operation.png" width="90%">
</p>

The boost converter serves as the primary power-processing stage of the energy harvesting front-end.

The simulation verifies:

- PMOS switching operation
- NMOS switching operation
- Inductor charging and discharging
- Diode conduction
- Energy transfer to the output capacitor
- Stable Discontinuous Conduction Mode (DCM) operation

These waveforms confirm the correct operation of the converter before integrating the MPPT controller.

---

# 2. Time-to-Voltage (T₂) Comparison Block

<p align="center">
<img src="T2_Comparison_Block/Complete_T2_Comparison.png" width="90%">
</p>

The Time-to-Voltage Converter (TVC) is responsible for translating the PMOS conduction interval into an analog voltage representation.

Supporting simulations validate:

- Capacitor precharge
- Previous-cycle voltage storage
- Present-cycle voltage generation
- Dynamic comparator operation
- Analog decision generation

This block forms the sensing core of the proposed MPPT architecture.

---

# 3. PWM Generator

<p align="center">
<img src="PWM_Generator/PWM_Waveform_Generation.png" width="80%">
</p>

The PWM Generator converts the analog control voltage into the switching signal required by the boost converter.

Simulation results verify:

- Stable switching frequency
- Accurate duty-cycle generation
- Reliable analog PWM operation
- Continuous control voltage tracking

---

# 4. Adaptive MPPT Operation

The proposed Adaptive TVCB-MPPT continuously adjusts the converter duty cycle until the photovoltaic source reaches its Maximum Power Point (MPP).

Unlike conventional fixed-step controllers, the adaptive perturbation mechanism automatically reduces the perturbation magnitude after convergence, thereby minimizing steady-state oscillations while maintaining rapid convergence.

The simulation results demonstrate:

- Stable closed-loop operation
- Adaptive perturbation control
- Improved steady-state tracking accuracy
- Smooth transition between coarse and fine tracking

---

# 5. Performance Evaluation

The overall controller performance was evaluated under multiple photovoltaic operating conditions.

Performance metrics include:

- MPPT Tracking Efficiency
- Tracking Accuracy
- Source Resistance Variation
- Input Voltage Characteristics
- Step-Size Comparison
- Error Reduction
- Performance Comparison with the Baseline TVCB-MPPT

Representative plots include:

- Efficiency vs. Source Resistance
- Input Voltage Characteristics
- MPPT Efficiency
- Tracking Error Comparison
- Overall Performance Summary

These results demonstrate the effectiveness of the proposed adaptive perturbation mechanism in improving steady-state performance without degrading convergence speed.

---

# Key Outcomes

The Cadence Virtuoso simulations confirm that the proposed architecture successfully achieves:

- Fully analog Maximum Power Point Tracking
- Reliable Time-to-Voltage conversion
- Stable boost converter operation
- Accurate PWM generation
- Fast online convergence
- High MPPT tracking efficiency
- Significant reduction in steady-state tracking error

---

The complete simulation campaign validates the feasibility of the proposed Adaptive Step-Size TVCB-MPPT architecture for ultra-low-power photovoltaic energy harvesting applications in battery-less Internet of Things (IoT) systems.