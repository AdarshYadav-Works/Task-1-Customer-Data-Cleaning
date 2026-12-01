# Task 1 – Customer Data Cleaning and Preprocessing

## Project Overview

This project focuses on cleaning and preprocessing a customer personality analysis dataset using Python and Pandas. The objective is to improve data quality, consistency, and reliability for further analysis.

## Tools and Technologies

- Python
- Pandas
- Google Colab
- GitHub

## Dataset Information

- Dataset: Customer Personality Analysis
- Total records: 2,240
- Original columns: 29
- Source: [Kaggle – Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)

## Data Cleaning Process

### 1. Data Exploration

- Loaded the tab-separated dataset using Pandas.
- Examined dataset dimensions, column names, data types, and descriptive statistics.
- Identified missing values and inconsistent categorical values.

### 2. Missing Value Treatment

- Identified 24 missing values in the Income column.
- Replaced missing values using the median income of 51,381.5.
- Selected median imputation to reduce the influence of extreme income values.

### 3. Duplicate Detection

- Checked for duplicate records.
- Verified customer ID uniqueness.
- No duplicate records or duplicate customer IDs were found.

### 4. Categorical Data Standardization

- Identified unusual marital status categories: Alone, Absurd, and YOLO.
- Grouped these seven records under the category Other.
- Preserved original values in the Marital_Status_Original column for transparency.

### 5. Date Format Standardization

- Converted Dt_Customer into datetime format.
- Verified that all customer enrollment dates were valid.

### 6. Outlier Investigation

- Examined the income distribution and identified an extreme income value of 666,666.
- Retained the original value because there was insufficient evidence to classify it as incorrect.

## Before and After Data Quality Report

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Total Records | 2,240 | 2,240 |
| Total Columns | 29 | 30 |
| Missing Income Values | 24 | 0 |
| Duplicate Records | 0 | 0 |
| Duplicate Customer IDs | 0 | 0 |
| Invalid Dates | 0 | 0 |

The additional column preserves the original marital status values.

## Key Achievements

- Resolved 100% of missing values.
- Retained 100% of customer records.
- Improved categorical data consistency.
- Standardized customer enrollment dates.
- Preserved original information for traceability.
- Generated a cleaned dataset for further analysis.

## Repository Files

| File | Description |
|---|---|
| marketing_campaign.csv | Original raw dataset |
| cleaned_marketing_campaign.csv | Cleaned and preprocessed dataset |
| Task_1_Customer_Data_Cleaning.ipynb | Python notebook containing the cleaning workflow |
| README.md | Project documentation |

## How to Run

1. Download the original dataset and Python notebook.
2. Open the notebook in Google Colab.
3. Upload marketing_campaign.csv to the Colab environment.
4. Run the notebook cells in sequence.
5. Generate the cleaned dataset.

## Conclusion

The customer dataset was successfully cleaned and validated without losing any customer records. The resulting dataset contains no missing values, duplicate records, or invalid dates and is ready for further exploratory data 
analysis and customer segmentation.

## Learning Outcomes

Through this task, I gained practical experience in data exploration, missing value treatment, duplicate detection, categorical standardization, outlier investigation, and data quality validation.
## Screenshots and Execution Evidence

### 1. Original Dataset Preview

![Dataset Preview](dataset_preview.png)

### 2. Missing Values Before Cleaning

![Missing Values](missing_values.png)

### 3. Duplicate Detection

![Duplicate Check](duplicate_check.png)

### 4. Missing Value Treatment

![Missing Value Treatment](missing_value_treatment.png)

### 5. Final Data Quality Report

![Final Quality Report](final_quality_report.png)
