# Digital Advertising Performance & Budget Optimization

## Project Overview

This project analyzes digital advertising performance across Google Ads, Meta Ads, and TikTok Ads to identify trends, evaluate campaign efficiency, and develop data-driven budget allocation strategies.

The project combines Python, SQL, statistical analysis, and Tableau to translate advertising data into actionable marketing recommendations.

## Interactive Tableau Dashboard

[View Interactive Dashboard](https://public.tableau.com/app/profile/sophia.tellez7992/viz/CampaignPerformanceHeatmap/DigitalAdvertisingPerformanceBudgetOptimization)
<img width="2398" height="1998" alt="Digital Advertising Performance   Budget Optimization (2)" src="https://github.com/user-attachments/assets/f86452e0-e1fe-45fb-b2af-0bf37f6dfe3e" />



The dashboard provides an interactive overview of advertising spending, revenue, conversions, platform efficiency, monthly performance trends, and campaign performance.

## Business Objectives

- Compare advertising performance across platforms.
- Identify high-performing campaign types, industries, and markets.
- Evaluate advertising costs and return on ad spend.
- Determine whether platform performance differences are statistically significant.
- Identify opportunities to improve advertising budget allocation.

## Dataset

- **Source:** Global Ads Performance — Kaggle
- **Observations:** 1,800
- **Original variables:** 14
- **Variables after feature engineering:** 22
- **Time period:** January–December 2024
- **Advertising platforms:** Google Ads, Meta Ads, and TikTok Ads

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy
- SQL (SQLite)
- Jupyter Notebook
- Tableau

## Project Structure

| Notebook | Description |
|---|---|
| 01_data_cleaning.ipynb | Data cleaning, validation, outlier investigation, and feature engineering |
| 02_exploratory_data_analysis.ipynb | Platform, campaign, industry, geographic, and monthly performance analysis |
| 03_sql_analysis.ipynb | SQL queries using aggregations, subqueries, window functions, and CTEs |
| 04_statistical_analysis.ipynb | Hypothesis testing and bootstrap confidence intervals |
| 05_budget_optimization.ipynb | Budget reallocation simulations, sensitivity analysis, and business recommendations |

## Key Findings

### Advertising Platform Performance

| Platform | ROAS | CPA | Budget Share | Revenue Share |
|---|---:|---:|---:|---:|
| TikTok Ads | 7.62x | 21.67 | 23.89% | 37.32% |
| Meta Ads | 5.66x | 28.75 | 18.96% | 22.01% |
| Google Ads | 3.47x | 48.43 | 57.16% | 40.67% |

- TikTok Ads achieved the highest ROAS and lowest CPA.
- Google Ads received the largest share of advertising spending but had the lowest ROAS.
- TikTok Search was the highest-performing platform and campaign combination, with a ROAS of 8.12.
- Google Ads had the highest underperformance rate at 12.92%.

### Statistical Analysis

- A Kruskal-Wallis test identified statistically significant differences in record-level ROAS distributions across advertising platforms (p < 0.001).
- Pairwise Mann-Whitney U tests identified significant differences between all three platform pairs after applying a Bonferroni correction.
- Bootstrap confidence intervals provided additional evidence of differences in aggregate advertising efficiency.

### Budget Optimization

Simulated reallocating portions of Google's advertising budget to TikTok while maintaining the same total advertising spending.

| Budget Reallocation | Modeled ROAS | Modeled Revenue Growth |
|---|---:|---:|
| Current allocation | 4.88x | 0% |
| 5% | 5.00x | 2.43% |
| 10% | 5.11x | 4.86% |
| 15% | 5.23x | 7.30% |

Sensitivity analysis showed that TikTok would need to achieve an incremental ROAS above 3.47 for the modeled budget reallocation to improve revenue, assuming Google's return on removed spending remains constant.

## Business Recommendations

- Conduct a controlled pilot test reallocating 5% of Google's advertising budget to TikTok.
- Investigate opportunities to expand high-performing TikTok Search and Display campaigns.
- Review underperforming Google Ads records to identify opportunities to improve efficiency.
- Continuously monitor ROAS, CPA, conversions, revenue, and advertising spending.
- Validate incremental advertising performance before implementing larger budget changes.

## Limitations

The dataset contains one year of advertising data. Statistical associations do not establish causation, and budget simulations assume historical ROAS remains constant unless otherwise specified.

Actual performance may be influenced by audience differences, attribution methods, diminishing returns, and other factors. The dataset's real-world representativeness and currency are not established.

## Project Status

Completed.
