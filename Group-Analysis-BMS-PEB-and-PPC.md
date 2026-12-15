# Group Analysis: BMS, PEB, and PPC

For `PAM_HGF` group studies, PAM provides an end-to-end hierarchical workflow combining **Random-Effects Bayesian Model Selection (RFX-BMS)**, **Parametric Empirical Bayes (`pam_peb` / `pam_groupstats_binary`)**, and **multi-level Posterior Predictive Checks (`pam_plot_ppc_binary`, `pam_predictions_plot_binary`)**. Complete working scripts are provided in `Tutorials/PAM_HGF/Level3_GroupAnalysis_PEB_PPC/`.

---

## 1. Random-Effects Bayesian Model Selection (BMS)

Each single-subject `fitModel` output returns a Laplace-approximated Log-Model Evidence (`est.optim.LME`), which balances goodness-of-fit against model complexity. Assemble the $N \times M$ matrix `LME` across $N$ subjects and $M$ candidate models.

### Unbalanced Multi-Dimensional Model Spaces (Two-Step Factorial RFX-BMS)

When comparing models spanning multiple decision architectures (DDM, RDM, LNR) crossed with perceptual classes (Null, Ideal, Est), different cells contain unequal numbers of nested modulation variants (e.g., 19 models total: 9 DDM, 7 RDM, 3 LNR). Running a flat `spm_BMS` gives families with more variants a larger cumulative prior weight.

To control for family size, PAM uses a **two-step RFX-BMS** procedure:

1. **Joint $3 \times 3$ Family-Level BMS (`spm_compare_families`):** Partition all models into the 9 mutually exclusive decision-by-perceptual cells under a **uniform family prior** (prior weight $1/9$ per cell, yielding symmetric $1/3$ marginal priors for each EAM family and each perceptual class). From the posterior cell-frequency draws, compute cell-level and marginal expected posterior probabilities (`exp_r`) and exceedance probabilities (`XP`).
2. **Conditional Model-Level BMS (`spm_BMS`):** Within the winning joint cell (whenever it contains more than one modulation configuration), run `spm_BMS` to select the winning mechanism via **Protected Exceedance Probability (`PXP`)** — which corrects `XP` for the Bayesian Omnibus Risk (BOR) that differences are due to chance.

```matlab
% Example: flat RFX-BMS within a winning family (LME is N_subjects x M_models)
[alpha, exp_r, xp, pxp, bor] = spm_BMS(LME_cell);
[~, best_idx] = max(pxp);
```

---

## 2. Hierarchical Group Inference via RFX-PEB (`pam_peb` & `pam_groupstats_binary`)

Once the winning model is identified, pool subject-level estimates with **Random-Effects Parametric Empirical Bayes (`pam_peb`)**, which wraps `spm_dcm_peb` from SPM12/SPM25. Unlike naive frequentist averaging of MAP point estimates, PEB weights each participant by their full Laplace posterior covariance (`est.optim.Sigma`) in unconstrained estimation space.

### Built-In Safeguards in `pam_peb`

* **Free-parameter filtering:** Fixed parameters (such as $T_{er} = -\infty$ in RDM/LNR or $\omega_3 = -\infty$ in 2-level eHGF) are excluded automatically from finiteness checks and second-level pooling; only parameters with positive prior variance (`priorsas > 0`) enter PEB.
* **Automatic one-step prior recentering:** If the empirical group mean departs substantially from the first-level prior mean relative to the prior variance, `pam_peb` automatically re-centers the first-level prior around the initial PEB group mean, updates subject posteriors, and re-runs PEB to prevent prior-induced shrinkage.
* **Handling of DDM $T_{er}$:** In DDM models, non-decision time $T_{er}$ is estimated at the first level to absorb individual motor/encoding latencies, and excluded from second-level PEB aggregation because its sigmoid transform is scaled by each participant's individual $\min(\text{RT})$.

### Running `pam_groupstats_binary`

`pam_groupstats_binary` executes `pam_peb`, back-transforms group means and $95\%$ Credible Intervals (CrIs) into interpretable parameter scales, computes posterior probabilities ($P_p$), group posterior parameter correlations, and quantitative PPCs, and exports publication-ready CSV tables:

```matlab
% Inputs: est_win ({N x 1} cell array of fitted winning models), model_family ('DDM', 'RDM', or 'LNR')
n_bins     = 5;       % Belief-congruence bins for group PPC
n_sim      = 500;     % Synthetic draws per trial (use 2000 for manuscript-grade precision)
csv_prefix = fullfile(res_dir, 'winning_model_summary');

group_stats = pam_groupstats_binary(est_win, model_family, n_bins, n_sim, csv_prefix);
```

Exported files:
* `<csv_prefix>_params.csv` — PEB group means, $95\%$ CrIs, $P_p$, MAP descriptives, and frequentist checks.
* `<csv_prefix>_correlations.csv` — Group-level PEB posterior parameter correlation matrix (for collinearity diagnostics).
* `<csv_prefix>_ppc.csv` — Group belief-bin and individual trial-by-trial PPC metrics.

---

## 3. Posterior Predictive Checks & Analytical Predictions

Good relative model evidence (BMS) does not guarantee absolute descriptive adequacy. Always validate the winning model with quantitative and visual PPCs.

### Quantitative PPC Metrics (Computed by `pam_groupstats_binary`)

Synthetic choice-RT datasets are simulated trial-by-trial using each participant's fitted parameters and latent belief trajectory:

* **Group belief-bin level:**
  * **Concordance Correlation Coefficient (CCC)** between observed and predicted Correct and Error RTs across belief bins.
  * **Mean Absolute Error (MAE)** for Choice Accuracy across belief bins.
* **Trial-by-trial individual level:**
  * Spearman's $\rho$ and $R^2$ comparing observed RTs against both choice-conditioned and unconditioned model-expected RTs.
  * **Simulated EAM Noise Ceiling:** Because evidence-accumulation RTs have irreducible stochastic variance even when the generating model is exact, PAM benchmarks observed trial-wise $R^2$ and $\rho$ against the theoretical ceiling obtained by evaluating expected RTs against synthetic data generated from the fitted model itself.

### Visual Diagnostics (`pam_plot_ppc_binary` & `pam_predictions_plot_binary`)

```matlab
% 1. Visual PPC: belief-binned quantiles (Q10, Q50, Q90), accuracy, and global defective histograms/CDFs
%    Saves two 600-DPI figures: <base>.png and <base>_dist.png
pam_plot_ppc_binary(est_win, model_family, [], [], [], [], fullfile(res_dir, 'ppc_winning.png'));

% 2. Analytical RT density predictions at Low / Neutral / High prior belief using PEB group parameters
pam_predictions_plot_binary(est_win, model_family, 'peb', fullfile(res_dir, 'pred_winning.png'));
```

* **Belief-binned quantile & accuracy plot (`<name>.png`):** Overlays empirical vs. simulated Mean RT, RT quantiles ($Q_{10}$, $Q_{50}$, $Q_{90}$), and choice accuracy across belief-congruence bins.
* **Global defective distributions (`<name>_dist.png`):** Compares empirical and predicted defective RT histograms (correct upward, errors downward) and defective CDFs scaled by overall response proportions (so correct and error curves sum to $1$).