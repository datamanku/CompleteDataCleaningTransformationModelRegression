



## Overview
This notebook demonstrates how to load a pre-trained machine learning pipeline and use it to make predictions on new data inputs.

## Contents
- Loads a serialized pipeline object (`pipe.pkl`) using pickle
- Prepares a sample user input array for prediction
- Uses the loaded pipeline to perform prediction in one step

## Requirements
- Python 3.x
- numpy
- scikit-learn (for pipeline if modification needed)
- pickle (standard Python library)

## Usage
1. Place `pipe.pkl` (serialized pipeline) in the working directory.
2. Modify or provide sample input in the specified format.
3. Run the prediction cell to get output (class label or probability).

## Input Format
- Input should be a NumPy array with shape `(1, 7)` corresponding to features:
  - Pclass, Sex, Age, SibSp, Parch, Fare, Embarked



