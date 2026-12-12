# Universal Upper-Limb Rehabilitation Exoskeleton

[![Status](https://img.shields.io/badge/Status-Active%20Development%20(FYP--II)-blue)]()
[![MATLAB/Simulink](https://img.shields.io/badge/Simulation-MATLAB%20%7C%20Simscape%20Multibody-orange)]()
[![CAD](https://img.shields.io/badge/CAD%20%26%20FEA-SolidWorks-red)]()
[![Hardware](https://img.shields.io/badge/Controller-ESP32%20%7C%20sEMG%20%26%20IMU-green)]()

A low-cost, locally manufacturable, 5-DOF wearable upper-limb exoskeleton designed for post-stroke shoulder and elbow rehabilitation. Developed in collaboration with physiotherapists at PAF Hospital (Islamabad) to address clinical accessibility, joint alignment, and patient safety in resource-constrained settings.

> **Project Status:** **Phase 1 (Modeling, CAD, FEA, and Closed-Loop Dynamic Simulation) Complete.** Phase 2 (Physical prototype fabrication, ESP32 firmware integration, and sEMG/IMU bench testing) is currently underway.

---

## 1. Clinical Motivation & Engineering Objectives
Stroke frequently impairs upper-limb motor function, requiring high-repetition physiotherapy that causes clinician fatigue and is limited by the high cost of imported robotic rehabilitation systems. Based on clinical interviews with practicing physiotherapists, this system prioritizes:
* **Anatomical Joint Alignment:** Mechanical axes aligned with natural shoulder and elbow rotation centers to prevent shear forces and injury.
* **Dual-Mode Rehabilitation:** **Passive mode** (fixed trajectory tracking for early-stage recovery) and **Active-Assistive mode** (intent-driven assistance via surface EMG and IMU signals).
* **Redundant Safety:** Mechanical hex-nut hard stops on joints paired with software range-of-motion (ROM) and torque saturation checks.
* **Local Manufacturability:** Fabricated using CNC/laser-cut stainless steel links, 3D-printed cuffs/brackets, and locally sourced materials.

---

## 2. System Architecture & Mechanical Design

| Subsystem | Specification |
| :--- | :--- |
| **Degrees of Freedom** | 5-DOF total (3 actuated in current model: Shoulder A/A, Shoulder F/E, Elbow F/E; 2-DOF wrist planned) |
| **Actuation & Drive** | ST3025 smart servos (Shoulder, 8:1 reduction, $\ge 16\text{ N}\cdot\text{m}$ req.) & ST3215 (Elbow, 6:1 reduction, $\ge 4.2\text{ N}\cdot\text{m}$ req.) via GT2 60T timing belts |
| **Sensing & Intent** | Surface EMG (biceps & deltoid), 6-axis IMU, and integrated servo position/velocity/current feedback |
| **Embedded Control** | ESP32 microcontroller communicating over a serial bus driver |

### CAD & Structural Validation (SolidWorks FEA)
![CAD Assembly](docs/images/cad_assembly.png)
*Isometric view of the SolidWorks assembly featuring adjustable slotted forearm rails, GT2 timing pulley drives, actuator mounting brackets, and mechanical joint range stops.*

Static structural analysis (`Static_Arm_Gravity`) was performed in SolidWorks Simulation under worst-case horizontal loading ($17.7\text{ N}$ upper arm + $17.17\text{ N}$ forearm/hand):
* **Maximum Von Mises Stress:** $22.87\text{ MPa}$ (at the shoulder bracket bend) vs. $292\text{ MPa}$ material yield strength.
* **Minimum Factor of Safety (FOS):** **1.7**, confirming structural safety and identifying opportunities for topology weight reduction in Phase 2.

---

## 3. Dynamic Modeling & Control Simulation

The human-exoskeleton system is modeled as a two-link manipulator in the sagittal plane:
$$M(q)\ddot{q} + C(q,\dot{q})\dot{q} + G(q) + \tau_f = \tau_a + \tau_{ext}$$

![Simulink and Simscape Control Model](docs/images/simulink_model.png)
*Complete Simulink model showing the rigid-body joint chain (`Revolute1`, `Revolute2`) and dual-loop gravity-compensated PD controllers.*

### Control Strategy
* **Passive Trajectory Tracking:** Feedforward 1-D Lookup Table (LUT) gravity compensation paired with a velocity-damped PD feedback controller ($\tau_{cmd} = K_p e(t) - K_d \dot{q}(t) + \tau_{LUT}(q)$) to eliminate derivative kick.
* **Active-Assistive Impedance Control (In Progress):** Envelope-extracted, MVC-normalized sEMG activation $a(t) \in [0,1]$ modulates virtual stiffness $K$ in $\tau_a = K(q_d - q) + B(\dot{q}_d - \dot{q})$.

### Simulation Results
Closed-loop trajectory tracking was validated in MATLAB/Simulink (`Simscape Multibody`) with a $3.5\text{ kg}$ surrogate human arm load across full functional ranges without mechanical collisions:

| Joint | Tested Trajectory | RMS Error | Max Abs Error | Peak Simulated Torque | Design Torque (FoS 1.15) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Shoulder F/E** | $90^\circ \rightarrow 210^\circ \rightarrow 90^\circ$ | $2.53^\circ$ | $5.70^\circ$ | $11.7\text{ N}\cdot\text{m}$ | $\ge 16.0\text{ N}\cdot\text{m}$ |
| **Elbow F/E** | $0^\circ \rightarrow 120^\circ \rightarrow 0^\circ$ | $1.14^\circ$ | $1.58^\circ$ | $3.2\text{ N}\cdot\text{m}$ | $\ge 4.2\text{ N}\cdot\text{m}$ |

---

## 4. Roadmap & Ongoing Work
* CNC laser cutting of stainless steel links & 3D printing of cuffs/brackets
* ESP32 firmware implementation for ST3025/ST3215 serial bus control
* sEMG/IMU signal conditioning and active-assistive impedance bench testing

---

## 5. Repository Structure & How to Run

```text
├── Simulation/             # Simulink & Simscape Multibody models (.slx)
├── MATLAB_Scripts/              # MATLAB initialization, gravity LUT, and plotting scripts (.m)
└── docs/
    └── images/           # CAD assembly and Simulink model architecture figures
