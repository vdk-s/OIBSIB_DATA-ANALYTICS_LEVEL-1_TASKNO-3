New York Airbnb Data Cleaning Project
📌 Project Overview

This project focuses on cleaning and preparing the New York City Airbnb 2019 dataset for analysis and machine learning tasks. The goal is to handle missing values, correct data types, remove inconsistencies, and produce a clean, usable dataset suitable for further Exploratory Data Analysis (EDA) or modeling.

Dataset used: AB_NYC_2019.csv
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

📂 Dataset Description

The dataset contains information about Airbnb listings in New York City, including:

Listing details (name, room type, price)

Host information

Location details

Reviews and availability data

Rows: ~48,000
Columns: 16
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
🛠️ Tools & Libraries Used

Python

Pandas

NumPy
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
🔍 Data Cleaning Steps Performed

Data Loading

Loaded the dataset using pandas.read_csv()

Verified successful loading using df.head(), df.shape(), and df.info()

Understanding the Data

Checked column names and data types

Identified missing values using df.isna().sum()

Handling Missing Values

Filled missing values in the name column with "Not Available"

Analyzed missing values in last_review (datetime column)

Ensured reviews_per_month contained valid numerical values

Data Type Validation

Verified numeric, categorical, and datetime columns

Ensured last_review was in datetime64[ns] format

Outlier & Value Checks

Analyzed price distribution using describe()

Removed invalid price values (e.g., zero-priced listings)

Final Verification

Rechecked missing values after cleaning

Confirmed dataset integrity using df.info()

Exporting Cleaned Data

Saved the cleaned dataset as:

AB_NYC_2019_cleaned.xslx
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
✅ Final Output

A fully cleaned and structured dataset

Ready for:

Exploratory Data Analysis (EDA)

Data visualization

Machine learning models
