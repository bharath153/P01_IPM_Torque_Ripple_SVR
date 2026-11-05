# IPM Torque-Ripple SVR — Result Snapshot

> Compact result/metadata repository for an SVR surrogate experiment in IPM motor design

## Status

This repository is intentionally kept as a **compact experiment snapshot**. The full electric-motor surrogate-modelling and optimization workflow is documented in the main repository:

**[Electric-Motor-Design-Surrogate-Optimization](https://github.com/bharath153/Electric-Motor-Design-Surrogate-Optimization)**

The current repository contains:
- this README;
- saved evaluation metrics;
- Python requirements metadata;
- repository configuration.

It does **not** currently contain the complete training source tree described by older versions of this README, so no incomplete quick-start instructions are presented here.

## Experiment Summary

The experiment evaluates Support Vector Regression with an RBF kernel as a surrogate for IPM torque-ripple prediction.

Saved metrics are available in:

```text
metrics.json
```

The repository reports approximately:
- R² = 0.985;
- RMSE = 0.56%.

These values should be interpreted in the context of the associated surrogate-modelling dataset and workflow described in the main electric-motor repository.

## Main Project

For:
- dataset description;
- 4,096 IPM design configurations;
- MATLAB–Python integration;
- SVR and neural-network surrogate modelling;
- NSGA-III optimization;
- Pareto-front analysis;
- engineering interpretation;

use:

**[Computational Intelligence for Electrical Machine Design](https://github.com/bharath153/Electric-Motor-Design-Surrogate-Optimization)**

## Why this repository remains public

It preserves a small, independently addressable experiment/result record while the main repository provides the complete engineering narrative.
