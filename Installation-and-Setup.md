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