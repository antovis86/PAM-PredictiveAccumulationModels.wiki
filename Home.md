# Welcome to the PAM Wiki

**Predictive Accumulation Models (PAM)** is a modular computational framework grounded in the *"Observing the Observer"* paradigm that integrates trial-by-trial Bayesian perceptual learning (**Hierarchical Gaussian Filter [HGF]** or **Volatile Kalman Filter [VKF]**) with **Evidence Accumulation Models (EAMs)**: the **Drift Diffusion Model (DDM)**, the **Lognormal Race Model (LNR)**, and the **Racing Diffusion Model (RDM)**.

<p align="center">
  <img src="https://raw.githubusercontent.com/antovis86/PAM-PredictiveAccumulationModels/main/assets/PAMoverview.png" alt="PAM Conceptual Overview" width="850"/>
</p>

By linking inferred latent perceptual states (prior beliefs $\hat{\mu}_1$, precision $\hat{\pi}_1$, or surprise) directly to decision-level parameters (starting point $w$, boundary separation/threshold $a$, drift rate $v$, or lognormal mean $\theta$), PAM enables principled hypothesis testing on **how expectations shape both choices and reaction time distributions**.

---

## Documentation Map

| Page | What You Will Find |
| :--- | :--- |
| **[1. Installation & Setup](Installation-and-Setup)** | Required external toolboxes (HGF, SPM, VKF, CBM), MATLAB path setup, and required data formats (`u`, `y`, `r.irr`). |
| **[2. Mathematical Framework & Models](Mathematical-Framework-and-Models)** | Full equations for 2-/3-level eHGF, DDM (WFPT), LNR, RDM (binary & categorical), parameter transformations, and the $T_{er}$ convention. |
| **[3. Task Design & Recovery Guidelines](Task-Design-and-Recovery-Guidelines)** | Practical recommendations from Simulation Sets 1–4: trial count ($T$), volatility regimes, sample size ($N$), full-model trade-offs, and individual-differences dispersion. |
| **[4. Group Analysis: BMS, PEB, and PPC](Group-Analysis-BMS-PEB-and-PPC)** | End-to-end group inference: $3 \times 3$ factorial RFX-BMS, hierarchical RFX-PEB with adaptive prior recentering (`pam_peb`), and multi-level PPCs against the EAM noise ceiling. |
| **[5. PAM-VKF & CBM Workflow](PAM-VKF-and-CBM-Workflow)** | Using the Volatile Kalman Filter as perceptual model and fitting groups hierarchically with the Computational and Behavioral Modeling (CBM) toolbox. |
| **[6. FAQ & Troubleshooting](FAQ-and-Troubleshooting)** | Fixes for common MATLAB, HGF/TAPAS, CBM (`ObjectiveLimit`), and model-identifiability issues. |

---

## Companion Resources

* **Preprint:** Visalli, A., Capizzi, M., Ambrosini, E., Kopp, B., & Vallesi, A. *Predictive Accumulation Models: Integrating Bayesian Perceptual Learning and Evidence Accumulation Models*. [arXiv:2411.13203](https://arxiv.org/abs/2411.13203)
* **Manuscript Reproducibility Archive (Data, Empirical Tutorial & Simulation Sets 1–4):** [Zenodo DOI: 10.5281/zenodo.24822663](https://doi.org/10.5281/zenodo.24822663)
* **Python Implementation:** [francesco-cal98/Pam---Predictive-Accumulator-models](https://github.com/francesco-cal98/Pam---Predictive-Accumulator-models)
* **R / Stan Implementation:** [Mar-Cald/PAM-PredictiveAccumulationModels](https://github.com/Mar-Cald/PAM-PredictiveAccumulationModels)