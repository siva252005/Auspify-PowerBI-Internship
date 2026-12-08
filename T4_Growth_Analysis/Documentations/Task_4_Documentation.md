# Task 4 – Netflix Content Growth Analysis Dashboard

## 1. Project Overview

**Internship:** Power BI Internship – Auspify Technologies  
**Task:** Task 4 – Netflix Content Growth Analysis  
**Dataset:** Netflix Movies and TV Shows Dataset  
**Tool:** Microsoft Power BI Desktop

### Objective

The objective of this task was to analyze Netflix's yearly content additions, growth patterns, cumulative content growth, and distribution between Movies and TV Shows.

An interactive Power BI dashboard was developed to understand yearly content trends, compare content types, and evaluate year-over-year growth.

---

## 2. Dataset Information

The dashboard uses the prepared Netflix dataset from Task 1.

| Attribute | Details |
|---|---|
| Dataset | Netflix Movies and TV Shows |
| Total Records | 8,790 |
| Total Movies | 6,126 |
| Total TV Shows | 2,664 |
| Data Tool | Power BI Desktop |

The analysis uses the `year_added` field to study the yearly content addition patterns.

---

## 3. Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Data Visualization
- Git and GitHub

---

## 4. Dashboard Development

### Step 1 – Dashboard Layout

Designed a Netflix-inspired dashboard using a dark background and consistent visual formatting.

The dashboard includes:

- KPI cards.
- Yearly content growth analysis.
- Movies and TV Shows comparisons.
- Cumulative content growth.
- Interactive analytical visualizations.

### Step 2 – Key Performance Indicators (KPIs)

Created five KPI cards to summarize the important metrics.

| KPI | Value |
|---|---:|
| Total Titles | 8,790 |
| Total Movies | 6,126 |
| Total TV Shows | 2,664 |
| YoY Growth | -20.28% |
| Latest Year Content | 1,498 |

### Step 3 – Data Visualizations

Developed six visualizations to analyze Netflix content growth.

**Chart 1 – Yearly Content Addition Trend**

Displays the total number of titles added to Netflix each year to identify yearly content addition patterns.

**Chart 2 – Movies vs TV Shows Growth Trend**

Compares yearly content additions between Movies and TV Shows to understand their respective growth patterns.

**Chart 3 – Year-over-Year Content Growth**

Analyzes the percentage increase or decrease in content additions compared with the previous year.

**Chart 4 – Cumulative Content Growth**

Displays the cumulative number of titles added over the years to understand the overall accumulation of Netflix content.

**Chart 5 – Netflix Content Added by Year and Type**

Uses a stacked column chart to compare yearly Movie and TV Show additions.

**Chart 6 – Content Distribution by Type**

Uses a doughnut chart to visualize the overall distribution of Movies and TV Shows.

---

## 5. DAX Measures and Calculations

Created DAX measures to perform yearly content analysis and growth calculations.

### 5.1 Total Titles

Calculates the total number of records in the dataset.

```dax
Total Titles =
COUNTROWS(Netflix_Dataset)
```

### 5.2 T4 Total Content Added

Calculates the total number of content records using the show_id column.

```dax
T4 Total Content Added =
COUNT('Netflix_Dataset'[show_id])
```

### 5.3 T4 Previous Year Content

Retrieves the content additions from the previous year.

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

### 5.4 T4 YoY Growth %

Calculates the percentage growth or decline compared with the previous year.

```dax
T4 YoY Growth % =
DIVIDE(
    [T4 Total Content Added] -
        [T4 Previous Year Content],
    [T4 Previous Year Content],
    BLANK()
)
```

### 5.5 T4 Latest Year YoY Growth %

Calculates the year-over-year growth percentage for the latest available year in the dataset.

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

---

## 6. Year-over-Year Growth Analysis

Year-over-Year (YoY) growth measures the percentage increase or decrease in content additions compared with the previous year.

### Formula

YoY Growth is calculated using:

Current Year Content − Previous Year Content, divided by Previous Year Content, multiplied by 100.

### Example: 2020–2021

| Metric | Value |
|---|---:|
| 2020 Content Additions | 1,879 |
| 2021 Content Additions | 1,498 |
| Previous Year Content | 1,879 |
| YoY Growth | -20.28% |

A negative percentage indicates a decrease in yearly content additions compared with the previous year.

---

## 7. Key Analytical Insights

Based on the dashboard analysis:

1. Netflix content additions increased significantly during the later years of the analyzed period.
2. The highest yearly content addition in the displayed data occurred in 2019, with 2,016 titles.
3. Movie additions are higher than TV Show additions.
4. Movies represent approximately 69.69% of the Netflix catalogue.
5. TV Shows represent approximately 30.31% of the Netflix catalogue.
6. Content additions declined by 20.28% in 2021 compared with 2020.
7. Cumulative content growth reached 8,790 titles in the dataset.

---

## 8. Dashboard Design and Formatting

Applied consistent formatting to improve dashboard readability.

- Netflix-inspired dark dashboard theme.
- Five KPI cards for important performance metrics.
- Six analytical visualizations.
- Consistent chart backgrounds and formatting.
- Blue color combination for Movie and TV Show comparisons.
- Clear chart titles and readable data labels.

---

## 9. Dashboard Validation

Performed the following validation checks:

- Verified total title calculations.
- Checked yearly content addition values.
- Validated previous-year content calculations.
- Reviewed YoY growth percentages.
- Checked cumulative content growth.
- Verified Movie and TV Show distribution.
- Reviewed chart formatting and data labels.

---

## 10. Dashboard Screenshot

The completed Netflix Content Growth Analysis Dashboard is stored in:

`T4_Growth_Analysis/Screenshots/Netflix_Content_Growth_Analysis.png`

The Power BI project file should be stored in the Task 4 folder.

---

## 11. Key Learnings

Through this task, I gained practical experience in:

1. Creating advanced DAX measures.
2. Performing year-over-year growth analysis.
3. Calculating previous-year values using CALCULATE and FILTER.
4. Using variables in DAX.
5. Understanding cumulative content growth.
6. Developing yearly trend visualizations.
7. Comparing Movies and TV Shows.
8. Designing analytical KPI cards.
9. Presenting business insights through Power BI dashboards.

---

## 12. Task Outcome

Successfully developed a Netflix Content Growth Analysis Dashboard using Power BI.

The dashboard provides insights into yearly content additions, cumulative growth, content-type comparisons, and year-over-year performance.

**Task 4 Status: Completed**

---

**Intern:** Siva  
**Organization:** Auspify Technologies  
**Internship:** Power BI Internship