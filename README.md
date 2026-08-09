# CodeAlpha Internship – Task 2

# Exploratory Data Analysis of E-Commerce Sales

## Project Overview

This project performs Exploratory Data Analysis (EDA) on an e-commerce sales dataset containing 5,000 records.

The analysis focuses on understanding the dataset structure, checking data quality, identifying trends and patterns, analyzing relationships between variables, detecting potential anomalies, and generating meaningful business insights.

## Project Objectives

- Understand the structure and characteristics of the dataset
- Check missing values and duplicate records
- Identify potential data-quality issues and anomalies
- Analyze revenue by product category
- Analyze revenue by region
- Understand customer payment preferences
- Study relationships between numerical variables
- Analyze monthly revenue trends
- Examine revenue distribution
- Detect potential revenue outliers
- Generate meaningful business insights

## Dataset

The dataset contains e-commerce sales information including:

- Order date
- Product category
- Region
- Quantity
- Unit price
- Discount
- Delivery days
- Customer rating
- Payment method
- Revenue

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- VS Code

## Exploratory Data Analysis

The following analyses were performed:

### 1. Dataset Exploration
- Dataset shape
- First few records
- Data types
- Statistical summary
- Missing value analysis
- Duplicate record analysis

### 2. Data Preparation
- Converted order dates into datetime format
- Examined date range
- Explored categorical variables

### 3. Data Quality Analysis
The following variables were checked for invalid values:

- Quantity
- Unit price
- Discount
- Delivery days
- Customer rating
- Revenue

### 4. Revenue Analysis
Revenue was analyzed by:
- Product category
- Region
- Month

### 5. Customer Analysis
Customer behavior was explored through:
- Payment method usage
- Customer ratings

### 6. Relationship Analysis
Relationships between numerical variables were analyzed using:
- Scatter plots
- Correlation matrix

### 7. Outlier Analysis
The IQR method was used to identify potential revenue outliers.

## Key Findings

- **Electronics** generated the highest total revenue of **1,829,899.22**.
- The **West** region generated the highest revenue of **1,345,582.16**.
- **Card** was the most commonly used payment method with **2,270 orders**.
- **Beauty** had the highest average customer rating at approximately **3.01**.
- Quantity had a moderate positive correlation with revenue (**0.624**).
- Unit price had the strongest positive correlation with revenue (**0.678**).
- Discount had a weak negative correlation with revenue (**-0.139**).
- **67 potential revenue outliers** were identified using the IQR method.
- The dataset contains a potential date-range anomaly because the monthly analysis extends from **2022 to 2035**.

## Project Structure

```text
codealpha_ecommerce_EDA/
│
├── dataset/
│   └── ecommerce_sales_analytics_5000.csv
│
├── notebooks/
│   └── ECommerce_EDA.ipynb
│
├── README.md
└── requirements.txt