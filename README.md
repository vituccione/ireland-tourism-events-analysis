# Tourism Events in Ireland — Pricing, Seasonality & Location

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.x-blue.svg)](https://www.python.org/)
[![Made with Jupyter](https://img.shields.io/badge/Jupyter-notebook-orange.svg)](tourism-events-analysis.ipynb)

> MSc Data Analytics project (Semester 1) — an end-to-end data-analysis pipeline
> exploring the factors that shape **tourism events in Ireland**, combining
> **exploratory data analysis**, **predictive modeling**, and **inferential statistics**
> under the **CRISP-DM** framework.

---

## Abstract

This study explores the factors shaping tourism events in Ireland, drawing on multiple data
sources to examine trends in **pricing, seasonality, and location**. Through careful data
preparation — addressing missing values, outliers, and feature engineering — a robust analysis
was conducted. Predictive modeling revealed that **booking platform** and **venue type** play a
key role in determining event prices, with **XGBoost** the top-performing model, explaining more
than half of the price variance. Inferential statistics (binomial, Poisson, and normal
distributions) provided deeper insight into patterns such as the likelihood of free events and
pricing trends.

## Research questions

- Do larger counties host more **free events** to engage wider audiences?
- Are free events more common in certain **seasons**, and what factors influence their occurrence?
- What factors drive **event pricing**, and how do these vary across contexts?
- How do **geographic, seasonal, and demographic** trends shape event availability and characteristics?

## Key findings

- **Booking platform** and **venue type** are the strongest predictors of event price.
- **XGBoost** was the best regressor, explaining nearly half of the variance in event prices —
  outperforming OLS, Elastic Net, Decision Tree, and Random Forest.
- Inferential statistics characterised the likelihood of free events (binomial), event-count
  patterns (Poisson), and price distributions (normal), adding interpretive depth beyond the
  predictive models.

---

## Approach

The analysis follows the **CRISP-DM** methodology end to end in a single, well-structured notebook:

1. **Materials & Methods** — data sources, software, programming paradigms, project management,
   and visualisation principles (Tufte).
2. **Exploratory Data Analysis** — data cleaning, missing-value handling, feature extraction
   (duration, season, weekend, distance from Dublin, population, foreign visitors, venue
   rating/type), descriptive statistics, outlier analysis, and correlation analysis.
3. **Modeling** — feature engineering (selection, encoding, log/Box-Cox transforms, scaling),
   train/test split, and five regressors:
   **OLS · Elastic Net · Decision Tree · Random Forest · XGBoost**.
4. **Results** — model comparison, feature importance, and inferential statistics
   (**binomial, Poisson, normal** distributions).

**Notebook:** [`tourism-events-analysis.ipynb`](tourism-events-analysis.ipynb)
&nbsp;·&nbsp; View on
[nbviewer](https://nbviewer.org/github/vituccione/ireland-tourism-events-analysis/blob/main/tourism-events-analysis.ipynb)

---

## Data

Four datasets are included under [`data/`](data/) (see [`data/README.md`](data/README.md) for the
full data dictionary and sources):

| File | Rows | Description |
|------|-----:|-------------|
| `events.csv` | ~20,400 | Tourism events: name, type, venue, county, coordinates, price, dates. |
| `population.csv` | ~2,100 | CSO census population by county and sex. |
| `tourism.csv` | ~500 | CSO tourism statistics by main reason for travel. |
| `venues.csv` | ~210 | Venue ratings and types (Google Places). |

> **Note:** the venue data was originally collected via the Google Places API. The API key has
> been removed; set your own in the relevant cell if you wish to re-collect venue data.

## Getting started

```bash
# create an environment (example with venv)
python -m venv .venv && source .venv/bin/activate
pip install pandas numpy scipy scikit-learn xgboost matplotlib seaborn statsmodels jupyterlab

jupyter lab   # then open tourism-events-analysis.ipynb and run top to bottom
```

The notebook reads the CSVs from `data/` relative to the repository root, so run Jupyter from
the project root.

## Repository structure

```
.
├── tourism-events-analysis.ipynb   # full CRISP-DM analysis (EDA → modeling → inference)
├── data/                           # 4 datasets + data dictionary
├── report/                         # written report (PDF)
├── LICENSE                         # MIT (code)
└── README.md
```

## Report

A written academic report accompanies the notebook — see [`report/`](report/).

## Tech stack

`Python` · `pandas` · `NumPy` · `SciPy` · `scikit-learn` · `XGBoost` · `statsmodels` ·
`Matplotlib` · `seaborn` · `Jupyter`

## Author

**Marco Vitucci** — MSc in Data Analytics.

## License

Code and notebook are released under the [MIT License](LICENSE). The written report and its
figures are © 2025 Marco Vitucci, all rights reserved. Dataset rights remain with their
respective providers (see [`data/README.md`](data/README.md)).
