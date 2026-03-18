
## Overview
    Implements multiple recommendation system techniques on the MovieLens dataset, including:

- TF-IDF based content recommendation
- User-profile-based content recommender
- User-based collaborative filtering
- Item-based collaborative filtering
- Manual SVD
- Matrix factorization using the Surprise library
- Hybrid recommendation model
- Neural-network-based content recommender
- Reinforcement learning based recommender
- Explainability methods for recommendation models

## Files Required

- `movies.csv`
- `ratings.csv`
- `tags.csv`
- `links.csv`

## Dependencies

```bash
pip install -r requirements.txt
````

## Recommended Environment

* Python 3.12
* NumPy 1.26.4
* pandas 2.2.3
* scikit-learn 1.6.1
* scipy 1.15.3
* scikit-surprise 1.1.4
* tensorflow 2.18.0
* matplotlib 3.10.0

## Important Note for Surprise Library

Task 6 uses the `scikit-surprise` library. This library may fail with NumPy 2.x.
To avoid import errors, use:

* `numpy<2`

If needed, install with:

```bash
pip install "numpy<2" scikit-surprise
```

## How to Run the Notebook

1. Open the notebook in Jupyter Notebook or Jupyter Lab.
2. Make sure all dataset files are in the same directory as the notebook.
3. Install all dependencies from `requirements.txt`.
4. Run the notebook cells from top to bottom in sequence.

## Output

The notebook produces:

* recommendation outputs for each model
* evaluation metrics such as RMSE, Precision@10, and Recall@10
* comparison tables across models
* explainability outputs for selected recommendations
