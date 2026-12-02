<p align="center">
  <img src="./readme-banner.svg" alt="ML Basics Practice — DATA PREPARATION · CLASSICAL MODELS · MODEL EVALUATION" width="100%" />
</p>

<p align="center"><strong>Small, runnable scripts I wrote while learning Python and machine learning. Each file does one thing and prints its result, so it is easy to read and re-run.</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/LANGUAGE-PYTHON-8B5CF6?style=for-the-badge&labelColor=171717" alt="LANGUAGE: PYTHON" />
  <img src="https://img.shields.io/badge/LIBRARIES-NUMPY___PANDAS-22D3EE?style=for-the-badge&labelColor=171717" alt="LIBRARIES: NUMPY · PANDAS" />
  <img src="https://img.shields.io/badge/FOCUS-CLASSICAL_ML-F59E0B?style=for-the-badge&labelColor=171717" alt="FOCUS: CLASSICAL ML" />
</p>

<p align="center">
  <a href="https://github.com/manivelx/ml-basics-practice"><img src="https://img.shields.io/badge/GITHUB-SOURCE-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub repository" /></a> &nbsp; <a href="https://manivelx.github.io"><img src="https://img.shields.io/badge/PORTFOLIO-MANIVELX.GITHUB.IO-EC4899?style=for-the-badge" alt="Portfolio website" /></a> &nbsp; <a href="https://www.linkedin.com/in/mr-manivel-r/"><img src="https://img.shields.io/badge/LINKEDIN-PROFILE-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn profile" /></a>
</p>

---

<h2 align="center">• layout •</h2>
<hr />

| Path | What it covers |
|---|---|
| `python-basics/basics.py` | FizzBuzz, palindrome check, word frequency, grading with dicts and functions |
| `tests/test_basics.py` | `pytest` tests for the functions in `basics.py` |
| `lists_functions.py`, `list_comprehension.py` | Lists, functions, list comprehensions |
| `numpy_basics.py` | Arrays, mean, standard deviation, reshaping |
| `pandas_basics.py` | DataFrames, filtering, new columns |
| `matplotlib_practice.py` | Scatter and line plot of study hours vs marks |
| `linear_regression.py` | Linear regression on a tiny study-hours dataset |
| `logistic_regression.py` | Logistic regression on a pass/fail example |
| `models/knn_iris.py` | k-NN on Iris, choosing k with cross-validation |
| `models/decision_tree_wine.py` | Decision tree depth vs over-fitting on the Wine dataset |
| `models/kmeans_blobs.py` | K-Means with elbow and silhouette score, saves a plot |
| `models/model_comparison.py` | Four classifiers compared with 5-fold cross-validation |

<h2 align="center">• setup •</h2>
<hr />

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

<h2 align="center">• run •</h2>
<hr />

```bash
python models/knn_iris.py
python models/decision_tree_wine.py
python models/kmeans_blobs.py       # writes outputs/kmeans_clusters.png
python models/model_comparison.py
python python-basics/basics.py
pytest
```

The `models/` scripts use datasets that ship with scikit-learn, so no download is needed.

<h2 align="center">• what i practised •</h2>
<hr />

- Splitting data into train and test sets and keeping the test set unseen
- Putting scaling inside a `Pipeline` so it never sees test data
- Choosing a hyperparameter (k, tree depth) with cross-validation instead of guessing
- Comparing models fairly with the same folds

<h2 align="center">• next •</h2>
<hr />

- A neural network example with scikit-learn's `MLPClassifier`
- Feature engineering on a real tabular dataset
- See [loan-approval-prediction](https://github.com/manivelx/loan-approval-prediction) for a complete small project
