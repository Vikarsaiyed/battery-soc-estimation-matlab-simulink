# 🔋 Li-Ion Battery 1-RC Equivalent Circuit Model & SOC Estimation

A MATLAB/Simulink implementation of a **1-RC Equivalent Circuit Model (ECM)** for lithium-ion battery modeling, parameter analysis, SOC estimation, and model validation using experimental battery data.


---

## 📌 Project Overview

Battery Equivalent Circuit Models (ECMs) are widely used in Battery Management Systems (BMS) because they provide a computationally efficient way to represent battery electrical behavior.

This project implements a **1-RC battery ECM** using:

* Open-Circuit Voltage (OCV) – SOC relationship
* Ohmic resistance \(R_0\)
* Polarization resistance \(R_1\)
* Polarization capacitance \(C_1\)
* Coulomb counting for SOC estimation
* MATLAB numerical implementation
* Simulink block-level implementation
* Experimental-data-based validation

The main objective is to develop a computationally efficient battery model that can be used as a foundation for **real-time BMS and embedded applications**.

---

## 🧠 1-RC ECM Architecture

The model consists of an OCV source, an ohmic resistance, and one RC polarization branch.

### Terminal Voltage

$$
V_t = OCV(SOC) - I R_0 - V_1
$$

where:

* \(V_t\) = terminal voltage
* \(OCV(SOC)\) = open-circuit voltage as a function of SOC
* \(I\) = battery current
* \(R_0\) = ohmic resistance
* \(V_1\) = voltage across the RC polarization branch

### RC Branch Dynamics

$$
\frac{dV_1}{dt}
=
-\frac{1}{R_1C_1}V_1
+
\frac{I}{C_1}
$$

The RC branch represents the battery's dynamic polarization behavior.

---

## 📊 Dataset

The project uses experimental data from the:

**NASA Prognostics Center of Excellence (PCoE) Li-Ion Battery Dataset**

The dataset contains experimental battery measurements including:

* Voltage
* Current
* Temperature
* Discharge cycles
* Battery aging information

Dataset source:

https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/

---

## 🛠️ Tools & Technologies

| Category           | Technology                 |
| ------------------ | -------------------------- |
| Modeling           | MATLAB                     |
| Simulation         | Simulink                   |
| Programming        | MATLAB / C                 |
| Battery Model      | 1-RC ECM                   |
| SOC Estimation     | Coulomb Counting           |
| Dataset            | NASA PCoE                  |
| Target Application | Battery Management Systems |

---

## 💻 MATLAB Implementation

The MATLAB implementation provides a numerical reference model for the battery ECM.

Main functions include:

* Battery state update
* SOC calculation
* RC voltage calculation
* Terminal voltage calculation
* Experimental-data comparison
* RMSE calculation

MATLAB is used as the reference implementation for comparison with the Simulink model.

---

## 🔧 Simulink Implementation

The same 1-RC ECM is implemented in Simulink using discrete-time blocks.

The Simulink model contains:

* SOC calculation
* OCV-SOC relationship
* Ohmic voltage drop
* RC polarization dynamics
* Terminal-voltage calculation

The MATLAB and Simulink implementations are compared to verify numerical consistency.

---

## 📈 Validation Results

The source project reports the following validation results:

| Metric                             |        Result |
| ---------------------------------- | ------------: |
| MATLAB vs. Measured Voltage RMSE   | **172.34 mV** |
| Simulink vs. Measured Voltage RMSE | **173.68 mV** |
| Simulink vs. MATLAB Difference     |   **3.25 mV** |
| RC Voltage \(V_1\) RMSE            |   **0.05 mV** |
| Ohmic Drop Error                   |   **0.00 mV** |
| Final SOC Error                    |    **0.0000** |

### SOC Tracking

* Initial SOC: **100%**
* Final SOC: **0%**
* SOC estimation method: **Coulomb counting**
* MATLAB/Simulink SOC: **matching result**

### Ohmic Drop Verification

| Parameter         |          Value |
| ----------------- | -------------: |
| Expected \(IR_0\) | **0.425178 V** |
| Simulink \(IR_0\) | **0.425178 V** |
| Error             |    **0.00 mV** |

---

## 🔬 Engineering Analysis

The model demonstrates the relationship between:

**Battery current → Ohmic drop → RC polarization → Terminal voltage**

The project provides a foundation for implementing more advanced BMS algorithms such as:

* Extended Kalman Filter (EKF)
* Unscented Kalman Filter (UKF)
* Online parameter identification
* State-of-Health (SOH) estimation
* Temperature-dependent battery modeling

---

## 📂 Repository Structure

```text
├── MATLAB/
│   ├── ecm_model.m
│   └── validation_script.m
│
├── Simulink/
│   └── ECM_1RC.slx
│
├── Data/
│   └── NASA_PCoE_B0005_discharge.mat
│
├── Results/
│   ├── validation_plots/
│   └── RMSE_calculation/
│
├── LICENSE
└── README.md
```

---

## ⚙️ How to Run

### MATLAB

1. Install MATLAB.
2. Clone this repository.
3. Open MATLAB.
4. Navigate to the `MATLAB` folder.
5. Run:

```matlab
validation_script
```

The script performs the battery-model calculations and validation.

### Simulink

1. Open MATLAB/Simulink.
2. Navigate to the `Simulink` folder.
3. Open:

```text
ECM_1RC.slx
```

4. Run the simulation.
5. Compare the Simulink output with the MATLAB reference model.

---

## 🚀 Applications

The model can serve as a foundation for:

* 🔋 Battery Management Systems (BMS)
* 🚗 Electric Vehicle battery modeling
* ⚡ Battery Energy Storage Systems (BESS)
* 📈 SOC estimation
* 🧠 State observer development
* 🧩 Kalman-filter-based estimation
* 💻 Embedded BMS development
* 🧪 Battery model validation

---

## 🔮 Future Work

Planned improvements include:

* [ ] Implement a 2-RC ECM
* [ ] Add temperature-dependent parameters
* [ ] Implement Extended Kalman Filter (EKF) SOC estimation
* [ ] Implement Unscented Kalman Filter (UKF)
* [ ] Add online parameter identification
* [ ] Implement SOH estimation
* [ ] Optimize the model for embedded C
* [ ] Perform Hardware-in-the-Loop (HIL) validation

---

## 🎯 Key Learning Outcomes

Through this project, the following concepts are explored:

* Battery equivalent circuit modeling
* Li-ion battery electrical behavior
* Parameter identification
* SOC estimation
* Coulomb counting
* RC transient response
* MATLAB numerical modeling
* Simulink implementation
* Model-to-model validation
* Error and RMSE analysis
* BMS algorithm development

---

## 📜 License & Attribution



The MIT License permits use, copying, modification, publication, distribution, and other forms of reuse, subject to retaining the copyright and permission notices.



The original license is retained in the `LICENSE` file.

---

## 👨‍💻 About

This repository is maintained as a learning and engineering project focused on:

**Battery Modeling • BMS • SOC Estimation • MATLAB/Simulink • Power Electronics • Energy Storage**
