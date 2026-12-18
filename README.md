<div align="center">

# Workplace Incident Analysis & LTI Classification

Exploratory Data Analysis & Baseline Classification Model for Workplace Lost Time Injury (LTI) Risk

<code>git clone https://github.com/naearthh/workplace-incident-lti-classification.git</code>

<p>
  <a href="#preview">Preview</a> ·
  <a href="#project-description">Project Description</a> ·
  <a href="#model-results">Model Results</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="#project-structure">Project Structure</a> ·
  <a href="#local-setup">Local Setup</a> ·
  <a href="#faq">FAQ</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.9+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/Scikit--learn-Classification-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/XGBoost-Baseline_Model-EB5B2B?style=flat-square" alt="XGBoost">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter">
</p>

</div>

---

This repository documents an end-to-end exploratory data analysis and baseline classification workflow on **2,699 workplace safety incident records** (January 2022 – December 2024) from the PT. Banana Coal `Log_Insiden_SHE` case study (BNSP Associate Data Scientist certification). It cleans inconsistent operational logs, removes post-incident variables that cause data leakage, and evaluates class-weighted Random Forest and XGBoost models to flag potential Lost Time Injury (LTI) events. Because the work relies on a static historical dataset with weak pre-incident signal, the resulting model is scoped as an early-warning baseline rather than a production prediction system.

<br>

## Preview

<table>
  <tr>
    <td width="50%">
      <a href="assets/charts/annual-incident-trend.png"><img src="assets/charts/annual-incident-trend.png" alt="Annual incident trend from 2022 to 2024" width="100%"></a>
      <p>Annual incident volume rises slightly each year, from 891 in 2022 to 898 in 2023 and 905 in 2024.</p>
    </td>
    <td width="50%">
      <a href="assets/charts/quarterly-trend-comparison.png"><img src="assets/charts/quarterly-trend-comparison.png" alt="Quarterly incident comparison across 2022 to 2024" width="100%"></a>
      <p>Quarterly comparison shows Q3 peaks in 2022 and 2024, while 2023 peaks earlier in Q1 and Q2.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="assets/charts/incidents-by-work-area.png"><img src="assets/charts/incidents-by-work-area.png" alt="Incident count by work area before label standardization" width="100%"></a>
      <p>Raw work-area counts show pit zones (Pit-B, Pit-C, Pit-A) carry the highest volume, alongside minor spelling variants that required standardization.</p>
    </td>
    <td width="50%">
      <a href="assets/charts/shift-vs-area-heatmap.png"><img src="assets/charts/shift-vs-area-heatmap.png" alt="Heatmap of shift versus work area" width="100%"></a>
      <p>Shift-by-area counts before cleaning highlight dense activity across Shift 1 and Shift 2 in pit areas and expose inconsistent shift labels.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="assets/charts/root-cause-distribution.png"><img src="assets/charts/root-cause-distribution.png" alt="Distribution of primary root causes" width="100%"></a>
      <p>Primary root causes are spread fairly evenly across equipment failure, poor communication, human error, and engineering factors.</p>
    </td>
    <td width="50%">
      <a href="assets/charts/quarterly-incident-trend.png"><img src="assets/charts/quarterly-incident-trend.png" alt="Continuous quarterly incident trend from Q1 2022 to Q4 2024" width="100%"></a>
      <p>Quarter-by-quarter series across all three years fluctuates between 207 and 236 recorded incidents per quarter.</p>
    </td>
  </tr>
</table>

<br>

## Project Description

### How it works

1. **Data profiling & cleaning** — Inspects the 2,699-row, 26-column `Log_Insiden_SHE` sheet, standardizes inconsistent categorical values (`Shift`, `Area_Kerja`), handles missing values, and corrects illogical numeric outliers in `Jam_Kerja`, exporting the cleaned dataset to `data_bersih.csv`.
2. **Exploratory data analysis** — Tracks annual and quarterly incident trends, maps incident concentration across work areas and shifts, breaks down incident severity (`Near Miss`, `First Aid`, `LTI`), and checks root-cause distributions.
3. **Leakage control & feature preparation** — Drops post-event variables that directly encode LTI outcomes (`Hari_Hilang_Kerja`, `LTIR_record`, `Severity_record`, `Fatality`, and derived incident-type indicators), then encodes operational, temporal, and environmental predictors into 50 model input features.
4. **Class-weighted modeling** — Splits the dataset using an 80/20 stratified train-test split (2,159 train / 540 test) and trains `RandomForestClassifier` (`class_weight="balanced"`) and `XGBClassifier` (`scale_pos_weight ≈ 11.78`) to address the 7.82% LTI class imbalance.
5. **Evaluation & artifact export** — Compares classification metrics across probability thresholds, selects threshold `0.10` for higher LTI recall, runs 5-fold cross-validation, and saves the trained models, feature list, and threshold into `models/`.

### Tech stack

| Layer | Technology | Role |
| --- | --- | --- |
| Language | Python 3.9+ | Core scripting and analysis runtime |
| Data processing | Pandas, NumPy | Cleaning, transformation, feature encoding, and aggregation |
| Visualization | Matplotlib, Seaborn | EDA trend plots, heatmaps, confusion matrices, and feature importance charts |
| Modeling & evaluation | Scikit-learn, XGBoost | Stratified splitting, Random Forest, XGBoost, cross-validation, and metric calculation |
| Serialization | Joblib | Exporting trained models, feature names, and threshold to `.pkl` files |
| Environment | Jupyter Notebook | End-to-end reproducible analysis and documentation |

<br>

## Model Results

Evaluated on the 20% stratified holdout test set (**540 records**: 498 non-LTI, 42 LTI) at probability threshold `0.10`:

| Model | Accuracy | Precision | Recall | F1-Score | AUC-ROC |
| --- | --- | --- | --- | --- | --- |
| Random Forest | 0.62 | 0.08 | 0.38 | 0.14 | 0.55 |
| **XGBoost (Baseline)** | **0.51** | **0.09** | **0.55** | **0.15** | **0.51** |

In a workplace safety (HSE) context, **Recall** is prioritized over overall accuracy because missing an actual Lost Time Injury carries a much higher human and operational cost than reviewing a false alert. XGBoost catches more LTI cases on the test set (**23 of 42**, recall `0.55`) than Random Forest (**16 of 42**, recall `0.38`), so it is selected as the baseline screening model. At the same time, low precision (`0.09`) and near-random AUC-ROC (`0.51`) show that the current historical log fields carry limited predictive signal for separating LTI from non-LTI events.

<br>

## Documentation

### Key EDA findings

| Area | Finding |
| --- | --- |
| Annual trend (2022–2024) | Recorded incidents ticked up slightly each year: **891** (2022) → **898** (2023) → **905** (2024). |
| Work area concentration | Active mining pit zones account for the largest share of incidents: **Pit-B (Coal Getting)**, **Pit-C (Hauling)**, and **Pit-A (Overburden)** lead ahead of support areas like Workshop and Office. |
| Severity composition | Most logs are lower-severity events: **Near Miss (41.66%)** and **First Aid (25.65%)**, while **LTI** accounts for **211 cases (7.82%)** out of 2,699 records. |
| Root causes | No single cause dominates; counts are distributed evenly across equipment failure, poor communication, human error, engineering/design, weather, and housekeeping, indicating multifactor risk. |

### Data preprocessing & leakage control

- **Label standardization:** Unified spelling and casing variants in `Shift` (such as `S2`, `Malam`, `shift1`) and `Area_Kerja` (such as `wrkshop`, `PIT-B`, `pit a`, `stock pile`) into consistent categories.
- **Missing values & numeric validation:** Handled missing fields and cleaned illogical numeric outliers in `Jam_Kerja` (negative or extreme values) before deriving safe working-hour features.
- **Data leakage removal:** Excluded post-incident outcome variables (`Hari_Hilang_Kerja`, `LTIR_record`, `Severity_record`, `Fatality`, and derived incident-type indicators) that are only known after an incident occurs and would artificially inflate model scores.
- **Class imbalance handling:** Kept the original data distribution intact and applied class weighting (`class_weight="balanced"` for Random Forest and `scale_pos_weight ≈ 11.78` for XGBoost) instead of synthetic oversampling.

### Scope & limitations

| Handled in this project | Left for future iteration |
| --- | --- |
| Data cleaning, category standardization, and outlier checks | Collecting richer pre-incident features (individual overtime hours, fatigue logs, training/certification history, equipment maintenance age) |
| Full EDA across time, work areas, shifts, severity, and root causes | Systematic hyperparameter tuning and feature selection with nested cross-validation |
| Strict removal of post-event leakage variables before modeling | Probability calibration and alert-threshold alignment with HSE operational capacity |
| Class-weighted Random Forest and XGBoost baseline with exported `.pkl` artifacts | Deployment into a live reporting dashboard or automated monitoring pipeline |

<br>

## Project Structure

```text
workplace-incident-lti-classification/
├── assets/
│   └── charts/
│       ├── annual-incident-trend.png           # Yearly incident counts (2022–2024)
│       ├── incidents-by-work-area.png          # Raw incident volume by work area
│       ├── quarterly-incident-trend.png        # Continuous quarterly series (Q1 2022–Q4 2024)
│       ├── quarterly-trend-comparison.png      # Year-over-year quarterly comparison
│       ├── root-cause-distribution.png         # Counts across primary root causes
│       └── shift-vs-area-heatmap.png           # Shift vs. work area incident heatmap
├── models/
│   ├── fitur_model.pkl                         # Ordered list of 50 encoded input features
│   ├── model_random_forest.pkl                 # Trained class-weighted Random Forest model
│   ├── model_xgboost.pkl                       # Trained class-weighted XGBoost baseline model
│   └── threshold_xgb.pkl                       # Selected probability threshold (0.10)
├── data_bersih.csv                             # Cleaned 2,699-row dataset exported from the notebook
├── workplace_incident_lti_analysis_ipynb.ipynb # Full EDA, preprocessing, modeling, and evaluation notebook
└── README.md                                   # Project overview and documentation
```

<br>

## Local Setup

**Prerequisites:** Python 3.9+ and Jupyter Notebook (or JupyterLab).

```bash
git clone https://github.com/naearthh/workplace-incident-lti-classification.git
cd workplace-incident-lti-classification
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
jupyter notebook workplace_incident_lti_analysis_ipynb.ipynb
```

<br>

## FAQ

**Why are accuracy (0.51) and precision (0.09) relatively low?**
LTI represents only 7.82% of all records, and the available operational log fields have low linear correlation with LTI severity. Lowering the decision threshold to `0.10` prioritizes catching potential LTI cases (55% recall), which naturally increases false positives and lowers accuracy and precision.

**Which variables were removed to prevent data leakage?**
Post-event variables that directly reflect or follow from an LTI classification—specifically `Hari_Hilang_Kerja`, `LTIR_record`, `Severity_record`, `Fatality`, and derived incident-type indicators (`Near_Miss`, `First_Aid`, `Medical_Treatment`, `Property_Damage`, `Jenis_Insiden`)—were excluded from the model input matrix.

**How do I load the `.pkl` files in `models/`?**
Load them with `joblib.load()`: read `models/fitur_model.pkl` to align your encoded input columns in the exact training order, generate LTI probabilities with `models/model_xgboost.pkl` (`predict_proba(X)[:, 1]`), and classify rows at or above `models/threshold_xgb.pkl` (`0.10`) as flagged LTI risks.

<hr>

<p align="center">
  <em>Honest baselines beat inflated metrics.<br>Good safety models start with clean data and clear limits.</em>
</p>
