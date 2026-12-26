# Startup Expansion Analysis | Power BI
A sales and marketing analysis project using Power Query and Power BI to explore store revenue, profit after marketing spend, marketing efficiency, and expansion across US states and cities.

## Problem
The project analyzes store data across two sales regions to understand where profit after marketing spend comes from, how efficiently marketing budgets are used, and how new stores compare with old ones.

## Data Source
[StartUP-Expansion dataset on GitHub](https://github.com/saksham1998/StartUP-Expansion)

The dataset contains **150 store records** across 35 states.

## Tools
- Power Query
- Power BI
- DAX

## Project Steps
1. **Data Cleaning & Preparation**
   - Loaded the Excel file using Power Query.
   - Set the correct data types.
   - Added a Profit column (Revenue - Marketing Spend). In this project, "profit" means profit after marketing spend only.

2. **Calculated Columns**
   - City State
   - Revenue Group

3. **DAX Measures**
   - Total Stores
   - New Stores
   - ROMS Ratio (profit after marketing per 1 USD of marketing spend)
   - State ROMS (states with 3+ stores)

4. **Dashboard Development**
   Built a five-page interactive Power BI dashboard:
   - Overview
   - States & Cities
   - Decomposition Tree
   - Treemap
   - Marketing Analysis

## Dashboard Screenshots
### 1. Overview
![Overview](images/01-overview.PNG)

### 2. States & Cities
![States and Cities](images/02-states.PNG)

### 3. Decomposition Tree
![Decomposition Tree](images/03-tree.PNG)

### 4. Treemap
![Treemap](images/04-treemap.PNG)

### 5. Marketing Analysis
![Marketing Analysis](images/05-marketing.PNG)

## Key Results
- Total revenue reached approximately **5.90M USD**, with **5.46M USD** remaining after marketing spend.
- Every 1 USD of marketing spend returned about **12.6 USD** of profit after marketing.
- Region 2 generated 3.05M profit (86 stores), and Region 1 generated 2.41M (64 stores).
- California recorded the highest profit (1.39M), followed by Texas (590K) and Florida (444K).
- Among states with 3+ stores, New York (18.0x) and Michigan (17.7x) had the highest ROMS.
- 100 stores had revenue of 29K or more, while 50 had about 25K or less, with similar average marketing spend.
- New stores averaged 42.9K profit compared with 35.9K for old stores.

## Recommendations
- Investigate why the low-revenue group underperforms before increasing its marketing budget.
- Study high-ROMS states to identify practices that could be tested elsewhere.
- Track more new stores before making expansion decisions.

## Limitations
- Profit only subtracts marketing spend, so it is not actual net profit.
- The dataset has only 10 new stores, so the comparison with old stores is not conclusive.
- Correlation between marketing spend and revenue is weak overall (0.09) and does not show cause.
- The dataset has no dates, so trends over time cannot be analyzed.

## Project Files
- `images/` – Dashboard screenshots.
