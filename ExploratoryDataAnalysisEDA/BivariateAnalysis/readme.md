

## Overview
This notebook demonstrates data analysis using pandas and seaborn, working with multiple datasets loaded via seaborn and from CSV files. It provides previews of the tips, iris, and flights datasets, as well as the Titanic dataset.

## Contents
- Loads and previews:
    - `tips` dataset (seaborn)
    - `iris` dataset (seaborn)
    - `flights` dataset (seaborn)
    - Titanic data from `train.csv`
- Displays sample rows and structure for each dataset

## Requirements
- pandas
- seaborn

## Usage
1. Ensure seaborn is installed for loading example datasets.
2. Place `train.csv` in the directory for Titanic analysis.
3. Run all cells for previews of multiple datasets.

## Datasets Used
- tips (`total_bill`, `tip`, `sex`, `smoker`, `day`, `time`, `size`)
- iris (`sepal_length`, `sepal_width`, `petal_length`, `petal_width`, `species`)
- flights (`year`, `month`, `passengers`)
- Titanic (`PassengerId`, `Survived`, `Pclass`, `Name`, `Sex`, `Age`, `SibSp`, `Parch`, `Ticket`, `Fare`, `Cabin`, `Embarked`)
