# Task Design and Recovery Guidelines

There are **no universal sample-size or trial-count rules** for Predictive Accumulation Models (PAM). Parameter identifiability, model separability, and statistical power depend strongly on your specific paradigm: the exact input schedule (`u`), task difficulty and error rates, response-time distributions, expected effect sizes, true between-subject variance, the chosen perceptual–decision model pairing, and whether your goal is group-level inference, model comparison, or individual-differences research.

Instead of relying on fixed rules of thumb, the recommended workflow is to run **task-specific *a priori* simulations** before collecting data—using your exact planned input sequence and realistic behavioral assumptions—to verify that your design can recover the parameters and distinguish the mechanisms you care about.

---

## 1. What to Check Before Designing Your Experiment

Before writing a simulation script or recruiting participants, align four core design choices with your scientific question.

### A. Match the Input Schedule (`u`) to the Perceptual Model
* **Do you actually need third-level meta-volatility ($\omega_3$)?** Estimating meta-volatility requires an input schedule with explicit transitions between **stable** and **volatile** environmental regimes. If outcome contingencies switch at a regular, predictable pace, a more parsimonious **2-level HGF** (fixing the third level) is generally preferable to an overparameterized 3-level model.
* **Test your input sequence (`u`) in isolation first:** Before pairing it with an EAM, fit a Bayes-optimal perceptual observer to `u` alone (via `tapas_fitModel([], u, ...)`). Inspect the resulting belief ($\hat{\mu}_1$) and volatility ($\mu_3$) trajectories: if your schedule does not produce clear, well-separated belief updates and uncertainty fluctuations on its own, adding more participants will not make perceptual parameters recoverable.
* **Decide whether individual perceptual volatility is part of your hypothesis:** If your research question targets strictly decision-level mechanisms and your task structure cannot reliably support participant-specific volatility estimation, consider including a fixed-volatility / reference-observer perceptual baseline in your model space—bearing in mind that freely estimating perceptual parameters (ideally aggregated hierarchically via PEB) remains preferable whenever the design supports it.

### B. Ensure Your Behavioral Data Are Diagnostic for Decision Mechanisms
* **Error trials are essential for separating EAM mechanisms:** Distinguishing belief modulations of bias or threshold (e.g., DDM starting point $w$, RDM threshold $a$) from modulations of accumulation speed (drift rate $v$) depends critically on **error-RT asymmetries** and the shape of defective cumulative distribution functions (e.g., fast vs. slow errors). If a task is too easy and participants perform near ceiling, competing decision mechanisms can produce nearly indistinguishable behavioral signatures.
* **Watch out for data loss and RT extremes:** High rates of missed responses, timeouts, or anticipatory responses (marked as `NaN`) simultaneously degrade perceptual belief tracking and EAM likelihood estimation. Check that your trial timing, deadline, and task difficulty yield clean RT distributions and a healthy balance of correct and error trials across belief states.
* **Favor mechanism-specific model variants over unconstrained full models:** Allowing prior beliefs to modulate multiple competing EAM parameters simultaneously (e.g., $\beta_w$ and $\beta_v$ together in `DDM_full`, or $\beta_a$ and $\beta_v$ together in `RDM_full`) introduces substantial posterior trade-offs. Plan a hypothesis-driven model space of parsimonious, mechanism-specific variants to compare via random-effects Bayesian Model Selection (BMS).

### C. Align the Design With Your Target Level of Inference
* **Group-level estimation and model comparison (PEB / BMS):** Hierarchical aggregation pools evidence across participants, which reduces sensitivity to single-subject estimation noise.
* **Individual-differences / correlational studies:** Within-study correlation recovery (e.g., relating PAM parameters to clinical scores, traits, or neural measures) depends jointly on individual estimation precision **and** on the true between-subject variability in your sample (analogous to the reliability paradox / range restriction). Typically, decision-level parameters (intercepts, non-decision time, validity slopes, belief-modulation slopes) are easier to rank reliably across individuals than higher-level perceptual volatility parameters ($\omega_2$, and especially $\omega_3$). Always simulate individual-level recovery under conservative (low-to-moderate) dispersion assumptions before committing to an individual-differences design.

---

## 2. Pre-Collection Simulation Workflow: Finding Out What Your Task Needs

Use the following workflow before launching data collection to determine whether your planned trial schedule, task difficulty, sample size, and candidate model space are adequate.

### Step 1: Build Candidate Input Schedules (`u`)
Create one or more candidate versions of your trial-wise input sequence `u` (varying sequence length, contingency strength, block duration, or stable-vs.-volatile transitions as needed for your experimental constraints).

### Step 2: Obtain Sequence-Specific Perceptual Priors
Fit the Bayes-optimal perceptual model to each candidate `u` alone. Use the resulting optimal perceptual parameters as reference centers when specifying priors and plausible generating ranges for your perceptual model.

### Step 3: Simulate Synthetic Behavior and Run a Plausibility Check
Use `tapas_simModel` to generate synthetic response sets (`[RT, choice]`) under plausible generating parameter ranges for your candidate PAM configuration(s).

Before running any model fits, **inspect the synthetic data**:
* Do simulated accuracy and error rates match what you expect in your task?
* Are there enough error trials across different belief/expectation levels to reveal error-RT asymmetries?
* Do the simulated RT quantiles and defective CDFs look like realistic human behavior for your paradigm?

If the simulated behavior looks unrealistic (e.g., near-100% accuracy or implausible RT tails), refine the task difficulty or generating parameters first.

### Step 4: Test Parameter Recovery (First-Level and Group-Level)
Fit the generating model back to your synthetic datasets using `tapas_fitModel` (and `pam_peb` when simulating cohorts). Evaluate recovery across your candidate design grid (e.g., different trial lengths, sample sizes, or levels of between-subject dispersion):
* **Rank-order & absolute accuracy:** Compute both Pearson correlation ($r$) and Root Mean Square Error (RMSE) / bias between true and estimated parameters. Do not rely on $r$ alone—low $r$ can reflect narrow simulated variance even when RMSE is small, while high $r$ can still hide systematic bias or shrinkage.
* **Posterior parameter trade-offs:** Inspect both first-level and PEB posterior correlation matrices to check whether any pair of parameters trades off excessively under your specific `u`.
* **First-level vs. hierarchical estimates:** For individual-differences designs, compare first-level MAP estimates against second-level PEB empirical Bayes individual estimates across multiple plausible levels of between-subject variability.

### Step 5: Test Model Recovery (Confusion Matrix)
If your study aims to arbitrate between competing cognitive hypotheses (e.g., `DDM_w` vs. `DDM_a` vs. `DDM_v`, `RDM_a` vs. `RDM_v`, or 2-level vs. 3-level HGF):
1. Simulate cohorts under **each** candidate model in your model space.
2. Fit **all** competing models to every simulated dataset.
3. Run random-effects BMS (`spm_BMS`) across repeated simulated cohorts.
4. Inspect the **model-recovery confusion matrix** (win rates, expected posterior probabilities, and Protected Exceedance Probabilities, $PXP$).

If two competing models frequently confuse one another in simulation, adjust the design—for example, by tuning stimulus difficulty to elicit more diagnostic errors, strengthening volatility transitions, extending the trial sequence, or simplifying the model space—and re-run the check until recovery is acceptable for your research goals.

---

## 3. Ready-to-Adapt Simulation Templates in This Repository

You do not need to write a pre-collection simulation pipeline from scratch. The repository includes two modular templates inside `Level2_Recovery_Simulation/`:

| Template Script | Purpose | What It Helps You Check |
| :--- | :--- | :--- |
| `rdm_group_recovery.m` | Cohort-level simulation, first-level fitting, and second-level PEB aggregation | Whether your planned trial sequence and sample size recover population-level group means (and can be extended to multi-model BMS recovery). |
| `lnr_individual_recovery.m` | Within-study simulation and individual-level recovery | Whether your planned trial sequence and expected between-subject dispersion support individual-differences correlations. |

### How to Adapt a Template to Your Own Experiment
1. **Plug in your own `u`:** Replace the template's input sequence with your exact planned stimulus/contingency schedule (or loop over candidate schedules/lengths).
2. **Swap in your models and priors:** Set `prc_config` and `obs_config` to your candidate perceptual and decision models, centering perceptual priors on the sequence-specific Bayes-optimal fit for your `u`.
3. **Set realistic generating distributions:** Choose parameter means and between-subject spreads that produce realistic accuracy, error rates, and RT distributions for your paradigm. If you have **pilot data**, use its empirical error rates and RT quantiles to calibrate your generating ranges before finalizing the full study design.
4. **Sweep your design factors:** Loop over the design variables you can control (e.g., trial count, sample size, difficulty/error rate, volatility schedule) and check where parameter recovery ($r$, RMSE), posterior correlations, and BMS confusion-matrix separability reach the standard required by your study.

---

## 4. Recommended Pre-Registration & Pilot Check

If possible, run a small behavioral pilot before full data collection:
1. Check empirical accuracy, error-trial availability, missing/anticipatory RT rates, and RT quantiles.
2. Feed those observed behavioral characteristics back into your recovery simulation script.
3. Verify that parameter recovery, posterior correlations, and model separability still hold under the *actual* behavioral regime produced by real participants—not just idealized simulated behavior.