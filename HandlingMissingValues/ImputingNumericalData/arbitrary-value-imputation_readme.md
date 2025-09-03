



## Overview
This notebook demonstrates arbitrary value imputation on the Titanic toy dataset using sklearn and pandas. It introduces new values (such as 99, -1, 999, -1) for missing numerical data as an alternative to standard imputation methods.

## Contents
- Loads data from `titanic_toy.csv`
- Applies arbitrary values to missing entries
- Compares feature distributions and relationships before and after imputation
- Displays covariance and correlation matrices

## Dataset Columns
- Age
- Fare
- Family
- Survived
- Age_99
- Age_minus1
- Fare_999
- Fare_minus1

## Requirements
- pandas
- numpy
- matplotlib
- scikit-learn

## Usage
1. Place `titanic_toy.csv` in the working directory.
2. Run the notebook cells for various imputation demonstrations and feature analysis.

## Example Tasks
- Impute missing values with arbitrary constants
- Analyze changes in statistical relationships due to imputation

