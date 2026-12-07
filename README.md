# 🎬 Netflix Data Analysis | Power BI Internship

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Preparation-blue)
![DAX](https://img.shields.io/badge/DAX-Measures-orange)
![GitHub](https://img.shields.io/badge/GitHub-Version%20Control-black)
![Internship](https://img.shields.io/badge/Auspify-Power%20BI%20Internship-red)
![Status](https://img.shields.io/badge/Tasks%201--4-Completed-success)

## 📌 Project Overview

This repository contains the practical projects completed as part of my **one-month Power BI Internship at Auspify Technologies**.

The internship focuses on developing practical skills in data preparation, data cleaning, data modeling, DAX calculations, business intelligence, and interactive dashboard development using Microsoft Power BI.

The Netflix Movies and TV Shows dataset is used across the tasks to explore content distribution, global insights, yearly additions, and content growth trends.

## 🎯 Internship Objectives

- Import, inspect, and prepare real-world datasets.
- Perform data cleaning and transformation using Power Query.
- Understand data quality and validation techniques.
- Create DAX measures for analytical calculations.
- Develop interactive Power BI dashboards.
- Analyze business trends and identify meaningful insights.
- Present analytical findings through effective visualizations.
- Maintain project documentation using Git and GitHub.

## 📊 Dataset Information

| Attribute | Details |
|---|---|
| Dataset | Netflix Movies and TV Shows |
| Source Format | CSV |
| Total Records | 8,790 |
| Total Columns | 10 |
| Data Tool | Power BI Desktop |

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

- **Microsoft Power BI Desktop** – Data modeling and dashboard development
- **Power Query** – Data cleaning and transformation
- **DAX** – Measures and analytical calculations
- **CSV** – Source dataset
- **Git** – Version control
- **GitHub** – Project hosting and documentation

---

# 🔹 Task 1 – Netflix Data Preparation

## 🎯 Objective

Import, inspect, clean, transform, and validate the Netflix dataset using Power BI and Power Query to establish a reliable data foundation for further analysis.

## 🔄 Data Preparation Workflow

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

Reviewed and applied appropriate data types.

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

**Unique Titles**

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

**Task 1 Status:** Completed

---

# 🔹 Task 2 – Netflix Content Overview Dashboard

## 🎯 Objective

Develop an interactive Power BI dashboard to analyze Netflix Movies and TV Shows using KPIs, visualizations, and interactive slicers.

## 🛠️ Tools Used

- Microsoft Power BI Desktop
- Power Query
- DAX
- Git and GitHub

## 📌 Dashboard Features

### 1. Key Performance Indicators (KPIs)

- Total Titles: 8,790
- Total Movies: 6,126
- Total TV Shows: 2,664
- Movies Percentage: 69.69%
- TV Shows Percentage: 30.31%

### 2. Data Visualizations

- Movies vs TV Shows – Doughnut Chart
- Content by Rating – Top 5 Horizontal Bar Chart
- Content by Release Year – Column Chart

### 3. Interactive Slicers

- Release Year
- Content Type
- Content Rating

## 🎨 Dashboard Design

- Netflix-inspired red and dark theme.
- Consistent KPI cards and chart panels.
- Interactive filter panel.
- Clear titles, labels, and data values.

## 📈 Key Insights

- Movies represent 69.69% of the Netflix catalogue.
- TV Shows represent 30.31% of the catalogue.
- TV-MA is the most common content rating in the full dataset.
- Content additions are concentrated in more recent release years.

## 📸 Dashboard Screenshot

![Netflix Content Overview Dashboard](./T2_Overview_Dashboard/Screenshots/Netflix_Content_Overview.png)

## 📁 Project Files

- Power BI Dashboard: `Netflix_Task2_Content_Overview.pbix`
- Dashboard Screenshot: `Netflix_Content_Overview.png`

## ✅ Validation

- Verified KPI calculations.
- Tested individual slicer selections.
- Tested combined slicer interactions.
- Verified that clearing filters restores the original totals.

**Task 2 Status:** Completed

---

# 🔹 Task 3 – Netflix Global Content Insights Dashboard

## 🎯 Objective

Analyze Netflix's global content distribution and identify trends across countries, content types, release years, and ratings using Power BI.

## 🛠️ Tools Used

- Power BI
- Power Query
- DAX
- Data Visualization

## 📌 Dashboard Features

### 1. KPI Cards

- Total Countries: 86
- Total Titles: 8,790
- Total Movies: 6,126
- Total TV Shows: 2,664
- Average Titles per Country: 102.21

### 2. Interactive Slicers

- Release Year
- Country
- Content Type
- Rating

### 3. Visualizations

- Top 10 Countries by Content
- Content Release Trend by Year
- Content Distribution by Rating
- Top 10 Movies by Country
- Top 10 TV Shows by Country
- Movies vs TV Shows Distribution

## 📈 Key Insights

- The United States has the highest content contribution with 3,240 titles.
- India ranks second with 1,057 titles.
- Movies account for approximately 69.69% of the total content.
- TV Shows account for approximately 30.31%.
- TV-MA is the most common content rating.

## 📸 Dashboard Screenshot

![Netflix Global Content Insights Dashboard](./T3_Global_Insights/Screenshots/Netflix_Global_Content_Insights.png)

**Task 3 Status:** Completed

---

# 🔹 Task 4 – Netflix Content Growth Analysis Dashboard

## 🎯 Objective

Analyze Netflix's yearly content additions, growth patterns, cumulative content growth, and distribution between Movies and TV Shows using Power BI.

The dashboard focuses on identifying yearly content trends, comparing Movies and TV Shows, and evaluating year-over-year growth.

## 🛠️ Tools Used

- Microsoft Power BI Desktop
- Power Query
- DAX
- Data Visualization

## 📌 Dashboard Features

### 1. Key Performance Indicators (KPIs)

| KPI | Result |
|---|---:|
| Total Titles | 8,790 |
| Movies Added | 6,126 |
| TV Shows Added | 2,664 |
| YoY Growth % | -20.28% |
| Latest Year Content | 1,498 |

### 2. Data Visualizations

**Chart 1 – Yearly Content Addition Trend**

Visualizes the number of Netflix titles added each year to identify yearly addition patterns.

**Chart 2 – Movies vs TV Shows Growth Trend**

Compares the yearly growth trends of Movies and TV Shows.

**Chart 3 – Year-over-Year Content Growth**

Analyzes the percentage increase or decrease in content additions compared with the previous year.

**Chart 4 – Cumulative Content Growth**

Displays the cumulative growth of Netflix content over the years.

**Chart 5 – Netflix Content Added by Year and Type**

Uses a stacked column chart to compare yearly Movie and TV Show additions.

**Chart 6 – Content Distribution by Type**

Uses a doughnut chart to visualize the overall distribution of Movies and TV Shows.

### 3. Dashboard Design

- Dark-themed dashboard with a Netflix-inspired red accent.
- Five KPI cards for important performance indicators.
- Six analytical visualizations.
- Consistent chart backgrounds and formatting.
- Blue color combination for Movie and TV Show comparisons.
- Clear chart titles and readable data labels.

## 📐 DAX Measures and Calculations

The following DAX measures were implemented for content analysis.

**1. Total Titles**

```dax
Total Titles = COUNTROWS(Netflix_Dataset)
```

**2. T4 Total Content Added**

```dax
T4 Total Content Added =
COUNT('Netflix_Dataset'[show_id])
```

**3. T4 Previous Year Content**

```dax
T4 Previous Year Content =
VAR CurrentYear =
    MAX('Netflix_Dataset'[year_added])
RETURN
    CALCULATE(
        [T4 Total Content Added],
        FILTER(
            ALL('Netflix_Dataset'[year_added]),
            'Netflix_Dataset'[year_added] = CurrentYear - 1
        )
    )
```

**4. T4 YoY Growth %**

```dax
T4 YoY Growth % =
DIVIDE(
    [T4 Total Content Added] -
        [T4 Previous Year Content],
    [T4 Previous Year Content],
    BLANK()
)
```

**5. T4 Latest Year YoY Growth %**

```dax
T4 Latest Year YoY Growth % =
VAR LatestYear =
    CALCULATE(
        MAX(Netflix_Dataset[year_added]),
        ALL(Netflix_Dataset[year_added])
    )

VAR CurrentYearContent =
    CALCULATE(
        [T4 Total Content Added],
        REMOVEFILTERS(Netflix_Dataset[year_added]),
        Netflix_Dataset[year_added] = LatestYear
    )

VAR PreviousYearContent =
    CALCULATE(
        [T4 Total Content Added],
        REMOVEFILTERS(Netflix_Dataset[year_added]),
        Netflix_Dataset[year_added] = LatestYear - 1
    )

RETURN
    DIVIDE(
        CurrentYearContent - PreviousYearContent,
        PreviousYearContent,
        BLANK()
    )
```

**Percentage Formatting:** The YoY Growth measures were formatted as percentages with two decimal places.

## 📈 Key Analytical Insights

- Netflix content additions increased significantly during the later years of the analyzed period.
- The highest yearly content addition in the displayed data occurred in 2019, with 2,016 titles.
- Movie additions are higher than TV Show additions.
- Movies represent approximately 69.69% of the Netflix catalogue.
- TV Shows represent approximately 30.31% of the Netflix catalogue.
- Content additions declined by 20.28% in 2021 compared with 2020.
- Cumulative content growth reached 8,790 titles in the dataset.

## 📊 Year-over-Year Growth Analysis

The YoY Growth calculation follows:

\[
\text{YoY Growth \%} =
\frac{\text{Current Year Content} -
\text{Previous Year Content}}
{\text{Previous Year Content}}
\times 100
\]

Example:

| Metric | Value |
|---|---:|
| 2020 Content Additions | 1,879 |
| 2021 Content Additions | 1,498 |
| Previous Year Content | 1,879 |
| YoY Growth | -20.28% |

A negative percentage indicates a decrease in yearly content additions compared with the previous year.

## 📸 Final Dashboard Screenshot

![Netflix Content Growth Analysis Dashboard](./T4_Content_Growth_Analysis/Screenshots/Netflix_Content_Growth_Analysis.png)

**Task 4 Status:** Completed

---

# 📁 Repository Structure

```text
Auspify-PowerBI-Internship/
│
├── Dataset/
│   └── Netflix_Dataset.csv
│
├── T1_Data_Preparation/
│   ├── Netflix_Task1_Data_Preparation.pbix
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
├── T2_Overview_Dashboard/
│   ├── Netflix_Task2_Content_Overview.pbix
│   └── Screenshots/
│       └── Netflix_Content_Overview.png
│
├── T3_Global_Insights/
│   └── Screenshots/
│       └── Netflix_Global_Content_Insights.png
│
├── T4_Content_Growth_Analysis/
│   ├── Netflix_Task4_Content_Growth_Analysis.pbix
│   └── Screenshots/
│       └── Netflix_Content_Growth_Analysis.png
│
└── README.md
```

*Note: The folder and file names shown above are the intended documentation structure. Adjust any names to match the actual files in the repository.*

---

# 📚 Key Learnings

Throughout this Power BI internship, I gained practical experience in:

- Importing and inspecting CSV datasets in Power BI.
- Cleaning and transforming data using Power Query.
- Understanding data quality and profiling features.
- Handling CSV parsing issues involving quoted fields.
- Applying appropriate data types to different columns.
- Inspecting Power BI table and model views.
- Creating DAX measures for data validation and analysis.
- Developing KPI cards and interactive dashboards.
- Building column, bar, line, area, and doughnut charts.
- Performing year-over-year and cumulative growth analysis.
- Presenting analytical findings through data visualization.
- Managing project files using Git and GitHub.

---

# 👨‍💻 Author

**Siva**

Power BI Intern – Auspify Technologies

GitHub: [@siva252005](https://github.com/siva252005)

Project Repository: [Auspify Power BI Internship](https://github.com/siva252005/Auspify-PowerBI-Internship)

---

## 🙏 Acknowledgement

I would like to thank **Auspify Technologies** for providing this internship opportunity and helping me gain practical experience in Power BI, business intelligence, and data analytics.

---

*This repository represents my practical learning journey in Power BI, data analytics, and business intelligence as part of the Auspify Technologies internship program.*