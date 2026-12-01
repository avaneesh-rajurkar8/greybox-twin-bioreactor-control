# Continuous Bioreactor Digital Twin & Grey-Box RL Control

A fault-tolerant state-estimation and control framework for continuous perfusion bioreactors operating under simultaneous sensor drift, feed fouling, and stochastic process noise. This project bridges mechanistic chemical engineering, deep sequence modeling, and reinforcement learning—validated end-to-end in closed-loop MATLAB/Simulink co-simulation against classical PID and Extended Kalman Filter (EKF) baselines.

> **Repository Scope:** This repository serves as a technical overview, methodology summary, and results showcase. Source code, Simulink plant models, and trained model weights are maintained privately pending manuscript preparation and are available upon request for academic or technical review.

---

## Problem Statement & Engineering Motivation

Continuous perfusion bioreactors offer higher volumetric productivity than batch systems, but operating them over extended campaigns (1,000+ hours) introduces severe control challenges:

* **Nonlinear Coupled Dynamics:** Cell growth, substrate consumption, and product formation are tightly coupled and sensitive to dilution rate and feed perturbations.
* **Unmeasured Progressive Faults:** Inline sensors experience gradual calibration drift while feed lines suffer from fouling—causing standard feedback controllers to track corrupted measurements into unsafe operating regions.
* **Hard Physical & Biological Constraints:** Actuators are subject to rate limits and lag dynamics, while the culture faces catastrophic failure modes at both extremes (biomass washout at low concentration and fouling/overflow at high concentration).
* **Limitations of Classical Baselines:** Standard decentralized PID controllers fail under sustained drift without supervisory intervention, and traditional Extended Kalman Filters (EKFs) degrade when unmodeled feed fouling violates nominal plant assumptions.

---

## System Architecture & Methodology


The framework is built as an integrated four-stage pipeline:

### 1. High-Fidelity Plant & Monte Carlo Data Generation (MATLAB/Simulink)
* Models a continuous perfusion bioreactor incorporating nonlinear growth, substrate maintenance, cell death, and product formation kinetics alongside realistic actuator lags and rate limiters.
* Injects stochastic process and measurement noise alongside randomized, progressive hardware faults (feed fouling and multi-sensor drift).
* Generates thousands of randomized excitation trajectories using parallel Monte Carlo simulations (`parsim`) to cover wide operating regimes without overfitting to nominal steady states.

### 2. Dual-Head Digital Twin (PyTorch)
* A causal convolutional-recurrent sequence architecture trained on sliding process windows to operate strictly in real time without future data leakage.
* **State Reconstruction Head:** Denoises and decouples true biological states (biomass, substrate, product) from corrupted sensor readings.
* **Fault Diagnosis Head:** Continuously estimates the underlying hardware and sensor drift rates, providing explicit fault awareness to downstream control.

### 3. Reinforcement Learning Controller (Stable-Baselines3 & Gymnasium)
* Trains a continuous-control Proximal Policy Optimization (PPO) agent inside a vectorized surrogate bioreactor environment to track dynamic product concentration setpoints.
* Reward shaping balances sustained setpoint tracking against actuator smoothness (minimizing valve chatter/wear) and tiered biological safety boundaries to prevent washout and overflow.

### 4. Physics-Informed Grey-Box Co-Simulation (MATLAB Engine)
* Connects the trained PyTorch observer and RL policy directly to the live Simulink plant for extended closed-loop campaigns.
* **Grey-Box Fusion:** Combines the neural digital twin's predictions with an adaptive mechanistic ODE observer and a supervisory safety shield—preserving physical consistency even under severe out-of-distribution drift.

---

## Benchmarking & Validation Protocol

To isolate the contribution of each architectural component and eliminate cherry-picking, the system was evaluated across **110 paired randomized seeds** (over 160,000 simulated campaign hours per controller tier) in live Simulink co-simulation:

1. **Tier 1 — Safety-PID (Raw):** Classical decentralized PID wrapped with a biological safety override (standard unguarded PID fails via biomass overflow).
2. **Tier 2 — Hybrid LSTM-PID:** Classical PID fed with denoised states from the neural digital twin, isolating the value of fault-tolerant state estimation.
3. **Tier 3 — Pure Black-Box PPO:** End-to-end neural observer + RL policy without mechanistic fusion, isolating the value of RL over PID.
4. **Tier 4 — Grey-Box LSTM-PPO (Proposed):** Full architecture fusing the neural twin, adaptive mechanistic observer, and PPO policy.
5. **Observer Parity Benchmark:** Direct head-to-head comparison of the Grey-Box Hybrid Twin against a sub-stepped Extended Kalman Filter (EKF) across all paired seeds.

Performance is evaluated using both standard control metrics (MAE, actuator total variation) and Six Sigma process capability metrics ($C_{pk}$, $P_{pk}$, Process Sigma, and in-spec compliance within a $\pm 0.50\text{ g/L}$ tolerance band).

---

## Key Results

### 1. State Reconstruction & Observer Parity
* **Validation Accuracy:** The digital twin achieves $R^2 > 0.998$ across all reconstructed biological states on unseen validation trajectories while accurately tracking simultaneous sensor and feed drifts.
* **EKF Comparison:** Across the 110 paired seeds, the Grey-Box Hybrid Twin reduces product state estimation MAE by **~85%** compared to a traditional EKF, outperforming the EKF on **100 out of 110** campaigns ($p < 10^{-20}$).


### 2. Closed-Loop Control Performance ($N = 110$ Paired Seeds)

| Controller Tier | Steady-State MAE Reduction (vs. Safety-PID) | In-Spec Compliance ($\pm 0.50\text{ g/L}$) | Process Capability | Dilution Valve Wear (vs. PID) |
| :--- | :---: | :---: | :---: | :---: |
| **1. Safety-PID (Raw)** | Baseline | 59.1% | Low ($< 3\sigma$) | Baseline |
| **2. Hybrid LSTM-PID** | ~53% reduction | 96.4% | Moderate (~4.5$\sigma$) | Comparable |
| **3. Pure Black-Box PPO** | ~59% reduction | 97.3% | Moderate (~4.6$\sigma$) | ~83% reduction |
| **4. Grey-Box LSTM-PPO** | **~74% reduction** | **99.1%** | **Near-Six Sigma (~5.8$\sigma$)** | **~85% reduction** |

* **Statistical Significance:** Paired $t$-tests confirm that every architectural addition—neural state estimation, RL policy optimization, and grey-box physics fusion—yields statistically significant error reductions ($p < 10^{-7}$ across all ablations).
* **Hardware Longevity:** The PPO-based controllers eliminate high-frequency PID chatter, cutting dilution actuator wear by **~85%** while maintaining tighter setpoint tracking.



---

## Technical Stack

* **Process Modeling & Co-Simulation:** MATLAB, Simulink, Parallel Computing Toolbox (`parsim`), MATLAB Engine API for Python
* **Deep Learning & RL:** Python, PyTorch (CUDA), Stable-Baselines3 (PPO), Gymnasium
* **Data & Statistical Analysis:** NumPy, SciPy, Pandas, Scikit-Learn, Matplotlib, Seaborn, Apache Parquet
