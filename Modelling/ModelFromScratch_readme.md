


## Overview
This notebook implements a custom simple linear regression model from scratch using numpy and pandas. It includes model fitting and prediction methods.

## Contents
- Defines a class `MyLR` with methods:
  - `fit`: calculates slope (m) and intercept (b) manually using formula
  - `predict`: applies learned linear equation to input
- Loads dataset `placement.csv`
- Demonstrates model usage with example data

## Dataset Columns
- cgpa
- package

## Requirements
- numpy
- pandas

## Usage
1. Place `placement.csv` file in the working directory.
2. Instantiate and train `MeraLR` model using `.fit()` method.
3. Use `.predict()` method to generate predictions on new data.
