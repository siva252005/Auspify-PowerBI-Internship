# Task 1 – Netflix Data Preparation & Validation

## 1. Project Overview

**Internship:** Power BI Internship – Auspify Technologies  
**Task:** Task 1 – Data Preparation  
**Dataset:** Netflix Movies and TV Shows Dataset  
**Tool:** Microsoft Power BI Desktop

### Objective

The objective of this task was to import, inspect, clean, transform, and validate the Netflix Movies and TV Shows dataset using Power BI and Power Query.

The task focused on establishing a clean and reliable dataset for further dashboard development and business intelligence analysis.

---

## 2. Dataset Information

The Netflix dataset contains information about movies and TV shows available on the Netflix platform.

| Attribute | Details |
|---|---|
| Dataset Name | Netflix Movies and TV Shows |
| File Format | CSV |
| Total Records | 8,790 |
| Total Columns | 10 |
| Source Tool | CSV Dataset |
| Processing Tool | Power BI Desktop |

### Dataset Columns

| Column Name | Description |
|---|---|
| show_id | Unique content identifier |
| type | Movie or TV Show |
| title | Content title |
| director | Director name |
| country | Country of production |
| date_added | Date added to Netflix |
| release_year | Original release year |
| rating | Content maturity rating |
| duration | Movie duration or TV show seasons |
| listed_in | Content categories and genres |

---

## 3. Tools and Technologies

- **Microsoft Power BI Desktop:** Dataset loading, inspection, and validation.
- **Power Query Editor:** Data cleaning and transformation.
- **DAX:** Data validation and analytical measures.
- **CSV:** Source dataset format.

---

## 4. Data Preparation Workflow

### Step 1 – Data Import and Inspection

Imported the Netflix CSV dataset into Power BI Desktop.

Opened Power Query Editor to inspect:
- Dataset structure.
- Column names.
- Available records.
- Data values and formats.

### Step 2 – Data Quality Analysis

Enabled the following Power Query features:

- Column Quality
- Column Distribution
- Column Profile

These features were used to examine the dataset and understand the distribution and quality of column values.

### Step 3 – CSV Parsing Correction

During data import, a CSV parsing issue was identified involving an embedded line break inside a quoted title.

To correct this issue, the Power Query M source code was updated to use:

```powerquery
QuoteStyle = QuoteStyle.Csv
```

This allows quoted CSV fields containing line breaks to be interpreted correctly.

### Step 4 – Data Type Validation

Reviewed the columns and applied appropriate data types.

| Column | Assigned Data Type |
|---|---|
| show_id | Text |
| type | Text |
| title | Text |
| director | Text |
| country | Text |
| date_added | Date |
| release_year | Whole Number |
| rating | Text |
| duration | Text |
| listed_in | Text |

**Important:** The duration column was retained as Text because it contains both movie duration information and TV show season information.

### Step 5 – Table Validation

Loaded the prepared dataset into Power BI.

Verified:
- Dataset record count.
- Table structure.
- Column names.
- Data availability.

### Step 6 – Data Model Inspection

Reviewed the Power BI Model View.

Confirmed that the prepared dataset was loaded as a single table without creating unnecessary relationships.

---

## 5. DAX Measures

Created the following DAX measures to validate the dataset.

### 5.1 Total Titles

Calculates the total number of records in the dataset.

```dax
Total Titles =
COUNTROWS(Netflix_Dataset)
```

**Result:** 8,790

### 5.2 Unique Titles

Calculates the number of unique content identifiers using the show_id column.

```dax
Unique Titles =
DISTINCTCOUNT(Netflix_Dataset[show_id])
```

**Result:** 8,790

### 5.3 Duplicate IDs

Calculates the difference between the total record count and unique identifier count.

```dax
Duplicate IDs =
[Total Titles] - [Unique Titles]
```

**Result:** 0

---

## 6. Data Validation Results

After completing the preparation process, the following validation results were obtained.

| Validation Metric | Result |
|---|---:|
| Total Titles | 8,790 |
| Unique Titles | 8,790 |
| Duplicate IDs | 0 |

### Validation Summary

- All 8,790 records were loaded into Power BI.
- All 8,790 records had unique show_id identifiers.
- No duplicate show_id identifiers were identified.
- The dataset structure and data types were reviewed.
- The prepared dataset was successfully loaded into Power BI.

**Note:** Unique show_id identifiers do not necessarily mean every content title is unique.

---

## 7. Screenshots and Evidence

The following screenshots document the completed data preparation workflow.

| Screenshot | Description |
|---|---|
| 01_PowerQuery.png | Power Query Editor |
| 02_DataQuality.png | Data Quality Analysis |
| 03_CSV_Fix.png | CSV Parsing Correction |
| 04_DataTypes.png | Data Type Validation |
| 05_TableView.png | Power BI Table View |
| 06_ModelView.png | Power BI Model View |
| 07_Validation.png | Validation Dashboard |
| 08_DuplicateCheck.png | Duplicate ID Check |

Screenshots are stored in:

`T1_Data_Preparation/Screenshots/`

---

## 8. Key Learnings

Through this task, I gained practical experience in:

1. Importing CSV datasets into Power BI.
2. Inspecting datasets using Power Query Editor.
3. Understanding Column Quality, Distribution, and Profile.
4. Identifying and resolving CSV parsing issues.
5. Applying appropriate data types.
6. Validating dataset records and unique identifiers.
7. Creating DAX measures for data validation.
8. Inspecting Power BI Table View and Model View.

---

## 9. Task Outcome

Successfully completed the Netflix dataset preparation and validation process.

The dataset was prepared and verified as the foundation for the subsequent Power BI dashboard development tasks.

**Task 1 Status: Completed**

---

**Intern:** Siva  
**Organization:** Auspify Technologies  
**Internship:** Power BI Internship