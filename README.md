# Predictive modelling to support quality improvement in long-term care: pain prediction using routinely collected data

Code accompanying the study *"Predictive modelling to support quality improvement in long-term care: development of four pain prediction models using routinely collected data"*.

This study uses cross-sectional data from the Dutch National Prevalence Measurement of Quality of Care (LPZ) to demonstrate the potential of routinely collected, standardised long-term care (LTC) data for predictive modelling, using **pain** as an example quality indicator. Four prediction models of increasing complexity were developed and compared:

1. **Logistic regression** — 23 candidate predictors selected a priori from the literature and clinical expertise (20 retained in the final model after excluding predictors with >50% missingness)
2. **XGBoost**
3. **Multi-layer perceptron (MLP)**
4. **Transformer** (tabular, entity-embedding based)

All four models used the full set of available LPZ variables (~415) except the logistic regression, which used the 23 pre-specified predictors above. Models were trained on 70% of the data and evaluated on a held-out 30% test set, with internal validation via stratified 5-fold nested cross-validation. Performance was assessed on discrimination (AUROC), calibration (intercept/slope), and clinical utility (decision curve analysis). SHAP was used for feature-importance/explainability.

This study follows the [TRIPOD+AI](https://doi.org/10.1136/bmj-2023-078378) reporting guideline and the [PROBAST+AI](https://doi.org/10.1136/bmj-2024-082505) risk-of-bias/applicability tool.

## Repository structure

```
.
├── 0_data_prep.ipynb                 # Cohort selection, feature engineering, missing data handling
├── 1_logistic_regression.ipynb       # Logistic regression: assumption checks, model fitting, interpretation
├── 2_gradient_boosted_trees.ipynb    # XGBoost: hyperparameter tuning (nested CV), training, evaluation
├── 3_mlp.ipynb                       # Multi-layer perceptron: preprocessing, training, evaluation
├── 4_transformer.ipynb               # Tabular transformer: entity embeddings, training, evaluation
├── requirements.txt
└── README.md
```

Each modelling notebook (1-4) covers hyperparameter tuning via nested cross-validation, final model training on the full training set, and evaluation on the independent test set (discrimination, calibration, decision curve analysis, and — where applicable — SHAP-based explainability).

## Data

This project uses data from the **National Prevalence Measurement of Quality of Care (LPZ | Landelijke Prevalentiemeting Zorgkwaliteit)**, coordinated by the Living Lab in Ageing and Long-Term Care, Maastricht University. LPZ data are **not publicly available**; access is subject to a data use agreement with the Living lab of ageing and long-term care. Contact the corresponding author for more information.

The final analytic sample comprised 18,773 nursing home residents (2016–2025), with pain present in 36.1%. Sample sizes and inclusion/exclusion criteria are detailed in the manuscript.

## Requirements

See [`requirements.txt`](requirements.txt). Developed and tested with Python 3.8.10.

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

Run the notebooks in order:

```bash
jupyter notebook 0_data_prep.ipynb
```

1. `0_data_prep.ipynb` must be run first, it produces the cleaned/split dataset used by all four modelling notebooks.
2. Notebooks `1`–`4` can then be run independently in any order; each trains and evaluates one model.

## Results summary

| Model | Test AUROC (95% CI) | Calibration intercept | Calibration slope |
|---|---|---|---|
| Logistic regression | 0.64 (0.62–0.66) | 0.02 | 1.04 |
| XGBoost | 0.71 (0.69–0.72) | -0.01 | 1.02 |
| Multi-layer perceptron | 0.70 (0.68–0.71) | 0.07 | 0.78 |
| Transformer | 0.61 (0.60–0.63) | 0.00 | 0.82 |

Full results, calibration plots, decision curve analyses, and SHAP feature-importance results are reported in the manuscript.

## Citation

If you use this code, please cite:

> Duijnstee SCFM, Sion KYJ, Zwakhalen SMG, Fayazi M, Aarts S. Predictive modelling to support quality improvement in long-term care: development of four pain prediction models using routinely collected data. *[journal, year, DOI — update once published]*.

## Contact

Sam Duijnstee — [sam.duijnstee@maastrichtuniversity.nl](mailto:sam.duijnstee@maastrichtuniversity.nl)
Department of Health Services Research, Maastricht University
