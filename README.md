# 🎬 Netflix Data Analysis | Power BI Internship

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Preparation-blue)
![DAX](https://img.shields.io/badge/DAX-Measures-orange)
![Status](https://img.shields.io/badge/Task%201-Completed-success)

## 📌 Project Overview

This project is part of my **one-month Power BI Internship at Auspify Technologies**.

The project focuses on preparing and validating the Netflix Movies and TV Shows dataset using Power BI and Power Query. It establishes a clean and reliable data foundation for building interactive dashboards and deriving business insights.

## 🎯 Project Objectives

- Import and inspect the Netflix dataset.
- Understand the dataset structure and data quality.
- Identify and resolve CSV parsing issues.
- Apply appropriate data types to each column.
- Profile and validate the dataset.
- Create DAX measures to verify record counts and unique identifiers.

## 📊 Dataset Information

| Attribute | Details |
|---|---|
| Dataset | Netflix Movies and TV Shows |
| Source format | CSV |
| Total records | 8,790 |
| Total columns | 10 |
| Data tool | Power BI Desktop |

### Dataset Columns

- `show_id` – Unique content identifier
- `type` – Movie or TV Show
- `title` – Content title
- `director` – Director name
- `country` – Country of production
- `date_added` – Date added to Netflix
- `release_year` – Original release year
- `rating` – Content maturity rating
- `duration` – Movie duration or TV show seasons
- `listed_in` – Content categories and genres

## 🛠️ Tools & Technologies

- **Power BI Desktop** – Data modeling and validation
- **Power Query** – Data cleaning and transformation
- **DAX** – Calculated measures and validation
- **CSV** – Source dataset
- **Git & GitHub** – Version control and project documentation

## 🔄 Task 1 – Data Preparation Workflow

### 1. Data Import and Inspection

Imported the Netflix CSV dataset into Power BI and inspected its structure, columns, and records using Power Query Editor.

![Power Query Editor](T1_Data_Preparation/Screenshots/01_PowerQuery.png)

### 2. Data Quality Analysis

Enabled Column Quality, Column Distribution, and Column Profile to examine the dataset and understand its values.

![Data Quality Analysis](T1_Data_Preparation/Screenshots/02_DataQuality.png)

### 3. CSV Parsing Correction

Identified a CSV parsing issue involving an embedded line break in a quoted title.

Updated the Power Query M source code to use:

```powerquery
QuoteStyle = QuoteStyle.Csv
```

This allows quoted CSV fields containing line breaks to be interpreted correctly.

![CSV Parsing Correction](T1_Data_Preparation/Screenshots/03_CSV_Fix.png)

### 4. Data Type Validation

Reviewed and applied appropriate data types:

| Column | Data Type |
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

The `duration` column was retained as Text because it contains both movie durations and TV show season information.

![Data Types](T1_Data_Preparation/Screenshots/04_DataTypes.png)

### 5. Table Validation

Loaded the prepared dataset into Power BI and verified the table structure and record count.

![Table View](T1_Data_Preparation/Screenshots/05_TableView.png)

### 6. Data Model Inspection

Reviewed the model view and confirmed the prepared dataset was loaded as a single table. No artificial relationships were created.

![Model View](T1_Data_Preparation/Screenshots/06_ModelView.png)

## 📐 DAX Measures

Created the following measures to validate the dataset.

**Total Titles**

```dax
Total Titles = COUNTROWS(Netflix_Dataset)
```

**Unique Titles (by show_id)**

```dax
Unique Titles = DISTINCTCOUNT(Netflix_Dataset[show_id])
```

**Duplicate IDs**

```dax
Duplicate IDs = [Total Titles] - [Unique Titles]
```

## ✅ Data Validation Results

| Validation Metric | Result |
|---|---:|
| Total Titles | 8,790 |
| Unique Titles (show_id) | 8,790 |
| Duplicate IDs | 0 |

The validation confirms that all 8,790 records have unique `show_id` identifiers.

**Note:** Unique identifiers do not necessarily mean every content title is unique.

### Validation Dashboard

![Validation Dashboard](T1_Data_Preparation/Screenshots/07_Validation.png)

### Duplicate ID Check

![Duplicate ID Check](T1_Data_Preparation/Screenshots/08_DuplicateCheck.png)


---

## 📊 Task 02 – Netflix Content Overview Dashboard

### 🎯 Objective

Develop an interactive Power BI dashboard to analyze Netflix Movies and TV Shows using KPIs, visualizations, and interactive slicers.

### 🛠️ Tools Used

- Microsoft Power BI Desktop
- Power Query
- DAX
- Git and GitHub

### 📌 Dashboard Features

**1. Key Performance Indicators (KPIs)**

- Total Titles: 8,790
- Total Movies: 6,126
- Total TV Shows: 2,664
- Movies Percentage: 69.69%
- TV Shows Percentage: 30.31%

**2. Data Visualizations**

- Movies vs TV Shows – Doughnut Chart
- Content by Rating – Top 5 Horizontal Bar Chart
- Content by Release Year – Column Chart

**3. Interactive Slicers**

- Release Year
- Content Type
- Content Rating

### 🎨 Dashboard Design

- Netflix-inspired red and dark theme.
- Consistent KPI cards and chart panels.
- Interactive filter panel.
- Clear titles, labels, and data values.

### 📈 Key Insights

- Movies represent 69.69% of the Netflix catalogue.
- TV Shows represent 30.31% of the catalogue.
- TV-MA is the most common content rating in the full dataset.
- Content additions are concentrated in more recent release years.

### 📸 Dashboard Screenshot

![Netflix Content Overview Dashboard](./T2_Overview_Dashboard/Screenshots/Netflix_Content_Overview.png)

### 📁 Project Files

- Power BI Dashboard: `Netflix_Task2_Content_Overview.pbix`
- Dashboard Screenshot: `Netflix_Content_Overview.png`

### ✅ Validation

- Verified KPI calculations.
- Tested individual slicer selections.
- Tested combined slicer interactions.
- Verified that clearing filters restores the original totals.

**Status:** Completed


## Task 3: Netflix Global Content Insights Dashboard

### Objective
To analyze Netflix's global content distribution and identify trends across countries, content types, release years, and ratings using Power BI.

### Tools Used
- Power BI
- Power Query
- DAX
- Data Visualization

### Dashboard Features

**1. KPI Cards**
- Total Countries: 86
- Total Titles: 8,790
- Total Movies: 6,126
- Total TV Shows: 2,664
- Average Titles per Country: 102.21

**2. Interactive Slicers**
- Release Year
- Country
- Content Type
- Rating

**3. Visualizations**
- Top 10 Countries by Content
- Content Release Trend by Year
- Content Distribution by Rating
- Top 10 Movies by Country
- Top 10 TV Shows by Country
- Movies vs TV Shows Distribution

### Key Insights
- The United States has the highest content contribution with 3,240 titles.
- India ranks second with 1,057 titles.
- Movies account for approximately 69.69% of the total content.
- TV Shows account for approximately 30.31%.
- TV-MA is the most common content rating.

### Dashboard Screenshot

![Netflix Global Content Insights Dashboard](./Task-03-Global-Content-Insights/Screenshots/Netflix_Global_Content_Insights.png)


## 📁 Project Structure

```text
Auspify-PowerBI-Internship/
│
├── Dataset/
│   └── Netflix_Dataset.csv
│
├── T1_Data_Preparation/
│   ├── Netflix_Task1_Data_Preparation.pbix
│   │
│   └── Screenshots/
│       ├── 01_PowerQuery.png
│       ├── 02_DataQuality.png
│       ├── 03_CSV_Fix.png
│       ├── 04_DataTypes.png
│       ├── 05_TableView.png
│       ├── 06_ModelView.png
│       ├── 07_Validation.png
│       └── 08_DuplicateCheck.png
│
└── README.md
```

## 📌 Key Learnings

- Importing and inspecting CSV datasets in Power BI.
- Understanding Power Query data profiling features.
- Handling CSV parsing issues involving quoted fields.
- Applying suitable data types to different columns.
- Inspecting Power BI table and model views.
- Creating DAX measures for data validation.
- Managing project files using Git and GitHub.

## 👨‍💻 Author

**Siva**

Power BI Intern – Auspify Technologies

GitHub: [@siva252005](https://github.com/siva252005)

Project Repository: [Auspify Power BI Internship](https://github.com/siva252005/Auspify-PowerBI-Internship)

---

*This project is part of my practical learning journey in Power BI and Data Analytics.*