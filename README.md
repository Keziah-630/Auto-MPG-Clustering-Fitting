# Auto-MPG-Clustering-Fitting
# Auto MPG – Clustering and Fitting

## Project Overview

This project investigates vehicle fuel efficiency using K-means clustering and linear regression.

## Dataset

Auto MPG Dataset

https://www.kaggle.com/datasets/uciml/autompg-dataset

- Original observations: 398
- Cleaned observations: 392
- Training observations: 313
- Testing observations: 79

## Methodology

- Data cleaning and preprocessing
- Descriptive statistical analysis
- Correlation analysis
- Linear regression fitting
- HC3 robust confidence intervals
- Prediction intervals and error bars
- K-means clustering
- Elbow and silhouette analysis
- Held-out clustering predictions
- Principal component analysis
- Feature sensitivity analysis
- Five-fold cross-validation
- Regression residual diagnostics

## Key Results

- Optimal number of clusters: 2
- Training silhouette score: 0.5789
- Held-out silhouette score: 0.6035
- Regression test R²: 0.6533
- Test MAE: 3.4641 MPG
- Test RMSE: 4.2064 MPG
- Prediction interval coverage: 97.47%
- PCA explained variance: 95.27%

## How to Run

Open the notebook in Google Colab, upload the Auto MPG CSV dataset and execute all code cells sequentially.

## Software and Libraries

Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Scikit-learn and Statsmodels.

## Reproducibility

A fixed random seed of 42 is used to support reproducible results. Git version control records changes to the code, documentation and analytical outputs.
