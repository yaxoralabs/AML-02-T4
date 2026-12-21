# Requirements — Purchase Conversion Prediction Model

**Domain:** AI & Machine Learning | **Difficulty:** Intermediate

> See [README.md](./README.md) to get started, and [SUBMISSION.md](./SUBMISSION.md) for the deliverables checklist, student documentation, and reflection questions.

---

## Project Overview
Marketing analysts need to predict which potential customers are likely to complete a purchase. Build a classification project that engineers useful features from a public purchase-conversion dataset, trains at least three classification models on the same split, and compares their predictive performance.

---

## Recommended Tech Stack & Allowed Alternatives
- **Core Stack:** Python, pandas, scikit-learn, Jupyter, feature engineering, comparing several models
- **Allowed Alternatives:**
  - **Programming Language:** R
  - **Data Processing (Python):** Polars
  - **Data Processing (R):** dplyr
  - **Machine Learning (R):** Tidymodels or Caret
  - **Jupyter & Python ML:** Jupyter and scikit-learn are required for Python (no alternative listed)

---

## Mandatory Requirements
1. **Tabular Dataset (2,000+ Rows):** Include a tabular dataset (or documented download script) with at least **2,000 rows**, **8 feature columns**, and a binary or categorical target representing purchase conversion.
2. **`DATA.md` Documentation:** Include `DATA.md` listing the dataset's source, licence, row count, and column count, confirming it meets the spec.
3. **Feature Engineering (2+ Derived Features):** Implement feature engineering in a script or notebook that creates at least **two derived or transformed features** from the original dataset.
4. **Compare Three+ Models:** Train and compare at least **three classification models** using the exact same training and testing data split.
5. **Committed Comparison Report:** Commit a comparison report showing **accuracy**, **precision**, **recall**, and **F1-score** for each model, with the selected model clearly identified.

---

## Dataset Deliverable
- Update **[DATA.md](./DATA.md)** with the dataset's source, licence, row count, and column count (at least 2,000 rows, 8 feature columns, and a binary or categorical target representing purchase conversion), and commit the dataset file (or documented download script) inside `data/`.
