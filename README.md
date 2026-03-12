# Breast Cancer Prediction Model

A machine learning classification model using decision trees to predict breast cancer diagnosis based on medical features.

## Overview

This project implements a decision tree classifier to predict whether a breast mass is malignant or benign using the Wisconsin Breast Cancer dataset. The model analyzes diagnostic measurements to make accurate predictions with high interpretability.

## Dataset

The Wisconsin Breast Cancer Dataset contains 569 samples with 30 numeric features computed from digitized images of fine needle aspirates (FNA) of breast mass.

### Features Include:
- Radius (mean, standard error, worst)
- Texture (mean, standard error, worst)
- Perimeter (mean, standard error, worst)
- Area (mean, standard error, worst)
- Smoothness (mean, standard error, worst)
- Compactness (mean, standard error, worst)
- Concavity (mean, standard error, worst)
- Concave points (mean, standard error, worst)
- Symmetry (mean, standard error, worst)
- Fractal dimension (mean, standard error, worst)

## Model Performance

| Metric | Score |
|--------|-------|
| Accuracy | 93% |
| Precision (Malignant) | 89% |
| Precision (Benign) | 95% |
| Recall (Malignant) | 92% |
| Recall (Benign) | 94% |
| F1-Score | 93% |

## Key Features

- **Decision Tree Classification**: Interpretable model showing exactly how predictions are made
- **Feature Importance Analysis**: Identifies which diagnostic measurements matter most
- **Cross-Validation**: Robust performance estimates
- **Visualization**: Decision tree and feature importance plots

## Technology Stack

- Python 3.10+
- scikit-learn
- pandas
- NumPy
- matplotlib
- seaborn

## Installation

```bash
pip install pandas scikit-learn matplotlib seaborn numpy
```

## Usage

Open the Jupyter notebook:

```bash
jupyter notebook breast_cancer_prediction.ipynb
```

## Results

The model achieves 93% accuracy in predicting breast cancer diagnosis. The most important features for prediction are:
1. Worst concave points
2. Worst area
3. Area error
4. Mean texture
5. Worst texture

## License

MIT License

## Author

Tony Tan
