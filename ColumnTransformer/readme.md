

## Overview
This notebook demonstrates data preprocessing techniques on a toy COVID-19 dataset using pandas and scikit-learn. It covers handling missing values and encoding categorical features.

## Contents
- Loads a sample COVID-19 dataset from `covid_toy.csv`
- Uses `SimpleImputer` for missing data imputation
- Applies `OneHotEncoder` and `OrdinalEncoder` for converting categorical columns
- Previews the dataset and its main features

## Dataset Columns
- age
- gender
- fever
- cough
- city
- has_covid

## Requirements
- pandas
- numpy
- scikit-learn

## Usage
1. Place `covid_toy.csv` in the notebook's working directory.
2. Run all cells in sequence to see preprocessing steps and resulting DataFrame outputs.

## Example Tasks
- Impute missing fever values
- Encode features such as gender, cough, city
- Prepare data for machine learning tasks


