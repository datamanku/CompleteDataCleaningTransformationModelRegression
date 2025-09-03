


## Overview
This notebook covers working with dates and times using pandas, demonstrating how to parse, extract, and manipulate temporal data from CSV files.

## Contents
- Loads order and message data from `orders.csv` and `messages.csv`
- Parses dates and timestamps
- Extracts date components: year, month, day, weekday, week number, quarter, semester
- Identifies weekends and generates readable labels for time columns
- Handles time formatting and extraction from datetime values

## Dataset Columns
### orders.csv
- date
- product_id
- city_id
- orders

### messages.csv
- date
- msg

## Requirements
- pandas
- numpy

## Usage
1. Place both `orders.csv` and `messages.csv` files in the working directory.
2. Run all cells to extract date parts, time parts, and produce feature engineering outputs for both datasets.

## Example Tasks
- Parse and convert string dates to datetime objects
- Add new features (year, month number, month name, day, weekday, weekend flag, week, quarter, semester)
- Extract time components (hour, minute, second) from message timestamps

