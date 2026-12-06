
# MESD: MOSFET Electrical Modeling and Machine Learning

Reproduction and extension of the research presented in **"Descriptor: MOSFET Electrical Simulation Dataset (MESD)"** (Zhang et al., IEEE Data Descriptions, 2024).

This project investigates feature importance and machine-learning-based prediction of MOSFET drain current using the publicly available MESD simulation dataset. The main objective is to evaluate how accurately regression models predict drain current at transistor widths excluded from training.

## 1. Project Objectives

**Paper Reproduction**
- Reproduce the feature-importance analysis presented in Figure 7 of the original MESD paper.
- Evaluate the contributions of transistor geometry, voltage biases, temperature, and process corner.
- Compare feature importance across three 55 nm NMOS devices.

**Research Extension**
- Compare linear, polynomial, tree-based, and neural-network regression models.
- Evaluate prediction accuracy at previously unseen transistor widths.
- Investigate feature transformations, width normalization, and feature ablation.
- Validate predictions using electrical I–V characteristics.

## 2. Reference

Y. Zhang et al., "Descriptor: MOSFET Electrical Simulation Dataset (MESD)," *IEEE Data Descriptions*, vol. 1, pp. 27–32, 2024.

- Paper: https://doi.org/10.1109/IEEEDATA.2024.3481356
- Dataset: https://github.com/SJTU-YONGFU-RESEARCH-GRP/MESD-MOSFET-Electrical-Simulation-Dataset
- Dataset DOI: https://doi.org/10.21227/wa5a-r991

## 3. Dataset

The experiments use three NMOS devices from the N55A 55 nm process technology.

| Device | Simulation sweeps | Operating points |
|---|---:|---:|
| N55A-nmos1 | 7,500 | 97,500 |
| N55A-nmos2 | 7,500 | 97,500 |
| N55A-nmos3 | 7,500 | 97,500 |

The data were generated using the BSIM4.5 compact model and Cadence Spectre simulation.

- **Input features:** Vgs, Vds, W, L, Temp, Corner
- **Prediction target:** Ids (drain current)
- **Simulation grid:** 10 widths, 10 lengths, 5 temperatures, 3 process corners, 5 drain voltages, and 13 gate voltages

Feature-importance experiments use all three devices. Regression experiments focus on `N55A-nmos1`, using 78,000 operating points after excluding zero-drain-bias and nonpositive-current records.

The dataset contains simulated transistor characteristics rather than physical measurements.

## 4. Methodology

The experimental workflow consists of:

1. **Data preprocessing:** Convert JSON voltage sweeps into tabular operating points and inspect the simulation characteristics.
2. **Feature-importance reproduction:** Reconstruct the decision-tree feature rankings reported in the original MESD paper.
3. **Data splitting:** Reserve two transistor widths for final testing and use width-grouped cross-validation on the remaining widths.
4. **Regression modeling:** Compare linear regression, polynomial regression, Ridge, Random Forest, XGBoost, and MLP.
5. **Feature analysis:** Investigate target transformations, width normalization, and feature ablation.
6. **Model evaluation:** Compare interpolation and edge-width performance, evaluate multiple random seeds, and examine predicted I–V curves.

All operating points belonging to a held-out width are excluded from model training.

## 5. Experimental Results

### Feature-Importance Reproduction

The reconstructed feature rankings are broadly consistent with the original MESD analysis, although their numerical values vary.

Additional experiments show that feature importance depends on the prediction target and preprocessing choices. In particular, using logarithmic drain current increases the relative importance of gate voltage, and excluding zero-drain-bias records reduces the importance assigned to drain voltage.

Feature ablation further confirms the contribution of temperature, even when its decision-tree importance is relatively low.

### Regression Model Comparison

The following results are from width-grouped cross-validation. RMSE is measured in decades of log10 drain current.

| Model | Interior-width RMSE | Edge-width RMSE |
|---|---:|---:|
| Linear Regression | 0.956 | 0.981 |
| XGBoost | 0.387 | 0.262 |
| Random Forest | 0.286 | 0.266 |
| Random Forest (width-normalized) | 0.117 | 0.180 |
| Polynomial Regression (degree 6) | 0.0577 | **0.0738** |
| Polynomial Ridge (degree 7) | 0.0428 | 0.1195 |
| MLP (128, 128) | **0.0393** | 0.0764 |

**Key findings:**
- The MLP achieves the lowest interior-width prediction error.
- Degree-6 polynomial regression provides a strong baseline and achieves the lowest edge-width error.
- Width normalization reduces Random Forest interior-width RMSE by approximately 59%.
- Model rankings depend on the validation protocol and the widths being predicted.

### Final Held-Out Test

The selected MLP was evaluated on two previously unseen transistor widths: **535 nm and 5033 nm**.

| Metric | Result |
|---|---:|
| RMSE | 0.0302 ± 0.0026 decades |
| RMSE 95% CI | [0.0283, 0.0320] |
| MAE | 0.0221 ± 0.0019 decades |
| Predictions within ±5% | 61.7% |
| Predictions within ±10% | 87.7% |
| Median on-current error | 3.0% |
| Median off-current error | 6.8% |

The predicted I–V curves generally follow the simulated characteristics, although larger relative errors can occur at low-current operating points.

These results apply to the selected dataset, model configuration, and unseen-width evaluation protocol.

## 6. Repository Structure

```text
mesd-ml-project/
├── data/
│   ├── raw/                # Original MESD data
│   └── processed/          # Preprocessed datasets
├── notebooks/
│   ├── 03_baseline_models.ipynb
│   └── MESD_project.ipynb
├── figures/                # Experimental plots (PDF and PNG)
├── pyproject.toml
├── uv.lock
└── README.md
```

The main notebook, `MESD_project.ipynb`, contains the feature-importance reproduction, regression comparisons, ablation experiments, and final model evaluation.

Raw and processed datasets are not included in the repository. Original simulation data can be obtained from the official MESD dataset.

## 7. Environment and Execution

The project uses Python, Jupyter, NumPy, pandas, Matplotlib, scikit-learn, and XGBoost. Dependencies are managed using `uv`.

Install the environment:

```bash
uv sync
```

Launch Jupyter:

```bash
uv run jupyter lab
```

Open:

```text
notebooks/MESD_project.ipynb
```

Download the required MESD JSON data from the original dataset repository before running experiments that depend on local data files.


## 8. License and Attribution

The MESD dataset and original publication belong to their respective authors. Refer to the official dataset repository for applicable usage terms.

This repository is an independent academic reproduction and extension of the original MESD research.
