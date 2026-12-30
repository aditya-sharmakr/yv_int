# Yv_int - Week 1: Data Gathering, Cleaning and Preprocessing

## Overview
This project cleans and preprocesses a real estate dataset so that it can be used for further analysis.

## Dataset
Melbourne Housing Snapshot (Kaggle, by dansbecker) with 13,580 rows and 21 columns, such as price, rooms, land size, building area, year built and location.

## Folder: week1
- `melb_data.csv`: original raw data
- `data_cleaning.ipynb`: cleaning code
- `cleaned_data.csv`: final cleaned data

## Problems Found
- 13,256 missing values in BuildingArea, YearBuilt, CouncilArea and Car
- Invalid values: building area of 0 and year built of 1196
- Outliers in Price, Landsize and BuildingArea

## Steps Performed
1. Explored the data and counted missing values
2. Marked invalid values as missing
3. Flagged outliers using the IQR method
4. Filled numeric values with the median and CouncilArea with "Unknown"
5. Corrected data types (date, text and integer)
6. Applied min-max scaling
7. Created a histogram, box plot and bar chart

## Result
The cleaned dataset has 13,580 rows, 30 columns and no missing values.

## Tools Used
Python, Pandas, NumPy, Matplotlib, Jupyter Notebook
