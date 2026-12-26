# WeIntern Week 1 — E-Commerce Sales Data Cleaning & Analysis

**Week:** 1 | **Objective:** Build disciplined habits in data cleaning, KPI analysis, visualization, and reporting.  
**Author:** Spoorthi Shetty

## Dataset Overview
- **Raw Dataset:** `data/raw/messy_ecommerce_sales_data.csv` (103 rows, 11 columns — kept untouched)
- **Cleaned Dataset:** `data/cleaned/cleaned_ecommerce_sales_data.csv` (84 valid rows, 11 columns)

## Tools & Libraries
- Python 3.14, `pandas`, `numpy`, `matplotlib`, Jupyter Notebook, VS Code

## Data Cleaning & Validation Summary
1. Stripped leading/trailing whitespace from column headers and text fields.
2. Dropped 1 exact duplicate row and reconciled conflicting `Order_ID` totals against `Quantity * Price`.
3. Quarantined/excluded 16 invalid rows with non-numeric or non-positive `Quantity` or `Price`.
4. Standardized dates, order statuses, payment methods, and mapped products to canonical categories.
5. Saved the cleaned output to `data/cleaned/cleaned_ecommerce_sales_data.csv` without altering the raw file.

## Key KPIs & Findings
- **Total Revenue:** `131,933.87`
- **Total Orders:** `84`
- **Average Order Value (AOV):** `1,570.64`
- **Total Units Sold:** `254`
- **Top Category:** `Books` (`40,073.31`)
- **Top Product:** `Shoes` (`14,728.67`)
- **Customers:** No repeat `Customer_Name` records appeared in the 84 cleaned orders.
- **Fulfillment Risk:** `Returned` (`24`) and `Cancelled` (`13`) outnumber `Delivered` (`9`), highlighting post-purchase friction.

## Project Structure
```text
WeIntern/
├── data/
│   ├── raw/
│   └── cleaned/
├── notebooks/
│   └── week1_analysis.ipynb
├── outputs/
│   ├── charts/
│   └── dashboard/
├── reports/
│   └── final_report.pdf
├── screenshots/
├── README.md
└── requirements.txt