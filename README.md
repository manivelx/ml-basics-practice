# ∑ Machine Learning — Practice Lab

Small, runnable experiments for learning the path from Python data handling to classical machine-learning models.

The scripts are deliberately compact. Each one focuses on a concept, prints useful output, and can be rerun independently.

## Learning map

| Area | Examples |
|---|---|
| Python foundations | `python-basics/basics.py`, lists, functions and comprehensions |
| Numerical data | `numpy_basics.py` — arrays, statistics and reshaping |
| Tabular data | `pandas_basics.py` — DataFrames, filtering and derived columns |
| Visualisation | `matplotlib_practice.py` — line and scatter plots |
| Regression | `linear_regression.py`, `logistic_regression.py` |
| Classification | `models/knn_iris.py`, `models/decision_tree_wine.py` |
| Clustering | `models/kmeans_blobs.py` |
| Model comparison | `models/model_comparison.py` |

## Environment

Python with the packages in `requirements.txt` is sufficient.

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

The scikit-learn examples use bundled toy datasets; they do not require a separate dataset download.

## Concepts practised

- Keep the test set separate from preprocessing and model fitting.
- Put scaling and encoding inside a `Pipeline`.
- Choose hyperparameters with cross-validation rather than guessing.
- Compare estimators using the same folds and metrics.

## Repository guide

- `models/` contains the focused model examples.
- `python-basics/` contains introductory Python exercises.
- `tests/` checks the reusable basics functions.
- `requirements.txt` lists runtime dependencies.

This is a learning repository, not a benchmark claiming general model performance. A natural next step is to compare these small examples with the more complete [loan approval project](https://github.com/manivelx/loan-approval-prediction).
