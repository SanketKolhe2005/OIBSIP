# Task 1: Exploratory Data Analysis (EDA) on Retail Sales Data

**Internship:** Oasis Infobyte (OIBSIP)  
**Track:** Data Analytics — Level 1  
**Folder:** `OIBSIP/DataAnalytics-L1-EDARetailSales/`

## Dataset Overview
- **Source File:** `retail_sales_dataset.csv`
- **Shape:** 1,000 rows × 9 columns (`Transaction ID`, `Date`, `Customer ID`, `Gender`, `Age`, `Product Category`, `Quantity`, `Price per Unit`, `Total Amount`)
- **Date Range:** `2023-01-01` to `2024-01-01` (`2024-01` contains only 2 transactions on `2024-01-01` totaling `$1,530.00`)
- **Data Quality:** `0` missing values, `0` duplicate rows, and `0` arithmetic mismatches (`Quantity * Price per Unit == Total Amount`)

## Key Metrics (KPIs)
- **Total Revenue:** `$456,000.00`
- **Total Transactions:** `1,000`
- **Total Units Sold:** `2,514`
- **Average Order Value (AOV):** `$456.00` (Median: `$135.00`)

## Category Performance
| Product Category | Transactions | Units Sold | Total Revenue | Revenue Share | Avg Order Value |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Electronics** | 342 | 849 | `$156,905` | 34.41% | `$458.79` |
| **Clothing** | 351 | 894 | `$155,580` | 34.12% | `$443.25` |
| **Beauty** | 307 | 771 | `$143,515` | 31.47% | `$467.48` |

## Key Insights & Recommendations
1. **Balanced Category Mix:** Revenue is split fairly evenly across Electronics (`34.41%`), Clothing (`34.12%`), and Beauty (`31.47%`), while Clothing leads unit volume (`894` units) and Beauty has the highest average order value (`$467.48`).
2. **Seasonality:** Among full 2023 months, **May 2023** recorded the highest revenue (`$53,150` across `105` orders), followed by **October 2023** (`$46,580`) and **December 2023** (`$44,690`), while **September 2023** was the lowest (`$23,620` across `65` orders).
3. **Price Drives Order Value:** `Price per Unit` correlates strongly with `Total Amount` (`r = 0.852`) compared to `Quantity` (`r = 0.374`). Focus on higher-value item bundles/upsells and run targeted promotions during softer months like September.

## Visualizations
- **Monthly Revenue Trend:** `Images/monthly_revenue.png`
- **Category Performance:** `Images/category_performance.png`
- **Revenue by Age Group & Gender:** `Images/age_gender_revenue.png`

## Repository Structure
- `Task1_EDA_Retail_Sales.ipynb` — Step-by-step EDA notebook (Colab & Jupyter compatible)
- `Images/monthly_revenue.png` — Monthly revenue trend chart
- `Images/category_performance.png` — Revenue and transaction count by category
- `Images/age_gender_revenue.png` — Revenue breakdown by age group and gender
- `README.md` — Project summary, findings, and repository overview
