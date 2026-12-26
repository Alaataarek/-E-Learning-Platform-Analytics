# SkillUp Egypt: E-Learning Platform Analytics

DS342 Data Analytics course project, dataset **DS34**.

## Overview
We analysed three years of course enrollments (October 2023 to September 2026) for SkillUp Egypt, an online platform selling recorded courses. The work covers data cleaning, a star schema, an interactive Power BI dashboard, revenue forecasting and a regression model.

## Tools
- Power BI Desktop (Power Query, data model, DAX)
- Microsoft Excel (forecasting functions, Data Analysis ToolPak)

## Repository structure
    ├── DS34_Dashboard.pbix      Power BI report
    ├── DS34_Dashboard.pdf       Exported dashboard pages
    ├── Data/
    │   ├── FCAI_DS34_E_Learning_Platform.xlsx   Raw data
    │   └── DS34_Models.xlsx     Cleaning log, DAX, forecast, regression
    ├── Report/
    │   └── DS34_Report.docx     Project report
    └── ins/
        └── DS342_Project_Brief_FCAI.pdf

## Key results
| Metric | Value |
|---|---|
| Records (raw / clean) | 1,245 / 1,226 |
| Total revenue | 1,908,873 EGP |
| Learners | 659 |
| Certificate rate | 21.0% |
| YoY revenue growth (latest year) | 29.7% |

## Main findings
- Programming is the top earning category (33.2% of revenue).
- Facebook brings the most learners.
- Mobile learners have a much lower certificate rate (10.8%) than laptop learners (33.5%).
- Repeat learners generate 75.4% of revenue.

## Forecasting and regression
- **FORECAST.ETS** was the most accurate method (MAE 11,632 EGP, MAPE 20.5%). The forecast for October 2026 to March 2027 is 481,947 EGP.
- The regression model explains about 61% of the variation in hours watched (R² = 0.606). Course length and device are the most important variables.

## How to open
Open `DS34_Dashboard.pbix` in Power BI Desktop. To refresh the data, update the file path in Power Query (Data source settings) to your local copy of the raw Excel file.

## Team
| Name | Contribution |
|---|---|
| Alaa Tarek Mohamed | Data modeling and dashboard |
| Omar Mostafa | Data cleaning and transformation |
| Omar Sayed Said | Forecasting |
| Rana Tarek Ahmed | Regression |
| Nagham Sabry Ahmed | DAX and dashboard |