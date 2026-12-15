# Mathematical Framework and Models

PAM decomposes perceptual decision-making under uncertainty into two coupled stages:
1. A **perceptual model** (e.g., 2- or 3-level enhanced HGF, or VKF) that maps the trial-by-trial sequence of sensory inputs $u(t)$ onto latent prior beliefs $\hat{\mu}_1(t)$ and prior precision $\hat{\pi}_1(t)$.
2. A **decision (response) model** (DDM, LNR, or RDM) whose evidence-accumulation parameters are modulated trial-by-trial by those inferred perceptual states to yield the joint likelihood of observed choice $c(t)$ and decision time $T(t) = \text{RT}(t) - T_{er}$.

---

## 1. Perceptual Model: Enhanced Hierarchical Gaussian Filter (eHGF)

In binary tasks, the agent infers the hidden stimulus probability $\mu_1(t) = s(\mu_2(t))$ via a hierarchy of Gaussian random walks.

**Level 2 (log-odds of stimulus probability):**

$$
\mu_2(t) = \hat{\mu}_2(t) + \frac{1}{\pi_2(t)} \delta_1(t), \qquad \pi_2(t) = \hat{\pi}_2(t) + \frac{1}{\hat{\pi}_1(t)}
$$

where $\delta_1(t) = u(t) - \hat{\mu}_1(t)$ is the sensory prediction error, the predicted input precision is

$$
\hat{\pi}_1(t) = \frac{1}{\hat{\mu}_1(t)\bigl(1 - \hat{\mu}_1(t)\bigr)} \in [4, +\infty)
$$

and the predicted second-level precision is

$$
\hat{\pi}_2(t) = \frac{1}{\frac{1}{\pi_2(t-1)} + \exp\bigl(\kappa \mu_3(t-1) + \omega_2\bigr)}
$$

**Level 3 (environmental log-volatility):**

$$
\mu_3(t) = \hat{\mu}_3(t) + \frac{1}{2\pi_3(t)} \kappa w(t)\delta_2(t)
$$

governed by the volatility prediction error $\delta_2(t)$, coupling strength $\kappa$ (fixed to `1` by default), tonic volatility $\omega_2$, and meta-volatility $\omega_3$.

**2-level vs. 3-level nesting:** Fixing $\kappa = 0$ and setting the prior variance of $\omega_3$ to `0` reduces the eHGF to a parsimonious **2-level eHGF** with a single free perceptual parameter ($\omega_2$)—ideal for constant-volatility reversal tasks. Leaving $\omega_3$ free (with $\kappa = 1$) yields the full **3-level eHGF** for variable meta-volatility designs.

---

## 2. Decision Models (EAMs)

### 2.1. Drift Diffusion Model (`DDM` — Wiener First-Passage Time)

A single noisy accumulator $X(T)$ with diffusion variance $\sigma^2 = 1$ starts at relative position $w(t) \in (0, 1)$ and diffuses with drift $v(t)$ toward upper boundary $a(t)$ ($c = 1$) or lower boundary $0$ ($c = 0$). Trial-wise parameters are modulated as follows.

**Relative starting point ($w$):**

$$
w(t) = 0.5 + \beta_w \bigl(\hat{\mu}_1(t) - 0.5\bigr), \qquad \beta_w \in (-1, 1)
$$

**Boundary separation ($a$, precision-modulated via log-linear link):**

$$
a(t) = \exp\Bigl(\alpha_a + \beta_a \bigl[s\bigl(\hat{\pi}_1(t) - 4\bigr) - 0.5\bigr]\Bigr)
$$

where $s(x) = (1 + e^{-x})^{-1}$ maps $\hat{\pi}_1(t) - 4 \in [0, +\infty)$ onto $[0.5, 1)$, so the regressor $s(\hat{\pi}_1(t) - 4) - 0.5 \in [0, 0.5)$ equals `0` at maximum uncertainty ($\hat{\mu}_1 = 0.5$). Negative $\beta_a$ implies narrowing boundaries (faster, more impulsive responses) under high belief precision.

**Drift rate ($v$):**

$$
v(t) = \mathbb{I}(u(t)=1)\Bigl[\alpha_v + \beta_v\bigl(\hat{\mu}_1(t) - 0.5\bigr)\Bigr] - \mathbb{I}(u(t)=0)\Bigl[\alpha_v + \beta_v\bigl((1 - \hat{\mu}_1(t)) - 0.5\bigr)\Bigr]
$$

**Non-decision time ($T_{er}$):** $T(t) = \text{RT}(t) - T_{er}$, with $T_{er} \in (0, \min(\text{RT}))$.

**Behavioral signatures:**
* Modulating **$w$** ($\beta_w > 0$) generates a strong **correct/error RT asymmetry**: expected stimuli yield fast correct responses and slow errors; unexpected stimuli shift $w$ toward the wrong boundary, producing **fast errors**.
* Modulating **$v$** ($\beta_v > 0$) boosts accuracy and accelerates both correct and error RTs symmetrically (identical conditional latency shapes at both boundaries).
* Modulating **$a$** ($\beta_a < 0$) speeds up responses at high belief precision at a slight cost to accuracy.

#### Extension — Surprise-Modulated DDM (`ddm_hgf_a_surprise`)

Replaces precision in $a(t)$ with centered bounded Shannon surprise:

$$
s_{\text{surp}}(t) = -\left(\frac{1}{1 - \log_2 p_{\text{obs}}(t)} - 0.5\right) \in (-0.5, +0.5)
$$

$$
a(t) = \exp\bigl(\alpha_a + \beta_a s_{\text{surp}}(t)\bigr)
$$

where $p_{\text{obs}}(t) = \hat{\mu}_1(t)$ if $u(t)=1$ and $1 - \hat{\mu}_1(t)$ if $u(t)=0$.

---

### 2.2. Lognormal Race Model (`LNR`)

Two independent accumulators ($c_1$ for $u=1$, $c_0$ for $u=0$) race with lognormal finishing times $y_i(t) \sim \text{Lognormal}(\theta_i(t), \sigma^2)$. The joint density of choice $c = m$ winning at time $T$ is:

$$
g(c = m, T) = f(T \mid \theta_m, \sigma^2) \prod_{i \neq m} \bigl[1 - F(T \mid \theta_i, \sigma^2)\bigr]
$$

The lognormal means are linearly modulated by stimulus validity and centered prior beliefs:

$$
\theta_{c_1}(t) = \alpha + \beta_{\text{val}} \mathbb{I}(u(t)=1) + \beta\bigl(\hat{\mu}_1(t) - 0.5\bigr)
$$

$$
\theta_{c_0}(t) = \alpha + \beta_{\text{val}} \mathbb{I}(u(t)=0) + \beta\bigl((1 - \hat{\mu}_1(t)) - 0.5\bigr)
$$

Lower $\theta$ means faster finishing times; therefore, typical valid-choice and congruent-expectation effects have **negative** $\beta_{\text{val}}$ and **negative** $\beta$.

---

### 2.3. Racing Diffusion Model (`RDM`)

Two (or $K$) independent diffusion accumulators race with Wald (Inverse Gaussian) first-passage time densities $f(T \mid a_i, v_i)$:

$$
g(c = m, T) = f(T \mid a_m, v_m) \prod_{i \neq m} \bigl[1 - F(T \mid a_i, v_i)\bigr]
$$

Both decision thresholds and drift rates use **exponential (log-linear) link functions** guaranteeing strict positivity.

**Decision thresholds ($a$):**

$$
a_{c_1}(t) = \exp\Bigl(\alpha_a + \beta_a\bigl(\hat{\mu}_1(t) - 0.5\bigr)\Bigr)
$$

$$
a_{c_0}(t) = \exp\Bigl(\alpha_a + \beta_a\bigl((1 - \hat{\mu}_1(t)) - 0.5\bigr)\Bigr)
$$

Negative $\beta_a$ lowers the threshold of the expected accumulator while raising the alternative—mirroring a starting-point shift ($w$) in the DDM and producing fast errors when prior expectations are violated.

**Drift rates ($v$):**

$$
v_{c_1}(t) = \exp\Bigl(\alpha_v + \beta_{\text{val}} \mathbb{I}(u(t)=1) + \beta_v\bigl(\hat{\mu}_1(t) - 0.5\bigr)\Bigr)
$$

$$
v_{c_0}(t) = \exp\Bigl(\alpha_v + \beta_{\text{val}} \mathbb{I}(u(t)=0) + \beta_v\bigl((1 - \hat{\mu}_1(t)) - 0.5\bigr)\Bigr)
$$

Positive $\beta_{\text{val}}$ and $\beta_v$ accelerate accumulation for the stimulus-congruent and expected accumulators, respectively.

**Categorical extension (`RDM_hgf_categorical`):** Generalizes directly to $K > 2$ response options by centering each accumulator's categorical belief $\hat{\mu}_{1,k}(t)$ around $1/K$.

---

## 3. Parameter Summary & Estimation-to-Native Transformations

Optimization runs in unconstrained real space $(-\infty, +\infty)$ via quasi-Newton BFGS. Parameters are mapped to native/link space via `*_transp.m`:

| Model | Parameter | Role | Transformation (Estimation $\to$ Native/Link) | Default $T_{er}$ |
| :--- | :--- | :--- | :--- | :--- |
| **eHGF** | $\omega_2, \omega_3$ | Tonic volatility / meta-volatility | Identity (unconstrained) | — |
| **DDM** | $\alpha_a$ | Boundary separation intercept (log scale) | Identity (enters $\exp(\cdot)$ link) | Free in $(0, \min(\text{RT}))$ |
| **DDM** | $\beta_a$ | Precision slope on boundary (log scale) | Identity (enters $\exp(\cdot)$ link) | — |
| **DDM** | $\alpha_v$ | Baseline drift rate magnitude | $\exp(x) \in (0, +\infty)$ | — |
| **DDM** | $\beta_w$ | Prior belief slope on starting point $w$ | $2 \cdot s(x) - 1 \in (-1, +1)$ | — |
| **DDM** | $\beta_v$ | Prior belief slope on drift rate $v$ | Identity (unconstrained) | — |
| **DDM** | $T_{er}$ | Non-decision time (seconds) | $\min(\text{RT}) \cdot s(x) \in (0, \min(\text{RT}))$ | Free |
| **LNR** | $\alpha, \beta_{\text{val}}, \beta$ | Lognormal mean intercept & slopes | Identity (unconstrained) | Fixed to `0` (`Termu = -Inf, Tersa = 0`) |
| **LNR** | $\sigma$ | Lognormal standard deviation | $\exp(x) \in (0, +\infty)$ | — |
| **RDM** | $\alpha_a, \beta_a$ | Threshold intercept & belief slope (log scale) | Identity (enters $\exp(\cdot)$ link) | Fixed to `0` (`Termu = -Inf, Tersa = 0`) |
| **RDM** | $\alpha_v, \beta_{\text{val}}, \beta_v$ | Drift intercept, validity & belief slopes (log scale) | Identity (enters $\exp(\cdot)$ link) | — |

### Why is $T_{er}$ fixed to `0` by default in RDM and LNR?

Within-subject posterior correlation analyses (Supplementary Information S1 of the PAM manuscript) show that freeing $T_{er}$ in RDM and LNR induces near-collinear single-subject posterior trade-offs ($|r| \approx 0.87$ to $0.97$ with $\alpha_a, \alpha_v$ in RDM and $\sigma, \beta_{\text{val}}$ in LNR). Fixing $T_{er} = 0$ eliminates these collinearities while preserving full recovery of belief-modulation slopes and perceptual volatility. If a specific application requires estimating $T_{er}$ in RDM or LNR, enable it explicitly by setting a finite prior mean (e.g., `c.Termu = 0`) and positive prior variance (e.g., `c.Tersa = 2`), then calling `align_priors(c)`.

### Nested Mechanism-Specific Variants

To build mechanism-specific models (e.g., `DDM_w`, `DDM_a`, `DDM_v`, `RDM_a`, `RDM_v`, or `Null` baselines), fix the unused modulation slopes to `0` by setting both their prior mean (`<param>mu = 0`, e.g., `b_amu = 0`) and prior variance (`<param>sa = 0`, e.g., `b_asa = 0`), then call `align_priors(c)`:

```matlab
% Example: DDM with starting-point modulation only (DDM_w)
c_ddm_w = ddm_hgf_config();
c_ddm_w.b_asa = 0;   % Disable boundary-precision modulation
c_ddm_w.b_vsa = 0;   % Disable drift-rate modulation
c_ddm_w = align_priors(c_ddm_w);
```
```