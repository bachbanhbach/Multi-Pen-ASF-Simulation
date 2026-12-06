# EXP-01 Formal Model Verification Report (`two-layer-farm.gaml`)

- **Total verification simulations:** `155` (batch wall time: `0.0s`)

## Summary Verification Matrix

| Test ID | Verification Criterion | Quantitative Result | Pass / Fail |
|---|---|---|---|
| **T1** | Zero-Transmission & Conservation ($S+E+I+R+R_m \equiv N$) | Max conservation error = `0`, Secondary pigs = `0`, Secondary pens = `0` | **PASS** |
| **T2** | Perfect Disinfection ($c_{bio}=1, \eta=1$, Human ON) | Realized compliance = `100.0%`, Farmer infections = `0`, Secondary pens = `0` | **PASS** |
| **T3A** | Markovian Single-Pen ABM vs ODE SEIR ($N=200, R=20$) | Max NRMSE = `2.44%` (S:2.44%, E:0.96%, I:1.13%, R:0.30%, Rm:1.65%), 365d immunity waning errors = `0` | **PASS** |
| **T3B** | Realistic ASF Single-Pen (20 pigs, Gamma k=16, $R=20$) | Mean Empirical $R_0$ = `4.15` (target `[2.8, 5.0]`), Mean FAR = `100.0%`, Peak Day = `15.4`, Realized CFR = `94.5%` | **PASS** |
| **T4** | Slatted-Wall Spatial Wave & Zero Cross-Row Leak (2×5 grid) | Row-1 infected pens mean = `5.00` (max `5/5`), Row-2 leaks = `0` | **PASS** |
| **T5** | Time-Step Invariance ($\Delta t \in \{1, 15, 60\}$ min, $R=20$) | Day-15 AR means: 1m=`33.1%`, 15m=`32.3%`, 60m=`33.9%` (KW `p=0.9227`); Day-45 FAR `p=0.3679`, T_sec `p=0.9324` | **PASS** |
| **T6** | Multi-Index Outbreak Syntax (`"1, 10"`, ZeroTx & Dual-Row Wall) | ZeroTx: label=`1;10`, init_pens=`2`, ever_pigs=`2`, spread=`0`; WallOnly: mean pens=`10.00/10` (Row1 wall=`537`, Row2 wall=`564`, max sec_wall=`8/8`, HMIR=`0.0%`) | **PASS** |

Verification figure saved to: `experiments/results/EXP01/exp01_verification_plot.png` (copied to `experiments/paper_outputs/figures/exp01_verification_plot.png`).