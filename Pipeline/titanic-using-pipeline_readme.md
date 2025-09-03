



## Overview
This notebook shows a complete Titanic survival prediction pipeline using scikit-learn. It includes data loading, preprocessing, feature engineering, selection, and model training within a cohesive pipeline.

## Contents
- Loads Titanic training data (`train.csv`)
- Handles missing values with `SimpleImputer`
- Applies one-hot encoding for categorical features (Sex, Embarked)
- Scales features using MinMaxScaler
- Selects best features using `SelectKBest` and chi-squared scoring
- Trains a `DecisionTreeClassifier`
- Uses GridSearchCV for hyperparameter tuning (e.g., max_depth)

## Requirements
- Python 3.x
- pandas
- numpy
- scikit-learn

## Usage
1. Place `train.csv` in the working directory.
2. Run all cells sequentially for full pipeline training and evaluation.
3. Tune parameters or modify pipeline steps as needed.

## Pipeline Steps
- Missing value imputation (Age, Embarked)
- One-hot encoding of categorical features
- Feature scaling
- Feature selection (chi-squared)
- Classification with decision tree

