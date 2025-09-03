

# Complete Data Science Project - Data Cleaning, Exploratory Data Analysis, Data Transformation and Machine Learning Pipelines

## Overview
This project demonstrates a comprehensive workflow for data cleaning, preprocessing, transformation, exploration and regression modeling using multiple datasets and machine learning techniques. It covers fundamental data analysis tasks, feature engineering, handling missing values, encoding categorical features, building models both with and without pipelines, and model evaluation.

The project extensively uses popular Python libraries such as pandas, numpy, scikit-learn, matplotlib, and seaborn.

## Project Structure and Datasets
The project consists of multiple Jupyter notebooks organized around key topics and datasets:

- **Titanic dataset** (`train.csv`): Explored in several notebooks demonstrating EDA, preprocessing, feature encoding, imputation strategies, and classification using pipelines and standalone code.
- **Placement dataset** (`placement.csv`): Used to analyze placement outcomes, implement linear regression from scratch, and visualize features.
- **Wine dataset** (`wine_data.csv`): Basic exploratory analysis focused on chemical properties.
- **Car dataset** (`cars.csv`): Demonstrates categorical encoding and feature preparation for resale price prediction.
- **COVID toy dataset** (`covid_toy.csv`): Illustrates imputation and encoding techniques.
- **Social Network Ads dataset** (`Social_Network_Ads.csv`): Used for feature scaling and analysis.
- **Height-Weight dataset** (`weight-height.csv`): Basic data loading and preview.

## Key Highlights
- **Exploratory Data Analysis (EDA)**: Loading, previewing, and summarizing datasets using pandas and seaborn.
- **Handling Missing Data**: Various imputation techniques implemented, including mean, median, arbitrary value, frequent category, random-sample imputation, and missing indicator features.
- **Feature Encoding**: OneHotEncoder and OrdinalEncoder usage, both standalone and in pipelines.
- **Scaling and Feature Selection**: MinMaxScaler and SelectKBest for scaling and feature importance.
- **Machine Learning Pipelines**: Building complete pipelines combining preprocessing and modeling (e.g., DecisionTreeClassifier), with automated hyperparameter tuning using GridSearchCV.
- **Custom Model Implementation**: A simple linear regression model implemented from scratch.
- **Model Prediction**: Prediction workflows both using pipelines and manual transformation steps for new sample data.

## Notable Notebooks
- `predict-using-pipeline.ipynb`: Demonstrates making predictions using a saved pipeline.
- `predict-without-pipeline.ipynb`: Shows manual preprocessing and prediction steps without a pipeline.
- `titanic-using-pipeline.ipynb` and `titanic-without-using-pipeline.ipynb`: Two approaches to Titanic survival prediction.
- `Model.ipynb`: Custom linear regression model implementation.
- `ModelFromScratch.ipynb`: Custom linear regression model implementation.
- `other_multiple_notebooks`: Step-by-step processes covering loading, EDA, preprocessing, and modeling.
- Additional notebooks covering imputation strategies, feature engineering, and dataset-specific analyses.

## How to Use This Project
1. Clone or download this repository.
2. Ensure all datasets (`train.csv`, `placement.csv`, `wine_data.csv`, `cars.csv`, `covid_toy.csv`, `Social_Network_Ads.csv`, `weight-height.csv`) are in the appropriate folders as used in notebooks.
3. Install required Python packages:
4. Run desired notebooks sequentially to explore data, preprocess, train models, and make predictions.
5. For prediction notebooks, ensure model artifacts (`pipe.pkl`, encoder `.pkl` files, classifier `.pkl`) are present in the specified directories.

## Dependencies
- Python 3.x
- numpy
- pandas
- scikit-learn
- matplotlib
- seaborn

This project reflects a hands-on journey through practical data science techniques and best practices with a focus on real-world datasets and predictive modeling.

