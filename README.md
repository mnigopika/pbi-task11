# 🚗 Automobile Data Cleaning & Transformation | Power BI

<p align="center">
  **Turning raw automobile data into a clean, analysis-ready Power BI model**
</p>


---

## 📌 Project Overview

This project focuses on cleaning, transforming and preparing an automobile dataset using **Microsoft Power BI**. The goal is to convert raw vehicle information into a consistent, analysis-ready dataset and create useful measures for comparing automobile specifications and prices.

The workflow uses **Power Query** for data cleaning and transformation, feature engineering for technical comparisons, and **DAX** for calculating key performance metrics.

## 🎯 Objectives

- Clean inconsistent and missing values in the automobile dataset.
- Apply conditional logic in Power Query for missing-value imputation.
- Correct column data types and prepare fields for analysis.
- Create engineered features to support technical vehicle comparisons.
- Build DAX measures for average vehicle price, horsepower, engine size and highway mileage.
- Deliver a clean automobile data model in Power BI.

## 📂 Dataset Details

| Detail | Description |
|---|---|
| Dataset | Automobile Data |
| Source file | `Automobile_data - Automobile_data.csv` |
| Records | 205 |
| Columns | 26 |
| Tool | Microsoft Power BI |
| Data preparation | Power Query |
| Calculations | DAX |

### Dataset columns

The dataset contains vehicle details such as:

- **Vehicle information:** `make`, `fuel-type`, `aspiration`, `body-style`, `num-of-doors`
- **Engine specifications:** `engine-type`, `engine-size`, `num-of-cylinders`, `horsepower`, `peak-rpm`
- **Dimensions and weight:** `wheel-base`, `length`, `width`, `height`, `curb-weight`
- **Performance:** `city-mpg`, `highway-mpg`, `compression-ratio`
- **Pricing and risk:** `price`, `symboling`, `normalized-losses`

## 🧹 Data Cleaning & Transformation

Data preparation is performed in **Power Query Editor**.

### 1. Missing-value identification

The source dataset uses `?` as a missing-value marker in several columns. These values need to be converted into proper null values before applying imputation.

| Column | Missing markers (`?`) |
|---|---:|
| normalized-losses | 41 |
| num-of-doors | 2 |
| bore | 4 |
| stroke | 4 |
| horsepower | 2 |
| peak-rpm | 2 |
| price | 4 |
| **Total** | **59** |

### 2. Missing-value imputation

A conditional approach can be used to handle missing values appropriately:

- **Numerical columns:** use a suitable statistic such as the median.
- **Categorical columns:** use the mode (most frequent value).
- **Price and other important analysis fields:** check missing records carefully and apply a suitable imputation or exclusion rule based on the analysis requirement.

> The `?` marker should first be replaced with `null`. Imputation should be applied only after the affected columns have the correct data types.

### 3. Data type correction

Convert columns into suitable data types before calculations:

| Data type | Example columns |
|---|---|
| Text | make, fuel-type, body-style, drive-wheels |
| Whole number | symboling, curb-weight, engine-size, city-mpg, highway-mpg |
| Decimal number | wheel-base, length, width, height, bore, stroke |
| Numeric price/performance | price, horsepower, peak-rpm, normalized-losses |

### 4. Data validation

- Check for remaining null values.
- Verify numeric conversions.
- Review unusual or invalid values.
- Check duplicate records.
- Confirm that important analysis columns are ready for DAX calculations.

## ⚙️ Feature Engineering

Feature engineering helps make technical comparisons between vehicles easier.

Derived fields can be created from existing automobile specifications in Power Query. These engineered features should support comparisons across vehicle types, engine specifications, dimensions and performance.

## 📊 DAX Measures

The following measures are used for the key automobile metrics. They assume the Power BI table is named `Automobile_data`.

### Average Price

```dax
Avg Price =
AVERAGE(Automobile_data[price])
```

### Average Horsepower

```dax
Avg Horsepower =
AVERAGE(Automobile_data[horsepower])
```

### Average Engine Size

```dax
Avg Engine Size =
AVERAGE(Automobile_data[engine-size])
```

### Average Highway MPG

```dax
Avg Highway MPG =
AVERAGE(Automobile_data[highway-mpg])
```

> **Note:** Ensure these four columns are converted to numeric data types in Power Query. If your Power BI table has a different name, replace `Automobile_data` in the formulas with your actual table name.


<img width="1361" height="679" alt="Screenshot 2026-12-03 111049" src="https://github.com/user-attachments/assets/4db65443-381a-461b-8faa-5d06ddff2cf5" />


## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Data modelling and reporting |
| Power Query Editor | Data cleaning and transformation |
| DAX | Measures and calculations |
| CSV | Raw dataset format |

## 📁 Project Files

| File | Description |
|---|---|
| `Automobile_data - Automobile_data.csv` | Original automobile dataset |
| `automobile.pbix` | Power BI project file |
| `README.md` | Project documentation |

## 🚀 Workflow

```text
Raw Automobile Dataset
          |
          ▼
    Import into Power BI
          |
          ▼
    Power Query Editor
          |
          ▼
  Missing Value Identification
          |
          ▼
 Conditional Imputation
          |
          ▼
   Data Type Correction
          |
          ▼
    Feature Engineering
          |
          ▼
       DAX Measures
          |
          ▼
   Clean Automobile Model
```

## 💡 Key Learning Outcomes

- Understanding data quality issues in real-world datasets.
- Handling missing values using conditional logic.
- Applying data transformation techniques in Power Query.
- Creating useful derived features for technical comparisons.
- Writing DAX measures using `AVERAGE()`.
- Preparing structured data for Power BI analysis.

## 👨‍💻 Project Information

**Project:** Week 11 – Automobile Data Cleaning & Transformation  
**Platform:** Microsoft Power BI  
**Focus:** Data Cleaning | Power Query | Feature Engineering | DAX

---

<p align="center">
  **🚘 Clean Data. Better Comparisons. Smarter Insights.**
</p>
