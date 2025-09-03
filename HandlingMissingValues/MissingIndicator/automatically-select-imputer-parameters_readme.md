



## Overview
This notebook shows how to perform automated hyperparameter selection for imputation strategies using pipelines and GridSearchCV in scikit-learn. It works with the Titanic dataset.

## Contents
- Loads Titanic data from `train.csv`
- Constructs preprocessing pipelines with numerical and categorical imputation
- Uses GridSearchCV to select imputer parameters and classifier strength
- Shows best scores and parameters

## Dataset Columns
- PassengerId
- Survived
- Pclass
- Name
- Sex
- Age
- SibSp
- Parch
- Ticket
- Fare
- Cabin
- Embarked

## Requirements
- pandas
- numpy
- scikit-learn

## Usage
1. Confirm `train.csv` is present.
2. Run notebook to see pipeline creation, hyperparameter grid setup, and search results.

## Example Tasks
- Automatic imputation strategy selection
- Model building with parameter optimization

