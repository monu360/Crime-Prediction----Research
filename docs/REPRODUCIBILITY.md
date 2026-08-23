# Reproducibility Guide

Step-by-step instructions to reproduce the full pipeline from raw data to SHAP explanations.

> **Data note (redistribution policy):** This repository contains code, notebooks, trained model
> artifacts, evaluation summaries, figures, and SHAP explanations only. Third-party/raw data and
> any dataset derived from it (merged, preprocessed, split, or per-observation prediction tables)
> are **not committed** unless redistribution is permitted by the original data source. Before
> running the pipeline, obtain the source files listed in [`DATA_SOURCES.md`](DATA_SOURCES.md)
> and place them in `Data Integration/`. The integrated dataset is also available from the
> corresponding author on reasonable request.

## 1. Environment

- Python 3.10+ (tested on macOS / any platform)
- Install dependencies:

```bash
pip install -r requirements.txt
```

## 2. Run Order

### Step 1 — Data Integration (`Data Integration/`)
1. `Crime and weather merge .ipynb` — merges NCRB crime with weather on (state, district, year).
2. `All Merge.ipynb` — merges in Census-2011 socioeconomic variables, produces `Master_Dataset.xlsx`.
3. Outputs (generated locally, not committed): `Master_Dataset.xlsx`.

### Step 2 — Preprocess and EDA (`Preprocess and EDA/`)
1. `Pre Process.ipynb`, `Pre process 2.ipynb` — cleaning: duplicates, missing values, outlier handling.
2. `EDA (Research) .ipynb`, `EDA (Research) 2.ipynb` — descriptive statistics, correlation heatmaps, temporal trends, spatial and distribution plots.
3. Outputs (generated locally, not committed): `preprocess_file.xlsx`, `filter.xlsx`, `final_preprocess_data.xlsx`. EDA figures are committed under `figure/`.

### Step 3 — Data Split (`Data split/`)
1. `Feature Engineering.ipynb` — lag variables, seasonal indicators, moving averages, normalized socioeconomic features; chronological train/validation/test split.
2. Outputs (generated locally, not committed):
   - `ML Data/` — `X_train.csv`, `X_test.csv`, `Y_train.csv`, `Y_test.csv`
   - `DL Data/` — scaled splits (`X_*_scaled.csv`, `Y_*_scaled.csv`) plus `district_encoder.pkl`, `state_encoder.pkl`, `x_scaler.pkl`

### Step 4 — ML Models (`ML Models/`)
1. Run each notebook: `RandomForest.ipynb`, `XGBoost.ipynb`, `LightGBM.ipynb`, `CatBoost.ipynb`, `ExtraTrees.ipynb`, `HistGradientBoosting.ipynb`.
2. `Model_Comparison.ipynb` — aggregates MAE / RMSE / MAPE (R2) / Mean Poisson Deviance across crime categories.
3. Outputs: per-model `Results/<Model>/` folders (evaluation tables, hyperparameter search tables, plots, and trained model artifacts are committed; per-observation `*_Predictions.xlsx` files are generated locally but not committed) and `Results/ModelComparison/`.

### Step 5 — DL Models (`DL Models/`)
1. Run each notebook: `Bi LSTM.ipynb`, `CNN Bi LSTM.ipynb`, `Residual MLP.ipynb`, `SAINT.ipynb`, `TabM.ipynb`, `FT Transformer.ipynb` (all multi-task with shared hidden layers and task-specific heads).
2. `Model_comparison.ipynb` — aggregates the four metrics across crime categories.
3. Outputs: per-model `Results/<Model>/` folders (evaluation tables, loss curves, figures, and `.pth` checkpoints committed; per-observation `*_Predictions.xlsx` files generated locally, not committed) and `Results/DeepLearning_4Metrics_Comparison_Table.xlsx`.

### Step 6 — XAI using SHAP (`XAI using SHAP/`)
1. `XAI for ML best model.ipynb` — SHAP for XGBoost.
2. `XAI for DL best Model.ipynb` — SHAP for SAINT.
3. Outputs: `Results/XGBoost/ExAI/` and `Results/SAINT/ExAI/` (summary/beeswarm/waterfall/heatmap plots, feature-importance tables).

## 3. Key Artifacts

| Artifact | Path | In repository? |
|---|---|---|
| Master dataset | `Data Integration/Master_Dataset.xlsx` | No (generated locally) |
| ML comparison table | `ML Models/Results/ModelComparison/ModelComparison.xlsx` | Yes |
| DL comparison table | `DL Models/Results/DeepLearning_4Metrics_Comparison_Table.xlsx` | Yes |
| Best ML model | `ML Models/Results/XGBoost/XGBoost_Model.pkl` | No (generated locally) |
| Best DL model | `DL Models/Results/SAINT/Best_SAINT.pth` | Yes |
| Per-observation prediction tables | `*_Predictions.xlsx` under each model's `Results/` | No (generated locally) |

## 4. Notes

- Evaluation uses a **chronological train/test split** (no future leakage).
- Targets are multiple crime categories (multi-output regression); metrics are averaged across categories.
- All notebooks save results under their `Results/` folder, so later stages never recompute earlier stages.
