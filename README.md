<p align="center">
  <img src="./logo.svg" width="96" height="96" alt="Machine learning model graph" />
</p>
<h1 align="center">From Data to Models</h1>
<p align="center"><strong>A practical path through classical machine learning.</strong></p>
<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&labelColor=20232a&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/NumPy-4DABCF?style=for-the-badge&labelColor=20232a&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&labelColor=20232a&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/scikit-learn-F7931E?style=for-the-badge&labelColor=20232a&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&labelColor=20232a" alt="Matplotlib" />
</p>


A practice lab that moves from Python data handling to classical machine-learning models. Each script focuses on one concept and can be run independently.
## Explore the lab

| Topic | Start here | Concepts |
|---|---|---|
| Python foundations | `python-basics/basics.py` | Variables, functions, lists and comprehensions |
| Numerical data | `numpy_basics.py` | Arrays, statistics and reshaping |
| Tabular data | `pandas_basics.py` | DataFrames, filtering and derived columns |
| Visualisation | `matplotlib_practice.py` | Line and scatter plots |
| Regression | `linear_regression.py`, `logistic_regression.py` | Fitting and prediction |
| Classification | `models/knn_iris.py`, `models/decision_tree_wine.py` | k-NN and decision trees |
| Clustering | `models/kmeans_blobs.py` | Unsupervised grouping |
| Model comparison | `models/model_comparison.py` | Compare estimators consistently |

## Set up

Python and the packages listed in `requirements.txt` are sufficient.

```bash
python -m venv .venv
source .venv/bin/activate
# Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Run an experiment

```bash
python python-basics/basics.py
python models/knn_iris.py
python models/decision_tree_wine.py
python models/kmeans_blobs.py
python models/model_comparison.py
pytest
```

The scikit-learn examples use bundled toy datasets; no separate dataset download is required.

## Habits worth learning

- Keep test data separate from preprocessing and model fitting.
- Put scaling and encoding inside a `Pipeline`.
- Select hyperparameters with cross-validation rather than guessing.
- Compare estimators using the same folds and metrics.

## Inside the repository

- `python-basics/` — introductory Python exercises.
- `models/` — focused machine-learning examples.
- `tests/` — tests for reusable basics functions.
- `requirements.txt` — Python dependencies.

This is a learning repository, not a benchmark claiming general model performance. For a more complete tabular classification exercise, see [Loan Approval Prediction](https://github.com/manivelx/loan-approval-prediction).