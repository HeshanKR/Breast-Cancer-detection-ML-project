# Breast Cancer Survival Prediction (Classification & Regression)

Summary
- Prepares, models and evaluates breast‑cancer data for two tasks:
  - Classification: predict mortality status.
  - Regression: predict survival months.

Files
- 5DATA002W.2 Coursework Dataset(25012025v6.0).csv — original dataset.
- classification_dataset_original.csv — unscaled classification data.
- classification_dataset.csv — scaled classification data (MinMax).
- regression_dataset.csv — regression dataset (target: Survival_Months).
- w2082289_5DATA002W.2_Final Python Notebook 1.ipynb — preprocessing, scaling and dataset exports.
- w2082289_5DATA002W.2_Final Python Notebook 2.ipynb — EDA and splitting examples.
- w2082289_5DATA002W.2_Final Python Notebook 3.ipynb — modeling and evaluation (classification & regression).

Key tools & libraries
- pandas, scikit-learn, imbalanced-learn (SMOTE), matplotlib.

Quick start (Windows)
1. Create and activate a virtual environment:
   - python -m venv .venv
   - .venv\Scripts\activate
2. Install dependencies (example):
   - pip install pandas scikit-learn imbalanced-learn matplotlib
3. Open the notebooks in VS Code / Jupyter and run in order:
   - Notebook 1 → Notebook 2 → Notebook 3

Notes
- classification_dataset.csv is scaled for models requiring normalized inputs. Use classification_dataset_original.csv to re-run preprocessing.
- regression_dataset.csv uses Survival_Months as the target for regression experiments.
- Notebooks include references to seminar material and reused code blocks.

License
- See the full license: [LICENSE](./LICENSE)