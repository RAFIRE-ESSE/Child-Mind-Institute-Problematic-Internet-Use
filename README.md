# Child Mind Institute — Problematic Internet Use

![Domain](https://img.shields.io/badge/Domain-Mental%20Health%20%26%20Sensor%20Data-blue?style=flat-square) ![Host](https://img.shields.io/badge/Host-Child%20Mind%20Institute-lightgrey?style=flat-square)

![Research Banner](./banner.png)

> **Host:** [`Child Mind Institute`]  
> **Platform Link:** [Kaggle Competition](https://www.kaggle.com/competitions/child-mind-institute-problematic-internet-use)  
> **Dataset Link:** [Kaggle Dataset](https://www.kaggle.com/competitions/child-mind-institute-problematic-internet-use/data)  
> **Domain:** `Mental Health & Sensor Data`

## Overview

This repository contains the developmental workspace and notebooks for the **Child Mind Institute — Problematic Internet Use** project. The primary focus of this project is in the domain of **Mental Health & Sensor Data** on Child Mind Institute. The codebase represents an iterative implementation of machine learning pipelines, structured to process datasets, train models, and validate predictions.

### Technical Methodology & Implementation

The codebase features a total of 16 cells across 1 notebook(s). The system implements several key architectural elements:
- **Training & Optimization**: Includes cross-validation strategy for stable predictions.

## System Architecture

```mermaid
flowchart TD
    Data[Tabular Datasets] --> Features[Feature Engineering & Selection]
    Features --> CV[Cross-Validation K-Fold Split]
    CV --> GBDT[GBDT Training: LightGBM / CatBoost / XGBoost]
    GBDT --> Ensemble[Weighted Blending & Ensembling]
    Ensemble --> Pred[Out-of-Fold Predictions & Inference]
    style Data fill:#1f2937,stroke:#4b5563,stroke-width:1.5px,color:#f9fafb
    style Features fill:#1f2937,stroke:#4b5563,stroke-width:1.5px,color:#f9fafb
    style CV fill:#1f2937,stroke:#4b5563,stroke-width:1.5px,color:#f9fafb
    style GBDT fill:#1f2937,stroke:#4b5563,stroke-width:1.5px,color:#f9fafb
    style Ensemble fill:#1f2937,stroke:#4b5563,stroke-width:1.5px,color:#f9fafb
    style Pred fill:#1f2937,stroke:#4b5563,stroke-width:1.5px,color:#f9fafb
```

## Notebook Architecture

### Inference & Submission

| Notebook / Script | Type | Versions | Average Size | Core Stack / Techniques |
| :--- | :--- | :--- | :--- | :--- |
| [LightGBM_LightGBM_XGBoost_XGBoost_CatBoost_SVM_Inference](./Inference%20%26%20Submission/LightGBM_LightGBM_XGBoost_XGBoost_CatBoost_SVM_Inference.ipynb) | Single Notebook | v1 | 42 KB | CatBoost, CoxPH Survival Analysis, LightGBM, Requests API, Scikit-Learn, XGBoost |

## Navigation Guidelines

> **Stage Guidelines**
>
- **EDA & Preprocessing**: Verify data loaders and inspect class distributions before model design.
- **Training & Validation**: Check training runs, loss curves, and model validation scores to evaluate performance.
- **Inference & Ensembling**: Run predictions on testing files and verify submission formatting.

---

> "The screen is a window into an abyss that devours the attention of the young."
>
> — **Vigneshwaran S**
