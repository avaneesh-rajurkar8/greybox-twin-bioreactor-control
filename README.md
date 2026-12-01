# Continuous Bioreactor Digital Twin & Grey-Box RL Control

A fault-tolerant state-estimation and control framework for continuous perfusion bioreactors operating under simultaneous sensor drift, feed fouling, and stochastic process noise. This project bridges mechanistic chemical engineering, deep sequence modeling, and reinforcement learning—validated end-to-end in closed-loop MATLAB/Simulink co-simulation against classical PID and Extended Kalman Filter (EKF) baselines.

> **Repository Scope:** This repository serves as a technical overview, methodology summary, and empirical results showcase. Source code, Simulink plant models, and trained weights are maintained privately pending manuscript preparation. 

---

## Problem Statement & Engineering Motivation

Continuous perfusion bioreactors offer higher volumetric productivity than batch systems, but operating them over extended campaigns (1,000+ hours) introduces severe control challenges:

* **Nonlinear Coupled Dynamics:** Cell growth (Monod kinetics), substrate maintenance, and mixed growth/non-growth-associated product formation (Luedeking-Piret kinetics) are tightly coupled and highly sensitive to dilution rate and feed perturbations.
* **Unmeasured Progressive Faults:** Inline sensors experience gradual calibration drift while feed lines suffer from fouling—causing standard feedback controllers to track corrupted measurements into unsafe operating regions.
* **Hard Physical & Biological Constraints:** Actuators are subject to rate limits and lag dynamics, while the culture faces catastrophic failure modes at both extremes (biomass washout at low concentration and biomass overflow at high concentration).
* **Limitations of Classical Baselines:** Standard decentralized PID controllers fail catastrophically via biomass overflow under sustained drift without supervisory intervention, and traditional Extended Kalman Filters (EKFs) degrade when unmodeled feed fouling violates nominal plant assumptions.

---

## System Architecture & Methodology


The framework is structured as an integrated four-stage pipeline:

### 1. High-Fidelity Plant & Monte Carlo Data Generation (MATLAB/Simulink)
* Models a continuous perfusion bioreactor with cell retention, incorporating **Monod growth kinetics**, **Luedeking-Piret product formation**, substrate maintenance, and cell death alongside realistic actuator lags and rate limiters.
* Injects stochastic process/measurement noise alongside randomized, progressive hardware faults (feed fouling and multi-sensor drift).
* Generates **5,000 randomized 300-hour excitation trajectories** via parallel Monte Carlo simulations (`parsim`), yielding **1.14M training** and **286k validation** sliding windows under a strict batch-level 80/20 split to prevent temporal data leakage.

### 2. Dual-Head Digital Twin (PyTorch)
* A causal convolutional-recurrent sequence architecture trained on sliding process windows to operate strictly in real time without future leakage.
* **State Reconstruction Head:** Denoises and decouples true biological states (biomass *X*, substrate *S*, product *P*) from corrupted sensor readings.
* **Fault Diagnosis Head:** Continuously estimates four simultaneous hardware and sensor drift rates, providing explicit fault awareness to downstream control.

### 3. Reinforcement Learning Controller (Stable-Baselines3 & Gymnasium)
* Trains a continuous-control Proximal Policy Optimization (PPO) agent over **3,000,000 timesteps** inside a vectorized surrogate bioreactor environment to track dynamic product concentration setpoints.
* Balances sustained setpoint tracking against actuator smoothness (minimizing valve chatter/wear) and tiered biological safety boundaries to prevent washout and overflow.

### 4. Physics-Informed Grey-Box Co-Simulation (MATLAB Engine)
* Connects the trained neural observer and PPO policy directly to the live Simulink plant for closed-loop validation.
* **Grey-Box Fusion:** Combines the neural digital twin's predictions with an adaptive mechanistic ODE observer featuring online stoichiometric parameter estimation and supervisory safety logic—preserving physical consistency across extended campaigns (**1,455 hours**, nearly **5×** the 300-hour training horizon) under severe out-of-distribution drift.

---

## Benchmarking & Validation Protocol

To isolate the contribution of each architectural component and eliminate cherry-picking, all controllers were evaluated across **110 paired randomized seeds** in live Simulink co-simulation against a ±0.50 g/L product specification band:

1. **Tier 1 — Safety-PID (Raw):** Classical decentralized PID wrapped with a biological safety override, evaluated over extended **1,455-hour campaigns** (160,050 simulated hours). *(Standard unguarded PID fails via biomass overflow.)*
2. **Tier 2 — Hybrid LSTM-PID:** Classical PID driven by denoised states from the neural digital twin, evaluated over **1,455-hour campaigns** (160,050 hours) to isolate the value of fault-tolerant state estimation.
3. **Tier 3 — Pure Black-Box PPO:** End-to-end neural observer + PPO policy without mechanistic fusion, evaluated strictly over the **300-hour nominal horizon** (**285 active control hours** post-warmup; 33,000 total hours across 110 seeds).
4. **Tier 4 — Grey-Box LSTM-PPO (Proposed):** Full architecture fusing the neural digital twin, adaptive mechanistic observer, and PPO policy, stress-tested over extended **1,455-hour campaigns** (160,050 hours—~5× longer active control than Tier 3).
5. **Observer Parity Benchmark:** Direct head-to-head comparison of the Grey-Box Hybrid Twin against a sub-stepped Extended Kalman Filter (EKF) across all 110 paired extended campaigns.

---

## Empirical Results

### 1. Dual-Head Digital Twin Validation (LSTM Observer)
Evaluated on **286,000 unseen validation windows** from held-out batches under simultaneous process noise, sensor drift, and feed fouling:

| Predicted Target | *R*<sup>2</sup> | MAE | RMSE |
| :--- | :---: | :---: | :---: |
| **Biomass Concentration (*X*)** | 0.9993 | 0.2657 g/L | 0.3797 g/L |
| **Substrate Concentration (*S*)** | 0.9997 | 0.0288 g/L | 0.0460 g/L |
| **Product Concentration (*P*)** | 0.9984 | 0.1274 g/L | 0.1910 g/L |
| **Hardware & Sensor Faults (4 Drift Rates)** | — | 0.000402 | 0.000448 |

* **Key Takeaway:** The causal Conv1D-LSTM achieves *R*<sup>2</sup> > 0.998 across every biological state while simultaneously regressing all four underlying hardware/sensor drift rates to below 5 × 10<sup>−4</sup> MAE, separating physical biological dynamics from sensor corruption in real time.

---

### 2. Observer Parity: Grey-Box Hybrid Twin vs. Traditional EKF (*N* = 110 Paired Seeds)

| Metric | Traditional EKF (Sub-Stepped) | Grey-Box Hybrid Twin (Proposed) | Improvement |
| :--- | :---: | :---: | :---: |
| **Product (*P*) Estimation MAE** | 0.626 g/L | **0.097 g/L** | **−84.5%** |
| **Head-to-Head Seed Win Rate** | 10 / 110 (9.1%) | **100 / 110 (90.9%)** | — |
| **Paired Statistical Significance** | — | ***p* = 2.66 × 10<sup>−21</sup>** | Highly Significant |

* **Key Takeaway:** Traditional EKF estimates diverge when unmodeled feed fouling violates nominal plant assumptions. Fusing the neural digital twin with an adaptive mechanistic observer cuts product estimation error by **84.5%** and outperforms the EKF on **100 of 110** paired campaigns.


---

### 3. Closed-Loop Control & Six Sigma Capability Benchmark (*N* = 110 Paired Seeds)
*Evaluated against dynamic product setpoint steps and a ±0.50 g/L specification tolerance.*

| Metric | 1. Safety-PID (Raw) | 2. Hybrid LSTM-PID | 3. Pure Black-Box PPO* | 4. Grey-Box LSTM-PPO |
| :--- | :---: | :---: | :---: | :---: |
| **Test Horizon (Active Control)** | 1,455 h (1,440 h) | 1,455 h (1,440 h) | **300 h (285 h)** | **1,455 h (1,440 h)** |
| **Campaign Survival** | 100.0% (110/110) | 100.0% (110/110) | 100.0% (110/110) | **100.0% (110/110)** |
| **Overall Campaign MAE** | 0.582 ± 0.308 g/L | 0.347 ± 0.122 g/L | 0.619 ± 0.126 g/L | **0.218 ± 0.102 g/L** |
| **Steady-State MAE** | 0.473 ± 0.330 g/L | 0.222 ± 0.136 g/L | 0.193 ± 0.124 g/L | **0.121 ± 0.104 g/L** |
| **Within-Campaign *C*<sub>pk</sub>** | 0.54 ± 0.67 | 1.07 ± 0.56 | 1.44 ± 1.06 | **4.63 ± 1.59** |
| **Process Sigma (Capped ≤ 6σ)** | 2.98σ ± 1.66σ | 4.49σ ± 1.39σ | 4.63σ ± 1.45σ | **5.81σ ± 0.77σ** |
| **Inter-Campaign *P*<sub>pk</sub> (Sigma)** | 0.03 (1.58σ) | 0.68 (3.53σ) | 0.83 (3.98σ) | **1.22 (5.16σ)** |
| **In-Spec Compliance** | 59.1% (65/110) | 96.4% (106/110) | 97.3% (107/110) | **99.1% (109/110)** |
| **Dilution Valve Wear (*TV*<sub>D</sub>)** | 0.519 ± 0.458 h<sup>−1</sup> | 0.553 ± 0.279 h<sup>−1</sup> | 0.087 ± 0.016 h<sup>−1</sup> | **0.084 ± 0.039 h<sup>−1</sup>** |

*\*Note on Tier 3 Horizon: Pure Black-Box PPO was tested solely on the 300-hour nominal horizon (285 active control hours post-warmup), whereas Tiers 1, 2, and 4 were stress-tested over 1,455-hour extended campaigns (~5× longer active control and accumulated drift). Because of the shorter window, Tier 3's overall campaign MAE carries a higher share of initial transient step-response error, while its cumulative valve wear (TV<sub>D</sub>) is accumulated over only 285 active hours.*

#### Key PPO & Control Insights
* **Short-Horizon Black-Box Baseline:** Over the 300-hour (285 active-hour) horizon, Pure Black-Box PPO reaches a steady-state MAE of 0.193 g/L and 97.3% in-spec compliance, demonstrating the value of learned continuous policies over PID.
* **Extended-Horizon Grey-Box Breakthrough:** Even when pushed to **~5× the active operating duration** (1,455 hours) with far greater accumulated sensor drift and feed fouling, **Grey-Box LSTM-PPO** still cuts steady-state MAE by **37.5%** relative to Black-Box PPO (0.193 → 0.121 g/L), more than **triples** within-campaign *C*<sub>pk</sub> (1.44 → 4.63), lifts inter-campaign *P*<sub>pk</sub> from 0.83 (3.98σ) to **1.22 (5.16σ)**, and achieves **99.1%** in-spec compliance.
* **Actuator Longevity & Safety:** Grey-Box LSTM-PPO eliminates high-frequency PID valve chatter, reducing dilution valve total variation (*TV*<sub>D</sub>) by **~84–85%** relative to 1,455-hour PID baselines—and even recording slightly *lower* cumulative wear over 1,440 active hours (0.084 h<sup>−1</sup>) than Pure Black-Box PPO accumulated over just 285 active hours (0.087 h<sup>−1</sup>)—with **100% survival** and zero washout or overflow failures across all 110 seeds.


---

### 4. Statistical Ablation Summary (*N* = 110 Paired Tests)

| Ablation Comparison | Isolated Contribution | Steady-State MAE Change | Additional Impact | Statistical Significance |
| :--- | :--- | :---: | :--- | :---: |
| **Hybrid LSTM-PID vs. Safety-PID** *(1,455 h)* | Neural State Estimation | **~−53%** | In-spec compliance 59.1% → 96.4% | — |
| **Grey-Box PPO vs. Hybrid LSTM-PID** *(1,455 h)* | RL Policy Optimization | **−45.7%** | ~85% lower dilution valve wear | *t* = −8.66, *p* = 4.71 × 10<sup>−14</sup> |
| **Grey-Box PPO (1,455 h) vs. Black-Box PPO (300 h / 285 h active)** | Mechanistic Physics Fusion + Long-Horizon Generalization | **−37.5%** | 3.2× higher *C*<sub>pk</sub>; lower cumulative *TV*<sub>D</sub> over ~5× duration | *t* = −5.80, *p* = 6.52 × 10<sup>−8</sup> |
| **Grey-Box PPO vs. Safety-PID** *(1,455 h)* | Full Proposed Framework | **−74.4%** | ~84% lower valve wear; 5.81σ process capability | *t* = −10.88, *p* = 4.15 × 10<sup>−19</sup> |
| **Grey-Box Twin vs. Traditional EKF** *(1,455 h)* | Hybrid State Observer | **−84.5%** *(Est. MAE)* | Wins 100 / 110 paired campaigns | *p* = 2.66 × 10<sup>−21</sup> |

---

## Technical Stack

* **Process Modeling & Co-Simulation:** MATLAB, Simulink, Parallel Computing Toolbox (`parsim`), MATLAB Engine API for Python
* **Deep Learning & RL:** Python, PyTorch (CUDA), Stable-Baselines3 (PPO), Gymnasium
* **Data & Statistical Analysis:** NumPy, SciPy, Pandas, Scikit-Learn, Matplotlib, Seaborn, Apache Parquet
