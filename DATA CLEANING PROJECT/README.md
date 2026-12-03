# Layoffs Data Cleaning with SQL

## Project Overview

This project focuses on cleaning and preparing a layoffs dataset using MySQL.

The goal is to transform raw, inconsistent data into a more structured and reliable dataset that can be used for further analysis.

## Tools Used

- MySQL
- MySQL Workbench
- SQL

## Data Cleaning Process

The project follows four main data-cleaning steps:

### 1. Removing Duplicates

- Used `ROW_NUMBER()` and `PARTITION BY` to identify duplicate records.
- Created a separate staging table to preserve the original dataset.
- Removed additional duplicate records.

### 2. Standardizing Data

- Used `TRIM()` to remove unwanted spaces.
- Standardized inconsistent industry names.
- Cleaned country names and removed trailing punctuation.
- Converted text-based dates into the DATE data type using `STR_TO_DATE()`.

### 3. Handling NULL and Blank Values

- Identified missing values using `IS NULL`.
- Converted blank industry values into NULL.
- Used a self-join approach to investigate missing industry information.
- Filled missing industry values when a consistent value was available for the same company.
- Removed records where both total layoffs and percentage laid off were missing.

### 4. Final Cleanup

- Removed the temporary `row_num` column.
- Retrieved and inspected the final cleaned dataset.

## SQL Concepts Practised

- Common Table Expressions (CTEs)
- Window Functions
- `ROW_NUMBER()`
- `PARTITION BY`
- `DISTINCT`
- `TRIM()`
- `LIKE`
- `UPDATE`
- `DELETE`
- `SELF JOIN`
- `STR_TO_DATE()`
- `ALTER TABLE`

## Repository Contents

- `layoffs_data_cleaning.sql` – SQL queries used throughout the data-cleaning process.

## Project Outcome

The project demonstrates the application of SQL techniques to identify duplicates, standardize inconsistent values, investigate missing information, and prepare a dataset for further analysis.
