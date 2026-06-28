# IPM Motor Torque Ripple Predictor via SVR Surrogate

> **Replacing FEA with Support Vector Regression for electric motor design**

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3-orange.svg)](https://scikit-learn.org/)
[![Domain](https://img.shields.io/badge/Domain-Electric%20Machine%20Design-green.svg)]()
[![Model](https://img.shields.io/badge/Model-SVR%20RBF%20kernel-purple.svg)]()

---

## Project Overview

| Item | Detail |
|------|--------|
| **Domain** | Electric Machine Design |
| **ML Model** | SVR (RBF kernel) |
| **Key Metric** | R² = 0.985 | RMSE = 0.56% |
| **Tech Stack** | Python, scikit-learn, SVR, GridSearchCV, Permutation Importance, Matplotlib |

---

## Problem Statement

Replacing FEA with Support Vector Regression for electric motor design. In engineering design, expensive simulations (FEA, CFD, dyno tests) limit the number of configurations that can be evaluated. Machine learning surrogates and classifiers allow rapid exploration of large design spaces, enabling smarter, faster engineering decisions.

---

## Repository Structure

```
P01_IPM_Torque_Ripple_SVR/
├── src/
│   └── train_svr.py              # Main training & evaluation script
├── plots/                         # Performance & analysis plots
├── docs/
│   └── technical_notes.md         # Extended methodology notes
├── metrics.json                   # Saved evaluation metrics
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Quick Start

### 1. Clone & install
```bash
git clone https://github.com/bharath153/P01_IPM_Torque_Ripple_SVR.git
cd P01_IPM_Torque_Ripple_SVR
pip install -r requirements.txt
```

### 2. Run the model
```bash
python src/train_svr.py
```

### 3. View results
All plots are saved to `plots/`. Metrics are saved to `metrics.json`.

---

## Results & Visualizations

### Model Performance
**R² = 0.985 | RMSE = 0.56%**

| Figure | Description |
|--------|-------------|
| `fig1_*` | Predicted vs Actual / Confusion Matrix |
| `fig2_*` | Feature Importance / Anomaly Scores |
| `fig3_*` | Learning Curve / ROC Curve |
| `fig4_*` | Design Space / Parametric Study |

---

## Methodology

### Data Generation
Synthetic data is generated using physics-informed equations derived from engineering fundamentals. The data generation pipeline mimics real experimental/simulation data to demonstrate production-grade methodology.

### Model Architecture
`SVR (RBF kernel)` — selected based on dataset characteristics (size, feature type, required uncertainty quantification).

### Validation Strategy
- 80/20 train-test split with fixed random seed
- 5-fold cross-validation for robust metric estimation
- Held-out test set never used during hyperparameter tuning

---

## References & Further Reading

- Forrester, A., Sóbester, A., & Keane, A. (2008). *Engineering Design via Surrogate Modelling*. Wiley.
- Scikit-learn documentation: [https://scikit-learn.org](https://scikit-learn.org)
- Relevant SAE/IEEE papers cited in `docs/technical_notes.md`

---

## Author

**Bharath Kanaiah Parthiban**  
M.Sc. Automotive Engineering — Politecnico di Torino (2025)  
Thesis: *Computational Intelligence for the Design of Electric Machines*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/YOUR_PROFILE)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black)](https://github.com/bharath153)

---

*Part of a 10-project portfolio in ML for Automotive Engineering*
