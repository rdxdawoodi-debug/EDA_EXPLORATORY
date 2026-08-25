# Heart Disease UCI — Exploratory Data Analysis

Exploratory data analysis on the Cleveland Heart Disease dataset (UCI ML Repository, id=45).
303 patients, 14 clinical variables, 297 rows after cleaning.

## Project goals (Task 2)

- Ask meaningful questions about the dataset before analysis
- Explore data structure, variables, and data types
- Identify trends, patterns, and anomalies
- Test hypotheses and validate assumptions using statistics and visualization
- Detect potential data issues for further analysis

## Key findings

- **Age vs. disease**: Independent samples t-test shows patients with heart disease
  are significantly older on average (t = -4.00, p = 7.86e-05, df = 295).
- **Strongest predictors** (by correlation with target): `thal` (0.527), `ca` (0.463),
  `oldpeak` (0.424), `exang` (0.421), `cp` (0.409).
- **Sex disparity**: males in this sample have a notably higher disease rate
  (112 of 201) than females (25 of 96).
- **Chest pain type 4 (asymptomatic)** is both the most common category and the
  one most associated with disease presence — counter-intuitive and worth flagging.

## Data issues identified

- Missing values: 4 nulls in `ca`, 2 nulls in `thal`
- Original target (`num`) ranges 0–4 (severity); binarized to 0/1 for this analysis
- Categorical columns (`sex`, `cp`, `fbs`, `restecg`, `exang`, `slope`, `thal`) are
  stored as `int64` and should be cast to `category` dtype before modeling
- Some `chol` values exceed 400 mg/dl — check before using mean-based methods

## Project structure

```
heart-disease-eda/
├── README.md
├── requirements.txt
├── notebook/
│   └── heart_disease_eda.ipynb
├── dashboard/
│   └── dashboard.html
└── .gitignore
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebook/heart_disease_eda.ipynb
```

To view the results dashboard, just open `dashboard/dashboard.html` in any browser —
no build step required.

## Data source

Janosi, A., Steinbrunn, W., Pfisterer, M., & Detrano, R. (1988).
Heart Disease [Dataset]. UCI Machine Learning Repository.
https://doi.org/10.24432/C52P4X
