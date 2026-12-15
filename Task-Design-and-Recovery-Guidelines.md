# Task Design and Recovery Guidelines

This page summarizes practical design recommendations derived from **Simulation Sets 1–4** of the PAM manuscript (Visalli et al.), covering single-subject identifiability, group-level hierarchical estimation, Bayesian Model Selection (BMS), three-level meta-volatility recovery, and individual-differences research.

---

## Quick Decision Table

| Research Goal | Recommended Perceptual Model | Minimum Trial Count ($T$) | Recommended Sample Size ($N$) | Key Design Requirement |
| :--- | :--- | :--- | :--- | :--- |
| **Mechanism selection** (`DDM_w` vs. `DDM_a` vs. `DDM_v`; `RDM_a` vs. `RDM_v`) | 2-level eHGF | $T \ge 320$ to $400$ | $N \ge 20$ | Balanced probabilistic reversals (e.g., $p = 0.2, 0.5, 0.8$) |
| **Group-level EAM & tonic volatility ($\omega_2$)** | 2-level eHGF | $T \ge 320$ to $400$ | $N = 20$ to $40$ | Hierarchical RFX-PEB (`pam_peb`) |
| **Group-level meta-volatility ($\omega_3$)** | 3-level eHGF | $T = 480$ to $640$ | $N \ge 25$ | Explicit **Variable Volatility** schedule (alternating stable and volatile phases) |
| **Individual differences in EAM parameters** | 2- or 3-level eHGF | $T \ge 320$ | $N \ge 30$ | Sufficient true between-subject variance |
| **Individual differences in tonic volatility ($\omega_2$)** | 2- or 3-level eHGF | $T \ge 640$ | $N \ge 30$ | Long trial sequence + substantial sample heterogeneity |
| **Individual differences in meta-volatility ($\omega_3$)** | *Not recommended at single-subject level* | — | — | Prefer group-level contrasts via RFX-PEB |

---

## 1. Single-Subject vs. Group-Level Parameter Recovery (Simulation Sets 1 & 2)

* **Decision parameters recover accurately even at the single-subject level:** Across 2,000 synthetic datasets (400 trials, 2-level eHGF), EAM intercepts, DDM non-decision time ($T_{er}$), LNR log-SD ($\sigma$), and validity slopes ($\beta_{\text{val}}$) achieved $r = 0.93$ to $0.99$. Belief-modulation slopes achieved $r = 0.83$ to $0.97$ (highest in `RDM_v` at $r = 0.97$, `RDM_a` at $r = 0.96$, and `DDM_w` at $r = 0.94$; followed by `DDM_a` at $r = 0.89$, `LNR` at $r = 0.87$, and `DDM_v` at $r = 0.83$).
* **Hierarchical PEB dramatically improves perceptual volatility ($\omega_2$) precision:** Single-subject $\omega_2$ estimates exhibit higher estimation noise (RMSE $= 0.38$ to $0.46$ in RDM; $0.64$ to $1.00$ in DDM and LNR). Pooling across subjects with random-effects PEB (`pam_peb`) reduces group-level $\omega_2$ RMSE to $0.12$ to $0.28$ ($r = 0.96$ to $0.99$) by $N = 20$, and to $0.06$ to $0.18$ ($r = 0.98$ to $>0.99$) by $N = 40$ to $60$.
* **Intra-family BMS converges rapidly:** Random-effects BMS (`spm_BMS`) distinguishes competing belief-modulation mechanisms within both DDM (`DDM_w` vs. `DDM_a` vs. `DDM_v`) and RDM (`RDM_a` vs. `RDM_v`) with high reliability even in small cohorts (mean $PXP = 0.862$ to $0.898$ at $N = 5$; $PXP = 0.979$ to $0.996$ at $N = 10$), converging to $PXP \ge 0.999$ ($100\%$ win rate) from $N \ge 20$ onward.

---

## 2. Mechanism-Specific Variants vs. Full Models

When all belief-modulation slopes are freed simultaneously (`DDM_full`, `RDM_full`), single-subject likelihoods introduce strong posterior parameter correlations. Under fixed-effects Bayesian parameter averaging (BPA), pronounced trade-offs emerge between:
* **DDM (`DDM_full`):** $\beta_w$ and $\beta_v$ ($r = -0.71$), $\alpha_a$ and $\alpha_v$ ($r = 0.66$), and $\alpha_a$ and $\beta_a$ ($r = -0.41$).
* **RDM (`RDM_full`):** $\beta_a$ and $\beta_v$ ($r = 0.92$), $\alpha_a$ and $\alpha_v$ ($r = 0.74$), and $\alpha_v$ and $\beta_{\text{val}}$ ($r = -0.73$).

Explicitly modeling between-subject variance via **random-effects PEB** removes intercept and validity-slope trade-offs (reducing $\alpha_a$ vs. $\alpha_v$ to $r = 0.04$ in DDM and $r = 0.06$ in RDM), but moderate structural dependencies persist between competing belief-modulation slopes ($\beta_w$ vs. $\beta_v$: $r = -0.48$ in `DDM_full`; $\beta_a$ vs. $\beta_v$: $r = 0.39$ in `RDM_full`).

**Recommendation:** Use **mechanism-specific nested variants** (`DDM_w`, `DDM_a`, `DDM_v`, `RDM_a`, `RDM_v`, `Null`) paired with RFX-BMS for primary hypothesis testing, and reserve full models as secondary diagnostic or hypothesis-driven checks.

---

## 3. Two-Level vs. Three-Level eHGF (Simulation Set 3)

Crossing trial length ($T \in \{320, 480, 640\}$) with volatility regime (Constant vs. Variable Volatility) across $K = 30$ populations ($N = 25$) revealed two clear rules:

1. **Constant-volatility tasks $\rightarrow$ Use a 2-level eHGF:** When contingency reversals occur at a regular, constant rate, freely estimating third-level meta-volatility ($\omega_3$) yields poorly constrained group estimates and degrades $\omega_2$ accuracy in drift-modulated DDM (`DDM_v`, $r = 0.67$ to $0.78$). Fix the 3rd level (2-level eHGF) whenever environmental volatility is not manipulated.
2. **Variable-volatility tasks $\rightarrow$ 3-level eHGF with $T = 480$ to $640$:** Introducing explicit transitions between stable phases (long constant-probability blocks) and volatile phases (frequent reversals) sharply improves both perceptual levels. At $T = 640$ under Variable Volatility, group-level PEB reaches $r = 0.93$ to $0.99$ (RMSE $= 0.15$ to $0.54$) for $\omega_2$ and $r = 0.73$ to $0.88$ (RMSE $= 0.48$ to $0.86$) for $\omega_3$, while EAM intercepts and validity slopes remain at $r \ge 0.98$ across all conditions.

---

## 4. Individual-Differences & Correlational Research (Simulation Set 4)

Within-cohort correlation ($r$) between true and estimated individual parameters depends jointly on estimation precision and true between-subject dispersion ($\sigma_Z$, tested at $15\%$, $30\%$, and $45\%$ of each parameter's half-range across $K = 20$ cohorts of $N = 30$):

* **Variance-dependence:** Restricted between-subject dispersion attenuates recovery $r$ even when absolute RMSE is low.
* **EAM vs. HGF parameters:** EAM intercepts, validity slopes, and modulation slopes achieve moderate-to-high individual recovery even at $T = 320$. Reliable individual ranking of $\omega_2$ requires extended sequences ($T = 640$) and substantial sample heterogeneity, whereas $\omega_3$ remains difficult to separate across individuals.
* **Empirical Bayes (PEB) vs. First-Level MAP:** Second-level empirical Bayes individual posteriors provide small, consistent within-cohort gains over first-level MAP for $\omega_2$ (median $\Delta r = +0.04$, IQR $[+0.01, +0.08]$, up to $+0.15$) while leaving EAM parameters virtually unchanged and keeping group means unbiased.

---

## 5. Testing Your Own Stimulus Sequence Before Data Collection

Always run a pre-collection parameter recovery check using your actual trial sequence (`u`), planned sample size (`N`), and candidate model. Two ready-to-adapt templates are included in `Tutorials/PAM_HGF/Level2_Recovery_Simulation/`:

* `rdm_group_recovery.m` — Group-level PEB recovery across LHS-sampled populations (adapted from Simulation Set 3).
* `lnr_individual_recovery.m` — Within-cohort individual recovery (MAP vs. PEB-RCM) across dispersion levels (adapted from Simulation Set 4).