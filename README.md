# Academic Performance Dashboard (Power BI)

An interactive, multi-page Power BI report for analyzing student academic performance across classes, subjects, grade types, and academic years.

**Tools:** Power BI, DAX

---

## Project Overview

The goal of this project is to turn raw grade data into a consistent analytical product: from high-level KPIs to class- and student-level details, with time-based analysis and forecasting.

The report includes:

- KPI cards (average grade, exam, homework, test, quiz, project)
- Distribution of grades by type, subject, class, and location
- Month-over-Month and Year-to-Date dynamics
- Statistical reference lines and forecast with a confidence interval
- Drill-through to student-level details and tooltip pages for extra context

## Report Pages

### 1. Academic Performance Overview
Entry page with KPI cards and a general picture of performance.

- Average, exam, homework, and test grades as KPI cards
- Map of average grade by state
- Donut chart: count of grades by type (homework, test, exam, project, quiz)
- Matrix: average grade by subject and class with gradient conditional formatting
- Table: number of grades by subject type (core / elective) and year
- Line chart: average grade timeline
- Bar chart: average grade by class

![Academic Performance Overview](images/01_overview.png)

### 2. Class Performance
Page for comparing classes with interactive filters.

- Slicers: grade type, department, academic year
- KPI cards by grade type
- Combo chart (columns + line): negative grades count and proportion by grade type
- Table of total grades by class
- Month-over-Month change in average grade (MoM%)

![Class Performance](images/02_class_performance.png)

### 3. Class Details (drill-through)
Student-level breakdown for a selected class: average grade and averages by exam, homework, project, test, and quiz.

![Class Details](images/03_class_details.png)

### 4. Analytics & Time Intelligence
Time-based and statistical analysis.

- Share of grades by subject
- Average grade vs. Year-to-Date average
- Average grade by date with percentile lines (25% / 75%), median, constant line, and forecast with confidence interval
- Average grade vs. Month-over-Month %

![Analytics & Time Intelligence](images/04_analytics.png)

### Additional: MoM% details (tooltip page)
Helper page showing previous grade, current average grade, and MoM% by month.

![MoM details](images/05_mom_details.png)

## What I Practiced

**Analytics and time intelligence**
- Analytics pane: percentiles, median, trend and constant lines
- Forecast with a confidence interval
- "Show value as" for quick calculations
- Quick measures via the Modeling menu
- Year-to-Date (YTD) running totals
- Month-over-Month difference and MoM%
- Comparing quick measures with manual DAX implementation

**DAX and data model**
- Dedicated `_Measures` table for storing measures
- Calculated columns: `Year`, `Month_Name`, `Month_Number`, `Year_Month`
- Measures with different filter-context behavior
- `CALCULATE` to modify filter context; `ALL` to remove filters
- Measures for comparison with the previous period

**Visualization and interactivity**
- KPI cards and multi-row cards with correct number formatting
- Bar, line, combo, donut charts, and maps
- Matrices with hierarchies, drill-down / drill-up, and gradient conditional formatting
- Slicers, page filters, and visual interactions
- Tooltip page and drill-through details

**Report design**
- Consistent style across all pages
- Unified page structure: header, KPI zone, analytical zone
- Navigation buttons between pages

## Author

Anastasiia Budzak — [GitHub](https://github.com/Budzachka)
