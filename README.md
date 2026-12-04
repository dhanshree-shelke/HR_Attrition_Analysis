# HR Attrition Analysis

## Project Overview
Employee attrition is a recurring cost and a strategic risk: every exit brings recruitment and onboarding costs, lost productivity and loss of institutional knowledge. This project analyses HR data (about 100,000 employee records across two datasets) to find **who is leaving, why they are leaving, and how the contributing factors relate to each other**, so that retention effort can be focused on the highest-risk segments.

## Dashboard Screenshots

### Power BI Dashboard 1
![Power BI Dashboard 1](PowerBI_Dashboard1.png)

### Power BI Dashboard 2
![Power BI Dashboard 2](PowerBI_Dashboard2.png)

### Power BI Dashboard 3
![Power BI Dashboard 3](PowerBI_Dashboard3.png)

## Problem Statement
Attrition is high and unevenly distributed, but its segments, drivers and relationships are not quantified, so retention action cannot be prioritised or measured.

## Objectives
- **Attrition overview:** attrition rate and headcount by department, job role, age group, salary slab, tenure and distance band
- **Attrition drivers:** compare attrition across overtime, stock options, business travel, marital status, job level and gender
- **Correlation and cross-tabulation:** attrition vs monthly income, attrition vs years since last promotion, age group x salary slab

## KPIs
- **Attrition rate** = leavers / employees
- **Share of exits** = leavers of a segment / total leavers
- **Employees** and **Leavers** (headcount)

## Tools & Technologies
| Tool | Usage |
|------|-------|
| MySQL | Table creation, data loading, attrition queries |
| Power BI | Interactive dashboard |
| Tableau | Dashboard |
| Excel | Dataset (HR_2) |

## Dataset
Two datasets of 50,000 records each (`HR_1.csv`, `HR_2.xlsx`) with 36 columns, including EmpID, Age, Attrition, Department, JobRole, MonthlyIncome, OverTime, StockOptionLevel, BusinessTravel, MaritalStatus, JobLevel, DistanceFromHome, YearsAtCompany and YearsSinceLastPromotion.

## Files in this Repository
| File | Description |
|---|---|
| `HR_1.csv` | HR dataset 1 (50,000 records) |
| `HR_2.xlsx` | HR dataset 2 (50,000 records) |
| `HR_Attrition_SQL_Queries.sql` | MySQL table, data load and attrition analysis queries |
| `HR_Analytics_PowerBI.pbix` | Power BI dashboard |
| `HR_Attrition_Tableau.twbx` | Tableau dashboard |
| `HR_Project_Presentation.pptx` | Project presentation: business problem, goals and KPIs |

## SQL Analysis
The SQL file creates the `HRCleanedData` table, loads both datasets, and calculates employee count, leavers and attrition rate by:
department, job role, age group, salary slab, tenure, distance from home, overtime, stock option level, business travel, marital status, job level, gender, monthly income, years since last promotion, and age group vs salary slab.

## How to Run
1. Save `HR_2.xlsx` as CSV.
2. In `HR_Attrition_SQL_Queries.sql`, replace `path/to/HR1.csv` and `path/to/HR2.csv` with the locations of your CSV files, then run the script in MySQL.
3. Open the `.pbix` in Power BI Desktop and the `.twbx` in Tableau.
