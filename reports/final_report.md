# WeIntern Week 1 — E-Commerce Sales Analysis Report

## 1. Title and Objective
**WeIntern Week 1 — E-Commerce Sales Data Cleaning & Analysis**  
Objective: Clean a messy e-commerce sales dataset without altering the raw source, compute core KPIs, build compact visualizations and a static dashboard mockup, and document actionable operational insights.

## 2. Dataset Overview
- **Raw file:** `data/raw/messy_ecommerce_sales_data.csv` (103 rows, 11 columns; leading whitespace in headers, 1 exact duplicate, missing/corrupted values).
- **Cleaned file:** `data/cleaned/cleaned_ecommerce_sales_data.csv` (84 valid rows, 11 columns).

## 3. Cleaning Summary
- Stripped whitespace from column names and text fields.
- Dropped 1 exact duplicate row and reconciled conflicting `Order_ID` totals against `Quantity * Price`.
- Quarantined/excluded 16 invalid rows with non-numeric or non-positive `Quantity` or `Price`.
- Standardized dates, order statuses, and payment methods; mapped products to canonical categories and recomputed `Total`.

## 4. KPI Summary
- **Total Revenue:** `131,933.87`
- **Total Orders:** `84`
- **Average Order Value (AOV):** `1,570.64`
- **Total Units Sold:** `254`
- **Top Category:** `Books` (`40,073.31`)
- **Top Revenue-Generating Product:** `Shoes` (`14,728.67`)

## 5. Trend Analysis
- **Monthly peaks:** `2025-02` (`19,391.34`), `2025-06` (`17,876.43`), and `2025-10` (`15,883.35`).
- **Low / outlier period:** `2023-01` (`705.78`) stands out as an anomalous/legacy timestamp relative to the 2025 cluster.

## 6. Customer Insights
- No repeat `Customer_Name` values appeared across the 84 cleaned orders, indicating single-order records in this sample (or anonymized/one-off IDs).
- Payment methods are led by `Cash on Delivery` (`27`), with `Bank Transfer`, `Credit Card`, and `PayPal` evenly split (`19` each).

## 7. Visualization Section
- ![Revenue by Category](../outputs/charts/revenue_by_category.png)  
  *Books leads category revenue (`40,073.31`), ahead of Home (`31,017.45`), while Electronics trails (`12,330.13`).*
- ![Monthly Sales Trend](../outputs/charts/monthly_sales_trend.png)  
  *Revenue clusters in 2025 with peaks in February, June, and October.*
- ![Payment Method Share](../outputs/charts/payment_method_share.png)  
  *Cash on Delivery accounts for the largest share of cleaned orders.*
- ![Dashboard Mockup](../outputs/dashboard/dashboard_mockup.png)  
  *Consolidated KPI banner and operational breakdowns.*

## 8. Key Findings
- `Returned` (`24`) and `Cancelled` (`13`) together outweigh `Delivered` (`9`) in the cleaned records.
- `Books` and `Clothing`/`Shoes` drive top-line performance despite `Electronics` having lower volume/revenue in the valid set.

## 9. Recommendations
- Audit return reasons and cancellation triggers (especially on `Cash on Delivery` orders) before scaling promotions.
- Enforce schema and numeric validation at ingestion so malformed prices/quantities (`abd`, `300$`, negatives) are caught upstream.

## 10. Limitations or Assumptions
- 16 invalid rows were excluded from KPI calculations; revenue totals reflect valid rows only.
- 1 remaining null in `Order_Date` was excluded from monthly time-series plotting.
- The `2023-01` record and absence of repeat customers should be verified against source ERP/CRM logs before forecasting.