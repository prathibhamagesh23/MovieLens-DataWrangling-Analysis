# MovieLens-DataWrangling-Analysis

A comprehensive data preprocessing and wrangling project developed in R using movie metadata and ratings datasets from Kaggle.

This project focuses on transforming raw and untidy movie datasets into a clean, structured, and analysis-ready format through preprocessing, feature engineering, data transformation, missing value handling, and outlier treatment techniques.

---

## Project Overview

The objective of this project is to demonstrate practical data wrangling workflows using real-world datasets.

The project includes:
- Data importing and inspection
- Data merging and integration
- Cleaning untidy datasets
- Handling missing and inconsistent values
- Data type conversions
- Factor labeling and ordering
- Outlier detection and treatment
- Feature engineering
- Data transformation and normalization
- Visualization of preprocessing results

---

## Datasets Used

### Dataset 1 — movies_metadata.csv
Contains detailed movie information including:
- Budget
- Revenue
- Genres
- Release dates
- Languages
- Popularity
- Production companies
- Ratings metadata

### Dataset 2 — ratings_small.csv
Contains:
- User ratings
- Movie IDs
- User IDs
- Rating timestamps

---

## Dataset Source

Kaggle Movie Dataset

https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset

---

## Technologies Used

### Programming Language
- R

### Libraries
- dplyr
- tidyr
- readr
- stringr
- ggplot2
- gridExtra

---

## Key Data Wrangling Tasks

### Data Import & Inspection
- Imported CSV datasets
- Checked structures and dimensions
- Inspected column names and variable types

### Data Cleaning
- Removed redundant columns
- Cleaned non-numeric IDs
- Converted variables into proper formats
- Removed duplicate records

### Data Type Conversion
- Character → Factor
- Character → Numeric
- Character → Integer
- Date formatting conversions

### Tidy Data Processing
- Restructured untidy data
- Simplified complex categorical fields
- Standardized text-based variables

### Missing Value Handling
- Mean imputation for numeric columns
- Mode imputation for categorical columns
- Missing value validation and verification

### Feature Engineering
Created a new variable:
- `profit = revenue - budget`

### Outlier Treatment
Applied outlier capping techniques on:
- Revenue
- Budget
- Popularity
- Vote count
- Profit

### Data Transformation
Applied logarithmic transformations to:
- Reduce skewness
- Normalize distributions
- Improve analytical readiness

---

## Visualizations

The project includes:
- Before vs after histograms
- Outlier comparison plots
- Distribution transformation visualizations
- Comparative preprocessing graphs

---
