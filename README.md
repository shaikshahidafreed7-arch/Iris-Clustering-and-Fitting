
# Iris Clustering and Fitting

## Project Overview

This project investigates Iris flower measurements using descriptive statistics, K-means clustering and ordinary least squares (OLS) linear regression. The aim is to identify natural morphological groups and predict petal width from petal length.

## Dataset

The Iris dataset contains 150 observations from three species: Setosa, Versicolor and Virginica.

The four numerical features are:

- Sepal length (cm)
- Sepal width (cm)
- Petal length (cm)
- Petal width (cm)

Dataset source:
https://www.kaggle.com/datasets/uciml/iris

## Methodology

- Data cleaning and preparation
- Descriptive statistical analysis
- Pearson correlation analysis
- 80:20 training and testing split
- Linear regression and prediction
- Confidence and prediction intervals
- Feature standardisation
- Elbow method and silhouette analysis
- K-means clustering
- Cluster centroid back-scaling
- Model performance evaluation

## Python Libraries

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Statsmodels

## How to Run

1. Open Google Colab.
2. Upload Iris_Clustering_and_Fitting.ipynb.
3. Select Runtime and Run all.
4. Upload Iris.csv when prompted.
5. Run all code chunks.
6. Download the generated figures and results.

## Key Results

| Performance Metric | Result |
|---|---:|
| Total observations | 150 |
| Training observations | 120 |
| Testing observations | 30 |
| Selected clusters | 2 |
| Training silhouette score | 0.5741 |
| Testing silhouette score | 0.6145 |
| Regression testing R² | 0.9207 |
| RMSE | 0.2141 cm |
| MAE | 0.1441 cm |
| Petal correlation | 0.9628 |

## Visualisations

- Figure 1: Mean petal length by species
- Figure 2: Linear fitting with uncertainty and predictions
- Figure 3: Correlation heatmap
- Figure 4: Elbow and silhouette analysis
- Figure 5: K-means clustering and unseen predictions
- Figure 6: Supplementary regression residual analysis

## Repository Files

- Iris.csv
- Iris_Clustering_and_Fitting.ipynb
- Iris_Clustering_and_Fitting.py
- iris_results/
- README.md

## Conclusion

The analysis identified two morphological clusters based on silhouette evaluation. Linear regression demonstrated strong predictive performance, with a testing R² of 0.9207. However, overlapping species characteristics, unequal residual variance and limited testing observations restrict generalisation.

## References

- Fisher (1936): https://archive.ics.uci.edu/dataset/53/iris
- James et al. (2023): https://www.statlearning.com/
- NIST (n.d.): https://itl.nist.gov/div898/handbook/pmd/section1/pmd132.htm
- Pedregosa et al. (2011): https://jmlr.org/papers/v12/pedregosa11a.html
- Rousseeuw (1987): https://doi.org/10.1016/0377-0427(87)90125-7

## Academic Purpose

This project was developed for the Clustering and Fitting coursework assessment to demonstrate data preparation, statistical analysis, machine learning, predictive modelling and visual communication using Python.
