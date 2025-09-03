



## Overview
This notebook shows step-by-step prediction without using a full pipeline, by individually transforming categorical variables and feeding transformed data to a trained classifier.

## Contents
- Loads serialized objects for OneHotEncoder for 'Sex' and 'Embarked'
- Loads trained classifier model separately
- Accepts user input and applies transformations manually
- Concatenates numerical and encoded features
- Makes a prediction using the trained classifier

## Requirements
- Python 3.x
- numpy
- scikit-learn
- pickle

## Usage
- Place serialized files (ohe_sex.pkl, ohe_embarked.pkl, clf.pkl) in models/ folder.
- Modify or provide the input array as shown.
- Run code to transform features and predict class label.

## Input Format
- Features: Pclass, Sex, Age, SibSp, Parch, Fare, Embarked



