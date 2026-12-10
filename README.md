# Early Warning Systems for Economic Crisis Detection in EU Member States

**A multi-stage machine learning approach** - MSc thesis in Data Science, University of Naples Federico II (defended 9 December 2026).

- Author: Muhammad Hamza
- Supervisor: Prof. Antonio D'Ambrosio
- Co-supervisor: Assoc. Prof. Esma Nur Çinicioğlu (Istanbul University)

This repository contains the thesis, the defence slides, the dataset, the code and all result tables and figures.

## What the project does

The model asks one question for each country and year: **will this country be in an economic crisis next year? (yes/no)**

- **Panel:** 30 advanced economies (26 EU members, without Slovakia, plus the USA, Canada, Japan and the UK), 2003-2023, 630 country-years.
- **Features:** 17 macro-financial, market (VIX) and governance indicators. 11 of them also get lags (1, 2, 3 years), a one-year change and 3- and 5-year rolling averages, giving **83 features**.
- **Label:** a hand-coded crisis calendar (financial, sovereign debt, pandemic, energy and recession crises) from published sources. A row is labelled 1 if the country is in crisis in the *following* year.
- **Split:** trained on 2003-2018 (480 rows), tested on 2019-2023 (150 rows, 54 crisis rows).
- **Four stages:** (1) baseline models, (2) governance indicators, (3) Eurozone vs non-Eurozone, (4) country fixed effects. A further comparison of seven models and SHAP / ALE explanations follow.

## Main results

Decision threshold 0.3. AUROC is one score for the whole test set (0.5 = guessing, 1.0 = perfect).

| Model | AUROC | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | 0.512 | 0.20 | 0.22 | 0.21 |
| Random Forest | 0.599 | 0.47 | 0.44 | 0.46 |
| XGBoost | 0.718 | 0.83 | 0.56 | 0.67 |

Stages (Random Forest):

| Stage | Model | Test AUROC |
|---|---|---|
| 1: baseline | RF Baseline | 0.599 |
| 2: + governance indicators | RF + Governance | 0.599 |
| 3: Eurozone group (90 rows) | RF Eurozone | 0.629 |
| 3: non-Eurozone group (60 rows) | RF Non-Eurozone | 0.541 |
| 4: + country fixed effects | RF + Fixed Effects | 0.552 |

Expanded comparison of seven models. The cross-validation is a 10-fold, row-ordered split that is not by calendar year, so it is more optimistic than the test:

| Model | Test AUROC | 10-fold CV AUROC (mean) |
|---|---|---|
| XGBoost | 0.721 | 0.882 |
| LightGBM | 0.697 | 0.883 |
| Logistic Regression | 0.512 | 0.745 |
| KNN | 0.496 | 0.731 |
| Random Forest | 0.479 | 0.865 |
| SVM | 0.439 | 0.770 |
| Extra Trees | 0.364 | 0.797 |

Top ten features by mean absolute SHAP value (XGBoost):

| Rank | Feature | Mean abs. SHAP |
|---|---|---|
| 1 | `vix_lag2` | 2.23 |
| 2 | `gdp_growth_roll3` | 0.69 |
| 3 | `gdp_growth` | 0.68 |
| 4 | `gdp_per_capita_growth` | 0.57 |
| 5 | `vix` | 0.42 |
| 6 | `current_account` | 0.34 |
| 7 | `fiscal_balance_lag1` | 0.33 |
| 8 | `inflation` | 0.29 |
| 9 | `current_account_lag1` | 0.28 |
| 10 | `unemployment_lag3` | 0.28 |

The strongest feature is the VIX two years earlier. This is a predictive pattern in this sample, not a causal claim, and it rests on few calendar years because every country shares the same VIX in a given year.

## Read these results with care

- The test set is small (150 rows, 54 crisis rows) and has no confidence intervals. The test years contain only the pandemic and energy-crisis observations.
- Missing values were filled using the full panel, so there is a small look-ahead risk. Cross-validation is not temporal.
- The crisis calendar is the author's judgment from published sources (Appendix B of the thesis), and the annual VIX averages were entered by hand.
- The governance stage is identical to the baseline because those indicators were already in it, so governance is not isolated.
- The model predicts "crisis next year: yes/no". It does not predict the crisis type or which country will be hit first.

## Repository layout

```
thesis/          the thesis (PDF)
presentation/    the defence slides (PDF)
data/            thesis_annual_dataset_FINAL.csv  +  DATA_DICTIONARY.md
notebooks/       01_build_dataset.ipynb   how the dataset was built (not re-run)
                 02_early_warning_models.ipynb   all models and results (executed)
results/         result tables (CSV)
figures/         ROC curves, confusion matrices, SHAP and ALE plots
requirements.txt pinned package versions
```

## Reproduce the results

```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab                                             # start it from the repository root
# open notebooks/02_early_warning_models.ipynb and run all cells (about 6 minutes)
```

The versions in `requirements.txt` matter. The Random Forest results changed with a newer scikit-learn / pandas in testing, which fits the instability noted in the thesis. With these pinned versions (Python 3.13), the notebook reproduces every number in the thesis tables exactly.

## Data sources

- World Bank World Development Indicators (10 macro-financial indicators) and Worldwide Governance Indicators (4 governance indicators)
- IMF World Economic Outlook / DataMapper (government debt, fiscal balance)
- Cboe VIX, annual averages (entered by hand)
- Crisis calendar built by the author from Laeven and Valencia (2018), IMF and OECD reports, ECB and European Commission assessments, and OECD recession dating

See `data/DATA_DICTIONARY.md` for every column. The CSV is a derived annual panel for research reproduction. Please check each provider's terms of use before reusing the underlying data.

## Licence

- Code: MIT (see `LICENSE`).
- The author's original crisis-calendar labels: CC BY 4.0.
- The thesis text and defence slides: (c) 2026 Muhammad Hamza, all rights reserved.
- Third-party data keeps its original terms.

## Citation

See `CITATION.cff`.
