# Bicycle Retail — Data Cleaning & Exploratory Data Analysis (EDA)

## Project Overview
This project performs end-to-end **data quality assessment, data cleaning, and exploratory data analysis (EDA)** for an Australian bicycle retail dataset. The goal is to uncover key customer demographics, regional trends, wealth patterns, and behavioral insights using **Python** to guide marketing and inventory decisions.

## Business Questions
- Which age groups, genders, and job industries make up the core customer base?
- How are customers distributed across states, and does car ownership affect bike purchases?
- How do wealth segments (`Mass`, `Affluent`, `High Net Worth`) vary across age brackets?
- What purchasing patterns appear across recency, order frequency, and customer segments?

## Data Cleaning & Preparation
Across four source tables (`Transactions`, `CustomerDemographic`, `NewCustomerList`, and `CustomerAddress`), the following preparation steps were completed:
- **Schema & Missing Values:** Dropped irrelevant columns and handled missing values appropriately based on missingness volume.
- **Data Standardization:** Unified inconsistent `gender` and `state` labels (`NSW`, `QLD`, `VIC`), and converted `product_first_sold_date` into datetime format.
- **Feature Engineering:** Created `Profit` (`list_price - standard_cost`), derived `Age` from date of birth, and corrected a +10-year binning shift in `Age Group` by grouping ages into accurate ranges (`18-29`, `30-39`, `40-49`, `50-59`, `60-69`, `70+`).
- **Metric Integrity:** Isolated `Approved` orders for profit analysis, calculated the `Cancelled` order rate separately, and deduplicated by `customer_id` for customer-level counts.

## Key EDA Insights
- **Age & Gender:** New customers (`N = 983`) span ages **19 to 82** (mean **49.6**), with the **40–49** age group as the largest buyer cohort. Female buyers slightly outnumber male buyers (**~51% vs. ~49%**).
- **Geography & Car Ownership:** **NSW** accounts for over half of total customers (exceeding **VIC** and **QLD** combined). Car ownership is split roughly **50/50** in all three states, showing it is not a key driver of bike purchases.
- **Wealth & Industry:** **Mass Customers** represent roughly **50%** of volume across every age group, while **Affluent** and **High Net Worth** segments are nearly equal. **Manufacturing**, **Financial Services**, and **Health** are the top customer industries.
- **Purchase Behavior & Segments:** Recent buyers (**< 50 days**) and repeat buyers (**8–12 orders**) generate the highest spend (up to **$12,000**), while nearly **50%** of customers fall into at-risk or lost segments compared to **~10%** in top loyal tiers.

## Recommendations
1. **Prioritize Core Markets:** Focus inventory and campaigns on **NSW**, the **40–49** demographic, and **Mass Customer** product tiers.
2. **Drive Repeat Purchases:** Introduce 2nd- and 3rd-order incentives for recent and potential buyers to grow lifetime value.
3. **Re-engage At-Risk Buyers:** Target inactive and high-risk customers with timed win-back offers.

## Tools Used
- **Python (`pandas`, `matplotlib`, `seaborn`):** Data cleaning, exploratory analysis, and visualization.

## Repository Contents
- `notebook.ipynb` — Full data cleaning and EDA notebook.
