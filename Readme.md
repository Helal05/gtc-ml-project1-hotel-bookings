# Hotel Bookings Data Cleaning & Preprocessing.

## Project Overview

This is the project for cleaning and preparing hotel booking data to be used for building a machine learning model for hotel booking cancellations. The raw data includes NA values as well as outliers and several columns, which require reformatting or encoding.

The main objective here is not to model but to have a clean and tidy data with which to model on later.

## What I Did

### Phase 1: Exploratory Data Analysis (EDA) & Data Quality Report

- Loaded the raw dataset and explored it with summary statistics (.describe(), .info()).

- Identified and visualized missing values using a summary table and a missing data heatmap.

- Detected outliers in key columns like adr (average daily rate) and lead_time using boxplots and statistical methods.

- Main Data Quality Issues Documented: High percentage of missing values in company (~94.3%) and agent (~13.7%) columns, a small number of missing values in country and children, and the presence of outliers in adr (including negative values and extremely high values).


### Phase 2: Data Cleaning & Imputation

- company and agent: Missing values were replaced with 0 to represent "None" or "Not applicable".

- country: Missing values were imputed with the mode (most frequent country).

- children: The few missing values were imputed with the median.

- Removed duplicate rows.

- Outliers: Extreme values in the adr (Average Daily Rate) column were capped. Values below 0 were set to 0, and values above a certain threshold (e.g., 1000) were winsorized/capped to prevent skewing the model.

- Ensured correct data types for all columns.

### Phase 3: Feature Engineering & Preprocessing

Created new features to provide more signal for the model:

- total_guests: Sum of adults, children, and babies.

- total_nights: Sum of stays_in_weekend_nights and stays_in_week_nights.

- is_family: A binary flag (1/0) indicating if the booking includes children or babies.

- One-Hot Encoding: Applied to low-cardinality categorical features (e.g., meal, market_segment, deposit_type).

- Frequency Encoding: Applied to high-cardinality features like country to avoid creating too many dummy variables. Infrequent categories were grouped into an "Other" group.

- Removed columns that give information unavailable at prediction time (reservation_status and reservation_status_date)

- The final cleaned dataset was split into training and testing sets (test_size=0.2, random_state=42) to prepare for machine learning modeling.


## Technologies Used

1-Python

2-Pandas (Data manipulation and analysis)

3-NumPy (Numerical computations)

4-Matplotlib & Seaborn (Data visualization)

5-Scikit-learn (Train-test split)

## How to Use

1. Download the cleaned CSV files to start building machine learning models.

2. Review or modify the notebook to understand or adjust the data cleaning process.

## Future Work

- Build predictive models for booking cancellation using the clean data.

- Tune preprocessing steps based on model feedback for better predictions.