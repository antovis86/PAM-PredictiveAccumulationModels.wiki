# Installation and Setup

PAM is a pure-MATLAB toolbox organized into two self-contained modeling branches (`PAM_HGF` and `PAM_VKF`) under `PAM_master/`, paired with graduated tutorials under `Tutorials/`.

---

## 1. Required Toolboxes

### MATLAB Toolboxes
* **Statistics and Machine Learning Toolbox** *(required for probability distributions, quantiles, and summary tests)*
* **Optimization Toolbox** *(required for `PAM_VKF` single-subject fitting via `fminunc` / `fmincon`)*
* **Parallel Computing Toolbox** *(optional, strongly recommended for multi-subject fitting, recovery simulations, and `parfor` loops)*

### External Open-Source Toolboxes

| Branch | Toolbox | Purpose | Repository / Link |
| :--- | :--- | :--- | :--- |
| **`PAM_HGF`** | **HGF Toolbox (standalone)** | Perceptual models (`ehgf_binary`, `hgf_categorical`), `fitModel`, `simModel`, `align_priors` | [ComputationalPsychiatry/hgf-toolbox](https://github.com/ComputationalPsychiatry/hgf-toolbox) |
| **`PAM_HGF`** *(group)* | **SPM12 / SPM25** | Random-effects BMS (`spm_BMS`, `spm_compare_families`) and PEB (`spm_dcm_peb`) | [fil.ion.ucl.ac.uk/spm](https://www.fil.ion.ucl.ac.uk/spm/) |
| **`PAM_VKF`** | **VKF Toolbox** | Binary Volatile Kalman Filter (`vkf_bin.m`) | [payampiray/VKF](https://github.com/payampiray/VKF) |
| **`PAM_VKF`** *(group)* | **CBM Toolbox** | Hierarchical Bayesian inference (`cbm_lap`, `cbm_hbi`) | [payampiray/cbm](https://github.com/payampiray/cbm) |

> **Important note on HGF Toolbox vs. TAPAS:**
> The GitHub `Tutorials/PAM_HGF/` scripts use the standalone **HGF Toolbox** (`ComputationalPsychiatry/hgf-toolbox`), where core functions are called without prefix (`fitModel`, `simModel`, `ehgf_binary_config`, `align_priors`). If you are running the legacy manuscript reproducibility scripts from the Zenodo archive (`doi: 10.5281/zenodo.24822663`), those rely on **TAPAS HGF Toolbox v7.1** (`tapas_fitModel`, `tapas_ehgf_binary_config`, etc.). Make sure not to mix both HGF versions on your MATLAB path simultaneously.

---

## 2. Setting Up the MATLAB Path

1. Clone or download `PAM-PredictiveAccumulationModels` to a local folder (e.g., `~/Documents/PAM-PredictiveAccumulationModels`).
2. Add `PAM_master` and your required external toolboxes to the MATLAB path:

```matlab
% Add PAM core functions
addpath(genpath('/path/to/PAM-PredictiveAccumulationModels/PAM_master'));

% For PAM_HGF workflows
addpath(genpath('/path/to/hgf-toolbox'));
addpath('/path/to/spm12');   % Add SPM root folder only (avoid genpath on SPM!)

% For PAM_VKF workflows
addpath(genpath('/path/to/VKF'));
addpath(genpath('/path/to/cbm'));
```

**SPM Tip:** Always use `addpath('/path/to/spm12')` (without `genpath`) and let SPM manage its own subdirectories, or run `spm('defaults', 'eeg')` / `spm('defaults', 'fmri')` once per session.

### Running the Tutorials
All scripts inside `Tutorials/` resolve paths dynamically using `matlab.desktop.editor.getActiveFilename`. Always **open the tutorial script in the MATLAB Editor** (e.g., `edit Tutorials/PAM_HGF/Level1_SingleSubject_HGF/ddm_2hgf_singlesubject.m`) and click **Run (F5)** or **Run Section** rather than invoking `run(...)` directly from the Command Window.

---

## 3. Input & Response Data Format

All binary PAM models (DDM, LNR, RDM in both `PAM_HGF` and `PAM_VKF`) follow a unified trial-by-trial convention:

| Variable | Dimensions | Coding & Units |
| :--- | :--- | :--- |
| **`u`** | $T \times 1$ numeric vector | Binary sensory stimulus identity on each trial: `0` or `1` (e.g., leftward vs. rightward RDK motion). |
| **`y`** | $T \times 2$ numeric matrix | Column 1: **Reaction Time (RT) in seconds** (strictly positive, e.g., `0.485`, **not** milliseconds!).<br>Column 2: **Observed choice** coded as `0` or `1`, matching the stimulus coding in `u`. |
| **Irregular trials (`r.irr`)** | `NaN` rows in `y` | Missed responses, anticipations (e.g., $\text{RT} < 0.15\text{ s}$), or outliers should be set to `[NaN, NaN]` in `y` **without removing the corresponding stimulus from `u`**. This preserves the exact perceptual belief trajectory while excluding irregular trials from the decision log-likelihood. |

### Categorical Models ($K > 2$ Alternatives)
For `RDM_hgf_categorical` (paired with `hgf_categorical`):
* `u` is a $T \times 1$ integer vector taking values in $\{1, 2, \dots, K\}$.
* `y` is a $T \times 2$ matrix with `[RT_sec, choice_int]`, where `choice_int` $\in \{1, 2, \dots, K\}$.

### Quick Sanity Checks Before Fitting
* Verify RTs are in **seconds** (not milliseconds): DDM diffusion variance is fixed to $\sigma^2 = 1$, and default priors assume RT $\sim 0.2\text{–}3.0\text{ s}$.
* Verify choice coding matches stimulus coding (`mean(u == y(:,2), 'omitnan')` should equal empirical accuracy, typically $> 0.50$).
* Never delete missed trials from `u`—keep the full sequence intact and mark missing responses as `NaN` in `y`.