# PAM-VKF and CBM Workflow

Alongside the HGF branch (`PAM_HGF`), PAM includes a **Volatile Kalman Filter (`PAM_VKF`)** branch that pairs Payam Piray's binary **Volatile Kalman Filter** perceptual model (Piray & Daw, 2020) with all three Evidence Accumulation Model families (**DDM**, **RDM**, and **LNR**). Single-subject estimation uses Maximum Likelihood Estimation (`fminunc`), while group-level hierarchical estimation and Bayesian model comparison build on Payam Piray's **Computational and Behavioral Modeling (`CBM`)** toolbox (`cbm_lap`, `cbm_hbi`, `cbm_hbi_null`; Piray et al., 2019) via dedicated PAM wrappers and post-processing utilities (`pam_cbm_summary`, `pam_vkf_to_est`).

---

## 1. Dependencies & Path Setup

### MATLAB Toolboxes
* **Optimization Toolbox** (`fminunc`, `optimoptions` — required for both single-subject MLE and CBM fitting)
* **Statistics and Machine Learning Toolbox**

### External Open-Source Toolboxes
* **VKF Toolbox:** [payampiray/VKF](https://github.com/payampiray/VKF) (`vkf_bin.m`)
* **CBM Toolbox:** [payampiray/cbm](https://github.com/payampiray/cbm) (add the `codes/` subfolder to your MATLAB path — required for hierarchical group inference)

```matlab
addpath(genpath('/path/to/PAM-PredictiveAccumulationModels/PAM_master'));
addpath(genpath('/path/to/VKF'));
addpath('/path/to/cbm/codes');
```

---

## 2. Parameter Spaces & Model Configuration

Every `PAM_VKF` configuration file (`PAM_ddm_vkf_config`, `PAM_rdm_vkf_config`, `PAM_lnr_vkf_config`) exposes two fields for each parameter:
* `<param>_x0`: initial or fixed value in **unconstrained estimation space**.
* `<param>_fix`: binary flag (`1` = fixed at `<param>_x0`, `0` = freely estimated).

| Model | Perceptual Parameters (Binary VKF) | Decision Parameters & Estimation Space | Default Free Count |
| :--- | :--- | :--- | :--- |
| **`PAM_ddm_vkf`** | `lambda` $\in (0, 1)$ (logit), `v0` $= 0.25$ (fixed, log), `omega` $> 0$ (log) | `a_a`, `b_a` (log-link boundary), `a_v` $> 0$ (log), `b_w` $\in (-1, 1)$ (scaled logit), `b_v` (linear), `Ter` $\in (0, \min(\text{RT}))$ (scaled logit) | **8** |
| **`PAM_rdm_vkf`** | `lambda` (logit), `v0` $= 0.25$ (fixed), `omega` (log) | `a_a`, `b_a`, `a_v`, `b_val`, `b_v` (all on **log-link scale**), `Ter` $= 0$ (fixed via `Ter_x0 = -Inf`, `Ter_fix = 1`) | **7** |
| **`PAM_lnr_vkf`** | `lambda` (logit), `v0` $= 0.25$ (fixed), `omega` (log) | `a`, `b_val`, `b` (linear on log-RT mean scale; negative slopes shorten finishing times), `sigma` $> 0$ (log), `Ter` $= 0$ (fixed via `Ter_x0 = -Inf`, `Ter_fix = 1`) | **6** |

### Defining Nested Variants & Optional $T_{er}$
* **Fixing modulation slopes:** To test mechanism-specific variants (e.g., `RDM_VKF_v` with drift-rate modulation only), fix the unused slope to `0` by setting `<param>_x0 = 0` and `<param>_fix = 1`.
* **Estimating $T_{er}$ in RDM or LNR:** $T_{er}$ is fixed to `0` by default to prevent near-collinear posterior trade-offs (see [Mathematical Framework & Models](Mathematical-Framework-and-Models)). To free it explicitly, set `c.Ter_x0 = 0; c.Ter_fix = 0;`.
* **Synchronizing `c.initpt` and `c.fix`:** Single-subject fitters (`PAM_ddm_vkf_fitModel`, `PAM_rdm_vkf_fitModel`, `PAM_lnr_vkf_fitModel`) and the utilities `pam_vkf_to_est` / `pam_cbm_summary` automatically synchronize `c.initpt` and `c.fix` from all `<param>_x0` and `<param>_fix` fields. When writing custom CBM wrappers that call `PAM_ddm_vkf`, `PAM_rdm_vkf`, or `PAM_lnr_vkf` directly, make sure `c.initpt` and `c.fix` are updated explicitly to match your `<param>_x0` / `<param>_fix` flags.

---

## 3. Single-Subject MLE Workflow

Single-subject examples across all three EAM families are available in `Tutorials/PAM_VKF/` (`ddm_vkf_singlesubject.m`, `rdm_vkf_singlesubject.m`, `lnr_vkf_singlesubject.m`).

```matlab
% Example: single-subject fit of RDM_VKF_v (drift modulation only; b_a fixed to 0)
c = PAM_rdm_vkf_config();
c.b_a_x0  = 0;
c.b_a_fix = 1;

est = PAM_rdm_vkf_fitModel(u, y, c);

% Convert fit into a PAM-compatible struct to plot analytical RT density predictions
est_compat = pam_vkf_to_est(est, u, y, 'RDM');
pam_predictions_plot_binary(est_compat, 'RDM', 'math');
```

Each single-subject fit returns parameter estimates in both unconstrained and native/link spaces (`est.final`, `est.final_obs`), along with optimization diagnostics (`est.optim.nll`, `ll`, `AIC`, `BIC`, `exitflag`).

---

## 4. Group-Level Hierarchical Inference with CBM

Ready-to-use CBM wrappers are provided in `PAM_master/PAM_VKF/CBM/`:
* `PAM_ddm_vkf_cbm.m`
* `PAM_rdm_vkf_cbm.m`
* `PAM_lnr_vkf_cbm.m`

Each wrapper returns the **positive log-likelihood** (`-PAM_<family>_vkf(...)`) expected by `cbm_lap`, applies a finite numerical floor (`log(eps)`) on extreme trials, and bounds $T_{er}$ smoothly by each participant's $\min(\text{RT})$ so that Laplace Hessian approximations remain well-conditioned.

### Standard 4-Step CBM Pipeline

1. **Format participant data:** Store all participants in an `{N x 1}` cell array `data_cbm`, where each entry `data_cbm{s}` is a struct containing:
   * `.u`: $T \times 1$ binary stimulus vector (`0` or `1`).
   * `.y`: $T \times 2$ response matrix `[RT_seconds, choice]` (mark missing or invalid trials as `NaN` without removing rows).
2. **Stage 1 — Individual Laplace Approximation (`cbm_lap`):** Fit each candidate model separately using weakly informative Gaussian priors (e.g., `prior.mean = zeros(K, 1); prior.variance = 6.25;`, where `K` matches the exact number of free parameters in that wrapper).
3. **Stage 2 — Hierarchical Bayesian Inference (`cbm_hbi` & `cbm_hbi_null`):** Pass all candidate model handles and Stage-1 `.mat` files to `cbm_hbi` to jointly estimate hierarchical group parameters, model frequencies, and Exceedance Probabilities (`XP`). Follow with `cbm_hbi_null` to compute **Protected Exceedance Probabilities (`PXP`)**.
4. **Stage 3 — Post-Processing, Parameter Export, and Visual PPCs (`pam_cbm_summary` & `pam_vkf_to_est`):**

```matlab
% Configuration matching the winning CBM model (e.g., RDM_VKF_v: b_a fixed to 0)
c_win = PAM_rdm_vkf_config();
c_win.b_a_x0  = 0;
c_win.b_a_fix = 1;

% 1. Print BMS table, HBI group estimates (estimation + native/link space with 95% CrIs), and export CSVs
summary = pam_cbm_summary(hbi_file, data_cbm, 'RDM', c_win, best_m, model_names, ...
                          fullfile(res_dir, 'cbm_rdm_vkf'));

% 2. Convert HBI individual posteriors into PAM-compatible est structs for group PPCs
est_hbi = pam_vkf_to_est(hbi_file, data_cbm, 'RDM', c_win, best_m);
pam_plot_ppc_binary(est_hbi, 'RDM', [], [], [], 2, fullfile(res_dir, 'ppc_rdm_vkf_hbi.png'));

% 3. Analytical RT density predictions at the HBI hierarchical group mean ('math' mode)
pam_predictions_plot_binary(summary.group_est, 'RDM', 'math', ...
                            fullfile(res_dir, 'pred_rdm_vkf_hbi.png'));
```

### Practical Notes on `pam_cbm_summary` and Plotting
* **Exported CSV tables:** When `csv_prefix` is supplied, `pam_cbm_summary` writes `<prefix>_bms.csv` (for `cbm_hbi`), `<prefix>_group_params.csv`, and `<prefix>_indiv_params.csv` (subject-level native/link estimates alongside model responsibilities).
* **Use `'math'` mode for analytical predictions:** Because `cbm_hbi` does not produce TAPAS/HGF Laplace covariance fields (`optim.Sigma`), pass `summary.group_est` to `pam_predictions_plot_binary(..., 'math')` rather than `'peb'`.
* **Group-level vs. individual $T_{er}$:** When $T_{er}$ is freely estimated (e.g., in DDM), `pam_cbm_summary` back-transforms each participant's $T_{er}$ using that participant's exact $\min(\text{RT})$, and evaluates the group-level native $T_{er}$ using the cohort average $\min(\text{RT})$ as reference upper bound.

### Illustrative Group Tutorials in `Tutorials/PAM_VKF/`
* **`rdm_vkf_group_cbm.m`:** Demonstrates an intra-family hierarchical comparison across nested RDM variants (`RDM_VKF_Null`, `RDM_VKF_a`, `RDM_VKF_v`, `RDM_VKF_Full`) from Stage 1 (`cbm_lap`) through Stage 2 (`cbm_hbi` / `cbm_hbi_null`) to `pam_cbm_summary` and group PPCs.
* **`multifamily_vkf_group_cbm.m`:** Demonstrates comparing **different EAM families** (**DDM vs. RDM vs. LNR**) directly within a single `cbm_hbi` call—taking advantage of CBM's ability to compare models with different parameter counts concurrently.

---

## References

* Piray, P., & Daw, N. D. (2020). A simple model for learning in volatile environments. *PLOS Computational Biology*, 16(7), e1007963. https://doi.org/10.1371/journal.pcbi.1007963
* Piray, P., Dezfouli, A., Heskes, T., Frank, M. J., & Daw, N. D. (2019). Hierarchical Bayesian inference for concurrent model fitting and comparison for group studies. *PLOS Computational Biology*, 15(6), e1007043. https://doi.org/10.1371/journal.pcbi.1007043