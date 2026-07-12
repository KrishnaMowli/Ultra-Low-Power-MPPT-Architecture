# Literature Review

This directory contains the primary research papers, reference material, and technical resources that guided the design and development of the proposed **Adaptive Step-Size Time-to-Voltage Converter Based Maximum Power Point Tracking (TVCB-MPPT)** architecture.

The literature survey was conducted to understand the state-of-the-art in low-power photovoltaic energy harvesting, analog Maximum Power Point Tracking (MPPT), boost converter design, adaptive control strategies, and ultra-low-power circuit techniques.

---

# Research Focus

The literature reviewed during this project spans the following research areas:

- Analog Maximum Power Point Tracking (MPPT)
- Time-Based MPPT Techniques
- Time-to-Voltage Converter Based MPPT
- Adaptive Step-Size Algorithms
- PWM-Based Energy Harvesting
- Boost Converter Design
- Battery-less IoT Energy Harvesting
- Low-Power CMOS Circuit Design

---

# Key References

## 1. Time-to-Voltage Converter Based MPPT

**Aditi Chakraborty and Ashis Maity**

**A Time-to-Voltage Converter-Based MPPT With 440 µs Online Tracking Time, 99.7% Tracking Efficiency for a Battery-Less Harvesting Front-End With Cold-Startup and Over-Voltage Protection**

IEEE Transactions on Circuits and Systems—I: Regular Papers, 2024.

This publication served as the primary reference for the proposed work. It introduced the Time-to-Voltage Converter (TVC) based MPPT architecture that replaces conventional time-averaging techniques with direct analog time-to-voltage conversion, enabling fast online tracking and high tracking efficiency.

The present project extends this architecture by introducing an **Adaptive Variable Step-Size Perturbation Mechanism** to further reduce steady-state oscillations while preserving the fast convergence characteristics of the original design.

---

## 2. Incremental Step-Sensing MPPT

Murali K. Rajendran et al.

**An Incremental Step Sensing MPPT Based SI-SIDO Energy Harvester With >99% Peak MPPT Efficiency**

IEEE Journal of Solid-State Circuits, 2024.

This work provided valuable insight into adaptive perturbation strategies and demonstrated how variable step-size control can improve tracking speed while maintaining high MPPT efficiency.

Several concepts related to adaptive hill-climbing influenced the perturbation modulation strategy adopted in this project.

---

## 3. Time-Based Direct MPPT

Junyoung Maeng et al.

**A Time-Based Direct MPPT Technique for Low-Power Photovoltaic Energy Harvesting**

IEEE Transactions on Industrial Electronics, 2024.

This paper presents an alternative time-domain approach for reducing controller power consumption in photovoltaic energy harvesting systems.

Its discussion on indirect power estimation and time-domain signal processing provided useful background during the design phase.

---

## 4. Self-Adaptive Time-Based MPPT

Karim Rawy et al.

**A Self-Adaptive Time-Based MPPT With 96.2% Tracking Efficiency**

IEEE Transactions on Circuits and Systems—I, 2017.

This work demonstrates adaptive timing-based MPPT for IoT applications and motivated further investigation into adaptive control techniques suitable for low-power photovoltaic systems.

---

## 5. PWM-Based MPPT

Mostafa Abedi and Aatmesh Shrivastava

**A New Power Efficient Wide-Range PWM-Based MPPT Circuit for Ultra-Low Power Energy Harvesters**

This work presents a low-power PWM generation technique for energy harvesting systems and highlights efficient duty-cycle modulation strategies suitable for analog MPPT implementations.

---

## 6. Automated MPPT

Mostafa Abedi and Aatmesh Shrivastava

**An Ultra-Low Power Automated Maximum Power Point Tracking Circuit with 99.9% Tracking Efficiency**

This publication investigates automatic activation and deactivation of MPPT controllers to minimize quiescent power consumption while maintaining high tracking efficiency.

---

## 7. Multi-Output Energy Harvesting

Murali K. Rajendran et al.

**A Dual Input Five Output Solar Energy Harvester with 93.46% Peak Efficiency**

This paper provided additional understanding of practical photovoltaic energy harvesting architectures and efficient power management techniques for battery-assisted systems.

---

## 8. Boost Converter Design

Brian T. Lynch

**Under the Hood of a DC/DC Boost Converter**

Texas Instruments Technical Report

This reference was used to understand boost converter operation, Discontinuous Conduction Mode (DCM), control strategies, and practical design considerations.

---

# Additional Background References

The following publications were consulted for specific circuit design concepts used during implementation:

- Multi-Phase Clock Generation using Injection-Locked Ring Oscillators
- Ultra-Low Jitter Phase-Locked Loop Design
- Timing generation techniques for high-speed mixed-signal systems

Although these works are not directly related to MPPT, they provided useful insights into oscillator design, timing generation, and analog circuit implementation.

---

# Research Contribution

The proposed work builds upon the Time-to-Voltage Converter Based MPPT architecture by introducing an adaptive perturbation mechanism capable of dynamically reducing the perturbation step size after convergence.

Compared to the baseline architecture, the proposed design aims to:

- Preserve the original **440 µs** online tracking time.
- Improve steady-state tracking accuracy.
- Reduce oscillation around the Maximum Power Point.
- Increase overall tracking efficiency.
- Enhance suitability for battery-less IoT energy harvesting systems.

---

The references included in this directory collectively establish the theoretical foundation for the proposed Adaptive Step-Size TVCB-MPPT architecture and provide the basis for the design methodology adopted throughout this project.