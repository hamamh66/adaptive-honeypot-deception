# Adaptive Honeypot Deception

**Code, data generator, and experiments for the paper:**
*Risk-Constrained Adaptive Honeypot Deception for Stealthy Intrusion Detection: A Reproducible Intelligent-System Evaluation*
Naif Alsharabi, Talal Alshammari, Shoayee Alotaibi, Ali Alferaidi, Amr Jadi, and Habib Hamam.

This repository reproduces **every number, table, and figure** reported in the paper. It contains an event-level session simulator with an attacker realism continuum, a 19-feature behavioral analytics pipeline, the Behavioral Separability Index (BSI) with its detectability bounds, and the full experimental campaign (realism sweep, hard negatives, leave-one-strategy-out, sequential early detection, calibration, imbalance/noise robustness, and evasion-cost analysis).

---

## Highlights

- **Attacker realism continuum.** A mimicry operator `M_λ(θ) = (1−λ)·θ_mal + λ·θ_norm` interpolates attacker behavior from naive automation (λ = 0) to human-like mimicry (λ = 1), instantiated as five profiles A0–A4.
- **Behavioral Separability Index.** Mean Jensen–Shannon divergence between legitimate and attack feature distributions, with provable distribution-free bounds on the error of *any* detector — verified empirically at every λ.
- **Sequential early detection.** Per-event posterior risk with a stopping rule: median attack detected after **3 events**, 85.9% before the first honey file is touched.
- **Operationally honest evaluation.** Six hard-negative legitimate scenarios (0.0% FPR), attack prevalence down to 0.5%, telemetry corruption up to 30%, probability calibration (isotonic ECE = 0.006), and an evasion–yield trade-off (full mimicry cuts attacker reconnaissance yield 15×).

## Key result

Detection performance is governed by behavioral separability, not classifier choice: F1 degrades monotonically from **1.000** (λ = 0, the classical non-overlapping setting where even logistic regression is perfect) to **0.806** (λ = 1), tracking the BSI (0.32 → 0.07) and always remaining within the proven detectability ceiling.

---

## Repository structure

```
.
├── Adaptive_Honeypot_Deception_Notebook.ipynb   # Event-level study: executed notebook (start here)
├── E13_Joint_Separability_Certificate.ipynb     # Finite-sample joint separability certificate
├── E14_Risk_Constrained_Deployment.ipynb        # Deployment-policy benchmark with certified budgets
├── Data/                                        # Generated datasets (CSV)
├── Outputs/
│   ├── Tables/                                  # Result tables (CSV, JSON)
│   └── Figures/                                 # Figures
└── README.md
```

## Quick start

Open `Adaptive_Honeypot_Deception_Notebook.ipynb` locally or in Google Colab and *Run all*. The notebook is fully self-contained, organized in 25 modules mirroring the paper's experiments, and writes all outputs to `Outputs/` (or `MyDrive/Outputs/` on Colab).

Runtime: ~15–25 minutes on a standard CPU.

## Joint separability certificate

`E13_Joint_Separability_Certificate.ipynb` is a self-contained companion notebook (about 2 minutes on a CPU). At each realism level λ it selects a detector on an independent sample, scores it once on 10,000 fresh sessions per class, and converts the result into a finite-sample certificate (one-sided Clopper–Pearson limits, δ = 0.05): an upper bound on the Bayes error and a lower bound on the joint total-variation distance between legitimate and attack behavior. The single-feature ceiling is computed on the same sample for comparison.

| λ | Single-feature TV ≥ | Joint TV ≥ | Bayes error ≤ |
|---|---|---|---|
| 0.0 | 0.972 | 0.999 | 0.0004 |
| 0.6 | 0.803 | 0.995 | 0.0023 |
| 0.8 | 0.639 | 0.970 | 0.0152 |
| 1.0 | 0.385 | 0.818 | 0.0910 |

Under full mimicry most of the remaining separability lies in dependence between features, so a low BSI should not be read as near-indistinguishability. The certificate is one-sided: it shows what is achievable, not what is impossible. Results are written to `Outputs/Tables/E13_joint_certificate.{csv,json}` and `Outputs/Figures/joint_certificate.pdf`; two runs give identical output regardless of the Python hash seed.

## Deployment-policy benchmark with certified budgets

`E14_Risk_Constrained_Deployment.ipynb` is a self-contained request-level benchmark (about 5 minutes on a CPU, seeds 101–505). Each session has 20 requests; after request 5 a policy adds 0, 1, 2 or 4 contextual decoys. Every session is simulated under all four actions with common random numbers, so policies are compared on paired traces. Budgets: at most 1 decoy per session and 0.05 decoy reads per legitimate session, on average.

Policies: no deployment, static decoy, random, a validation-selected risk rule, a learned counterfactual policy (unconstrained and constrained), and a gate whose two budgets are enforced by conformal risk control.

| Scenario | Policy | Sensitive reads per attack | Decoys/session | Legitimate diversion |
|---|---|---|---|---|
| Matched | No deployment | 7.64 | 0.00 | 0.000 |
| Matched | Static (1 decoy) | 6.80 | 1.00 | 0.043 |
| Matched | Risk rule | 5.51 | 0.98 | 0.020 |
| Matched | Learned constrained | 5.59 | 0.92 | 0.019 |
| Matched | Certified gate | 5.52 | 0.97 | 0.021 |
| Decoy-aware attackers | Learned constrained | 7.00 (from 7.59) | 0.92 | 0.017 |
| Legitimate shift | Certified gate | 5.53 | 1.32 | 0.129 |
| Legitimate shift | Certified gate, recalibrated | 5.95 | 0.55 | 0.011 |

Risk-conditioned deployment removes about two sensitive reads per attack within both budgets; a simple risk rule does as well as the learned policy. Most of the benefit is lost against decoy-aware attackers, and under a shift in legitimate behavior every policy exceeds its budgets until it is recalibrated. Per-seed results, paired differences, and selection grids are in `Outputs/Tables/E14_controller_*`. The benchmark is synthetic and rests on stated behavioral assumptions, which are fixed at the top of the notebook.

## Reproducibility

All random seeds are fixed; a complete run reproduces the paper's reported values exactly, including:

| Quantity | Value |
|---|---|
| BSI (easy / main dataset) | 0.444 / 0.166 |
| F1 across realism sweep (λ = 0 → 1) | 1.000 → 0.806 |
| Recall on human-like profile A4 (holdout / unseen) | 0.605 / 0.490 |
| Median time-to-detection | 3 events |
| Detected before first honey-file access | 85.9% |
| Calibration ECE (isotonic) | 0.0065 |
| Attacker yield-rate collapse under full mimicry | 15× |

Tested with Python 3.11 and scikit-learn 1.x; minor version differences may shift third decimals.

## Archive

Archived on Zenodo: [10.5281/zenodo.24900792](https://doi.org/10.5281/zenodo.24900792) (all versions).

## Citation

If you use this code, please cite the paper:

```bibtex
@article{alsharabi2026adaptive,
  title   = {Risk-Constrained Adaptive Honeypot Deception for Stealthy Intrusion
             Detection: A Reproducible Intelligent-System Evaluation},
  author  = {Alsharabi, Naif and Alshammari, Talal and Alotaibi, Shoayee and
             Alferaidi, Ali and Jadi, Amr and Hamam, Habib},
  year    = {2026},
  note    = {Under review}
}
```

## License

Released under the MIT License (see `LICENSE`).

## Contact

Corresponding author: Naif Alsharabi — n.sharabi@uoh.edu.sa

## Acknowledgment

This research was funded by the Scientific Research Deanship at the University of Ha'il, Saudi Arabia, under project number RG-25 013.
