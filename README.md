# Decodelabs---Internships-
# Project 1: Data Cleaning & Preparation

## 📌 Project Overview

This project focuses on cleaning and preparing a raw e-commerce dataset for further data analysis.

The project was completed as part of the **Decodelab Data Analytics Internship – Project 1**.

The main goal was to transform the raw dataset into a clean, consistent, and analysis-ready dataset by identifying and handling missing values, checking for duplicate records, validating data types, and checking the consistency of numerical variables.

---

## 🎯 Project Objectives

The objectives of this project were to:

- Identify missing values in the dataset.
- Handle missing values appropriately.
- Check for duplicate records.
- Verify and correct data formats.
- Validate numerical data.
- Check consistency between related variables.
- Produce a clean and analysis-ready dataset.

---

## 📊 Dataset Description

The dataset is an e-commerce transaction dataset containing **1,200 records and 14 variables**.

### Variables

| Variable | Description |
|---|---|
| OrderID | Unique identification number for each order |
| Date | Date the order was placed |
| CustomerID | Unique identification number for each customer |
| Product | Product purchased |
| Quantity | Number of units purchased |
| UnitPrice | Price per unit of the product |
| ShippingAddress | Customer's shipping address |
| PaymentMethod | Payment method used for the order |
| OrderStatus | Current status of the order |
| TrackingNumber | Shipment tracking number |
| ItemsInCart | Number of items in the customer's cart |
| CouponCode | Coupon or promotional code used |
| ReferralSource | Source through which the customer was referred |
| TotalPrice | Total price of the order |

---

## 🔍 Data Quality Assessment

The raw dataset was examined to identify common data quality issues.

### 1. Missing Values

The initial dataset contained missing values in the `CouponCode` column.

- Total records: **1,200**
- Missing `CouponCode` values: **309**

The missing values were handled by replacing them with:

`No Coupon`

This was considered appropriate because a missing coupon code indicates that no coupon was applied to the order.

### 2. Duplicate Records

The dataset was checked for duplicate records.

- Duplicate rows found: **0**

Therefore, no records were removed due to duplication.

### 3. Data Types and Formatting

The variables were reviewed to ensure that the appropriate data types and formats were used.

The following were checked:

- Dates
- Numerical variables
- Categorical/text variables
- Currency and price-related values

### 4. Data Consistency

The relationship between `Quantity`, `UnitPrice`, and `TotalPrice` was checked.

The expected relationship was:

**TotalPrice = Quantity × UnitPrice**

The values were found to be consistent.

---

## 🛠️ Data Cleaning Process

The following steps were carried out during the cleaning process:

### Step 1: Data Inspection

The raw dataset was loaded and inspected to understand its structure, variables, and data quality.

### Step 2: Missing Value Identification

Each column was checked for missing values.

The `CouponCode` column contained **309 missing values**.

### Step 3: Missing Value Treatment

The missing `CouponCode` values were replaced with **"No Coupon"**.

### Step 4: Duplicate Check

The dataset was checked for duplicate records.

No duplicate rows were identified.

### Step 5: Data Format Validation

The date, numerical, and categorical variables were reviewed to ensure appropriate formatting.

### Step 6: Numerical Validation

The `TotalPrice` variable was checked against `Quantity × UnitPrice` to ensure consistency.

### Step 7: Final Dataset

After the cleaning process, the final dataset was saved as a cleaned and analysis-ready dataset.

---

## 📈 Final Data Quality Summary

| Data Quality Check | Result |
|---|---|
| Total Records | 1,200 |
| Total Variables | 14 |
| Missing Values Before Cleaning | 309 |
| Missing Values After Cleaning | 0 |
| Duplicate Rows | 0 |
| Data Consistency | Verified |
| Final Dataset Status | Analysis-ready |

---

## 📁 Project Files

### `data/raw_dataset.xlsx`

This file contains the original dataset provided for the project before cleaning.

### `data/cleaned_dataset.xlsx`

This file contains the cleaned and analysis-ready dataset after the data cleaning process.

---

## 🧰 Tools Used

- Microsoft Excel
- Data Cleaning Techniques
- Data Validation
- GitHub

---

## 💡 Key Findings

The major data quality issue identified in the raw dataset was missing information in the `CouponCode` column.

A total of **309 missing coupon codes** were identified and replaced with **"No Coupon"**.

The dataset contained **no duplicate rows**, and the relationship between `Quantity`, `UnitPrice`, and `TotalPrice` was verified to be consistent.

After cleaning, the dataset contained **1,200 records with 14 variables and no missing values**, making it suitable for further data analysis.

---

## 👤 Author

**Vivian Chinelo**

**Data Analytics Intern**

**Decodelab – Project 1: Data Cleaning & Preparation**
