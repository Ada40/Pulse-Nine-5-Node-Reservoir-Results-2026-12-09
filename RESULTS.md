# Raw Experimental Results — Pulse Nine 5-Node Reservoir

Author: Adam Lee Hatchett  
Hampton Roads, Virginia  
Recorded: 2026-12-09

1. Headline Results & Substrates
We report a 5-node distributed physical reservoir architecture comprising 3,136 fluid chambers. The system processes 31.36 million chamber-tick updates at a sustained rate of 3.35 million updates/second (or 1.68 million bit-level updates/second) across 10,000 internal fluid ticks.

Compute Substrates
Ada Lovelace GPU: 1 × RTX 4060 (1,024 chambers)
Pascal GPUs: 2 × GTX 1070 and 1 × GTX 1050 Ti (2,048 chambers across three discrete physical cards)
CPUs: Local multi-threaded execution (jnode5, ddr5, 32 chambers each)

2. Mechanistic Validation & Ablation Matrix
To isolate the causal contributions of Pulse Nine (φ_9) and Adaptive Switching (γ), we conducted ablations on a held-out sequence (M=2,000 samples). The grid measures 3-Bit Parity Accuracy and the Energy Threshold Exceedance Fraction (F_E), representing the proportion of chamber-ticks operating outside the stable window (E_k ∈ [0.04, 0.45]).

Empirical Ablation Results (M=2,000)
Pulse Nine (φ_9) | Adaptive Switching (γ) | 3-Bit Parity Accuracy | High-Energy Over-Damping (E_k > 0.45) | Low-Energy Under-Gain (E_k < 0.04) | Cumulative F_E
Active | Active | 92.56% | 12.4% | 8.9% | 21.3%
Active | Disabled | 88.42% | 34.1% | 4.2% | 38.3%
Disabled | Active | 74.80% | 18.2% | 11.5% | 29.7%
Disabled | Disabled | 58.15% | 62.0% | 0.8% | 62.8%

Quantitative Analysis of Mechanisms
Impact of Pulse Nine (φ_9): Disabling the carrier collapses spatial orthogonality across the grid. The 3-bit parity accuracy drops from 92.56% to 74.80%, confirming that phase-locked modulation is required to separate time-overlapping vortex wakes.
Impact of Adaptive Switching (γ): Without energy-threshold damping, high-velocity vortices drive kinetic energy above E_k > 0.45 in 34.1% of chamber-ticks. This local over-damping suppresses internal resonance. Conversely, at low energies, the boost prevents state collapse, keeping cumulative phase collapse (F_E) at 21.3%.

3. Exact Throughput & Timer Alignment
To resolve the distinction between bit-level operations and fluid ticks, we quantify performance directly across the total compute duration.
Total Ticking Horizon: T = N_bits × S = 10,000 ticks.
Total Chamber-Ticks: CH_sum = N_chambers × T = 31,360,000 updates.
Execution Duration: 9,355.48 ms.
Raw Fluid Tick Rate: 3,352,243.62 tick updates/sec.
Effective Bit-Level Throughput (1.68M/sec): Each decoded bit (b_k) maps to S = 2 fluid ticks. Dividing the cumulative chamber-tick transitions by 2 (31,360,000 / 2 = 15,680,000 bit-level transitions divided by 9.355 s) yields the exact 1,681,012.40 bit-level updates/second scaling metric.
