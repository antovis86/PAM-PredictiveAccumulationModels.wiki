# FAQ and Troubleshooting

Quick fixes and practical answers for the most common setup, plotting, optimization, and modeling questions in PAM.

---

## Setup, Plotting & Optimization

### 1. `Undefined function 'fitModel'` or shadowed HGF functions
* **Cause:** Either the standalone **HGF Toolbox** (`ComputationalPsychiatry/hgf-toolbox`) is not on your MATLAB path, or both standalone `hgf-toolbox` and legacy **TAPAS** (`tapas_fitModel`) are on the path simultaneously.
* **Fix:** Keep **only one** HGF distribution on your MATLAB path at a time:
  * Use standalone `hgf-toolbox` (`fitModel`, `simModel`, `ehgf_binary_config`, `align_priors`) for all scripts in this GitHub repository (`Tutorials/PAM_HGF/`).
  * Use TAPAS HGF v7.1 (`tapas_*`) only when reproducing the archived legacy scripts from the Zenodo package.

### 2. Error curves are missing in PPC quantile panels (`Q10`, `Q50`, `Q90`) and appear only in Mean RT
* **Cause:** By default, `pam_plot_ppc_binary` requires at least `min_trials = 5` responses per subject inside each belief bin to compute RT quantiles (because 10th and 90th percentiles collapse to min/max on very few trials), and at least 2 valid subjects per bin to plot a group bin point. On high-accuracy datasets, error counts in *Neutral* and *High* belief bins frequently fall below 5.
* **Fix:** Pass a lower `min_trials` threshold (e.g., `2` or `3`) as the **6th argument**:
  ```matlab
  pam_plot_ppc_binary(est_win, model_family, [], [], [], 2, out_filename);
  ```

### 3. `pam_predictions_plot_binary(..., 'peb')` fails on `PAM-VKF` or `CBM` fits
* **Cause:** The `'peb'` pooling mode requires TAPAS/HGF Laplace fields (`optim.LME` and `optim.Sigma`), which are not produced by `PAM_*_vkf_fitModel` or `cbm_hbi`.
* **Fix:** Use `'math'` mode with the group structure returned by `pam_cbm_summary` (or a single-subject struct from `pam_vkf_to_est_binary`):
  ```matlab
  pam_predictions_plot_binary(summary.group_est, 'RDM', 'math', out_filename);
  ```

### 4. `cbm_lap` reports `Positive hessian found, but not a good gradient` or `The value of 'range' is invalid`
* **High curvature in continuous EAM likelihoods:** Continuous RT-choice likelihoods (especially log-linked RDM/DDM parameters) have substantially steeper curvature than discrete-choice models, so finite-difference gradients at convergence can remain slightly above CBM's strict default `tolgrad` ($0.001$). Widening `tolgrad` slightly and keeping random initialization ranges moderate resolves this cleanly.
* **Column-vector requirement for `range`:** `cbm_optim_config` requires `range` to be a **2-row column vector** (`[-2; 2]`), not a row vector (`[-2, 2]`).
* **Pass matching optimizer options to `cbm_hbi` as well:** Supply the same tolerance and range structure as the 6th argument to `cbm_hbi` so hierarchical updates use consistent convergence criteria:
  ```matlab
  config_lap = struct('tolgrad', 1e-2, 'range', [-2; 2]);
  cbm_lap(data_cbm, model_fn, prior, lap_file, config_lap);

  config_hbi_opt = struct('tolgrad', 1e-2, 'range', [-2; 2]);
  cbm_hbi(data_cbm, models_cbm, lap_files, hbi_file, [], config_hbi_opt);
  ```
* **Check free-parameter count:** Verify that `prior.mean` has exact length `sum(~c.fix)` matching your wrapper (`8` for default DDM, `7` for default RDM, `6` for default LNR).

---

## Data Formatting & Modeling Choices

### 5. How should I handle missing trials, anticipations, or RT outliers?
Do **not** delete rows from `u` and `y`—removing trials breaks the temporal continuity of perceptual belief updating. Keep the stimulus sequence `u` intact and mark invalid response rows as `NaN` in `y`:
```matlab
% RTs must be strictly positive and expressed in seconds (not milliseconds)
bad_trials = isnan(y(:, 1)) | isnan(y(:, 2)) | y(:, 1) < 0.15;
y(bad_trials, :) = NaN;
```
Both `PAM_HGF` (via `r.irr`) and `PAM_VKF` exclude `NaN` rows from the EAM likelihood while continuing to update latent beliefs trial-by-trial.

### 6. Why is $T_{er}$ fixed to `0` by default in RDM and LNR, and how do I free it?
Within-subject posterior correlation analyses (Supplementary Information S1 of the PAM manuscript) show that freeing $T_{er}$ in RDM and LNR induces near-collinear single-subject posterior trade-offs ($\vert{}r\vert{} \approx 0.87$ to $0.97$) with threshold and drift parameters (RDM) or with $\sigma$ and $\beta_{\text{val}}$ (LNR). If your application explicitly requires estimating $T_{er}$:
* **In `PAM_HGF`:**
  ```matlab
  c.Termu = 0;
  c.Tersa = 2;
  c = align_priors(c);
  ```
* **In `PAM_VKF`:**
  ```matlab
  c.Ter_x0  = 0;
  c.Ter_fix = 0;
  ```

### 7. How many trials and participants do I need, and should I use a 2-level or 3-level eHGF?
Required trial counts, sample sizes, and perceptual model complexity depend directly on your specific paradigm—including the input schedule (`u`), task difficulty and error rate, RT distributions, between-subject variability, and inferential goal (group-level estimation, model comparison, or individual differences). As a general design principle, only include third-level meta-volatility ($\omega_3$) when your input schedule explicitly transitions between stable and volatile phases, and run *a priori* parameter- and model-recovery simulations tailored to your exact planned `u` before collecting data. See [Task Design & Recovery Guidelines](Task-Design-and-Recovery-Guidelines) for the pre-collection checklist and instructions on adapting the simulation templates in `Tutorials/PAM_HGF/Level2_Recovery_Simulation/`.