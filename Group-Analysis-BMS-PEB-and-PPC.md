# Group Analysis: BMS, PEB, and PPC

For `PAM_HGF` group studies, PAM builds on established hierarchical Bayesian inference tools implemented in **SPM**—specifically **Random-Effects Bayesian Model Selection (RFX-BMS)** (`spm_BMS`, `spm_compare_families`; Stephan et al., 2009; Penny et al., 2010; Rigoux et al., 2014) and **Parametric Empirical Bayes (PEB)** (`spm_dcm_peb`; Friston et al., 2016)—and provides dedicated wrapper and diagnostic utilities (`pam_peb`, `pam_groupstats_binary`, `pam_plot_ppc_binary`, `pam_predictions_plot_binary`) tailored to PAM model structures. Complete working scripts illustrating these steps are provided in `Tutorials/PAM_HGF/Level3_GroupAnalysis_PEB_PPC/`.

---

## 1. Random-Effects Bayesian Model Selection (RFX-BMS)

Each single-subject `fitModel` output returns a Laplace-approximated Log-Model Evidence (`est.optim.LME`), which balances goodness-of-fit against model complexity. Assemble the $N \times M$ matrix `LME` across $N$ subjects and your $M$ candidate models, and compare whichever model space best reflects your research hypotheses.

### Direct Model-Level Comparison (`spm_BMS`)

When comparing a balanced set of competing hypotheses directly (for example, testing which decision mechanism is modulated within a single EAM family, such as `DDM_w` vs. `DDM_a` vs. `DDM_v`, or comparing a small set of perceptual models), pass the `LME` matrix directly to SPM's `spm_BMS`:

```matlab
% LME is an N_subjects x M_models matrix of single-subject log-model evidences
[alpha, exp_r, xp, pxp, bor] = spm_BMS(LME);
[~, best_idx] = max(pxp);
```

Key outputs include the expected posterior model frequency (`exp_r`), the Exceedance Probability (`xp`), the Bayesian Omnibus Risk (`bor`), and the **Protected Exceedance Probability (`pxp`)**, which corrects `xp` for the probability that observed differences in model evidence arose by chance (Rigoux et al., 2014).

### Family-Level & Hierarchical Comparisons (`spm_compare_families`)

If your candidate space groups models along one or more theoretical dimensions—especially when families contain **unequal numbers of nested variants**—a flat `spm_BMS` gives larger families greater cumulative prior weight. In such cases, SPM's `spm_compare_families` (Penny et al., 2010) allows you to partition models into mutually exclusive families under a uniform family prior before optionally drilling down within the winning family.

> **Illustrative example (PAM validation manuscript):** In the empirical tutorial of the PAM manuscript, the goal was to compare three decision architectures (DDM, RDM, LNR) crossed with three perceptual classes (Null, Ideal, Est) across nested belief-modulation variants (19 models in total: 9 DDM, 7 RDM, 3 LNR). Because the 9 decision-by-perceptual cells had unequal sizes (1 to 4 models per cell), the tutorial illustrated a two-step RFX-BMS workflow:
> 1. **Joint family-level BMS (`spm_compare_families`):** Partition the 19 models into the 9 decision-by-perceptual cells under a uniform family prior ($1/9$ per cell, yielding symmetric $1/3$ marginal priors across decision families and across perceptual classes) to evaluate cell-level and marginal `exp_r` and `XP`.
> 2. **Conditional follow-up (`spm_BMS`):** Within the winning joint cell (when it contains multiple modulation variants), run `spm_BMS` to select a single winning configuration by `PXP` for subsequent parameter inference and posterior predictive checks.
>
> Your own study does not need to adopt this specific $3 \times 3$ structure—define your model space and family partitions strictly around your experimental hypotheses.

---

## 2. Hierarchical Group Inference via RFX-PEB (`pam_peb` & `pam_groupstats_binary`)

Once a model of interest is selected (whether the BMS winner or a hypothesis-driven model), you can aggregate subject-level parameters with **Random-Effects Parametric Empirical Bayes (`spm_dcm_peb`)** via PAM's `pam_peb` wrapper. Unlike naive frequentist averaging of MAP point estimates, PEB weights each participant by their full Laplace posterior covariance (`est.optim.Sigma`) in unconstrained estimation space while modeling between-subject variance explicitly.

### Built-In Safeguards in `pam_peb`

* **Free-parameter filtering:** Fixed parameters (such as $T_{er} = -\infty$ in RDM/LNR or $\omega_3 = -\infty$ in 2-level eHGF) are excluded automatically from finiteness checks and second-level pooling; only parameters with positive prior variance (`priorsas > 0`) enter PEB.
* **Automatic one-step prior recentering:** If the empirical group mean departs substantially from the first-level prior mean relative to the prior variance, `pam_peb` automatically re-centers the first-level prior around the initial PEB group mean, updates subject posteriors, and re-runs PEB to guard against prior-induced shrinkage.
* **Handling of DDM $T_{er}$:** In DDM models, non-decision time $T_{er}$ is estimated at the first level to absorb individual motor/encoding latencies, and excluded from second-level PEB aggregation because its sigmoid transform is scaled by each participant's individual $\min(\text{RT})$.

### Running `pam_groupstats_binary`

`pam_groupstats_binary` wraps `pam_peb`, back-transforms group means and $95\%$ Credible Intervals (CrIs) into interpretable parameter scales, computes posterior probabilities ($P_p$), group posterior parameter correlations, and quantitative PPCs, and exports summary CSV tables:

```matlab
% Inputs: est_win ({N x 1} cell array of fitted models), model_family ('DDM', 'RDM', or 'LNR')
n_bins     = 5;       % Belief-congruence bins for group PPC
n_sim      = 500;     % Synthetic draws per trial (e.g., use 2000 for publication-grade precision)
csv_prefix = fullfile(res_dir, 'winning_model_summary');

group_stats = pam_groupstats_binary(est_win, model_family, n_bins, n_sim, csv_prefix);
```

Exported files:
* `<csv_prefix>_params.csv` — PEB group means, $95\%$ CrIs, $P_p$, MAP descriptives, and frequentist checks.
* `<csv_prefix>_correlations.csv` — Group-level PEB posterior parameter correlation matrix (for collinearity diagnostics).
* `<csv_prefix>_ppc.csv` — Group belief-bin and individual trial-by-trial PPC metrics.

---

## 3. Posterior Predictive Checks & Analytical Predictions

Relative model evidence (BMS) identifies the best-performing model *within* your candidate set, but does not by itself verify absolute descriptive adequacy. Always validate selected models with quantitative and visual Posterior Predictive Checks (PPCs).

### Quantitative PPC Metrics (Computed by `pam_groupstats_binary`)

Synthetic choice-RT datasets are simulated trial-by-trial using each participant's fitted parameters and latent belief trajectory:

* **Group belief-bin level:**
  * **Concordance Correlation Coefficient (CCC)** between observed and predicted Correct and Error RTs across belief bins.
  * **Mean Absolute Error (MAE)** for Choice Accuracy across belief bins.
* **Trial-by-trial individual level:**
  * Spearman's $\rho$ and $R^2$ comparing observed RTs against both choice-conditioned and unconditioned model-expected RTs.
  * **Simulated EAM Noise Ceiling:** Because evidence-accumulation RTs have irreducible stochastic variance even when the generating model is exact, `pam_groupstats_binary` benchmarks observed trial-wise $R^2$ and $\rho$ against the theoretical ceiling obtained by evaluating expected RTs against synthetic data generated from the fitted model itself.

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