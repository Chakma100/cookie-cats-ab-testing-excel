# Cookie Cats A/B Testing — Player Retention Analysis

An Excel-based Product Analytics project evaluating how changing the first progression gate from level 30 to level 40 impacts player retention and engagement.

## Project Overview
Analyzed an A/B test involving **90,189 players** to compare two game-design variations:
- **Control:** Gate at level 30 (`gate_30`)
- **Treatment:** Gate at level 40 (`gate_40`)

## Key Results

| Metric | Result |
|---|---:|
| Day-1 Retention Difference | -0.59 percentage points |
| Day-7 Retention Difference | -0.82 percentage points |
| Z-Statistic | -3.1639 |
| P-Value | 0.001557 |
| 95% Confidence Interval | [-1.33%, -0.31%] |

*Differences represent Treatment minus Control.*

## Key Insight & Recommendation
The treatment group showed statistically significant lower Day-7 retention than the control group. The recommendation is to retain `gate_30` rather than broadly roll out `gate_40`.

## Dashboard

![Cookie Cats A/B Testing Dashboard](03_Dashboard_Screenshots/cookie_cats_ab_testing_dashboard.png)

## Tools & Skills
**Excel 2021 | Power Query | Data Cleaning | EDA | Retention Analysis | A/B Testing | Two-Proportion Z-Test | Dashboard Development**

## Project Deliverables
- [Excel Workbook](02_Excel_Workbook/cookie_cats_working.xlsx)
- [PDF Report](04_Project_Report/Cookie_Cats_AB_Testing_Project_Report.pdf)
- [Dataset Source – Kaggle](https://www.kaggle.com/datasets/yufengsui/mobile-games-ab-testing)