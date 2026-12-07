# Breast Cancer Classification with Principal Component Analysis (PCA)

This project demonstrates how Principal Component Analysis (PCA) reduces high-dimensional medical data from 30 features down to 2 principal components while preserving classification accuracy and enabling 2D and 1D visual separability.

## Project Overview
* Dataset: Scikit-Learn Breast Cancer Wisconsin diagnostic dataset (569 samples, 30 numerical tumor features, binary target: Malignant vs. Benign).
* Baseline Model (All 30 Features):
  * Trained a DecisionTreeClassifier on the original 30 features using an 80/20 stratified train-test split.
  * Achieved 100% training accuracy and 87.7% test accuracy.
* Dimensionality Reduction (PCA):
  * Standardized all 30 features using StandardScaler so variance is measured on a common scale.
  * Applied PCA (n_components=2) to compress 30 features into 2 orthogonal principal components (X1 and X2), capturing 63.24% of total cumulative variance (44.27% in PC1 and 18.97% in PC2).
* Post-PCA Model & Visualization:
  * Retrained the DecisionTreeClassifier on the 2D transformed dataset, achieving 86.0% test accuracy with 15x fewer input features and faster training time.
  * Visualized class separation across 2D principal component space and 1D projections using Matplotlib.

## Tools Used
* Language: Python
* Libraries: Pandas, NumPy, Scikit-Learn (PCA, StandardScaler, DecisionTreeClassifier), Matplotlib
