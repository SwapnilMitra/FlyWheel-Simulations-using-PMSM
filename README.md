# High-Speed PMSM FOC Control (150kW)

This project implements a Field Oriented Control (FOC) strategy for a high-performance Permanent Magnet Synchronous Motor (PMSM) using MATLAB Simulink. The system is designed to handle high-speed operations up to **23,000 RPM** with precise torque and speed tracking.

## 🚀 Key Features
* **Control Strategy:** Closed-loop FOC with Space Vector PWM (SVPWM).
* **Inverter Logic:** 700V DC Link with optimized modulation index.
* **Robustness:** Implemented Anti-Windup PI controllers to handle torque saturation (55 Nm limit).
* **Performance:** Stable tracking of aggressive acceleration ramps (280 rad/s²).

## 🛠️ System Specifications
* **Motor Power:** 150 kW
* **DC Link Voltage:** 700 V
* **Max Speed:** 23,000 RPM (2400 rad/s)
* **Sampling Time:** 1e-6 s (1 µs)

## 📊 Results
The simulation demonstrates smooth starting and precise tracking of the reference speed.
* **Speed Tracking:** < 1% steady-state error.
* **Currents:** Clean sinusoidal stator currents at high frequency (766 Hz).

## 💻 How to Run
1. Clone the repository.
2. Open `FlyWheel_Simulations.slx` in MATLAB/Simulink (Recommended: 2022b or later).
3. Run the simulation.
4. Open the `Scope` blocks to view Speed, Torque, and Current waveforms.

---
*Created by Swapnil Mitra*
