# GG-ASPO: Joint Spectrum Allocation and Interference Mitigation for 6G Networks

MATLAB simulation framework for the study *"Joint Optimization of Spectrum Allocation and Interference Mitigation for Emerging 6G Wireless Communication Networks"*.

It compares the proposed **Graph-Guided Adaptive Spectrum and Power Optimization (GG-ASPO)** method with four baselines: Genetic Algorithm (GA), Particle Swarm Optimization (PSO), WMMSE and Graph Coloring.

> All results come from simulation, not field measurements.

## Highlights (100 users, mean of 30 runs)

- **Throughput:** 929.0 Mbps, which is 17.8% above the next best method (GA, 788.4 Mbps)
- **Outage:** 57.9%, which is 4.2 percentage points below the next best (WMMSE, 62.1%)
- **Objective utility:** 0.476, which is 13.5% above the next best (GA, 0.419)
- **Trade-offs:** GG-ASPO is not the best in energy efficiency, average SINR, interference or fairness at this load, and has the longest run time

## Contents

- [Architecture](#architecture)
- [System model](#system-model)
- [Algorithms](#algorithms)
- [Performance metrics](#performance-metrics)
- [Getting started](#getting-started)
- [Outputs](#outputs)
- [Results](#results)
- [Limitations](#limitations)

## Architecture

![Animated architecture of the simulation framework](architecture.svg)

Every algorithm is tested on the same network realization. GA and PSO start from random solutions, while WMMSE, Graph Coloring and GG-ASPO start from the graph-coloring channel allocation.

### GG-ASPO optimization loop

```mermaid
flowchart TD
    A([Network realization]) --> B[Build interference graph]
    A --> C[Graph-coloring channels]
    C --> D[Evaluate 8 power profiles]
    D --> E[Keep the best as current solution]
    E --> F{Evaluations left?<br/>budget = 738}
    F -- Yes --> G{Pick a move at random}
    G -- "25%" --> H[Lower power of<br/>strong interferers]
    G -- "25%" --> I[Raise power of users<br/>near SINR threshold]
    G -- "50%" --> J[Reassign channels]
    B --> J
    H --> K[Evaluate utility]
    I --> K
    J --> K
    K --> L{Utility improved?}
    L -- Yes --> M[Accept new solution]
    L -- No --> N[Keep current solution]
    M --> F
    N --> F
    F -- No --> O([Best channels and powers])
```

### Code structure

| Function | Role |
|---|---|
| `makeNetwork` | Places users, assigns base stations, computes channel gains |
| `graphColorAllocation` | Greedy weighted channel assignment |
| `runGA`, `runPSO`, `runWMMSE`, `runGGASPO` | Optimizers |
| `interferenceGraph`, `weightedPick` | GG-ASPO graph and user selection |
| `decodeVector`, `encodeVector` | Convert between optimizer vectors and allocations (`encodeVector` is currently unused) |
| `objectiveValue` | Weighted utility |
| `metricVector` | The seven performance metrics |
| `fitToLength` | Pads or trims convergence curves |

## System model

An uplink network with 7 fixed base stations in a 1 km × 1 km area. Users are placed uniformly at random and served by the nearest base station.

| Parameter | Value |
|---|---|
| Carrier frequency | 28 GHz |
| System bandwidth | 100 MHz |
| Orthogonal channels | 10 (10 MHz each) |
| Base stations | 7 |
| Users | 20, 40, 60, 80, 100 |
| Maximum transmit power per user | 30 dBm |
| Receiver noise figure | 7 dB (noise ≈ −97 dBm per channel) |
| Outage threshold (SINR) | 0 dB |
| Independent runs | 30 |
| Iterations | 40 |
| Population size (GA, PSO) | 18 |

**Path loss** (distance `d` in metres, minimum 5 m):

$$PL(d) = 32.4 + 20\log_{10}(28) + 30\log_{10}(d) \quad \text{dB}$$

**Interference** comes from users in other cells on the same channel. Users of the same cell on the same channel split its bandwidth equally.

**Objective utility** (higher is better):

$$f = 0.35\min\left(\tfrac{SE}{10},1\right) + 0.25\min\left(\tfrac{EE}{50},1\right) + 0.20J + 0.20(1-P_{out}) - 0.20\,\overline{\left(\tfrac{I}{I+N}\right)}$$

where `SE` is network spectral efficiency (bps/Hz), `EE` is energy efficiency (Mbit/J, transmit power only), `J` is Jain's fairness index, `P_out` is outage probability, `I` is interference and `N` is noise.

## Algorithms

| Algorithm | Optimizes | Starting point | Notes |
|---|---|---|---|
| GA | Channel and power | Random | Elitism, tournament selection, uniform crossover, decaying mutation |
| PSO | Channel and power | Random | Inertia weight 0.9 → 0.4, c1 = c2 = 1.7 |
| WMMSE | Power only | Half power | Channels fixed by graph coloring; damped updates |
| Graph Coloring | Channel only | n/a | Greedy weighted coloring at full power |
| **GG-ASPO** | Channel and power | Graph coloring with 8 power profiles | Interference-guided local search |

### How GG-ASPO works

1. **Build an interference graph** from relative channel gains. Same-cell users get edge weight 1.
2. **Evaluate structured starting points:** graph-coloring channels with four uniform power levels and four fractional power-control profiles.
3. **Apply guided group moves** to a small set of users, picked at random with weights based on the move type:
   - reduce the power of strong interferers
   - raise the power of users near the SINR threshold
   - move high-interference users to one of the three lowest-cost channels (chosen with probability 1/2, against 1/4 for each power move)
4. **Accept a move only if the utility improves.**

GA, PSO and GG-ASPO each use **738 objective evaluations** (18 × 41).

## Performance metrics

For user `i`, the rate is $R_i = \frac{B_{ch}}{n_i}\log_2(1+\mathrm{SINR}_i)$, where $B_{ch}$ is the channel bandwidth and $n_i$ is the number of users in the same cell sharing that channel. $U$ is the number of users, $B$ the system bandwidth, $p_i$ the transmit power and $I_i$ the received interference.

| # | Metric | Definition | Better |
|---|---|---|---|
| 1 | Throughput (Mbps) | $\sum R_i / 10^6$ | Higher |
| 2 | Spectral efficiency (bps/Hz) | $\sum R_i / B$ | Higher |
| 3 | Energy efficiency (bits/Joule) | $\sum R_i / \sum p_i$ | Higher |
| 4 | Interference power (dBm) | $10\log_{10}(1000 \cdot \mathrm{mean}(I_i))$ | Lower |
| 5 | SINR (dB) | $\mathrm{mean}(10\log_{10}\mathrm{SINR}_i)$ | Higher |
| 6 | Outage probability (%) | Percentage of users with SINR below 0 dB | Lower |
| 7 | Fairness index (Jain) | $(\sum R_i)^2 / (U \sum R_i^2)$ | Higher |

The script and the tables below report energy efficiency in **Mbit/J** (1 Mbit/J = 10⁶ bits/Joule).

## Getting started

### Requirements

- MATLAB R2019b or later (recommended)
- No toolboxes required

### Run

1. Save the script as `gg_aspo_6g.m`.
2. In MATLAB, open its folder and run:

```matlab
gg_aspo_6g
```

The script starts with `clear; clc; close all;`, so save any workspace variables first.

### Configuration

Edit the `cfg` block at the top of the script:

```matlab
cfg.usersVec  = [20 40 60 80 100];  % user loads
cfg.numRuns   = 30;                 % independent runs
cfg.maxIter   = 40;                 % optimizer iterations
cfg.popSize   = 18;                 % population size
```

`cfg.numBS` must stay at 7 because the base-station positions are fixed. `cfg.wmmseIter` is currently unused: WMMSE runs for `cfg.maxIter` iterations.

### Reproducibility

Each user load and run has its own seed, `rng(2026 + 1000*iu + ir, 'twister')`, so all algorithms are tested on the same network realizations.

## Outputs

Everything is saved to `GG_ASPO_6G_Results_revised/`.

| File | Content |
|---|---|
| `GG_ASPO_Complete_Results.xlsx` | Sheets: means, standard deviations, 100-user comparison, run time, convergence, power sweep |
| `All_UserCount_Results.xlsx` / `.csv` | Mean metrics for every load |
| `Results_StandardDeviation.xlsx` | Standard deviation across runs |
| `Final_Comparison.xlsx` / `.csv` | Comparison at 100 users |
| `Convergence_Results.csv` | Utility per iteration (100 users) |
| `Power_Sweep_Results.csv` | Throughput against maximum transmit power |
| `GG_ASPO_Raw_and_Averaged_Data.mat` | Raw and averaged data |
| `Figure_01_*.png` to `Figure_10_*.png` | Plots |

## Results

### Comparison at 100 users (mean ± standard deviation)

| Metric | GA | PSO | WMMSE | Graph Coloring | GG-ASPO |
|---|---|---|---|---|---|
| Throughput (Mbps) ↑ | 788.4 ± 107.9 | 737.5 ± 118.0 | 761.3 ± 93.8 | 760.0 ± 99.1 | **929.0 ± 77.9** |
| Spectral efficiency (bps/Hz) ↑ | 7.88 ± 1.08 | 7.38 ± 1.18 | 7.61 ± 0.94 | 7.60 ± 0.99 | **9.29 ± 0.78** |
| Energy efficiency (Mbit/J) ↑ | **14.22 ± 2.42** | 13.64 ± 2.18 | 8.44 ± 1.11 | 7.60 ± 0.99 | 10.69 ± 1.34 |
| Interference (dBm) ↓ | −102.22 ± 0.48 | **−102.26 ± 0.53** | −100.26 ± 0.31 | −99.08 ± 0.39 | −100.96 ± 0.53 |
| Average SINR (dB) ↑ | −3.62 ± 0.72 | −3.76 ± 0.76 | −3.08 ± 1.07 | **−1.11 ± 0.73** | −1.37 ± 0.73 |
| Outage (%) ↓ | 67.8 ± 4.5 | 69.7 ± 4.7 | 62.1 ± 4.6 | 63.7 ± 5.3 | **57.9 ± 5.0** |
| Jain fairness ↑ | 0.260 ± 0.060 | 0.260 ± 0.055 | 0.383 ± 0.073 | **0.398 ± 0.085** | 0.329 ± 0.069 |
| Run time (s) ↓ | 0.281 | 0.283 | 0.026 | **0.0012** | 0.341 |

### Throughput

![Throughput vs users](GG_ASPO_6G_Results_revised/Figure_01_Throughput_Mbps.png)

| Users | GA | PSO | WMMSE | Graph Coloring | GG-ASPO |
|---|---|---|---|---|---|
| 20 | 234.8 | 232.9 | 297.1 | **300.1** | 258.8 |
| 40 | 485.9 | 463.2 | 562.6 | 567.9 | **576.0** |
| 60 | 677.9 | 635.6 | 725.6 | 731.4 | **824.0** |
| 80 | 714.8 | 658.5 | 731.0 | 733.6 | **873.1** |
| 100 | 788.4 | 737.5 | 761.3 | 760.0 | **929.0** |

GG-ASPO's throughput advantage appears at medium and high load. At 20 users, Graph Coloring and WMMSE are better.

### Spectral efficiency

![Spectral efficiency vs users](GG_ASPO_6G_Results_revised/Figure_02_SpectralEfficiency_bpsHz.png)

Spectral efficiency is throughput divided by 100 MHz, so the ranking matches throughput.

### Energy efficiency (Mbit/J)

![Energy efficiency vs users](GG_ASPO_6G_Results_revised/Figure_03_EnergyEfficiency_MbitPerJ.png)

| Users | GA | PSO | WMMSE | Graph Coloring | GG-ASPO |
|---|---|---|---|---|---|
| 20 | **23.12** | 21.92 | 15.03 | 15.01 | 21.45 |
| 40 | **20.82** | 20.11 | 14.30 | 14.20 | 17.11 |
| 60 | **19.32** | 19.08 | 12.56 | 12.19 | 15.16 |
| 80 | **15.65** | 15.09 | 9.78 | 9.17 | 12.36 |
| 100 | **14.22** | 13.64 | 8.44 | 7.60 | 10.69 |

### Interference power (dBm, lower is better)

![Interference vs users](GG_ASPO_6G_Results_revised/Figure_04_Interference_dBm.png)

| Users | GA | PSO | WMMSE | Graph Coloring | GG-ASPO |
|---|---|---|---|---|---|
| 20 | −113.23 | −113.56 | −110.06 | −109.96 | **−115.55** |
| 40 | −106.82 | **−107.15** | −103.76 | −103.60 | −106.79 |
| 60 | −104.13 | **−104.55** | −101.69 | −101.27 | −103.23 |
| 80 | −103.09 | **−103.37** | −100.85 | −100.04 | −101.88 |
| 100 | −102.22 | **−102.26** | −100.26 | −99.08 | −100.96 |

### Average SINR (dB)

![Average SINR vs users](GG_ASPO_6G_Results_revised/Figure_05_AverageSINR_dB.png)

| Users | GA | PSO | WMMSE | Graph Coloring | GG-ASPO |
|---|---|---|---|---|---|
| 20 | −2.76 | −2.76 | 0.57 | **0.61** | −1.38 |
| 40 | −2.41 | −2.45 | 0.17 | **0.29** | −0.12 |
| 60 | −2.35 | −2.63 | −0.36 | **0.13** | −0.07 |
| 80 | −3.37 | −3.53 | −2.00 | **−0.88** | −1.15 |
| 100 | −3.62 | −3.76 | −3.08 | **−1.11** | −1.37 |

### Outage probability (%, lower is better)

![Outage vs users](GG_ASPO_6G_Results_revised/Figure_06_OutageProbability_pct.png)

| Users | GA | PSO | WMMSE | Graph Coloring | GG-ASPO |
|---|---|---|---|---|---|
| 20 | 51.2 | 54.8 | **50.7** | 51.0 | **50.7** |
| 40 | 54.3 | 58.9 | 52.6 | 52.6 | **48.9** |
| 60 | 59.2 | 63.0 | 56.0 | 56.3 | **49.8** |
| 80 | 64.4 | 67.5 | 60.9 | 62.3 | **56.8** |
| 100 | 67.8 | 69.7 | 62.1 | 63.7 | **57.9** |

### Jain fairness index

![Fairness vs users](GG_ASPO_6G_Results_revised/Figure_07_JainFairness.png)

| Users | GA | PSO | WMMSE | Graph Coloring | GG-ASPO |
|---|---|---|---|---|---|
| 20 | 0.511 | 0.507 | 0.528 | 0.519 | **0.552** |
| 40 | 0.417 | 0.404 | 0.486 | 0.476 | **0.493** |
| 60 | 0.347 | 0.328 | **0.448** | 0.446 | 0.434 |
| 80 | 0.299 | 0.292 | 0.406 | **0.414** | 0.370 |
| 100 | 0.260 | 0.260 | 0.383 | **0.398** | 0.329 |

### Convergence (100 users)

![Convergence](GG_ASPO_6G_Results_revised/Figure_08_Convergence.png)

| Iteration | GA | PSO | WMMSE | Graph Coloring | GG-ASPO |
|---|---|---|---|---|---|
| 1 | 0.335 | 0.328 | 0.366 | 0.390 | **0.410** |
| 10 | 0.367 | 0.351 | 0.403 | 0.390 | **0.448** |
| 20 | 0.386 | 0.365 | 0.404 | 0.390 | **0.460** |
| 40 | 0.419 | 0.396 | 0.404 | 0.390 | **0.476** |

GA, PSO and GG-ASPO are still improving at iteration 40. WMMSE levels off early; it optimizes a weighted-MSE (sum-rate) criterion, and its curve shows this study's utility evaluated at each step.

### Throughput against maximum transmit power (100 users)

![Throughput vs power](GG_ASPO_6G_Results_revised/Figure_09_Throughput_vs_Power.png)

| Max power (dBm) | GA | PSO | WMMSE | Graph Coloring | GG-ASPO |
|---|---|---|---|---|---|
| 10 | 66.4 | 57.9 | 56.2 | 62.7 | **78.1** |
| 15 | 136.1 | 121.3 | 123.1 | 131.5 | **164.7** |
| 20 | 266.4 | 241.5 | 252.7 | 262.9 | **326.7** |
| 25 | 484.3 | 445.9 | 469.8 | 479.1 | **588.8** |
| 30 | 788.4 | 737.5 | 761.3 | 760.0 | **929.0** |

Allocations are optimized at 30 dBm and then scaled down. They are not re-optimized at each power level.

### Execution time (seconds per network realization)

![Execution time](GG_ASPO_6G_Results_revised/Figure_10_Execution_Time.png)

| Users | GA | PSO | WMMSE | Graph Coloring | GG-ASPO |
|---|---|---|---|---|---|
| 20 | 0.046 | 0.046 | 0.0045 | **0.0004** | 0.039 |
| 40 | 0.096 | 0.094 | 0.0080 | **0.0003** | 0.103 |
| 60 | 0.158 | 0.156 | 0.0133 | **0.0006** | 0.196 |
| 80 | 0.216 | 0.217 | 0.0192 | **0.0009** | 0.262 |
| 100 | 0.281 | 0.283 | 0.0257 | **0.0012** | 0.341 |

Timings depend on hardware and MATLAB version.

## Limitations

- **Noise-limited regime:** mean interference (−116 to −99 dBm) is below the noise power (≈ −97 dBm). The results say little about strongly interference-limited deployments.
- **High outage:** 49–70% of users fall below 0 dB SINR across all methods and loads.
- **Simplified channel:** no shadowing, small-scale fading, blockage, antenna gain or beamforming.
- **6G scope:** 28 GHz is also a 5G band. Sub-THz links, cell-free MIMO, RIS and other candidate 6G technologies are not modelled.
- **Unequal starting points:** GG-ASPO starts from graph coloring and structured power profiles, while GA and PSO start randomly. An ablation study is needed to separate the effect of initialization from that of the guided search.
- **No significance testing:** means and standard deviations are reported without hypothesis tests.
- **Novelty:** GG-ASPO should be checked against recent literature before any novelty claim.
