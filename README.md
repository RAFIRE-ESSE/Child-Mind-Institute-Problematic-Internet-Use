# 🧠 Child Mind Institute — Problematic Internet Use

![Mental Health](https://img.shields.io/badge/-Mental%20Health-1a1b26?style=flat-square&logoColor=c0caf5) ![Time Series](https://img.shields.io/badge/-Time%20Series-1a1b26?style=flat-square&logoColor=c0caf5) ![Sensor Data](https://img.shields.io/badge/-Sensor%20Data-1a1b26?style=flat-square&logoColor=c0caf5) ![Pediatrics](https://img.shields.io/badge/-Pediatrics-1a1b26?style=flat-square&logoColor=c0caf5)

![Banner](./banner.png)

> [!IMPORTANT]
> **Host:** `Child Mind Institute`  
> **Platform Link:** [Kaggle Competition](https://www.kaggle.com/competitions/child-mind-institute-problematic-internet-use)  
> **Dataset Link:** [Kaggle Dataset](https://www.kaggle.com/competitions/child-mind-institute-problematic-internet-use/data)  
> **Domain:** `Mental Health & Sensor Data`

## 📖 Overview

Predicting problematic internet use in kids using actigraphy sensor data from wristbands. I focused on extracting meaningful sleep states and daily patterns from raw time series data.

## ⚙️ Standard Pipeline Workflow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'background': '#0f0f12', 'primaryColor': '#1a1b26', 'edgeLabelBackground':'#11111b', 'tertiaryColor': '#1a1b26'}}}%%
flowchart LR
    A[Data Gathering] --> B[Preprocessing & EDA]
    B --> C[Model Training]
    C --> D[Inference & Submission]
    style A fill:#1e1e24,stroke:#7aa2f7,stroke-width:2px,color:#c0caf5
    style B fill:#1e1e24,stroke:#bb9af7,stroke-width:2px,color:#c0caf5
    style C fill:#1e1e24,stroke:#f7768e,stroke-width:2px,color:#c0caf5
    style D fill:#1e1e24,stroke:#9ece6a,stroke-width:2px,color:#c0caf5
```

## 🗂️ Notebook Architecture & Inventory

### 📂 Inference & Submission
*Prediction pipeline and Kaggle submission file generation.*

| Script / Notebook | Type | Versions | Average Size | Core Stack / Techniques |
|:------------------|:-----|:---------|:-------------|:------------------------|
| 📄 [LightGBM_LightGBM_XGBoost_XGBoost_CatBoost_SVM_Inference](./Inference%20%26%20Submission/LightGBM_LightGBM_XGBoost_XGBoost_CatBoost_SVM_Inference.ipynb) | Single Notebook | `v1` | `42 KB` | `LightGBM, XGBoost, CatBoost` |

---

## 🚀 Navigation & Usage Guidelines

> [!TIP]
> 1. **EDA & Preprocessing**: Verify data loaders, actigraphy or DICOM image transformations before model training.
> 2. **Training & Optimization**: Check model definition parameters and training logs to reproduce network weights.
> 3. **Inference & Post-Processing**: Run final pipelines to verify predictions and check submission formats.


---

> *"The screen is a window into an abyss that devours the attention of the young."*
>
> — **Vigneshwaran S**
