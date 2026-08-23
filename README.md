# Explainable Multi-Task Deep Learning for Joint Prediction of Multiple Crime Categories in India

**Using Environmental and Socioeconomic Variables**

[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/) [![Models: ML + DL](https://img.shields.io/badge/Models-12-brightgreen.svg)](#results-summary) [![Explainability: SHAP](https://img.shields.io/badge/XAI-SHAP-orange.svg)](XAI%20using%20SHAP/)

---

## Overview

This repository contains a reproducible AI research framework for the **joint prediction of multiple crime categories across Indian districts** using publicly available crime (NCRB), socioeconomic (Census), and environmental/weather data.

The project develops, benchmarks, and explains both classical machine learning and state-of-the-art deep learning models:

- **6 Machine Learning models**: Random Forest, XGBoost, LightGBM, CatBoost, Extra Trees, HistGradientBoosting
- **6 Deep Learning models**: Bi-LSTM, CNN-BiLSTM-Attention, Residual MLP, SAINT, TabM, FT-Transformer
- **Explainable AI**: SHAP analysis for the best ML model (XGBoost) and best DL model (SAINT)

> **Research question**: Can environmental and socioeconomic variables jointly explain and predict multiple crime categories at the district level in India?

## Dataset

| Property                | Value                                                                 |
| ----------------------- | --------------------------------------------------------------------- |
| Records                 | 4,164 district-year observations                                      |
| Period                  | 2017 – 2022 (6 years)                                                  |
| Spatial resolution      | District (690 unique districts, 694 observations per year)            |
| Crime variables         | 38 aggregated crime categories (NCRB IPC crime data)                  |
| Predictor variables     | 18 predictors (geographical, socioeconomic, demographic, weather)     |
| Socioeconomic variables | Census 2011 district-level indicators                                 |
| Environmental variables | Weather variables (2017–2022), World Weather Online                   |
| Target                  | 38 crime categories (multi-output regression)                        |

> **Note on data availability:** Raw source data (NCRB crime records, World Weather Online
> weather data, Census 2011 socioeconomic data) are **not redistributed in this repository**
> due to third-party licensing terms. See [`docs/DATA_SOURCES.md`](docs/DATA_SOURCES.md) for
> original source links and instructions to reconstruct the integrated dataset. 


## Results Summary

### Machine Learning Models (averaged over all crime categories)

| Model                 | R² ↑      | RMSE ↓    | MAE ↓    | Mean Poisson Deviance ↓ | Rank |
| ---------------------- | --------- | --------- | -------- | ----------------------- | ---- |
| **XGBoost**            | **0.463** | **258.6** | **92.9** | **119.8**               | 1    |
| Random Forest          | 0.399     | 291.7     | 102.2    | 134.9                    | 2    |
| CatBoost                | 0.364     | 296.0     | 105.5    | 211.6                    | 3    |
| HistGradientBoosting    | 0.344     | 317.9     | 114.2    | 300.8                    | 4    |
| LightGBM                | 0.336     | 311.3     | 115.3    | 313.7                    | 5    |
| Extra Trees             | 0.307     | 312.3     | 113.2    | 156.0                    | 6    |

### Deep Learning Models

| Model                 | R² ↑      | MAE ↓    | RMSE ↓    | Mean Poisson Deviance ↓ | Rank |
| ---------------------- | --------- | -------- | --------- | ----------------------- | ---- |
| **SAINT**              | **0.467** | **70.5** | **247.2** | **140.2**               | 1    |
| CNN-BiLSTM-Attention    | 0.384     | 76.3     | 369.1     | 179.1                    | 2    |
| FT-Transformer          | 0.371     | 88.2     | 387.6     | 169.6                    | 3    |
| Residual MLP            | 0.246     | 95.0     | 446.7     | 237.6                    | 4    |
| TabM                    | 0.222     | 102.7    | 484.3     | 271.8                    | 5    |
| Bi-LSTM                 | 0.207     | 103.0    | 492.8     | 248.5                    | 6    |

### Explainable AI (SHAP)

SHAP analysis identifies the most important environmental and socioeconomic drivers for each crime category:

- **ML best model**: XGBoost → [`XAI using SHAP/Results/XGBoost/`](XAI%20using%20SHAP/Results/XGBoost)
- **DL best model**: SAINT → [`XAI using SHAP/Results/SAINT/`](XAI%20using%20SHAP/Results/SAINT)

## Repository Structure

```
.
├── Data Integration/        # Merge notebooks + data dictionary (raw source data not redistributed — see docs/DATA_SOURCES.md)
├── Preprocess and EDA/      # Cleaning notebooks, EDA notebooks (data outputs generated locally, not redistributed)
├── Data split/              # Feature engineering notebook (train/test split outputs generated locally, not redistributed)
│   ├── ML Data/             # (generated locally) Raw train/test splits for ML models
│   └── DL Data/             # (generated locally) Scaled splits + encoders/scaler for DL models
├── ML Models/               # 6 ML model notebooks + Model_Comparison + Results/
├── DL Models/               # 6 DL model notebooks + Model_comparison + Results/
├── XAI using SHAP/          # SHAP explainability for best ML and DL models + Results/
└── docs/                    # Data source documentation & reproducibility guide
```


## Reproducibility

1. **Environment**: Python 3.10+, install dependencies with `pip install -r requirements.txt`
2. **Data**: Since raw third-party data is not included in this repository, obtain the source
   files yourself before running the notebooks — see [`docs/DATA_SOURCES.md`](docs/DATA_SOURCES.md)
   for links to NCRB, World Weather Online, and Census 2011, and place them in `Data Integration/`.
3. **Run order** (see [`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md)):
   `Data Integration` → `Preprocess and EDA` → `Data split` → `ML Models` → `DL Models` → `XAI using SHAP`
4. Trained model artifacts (`.pkl`, `.pth`) and all evaluation tables/figures are saved under each model's `Results/` folder.

## Key Findings

- **SAINT** (Self-Attention and Intersample Transformer) achieves the best overall performance (R² = 0.467, MAE = 70.5), outperforming all ML baselines and other deep architectures.
- **XGBoost** is the strongest classical baseline (R² = 0.463), competitive with deep models at a fraction of the training cost.
- Attention-based tabular models (SAINT, FT-Transformer) outperform recurrent architectures (Bi-LSTM) on this district-level tabular prediction task.
- SHAP reveals distinct variable importance profiles per crime category, supporting category-specific policy insights.

## Data Availability

The integrated district-year dataset constructed and analyzed in this project is available from
the corresponding author on reasonable request. Raw third-party sources are not redistributed in
this repository; see [`docs/DATA_SOURCES.md`](docs/DATA_SOURCES.md) for original source links.

## License

Code in this repository is released under the MIT License — see [LICENSE](LICENSE). This license
covers the code only; it does not extend to any third-party data referenced or used by this project.

## Contact

**Authors**


- **Prof. Ishapathik Das** — Department of Mathematics and Statistics, Indian Institute of Technology Tirupati — ishapathik@iittp.ac.in
- **Monu Prajapati** — Research Intern, Department of Mathematics and Statistics, Indian Institute of Technology Tirupati — zmonu87@gmail.com
