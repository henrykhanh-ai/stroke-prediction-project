# Stroke Prediction Analysis

**Mini-Project 5 — AI Engineering Foundation Course (Quanskill)**

A domain-informed walkthrough of 30 questions across 3 modules (Pandas, NumPy, and Mathematics for AI), using the Stroke Prediction Dataset from Kaggle.

> *"I'm coming to data science after roughly 10 years in insurance and risk analysis. Stroke prediction felt like a natural first dataset because it overlaps with what I already think about every day: how do you assess risk for a person, and what signals actually carry weight?"*

**Author:** Henry Khanh · [github.com/henrykhanh-ai](https://github.com/henrykhanh-ai)
**Submission Date:** 23 May 2026

---

## Quick Review (no setup needed)

The fastest way to grade this submission — everything is pre-rendered:

1. **`report/final_report.pdf`** — 26-page detailed report (executive summary, module findings, cross-evidence comparison, glossary, references)
2. **`overview.html`** — one-page visual summary (open in any browser)
3. **`outputs/figures/`** — 8 charts already generated
4. **`outputs/feature_cards/card_01_age.png`** — Age spotlight card
5. **`outputs/tables/`** — 4 aggregation summary tables (CSV)
6. **`notebooks/`** — 3 notebooks with code logic + markdown analysis

For most reviewers, reading the report + opening notebooks to verify code logic is sufficient. The pre-rendered outputs reflect the results of running the notebooks end-to-end.

---

## To Re-Run the Notebooks (optional)

> ⚠ **Notebook execution order matters.** Module 3 must run **first** because it produces `cleaned.csv` that Modules 1 and 2 consume.

| Order | Notebook | Produces |
|---|---|---|
| **1** | `notebooks/03_pandas_SUBMISSION.ipynb` | `data/processed/cleaned.csv` + `final_encoded.csv` |
| **2** | `notebooks/01_numpy_SUBMISSION.ipynb` | PCA projection figure |
| **3** | `notebooks/02_math_SUBMISSION.ipynb` | Gradient descent + regularization figures |

To run each: open the notebook, then **Cell → Run All**.

### Setup

```bash
# 1. Create virtual environment
python -m venv venv
.\venv\Scripts\Activate.ps1     # Windows PowerShell
# source venv/bin/activate      # macOS/Linux

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch Jupyter
jupyter notebook
```

### Note on `hk_style` module

Notebook `03_pandas_SUBMISSION.ipynb` imports a custom visualization helper (`from src.hk_style import ...`) that's part of a personal visualization library not included in this submission. If you want to re-execute that notebook, you have two options:

- **Option A (recommended):** Review the pre-rendered figures in `outputs/figures/` and `outputs/feature_cards/` — they are the exact outputs of the notebook.
- **Option B:** Comment out the `from src.hk_style import ...` line and replace function calls (`apply_hk_style()`, `hk_watermark()`, etc.) with no-ops. The analytical code runs independently; only styling/branding will be lost. Modules 1 and 2 do not require `hk_style` and run as-is.

---

## Project Structure

```
stroke-prediction-project/
│
├── data/
│   ├── raw/healthcare-dataset-stroke-data.csv    Source data (Kaggle)
│   └── processed/                                Generated when notebooks run
│
├── notebooks/
│   ├── 03_pandas_SUBMISSION.ipynb                Module 3 — run first
│   ├── 01_numpy_SUBMISSION.ipynb                 Module 1
│   └── 02_math_SUBMISSION.ipynb                  Module 2
│
├── outputs/
│   ├── figures/   (8 PNG)                        Charts produced by notebooks
│   ├── feature_cards/                            Age spotlight card
│   └── tables/    (4 CSV)                        Aggregation summaries
│
├── report/
│   └── final_report.pdf                          26-page detailed report
│
├── overview.html                                 Visual one-page summary
├── requirements.txt
└── README.md                                     (this file)
```

---

## What was done

### Module 3 — Pandas (Data Wrangling, EDA, Feature Engineering)
- Cleaned 201 missing BMI values with median imputation and removed 1 outlier sample
- Computed stroke rates by smoking status, work_type, age groups, and BMI categories
- Built a correlation heatmap and a glucose boxplot with ADA clinical reference thresholds
- Engineered a `glucose_to_bmi_ratio` feature — and honestly reported it underperformed
- Produced `final_encoded.csv` (5,109 × 22) ready for sklearn

### Module 1 — NumPy (Vectorization & Linear Algebra)
- Vectorized descriptive statistics, normalization (Min-Max vs Z-score), and pairwise distances
- Correlation matrix from scratch, verified against `np.corrcoef`
- **PCA from scratch** using `np.linalg.eigh` — PC1 captures 79.75% of variance
- Batch processing demonstration

### Module 2 — Mathematics for AI (Linear Algebra & Optimization)
- Linear regression closed-form via normal equation
- MSE gradient derived from scratch
- **Gradient descent from scratch** with convergence curve
- SVD verification — equivalence with PCA on centered data confirmed
- **L1 (Lasso) vs L2 (Ridge) vs Vanilla** regression comparison

---

## Top patterns observed in this dataset

These are descriptive observations, not causal claims. See the report's Section 8 ("What This Dataset Cannot Tell Us") for boundary-of-inference discussion.

1. **Age dominates** — Senior (60+) stroke rate is roughly 57× the child rate.
2. **Three independent moderate signals** — `avg_glucose_level`, `hypertension`, `heart_disease` all correlate ~0.13 with stroke; pairwise correlations between them under 0.3.
3. **Self-employed has the highest stroke rate by work_type** (7.94%) — likely overlaps with age.
4. **Counter-intuitive smoking pattern** — former smokers > current smokers in stroke rate. Section 7 of the report compares this to 2024–2025 evidence and explains why the dataset pattern is reversed from current literature.
5. **Observed obesity-paradox-like pattern** — Overweight (7.14%) > Obese (5.10%). Pattern present in the data, but I'm not claiming a causal explanation from EDA alone.

**Honest negative result:** The engineered `glucose_to_bmi_ratio` feature underperformed raw `avg_glucose_level` (correlation 0.077 vs 0.132). Dividing by BMI diluted the signal rather than sharpening it.

---

## What's in the report (`report/final_report.pdf`)

The 26-page PDF contains everything in this README plus:

- **Section 7** — Comparison of dataset patterns against 2024–2025 clinical evidence (CDC, WHO, AHA, GBD, ESO), with each row color-coded by status (still valid / debated / dataset misleading).
- **Section 8** — *What this dataset cannot tell us.* Causal, temporal, population, and granularity questions the data cannot answer. Important for anyone building on this work.
- **Section 11** — Glossary with 22 technical terms.
- **Section 12** — 18 references in AMA citation format with DOIs, PubMed PMC IDs, and URLs.

---

## Tech stack

Python 3.10+ · Pandas 2.2 · NumPy 1.26 · Matplotlib · Seaborn · Jupyter

All ML mathematics (PCA, SVD, gradient descent, L1/L2 regularization) is implemented from scratch in raw NumPy. No `sklearn` calls.

---

## Disclaimer

The dataset author (Kaggle: fedesoriano) marked the data collection methodology as confidential. Findings here reflect *this dataset only* and should not be used to guide clinical decisions. For clinical reference, validated tools like the Framingham Stroke Risk Profile remain the standard.

This is an educational submission for the AI Engineering Foundation Course, not a clinical risk calculator.

---

**Henry Khanh**
[github.com/henrykhanh-ai](https://github.com/henrykhanh-ai) · May 2026
