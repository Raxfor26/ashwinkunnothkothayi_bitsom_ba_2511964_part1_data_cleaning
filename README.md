# Orders Dataset — Data Cleaning & Analysis

> **Project:** Orders Dataset Cleaning and Analysis
> **Dataset Period:** 2024 – 2025
> **Source Files:** `cleaned_orders.xlsx` · `data_quality_report.xlsx` · `pivot_summary.xlsx` · `cleaning_log.md`

---

## Table of Contents

1. [Problem Summary](#1-problem-summary)
2. [Dataset Description](#2-dataset-description)
3. [Tools Used](#3-tools-used)
4. [Cleaning Steps Performed](#4-cleaning-steps-performed)
5. [Business Rules Applied](#5-business-rules-applied)
6. [Summary of Data Quality Issues Found](#6-summary-of-data-quality-issues-found)
7. [Summary of Final Pivot Reports](#7-summary-of-final-pivot-reports)
8. [Key Business Insights](#8-key-business-insights)
9. [Assumptions and Limitations](#9-assumptions-and-limitations)
10. [Screenshots](#10-screenshots)

---

## 1. Problem Summary

The raw orders dataset (`raw_orders.xlsx`) for the period 2024–2025 contained several data quality issues that prevented reliable sales analysis. The specific problems identified included missing values in critical fields (region, ship mode, discount), exact and conflicting duplicate records, invalid discount values (both negative and above business-allowed thresholds), date sequence errors where the ship date preceded the order date, mismatched sales and profit figures versus formula-derived calculations, and order and payment status records that should not be included in revenue summaries.

The objective of this project was to:

- Audit the raw data and document every issue discovered.
- Apply defined business rules to clean, impute, and flag problematic records without deleting valid data.
- Produce a clean dataset (`cleaned_orders.xlsx`) alongside a structured quality report (`data_quality_report.xlsx`).
- Generate aggregated pivot summaries (`pivot_summary.xlsx`) of the cleaned, completed-order data for business decision-making.
- Document all decisions, assumptions, and limitations in a cleaning log (`cleaning_log.md`).

> **Source:** `cleaning_log.md`

---

## 2. Dataset Description

### 2.1 File Overview

| File | Purpose | Sheets |
|------|---------|--------|
| `cleaned_orders.xlsx` | Primary cleaned dataset | `raw_orders`, `business_rules` |
| `data_quality_report.xlsx` | Quality audit records | `missing_values`, `duplicate_values`, `invalid_discount`, `date_issue`, `order_status_issue`, `sales,profit_mismatch`, `clean_vs_flagged`, `Complete_Summary` |
| `pivot_summary.xlsx` | Aggregated summaries of cleaned data | `sales_by_region`, `sales_by_category`, `orders_by_shipmode`, `profitmargin_by_segment`, `excluded_orders_by_region`, `monthly_sales_trend` |
| `cleaning_log.md` | Full audit and documentation log | — |

### 2.2 Row Counts

| Stage | Row Count | Source |
|-------|-----------|--------|
| Raw file (`raw_orders.xlsx`) | 932 | `data_quality_report.xlsx → duplicate_values` |
| Exact duplicate rows removed | 20 | `data_quality_report.xlsx → duplicate_values` |
| **Final cleaned file (`cleaned_orders.xlsx`)** | **912** | `data_quality_report.xlsx → clean_vs_flagged` |

### 2.3 Column Schema

The `cleaned_orders.xlsx → raw_orders` sheet contains the following columns:

| Column | Description |
|--------|-------------|
| `order_id` | Unique order identifier (e.g., `ORD-2024-10001`) |
| `order_id count` | Frequency count of this order_id (flags conflicting duplicates when > 1) |
| `order_date` | Date the order was placed |
| `order_month` | Extracted month from order_date *(derived)* |
| `order_year` | Extracted year from order_date *(derived)* |
| `ship_date` | Date the order was shipped |
| `data_check` | `"No duplicate"`, `"Conflicting duplicate"`, or `"ERROR: Shipped Before Ordered"` *(derived)* |
| `shipping_delay_days` | `ship_date − order_date` in days; negative = data error *(derived)* |
| `customer_id` | Unique customer identifier |
| `customer_name` | Customer's full name |
| `segment` | Customer segment: Consumer, Corporate, Home Office, Small Business |
| `region` | Geographic region: North, South, East, West, Unknown (imputed) |
| `state` | State of delivery |
| `city` | City of delivery |
| `category` | Product category: Furniture, Office Supplies, Technology |
| `sub_category` | Product sub-category (e.g., Chairs, Copiers, Paper) |
| `product_name` | Product name |
| `ship_mode` | Shipping mode: First Class, Second Class, Standard Class, Same Day, Unknown (imputed) |
| `quantity` | Quantity ordered |
| `unit_price` | Price per unit |
| `discount` | Original discount value (preserved as-is, including invalid values) |
| `cleaned_discount` | Corrected discount (invalid values set to 0) *(derived)* |
| `sales` | Original sales figure |
| `calculated_sales` | Formula-derived sales figure *(derived)* |
| `cost` | Cost of goods |
| `profit` | Original profit figure |
| `calculated_profit` | Formula-derived profit figure *(derived)* |
| `profit_margin` | `calculated_profit / calculated_sales` *(derived)* |
| `payment_status` | Paid, Pending, Failed, Refunded |
| `order_status` | Completed, Cancelled, Returned |
| `data_quality_flag` | Composite flag string listing all issues per row *(derived)* |

> **Source:** `cleaned_orders.xlsx → raw_orders` (column headers and sample rows)

---

## 3. Tools Used

| Tool | Role in Project |
|------|----------------|
| **Microsoft Excel** | Primary tool for data cleaning, formula derivation, pivot table creation, and workbook management. Used to build all three output `.xlsx` files. |
| **Visual Studio Code (VS Code)** | Used to write and edit `cleaning_log.md` — the plain-text Markdown documentation log for all cleaning decisions and audit notes. |
| **Google Gemini** | AI assistant used for support during the data cleaning and analysis process. |
| **Claude (Anthropic)** | AI assistant used for support during the data cleaning and analysis process. |

---

## 4. Cleaning Steps Performed

All actions below are sourced from `data_quality_report.xlsx` (individual issue sheets and `clean_vs_flagged`) and `cleaning_log.md`.

### 4.1 Raw File Preservation

The original raw file (`raw_orders.xlsx`) was **not overwritten**. A separate cleaned file (`cleaned_orders.xlsx`) was created to preserve the original data for audit purposes.

> *Source: `cleaned_orders.xlsx → business_rules`, Rule: "Raw file"*

---

### 4.2 Missing Value Imputation

| Column | Missing Count | Action Taken |
|--------|--------------|--------------|
| `region` | 25 rows | Filled with `"Unknown"` |
| `ship_mode` | 21 rows | Filled with `"Unknown"` |
| `discount` | 18 rows | Filled with `0` |

- The 18 missing `discount` rows were merged with existing zero-discount records in the final dataset. They are **not** separately listed in the `missing_values` worksheet (noted as: *"No (missing rows merged with other 0 discount values)"*).
- One record (`ORD-2024-10113`) had both a missing region and other co-occurring issues; it appears in combined flag strings in `raw_orders → data_quality_flag`.

> *Source: `data_quality_report.xlsx → missing_values`*

---

### 4.3 Duplicate Removal and Flagging

| Action | Count |
|--------|-------|
| Total rows in raw file | 932 |
| Exact duplicate rows found | 40 (20 pairs) |
| Exact duplicate rows removed | 20 |
| `order_id`s with conflicting data | 12 unique IDs (24 rows) |
| Conflicting duplicate rows retained and flagged | 24 |

- **Exact duplicates:** One copy of each of the 20 duplicate pairs was removed; the retained copy remained in the cleaned file.
- **Conflicting duplicates:** All 24 rows were **retained** in the cleaned file and marked in the `data_check` column as `"Conflicting duplicate"`. These require human review before use in analysis.

> *Source: `data_quality_report.xlsx → duplicate_values`*

---

### 4.4 Discount Cleaning

| Issue | Count | Action |
|-------|-------|--------|
| Negative discount values | 15 rows | `cleaned_discount` set to `0`; flagged as `"Negative discount"` |
| Discounts above allowed range (55% or 65%) | 15 rows | `cleaned_discount` set to `0`; flagged as `"Discount above allowed range"` |

- The original `discount` column was **not altered** — the raw value is preserved for audit purposes.
- A separate `cleaned_discount` column holds the corrected values.

> *Source: `data_quality_report.xlsx → invalid_discount`*

---

### 4.5 Date Standardisation

| Issue | Count | Action |
|-------|-------|--------|
| Mixed date formats in raw file | 4 rows | Standardised to `dd-mm-yyyy` |
| `ship_date` before `order_date` (before deduplication) | 95 rows | Flagged; dates left uncorrected |
| `ship_date` before `order_date` (after deduplication) | 91 rows | `data_check` = `"ERROR: Shipped Before Ordered"`; `shipping_delay_days` shows negative values |

- Examples: `ORD-2024-10003` (order_date: 2024-08-06, ship_date: 2024-06-15, delay: −52 days) and `ORD-2025-10007` (order_date: 2025-10-04, ship_date: 2025-04-16, delay: −171 days).
- Original date values were **not corrected** — they were left as-is pending investigation.

> *Source: `data_quality_report.xlsx → date_issue`*

---

### 4.6 Derived / Calculated Columns Added

The following columns were computed and added to `cleaned_orders.xlsx → raw_orders`:

| Column | Description |
|--------|-------------|
| `order_month` | Extracted from `order_date` |
| `order_year` | Extracted from `order_date` |
| `shipping_delay_days` | `ship_date − order_date` (negative = shipped before ordered) |
| `calculated_sales` | Re-derived sales figure (formula-based) |
| `calculated_profit` | Re-derived profit figure (formula-based) |
| `profit_margin` | `calculated_profit / calculated_sales` |
| `data_quality_flag` | Composite flag string combining all issue labels per row |
| `data_check` | `"No duplicate"`, `"Conflicting duplicate"`, or `"ERROR: Shipped Before Ordered"` |
| `cleaned_discount` | Corrected discount value (negatives and out-of-range values set to 0) |

> *Source: `cleaned_orders.xlsx → business_rules`, Rule: "Calculated fields"*

---

### 4.7 Order / Payment Status Flagging

| Status | Count | Action |
|--------|-------|--------|
| Cancelled orders | 145 | Flagged as `"Order cancelled"` in `data_quality_flag` |
| Returned orders | 163 | Not flagged on the basis of return alone; co-occurring issues flagged separately |
| Failed payment | 69 | Flagged as `"Payment failed"` in `data_quality_flag` |
| Refunded payment | 71 | Flagged as `"Payment refund"` in `data_quality_flag` |

> *Source: `data_quality_report.xlsx → order_status_issue`*

---

### 4.8 Sales & Profit Mismatch Flagging

| Issue | Count | Action |
|-------|-------|--------|
| `sales` ≠ `calculated_sales` | 51 rows | Flagged as `"Sales calculation mismatch"` |
| `profit` ≠ `calculated_profit` | 54 rows | Flagged as `"Profit calculation mismatch"` |
| Both mismatches | 35 rows | Both flags applied |

- The original `sales` and `profit` columns were **not corrected**; both original and calculated values are preserved side-by-side for comparison.

> *Source: `data_quality_report.xlsx → sales,profit_mismatch`*

---

## 5. Business Rules Applied

All rules are sourced directly from `cleaned_orders.xlsx → business_rules`.

| # | Rule Area | Rule |
|---|-----------|------|
| 1 | **Raw file** | Do not overwrite `raw_orders.xlsx`. Create `cleaned_orders.xlsx` separately. |
| 2 | **Missing region** | Fill as `Unknown` and flag in quality report. |
| 3 | **Missing ship_mode** | Fill as `Unknown` and flag in quality report. |
| 4 | **Missing discount** | Treat as 0 only if all other sales fields are valid; otherwise flag. |
| 5 | **Discount** | Flag negative discounts and unusually high discounts as invalid. |
| 6 | **Cancelled / Failed / Refunded** | Do not include non-completed / failed / refunded records in completed-sales summaries. |
| 7 | **Date sequence** | Flag `ship_date` earlier than `order_date`. |
| 8 | **Duplicates** | Remove exact duplicate copies; flag conflicting duplicate `order_id`s. |
| 9 | **Calculated fields** | Create `calculated_sales`, `calculated_profit`, `profit_margin`, `shipping_delay_days`, `order_month`, `order_year`, and `data_quality_flag`. |
| 10 | **Documentation** | Document all cleaning decisions and assumptions in `cleaning_log.md`. |

> *Source: `cleaned_orders.xlsx → business_rules`*

---

## 6. Summary of Data Quality Issues Found

### 6.1 Issue Counts at a Glance

All counts sourced from `data_quality_report.xlsx → Complete_Summary` and corroborated by individual issue sheets.

| Issue Type | Count | Source Sheet |
|------------|-------|--------------|
| Missing `region` | 25 | `missing_values` |
| Missing `ship_mode` | 21 | `missing_values` |
| Missing / blank `discount` | 18 | `missing_values` |
| Exact duplicate rows found | 40 | `duplicate_values` |
| Exact duplicate rows removed | 20 | `duplicate_values` |
| `order_id`s with conflicting data | 12 unique IDs (24 rows) | `duplicate_values` |
| Negative discount values | 15 | `invalid_discount` |
| Discounts above allowed range (>50%) | 15 | `invalid_discount` |
| Cancelled orders | 145 | `order_status_issue` |
| Returned orders | 163 | `order_status_issue` |
| Failed payment | 69 | `Complete_Summary` |
| Refunded orders | 71 | `Complete_Summary` |
| `ship_date` before `order_date` (before deduplication) | 95 | `date_issue` |
| `ship_date` before `order_date` (after deduplication) | 91 | `date_issue` |
| Mixed date formats | 4 | `date_issue` |
| Sales calculation mismatches | 51 | `sales,profit_mismatch` |
| Profit calculation mismatches | 54 | `sales,profit_mismatch` |
| Both sales & profit mismatches | 35 | `sales,profit_mismatch` |

### 6.2 Clean vs Flagged Summary

| Metric | Count | Source |
|--------|-------|--------|
| Total rows in raw file | 932 | `clean_vs_flagged` |
| Rows removed (exact duplicates) | 20 | `clean_vs_flagged` |
| Total rows in cleaned file | 912 | `clean_vs_flagged` |
| Clean rows (no flags) | 601 | `clean_vs_flagged` |
| Flagged rows | 311 | `clean_vs_flagged` |
| Rows with more than one flag | 114 | `clean_vs_flagged` |
| Total flagged instances (across all flags) | 575 | `clean_vs_flagged` |

> The total flagged instances (575) exceeds the flagged row count (311) because 114 rows carry multiple flags simultaneously.

### 6.3 Records Excluded from Sales Summaries

Per Business Rule 6, the following records were excluded from completed-sales pivot summaries:

| Exclusion Category | Count | Source |
|--------------------|-------|--------|
| Cancelled orders | 145 | `excluded_orders_by_region` |
| Returned orders | 163 | `excluded_orders_by_region` |
| Failed payment | 69 | `excluded_orders_by_region` |
| Refunded payment | 71 | `excluded_orders_by_region` |
| **Total unique rows excluded from sales summary** | **377** | `clean_vs_flagged` |
| Payment refunded summarised separately | 71 | `clean_vs_flagged` |
| **Rows in completed-sales summary** | **604** | `clean_vs_flagged` |

---

## 7. Summary of Final Pivot Reports

All pivot reports cover `order_status = "Completed"` records only (604 rows), consistent with Business Rule 6.

> *Source: `pivot_summary.xlsx` — all six sheets*

---

### 7.1 Sales by Region

| Region | Total Sales (₹) | Total Profit (₹) |
|--------|----------------|-----------------|
| South | 22,99,922.30 | 6,65,981.17 |
| East | 21,93,088.40 | 6,82,159.50 |
| North | 21,27,371.68 | 6,36,269.99 |
| West | 21,03,534.90 | 5,99,535.84 |
| Unknown *(imputed region)* | 2,94,896.52 | 99,905.37 |
| **Grand Total** | **90,18,813.80** | **26,83,851.87** |

> *Source: `pivot_summary.xlsx → sales_by_region`*

---

### 7.2 Sales by Category and Sub-Category

| Category | Sub-Category | Total Sales (₹) | Total Profit (₹) |
|----------|-------------|----------------|-----------------|
| **Furniture** | — | **31,30,643.88** | **9,32,366.26** |
| | Chairs | 9,81,510.45 | 2,94,275.22 |
| | Furnishings | 7,77,975.31 | 2,24,417.66 |
| | Bookcases | 6,90,857.62 | 2,03,509.67 |
| | Tables | 6,80,300.50 | 2,10,163.71 |
| **Office Supplies** | — | **27,67,121.29** | **8,08,748.91** |
| | Storage | 6,83,205.73 | 1,92,259.11 |
| | Paper | 6,06,961.59 | 1,73,870.38 |
| | Art | 5,83,015.56 | 1,67,529.65 |
| | Binders | 5,55,372.05 | 1,66,544.82 |
| | Labels | 3,38,566.35 | 1,08,544.94 |
| **Technology** | — | **31,21,048.63** | **9,42,736.70** |
| | Copiers | 8,82,569.84 | 2,61,137.14 |
| | Accessories | 7,97,032.87 | 2,41,295.72 |
| | Phones | 7,80,947.28 | 2,29,331.08 |
| | Machines | 6,60,498.64 | 2,10,972.76 |
| **Grand Total** | | **90,18,813.80** | **26,83,851.87** |

> *Source: `pivot_summary.xlsx → sales_by_category`*

---

### 7.3 Orders by Ship Mode

| Ship Mode | Order Count |
|-----------|-------------|
| Standard Class | 239 |
| Second Class | 220 |
| First Class | 219 |
| Same Day | 203 |
| Unknown *(imputed ship_mode)* | 20 |
| **Grand Total** | **901** |

> *Source: `pivot_summary.xlsx → orders_by_shipmode`*

---

### 7.4 Profit Margin by Customer Segment

| Segment | Avg Profit Margin | Total Sales (₹) | Total Profit (₹) |
|---------|------------------|----------------|-----------------|
| Consumer | 31.16% | 22,47,353.55 | 6,71,333.65 |
| Corporate | 30.30% | 20,56,780.15 | 6,18,394.81 |
| Home Office | 30.32% | 23,40,981.59 | 7,02,672.45 |
| Small Business | 30.14% | 23,73,698.51 | 6,91,450.96 |
| **Grand Total** | **30.47%** | **90,18,813.80** | **26,83,851.87** |

> *Source: `pivot_summary.xlsx → profitmargin_by_segment`*

---

### 7.5 Excluded Orders by Region

#### Cancelled and Returned

| Region | Cancelled | Returned | Total |
|--------|-----------|----------|-------|
| East | 30 | 45 | 75 |
| North | 48 | 37 | 85 |
| South | 35 | 37 | 72 |
| Unknown | 2 | 4 | 6 |
| West | 30 | 40 | 70 |
| **Grand Total** | **145** | **163** | **308** |

#### Failed and Refunded

| Region | Failed | Refunded | Total |
|--------|--------|----------|-------|
| East | 13 | 14 | 27 |
| North | 20 | 20 | 40 |
| South | 20 | 20 | 40 |
| Unknown | 2 | 3 | 5 |
| West | 14 | 14 | 28 |
| **Grand Total** | **69** | **71** | **140** |

> *Source: `pivot_summary.xlsx → excluded_orders_by_region`*

---

### 7.6 Monthly Sales Trend (Completed Orders Only)

| Year | Month | Total Sales (₹) | Total Profit (₹) |
|------|-------|----------------|-----------------|
| **2024** | Jan | 2,11,144.96 | 76,577.87 |
| | Feb | 3,61,398.57 | 1,11,055.32 |
| | Mar | 2,19,744.29 | 68,060.38 |
| | Apr | 2,22,975.99 | 60,255.35 |
| | May | 3,34,940.45 | 81,263.29 |
| | Jun | 3,72,590.52 | 1,09,853.29 |
| | Jul | 2,38,484.42 | 64,477.91 |
| | Aug | 2,58,691.61 | 82,131.40 |
| | Sep | 2,46,583.72 | 65,891.04 |
| | Oct | 3,59,839.83 | 1,03,018.17 |
| | Nov | 2,15,963.09 | 79,089.94 |
| | Dec | 2,48,915.95 | 72,347.64 |
| **2024 Total** | | **32,91,273.40** | **9,74,021.60** |
| **2025** | Jan | 2,53,369.30 | 71,527.58 |
| | Feb | 4,29,885.65 | 1,26,562.94 |
| | Mar | 3,44,560.12 | 1,01,089.38 |
| | Apr | 2,80,543.70 | 75,602.15 |
| | May | 2,50,354.25 | 79,578.44 |
| | Jun | 1,99,953.90 | 62,559.55 |
| | Jul | 2,60,797.04 | 75,029.80 |
| | Aug | 2,51,373.36 | 78,668.83 |
| | Sep | 2,92,979.28 | 85,494.01 |
| | Oct | 79,974.82 | 20,825.09 |
| | Nov | 62,683.20 | 19,329.89 |
| | Dec | 40,293.16 | 12,200.52 |
| **2025 Total** | | **27,46,767.78** | **8,08,468.18** |
| **Grand Total** | | **60,38,041.19** | **17,82,489.78** |

> *Source: `pivot_summary.xlsx → monthly_sales_trend`*

---

## 8. Key Business Insights

The following insights are derived strictly from the data in the three Excel files and the cleaning log.

1. **South leads in sales; East leads in profit.** South region generated the highest total completed sales (₹22,99,922), while East delivered the highest total profit (₹6,82,159) from completed orders. All four main regions were within ~9% of each other in total sales, indicating reasonably balanced geographic distribution.
   > *Source: `pivot_summary.xlsx → sales_by_region`*

2. **Furniture and Technology are the two largest categories — nearly equal.** Furniture (₹31,30,644) and Technology (₹31,21,049) are almost identical in total sales from completed orders, together accounting for roughly 69% of revenue. Technology leads on profit (₹9,42,737 vs ₹9,32,366).
   > *Source: `pivot_summary.xlsx → sales_by_category`*

3. **All customer segments show uniform profit margins (~30%).** Consumer (31.16%), Corporate (30.30%), Home Office (30.32%), and Small Business (30.14%) are clustered within 1 percentage point of each other. No segment meaningfully outperforms the others on margin.
   > *Source: `pivot_summary.xlsx → profitmargin_by_segment`*

4. **Standard Class is the most-used shipping mode.** Standard Class accounts for 239 orders (out of 901 recorded), narrowly ahead of Second Class (220) and First Class (219). Same Day accounts for 203 orders. The distribution across the four main modes is very even.
   > *Source: `pivot_summary.xlsx → orders_by_shipmode`*

5. **North region has the highest cancellation count.** North recorded 48 cancelled orders — the highest of any region — while also having 37 returned orders (85 total exclusions on those two statuses alone).
   > *Source: `pivot_summary.xlsx → excluded_orders_by_region`*

6. **2025 completed-sales outperform 2024 in early months but trail overall.** February 2025 (₹4,29,886) and March 2025 (₹3,44,560) exceeded equivalent 2024 months, but October–December 2025 recorded very low sales (₹40,293–₹79,975). 2024 total completed sales (₹32,91,273) exceed 2025 (₹27,46,768), though the 2025 data for Q4 may be incomplete given the sharp drop.
   > *Source: `pivot_summary.xlsx → monthly_sales_trend`*

7. **Over one-third of all rows carry at least one data quality flag.** Of 912 cleaned rows, 311 (34%) carry at least one flag and 114 (12.5%) carry more than one. Only 601 rows are fully clean, meaning approximately 34% of the dataset requires review or caution before use in downstream analysis.
   > *Source: `data_quality_report.xlsx → clean_vs_flagged`*

8. **91 orders have ship dates before their order dates.** These are likely data entry errors and represent a significant data integrity risk. All 91 were flagged with `"ERROR: Shipped Before Ordered"` and the `shipping_delay_days` column shows negative values (e.g., −52 to −323 days). These records were not corrected and remain in the dataset.
   > *Source: `data_quality_report.xlsx → date_issue`*

9. **Imputed "Unknown" region contributes meaningful sales.** The 25 rows where region was missing were filled with `"Unknown"` and contributed ₹2,94,896.52 in completed-order sales and ₹99,905.37 in profit — not negligible. Resolving these missing regions could improve regional analysis accuracy.
   > *Source: `pivot_summary.xlsx → sales_by_region`; `data_quality_report.xlsx → missing_values`*

10. **Sales and profit mismatches affect 51 and 54 rows respectively.** The discrepancy between the original `sales`/`profit` columns and the formula-derived `calculated_sales`/`calculated_profit` columns is flagged but uncorrected. The 35 rows with both types of mismatch are especially unreliable for financial reporting.
    > *Source: `data_quality_report.xlsx → sales,profit_mismatch`*

---

## 9. Assumptions and Limitations

> All assumptions and limitations are sourced from `cleaning_log.md`.

### 9.1 Assumptions Made

| # | Assumption |
|---|-----------|
| 1 | **Discount threshold defined as >50%.** Business Rule 5 flagged "unusually high discounts" without specifying a numeric cutoff. The threshold was inferred as discount > 0.50 based on observed data — values of 0.55 and 0.65 (and percentage-format entries like 70%, 85%) were the only values above 0.50 and were all flagged and cleaned to 0. |
| 2 | **Missing discount treated as zero.** The 18 missing `discount` rows were filled with `0` (per Rule 4), assuming all other sales fields for those rows were valid. These rows are now indistinguishable in the `discount` column from genuine zero-discount records (identified only via `data_quality_flag = "Missing discount"`). |
| 3 | **Returned orders not flagged as a primary data issue.** 163 returned orders carry no return-specific flag in `data_quality_flag`, as returns are treated as a normal business outcome handled at the reporting stage (excluded from sales summaries), not a data quality error. |
| 4 | **Negative `shipping_delay_days` treated as data entry error.** Where `ship_date` precedes `order_date`, `shipping_delay_days` is negative. These are treated as errors, flagged via `data_check`, and left uncorrected. |
| 5 | **`cleaned_discount` replaces invalid discounts with 0.** Both negative discounts and above-range discounts are set to 0 in `cleaned_discount`. The original `discount` column is preserved unchanged. |
| 6 | **Conflicting duplicate `order_id`s retained for human review.** When the same `order_id` appeared multiple times with differing field values (12 `order_id`s, 24 rows), all rows were retained and flagged. The correct record cannot be determined programmatically. |
| 7 | **Pending payment status not flagged.** 86 records with `payment_status = "Pending"` were not assigned a specific flag. "Pending" is treated as an in-progress state, not an error condition. |
| 8 | **Pivot summaries cover completed orders only.** All six pivot sheets in `pivot_summary.xlsx` are based on `order_status = "Completed"` records (604 rows), consistent with Business Rule 6. |

### 9.2 Limitations of the Cleaning Process

| # | Limitation |
|---|-----------|
| 1 | **No explicit discount threshold documented.** The >50% threshold was inferred from data, not from a formal specification. If the actual business threshold differs, re-classification will be needed. |
| 2 | **Date errors not corrected.** The 91 records where `ship_date` precedes `order_date` were flagged but not corrected. Root cause (data entry error vs. system issue) is unknown; no corrected values are available. |
| 3 | **4 mixed-format date records.** Original raw date values before standardisation are not retained in the cleaned file. The exact format inconsistency cannot be audited from the three source files alone. |
| 4 | **Conflicting duplicate rows unresolved.** 24 rows (12 `order_id`s) with conflicting field values require manual domain-expert review before they can be used in analysis. |
| 5 | **Returned orders indistinguishable via flag alone.** 163 returned orders carry no return-specific `data_quality_flag`. Analysis relying solely on `data_quality_flag = "Clean"` would inadvertently include some returned orders. |
| 6 | **Pending payment status unaddressed.** 86 records with `payment_status = "Pending"` are not flagged; their treatment in downstream analysis (include or exclude) is not specified in the source files. |
| 7 | **Sales and profit mismatches not corrected.** 51 sales and 54 profit mismatches were flagged but left uncorrected. Correct values cannot be determined without access to source transaction records. |
| 8 | **38 trailing unnamed columns in `raw_orders`.** The file contains 38 trailing empty columns (`Unnamed: 31` through `Unnamed: 68`) — likely an artefact of the AutoRecovery process. These contain no data but add noise to the schema. |
| 9 | **Missing discount merged with zero-discount rows.** Without checking `data_quality_flag`, the 18 originally-missing discount rows are indistinguishable from genuine zero-discount records. |
| 10 | **Financial scope of excluded orders unknown.** The total sales/profit value of the 377 rows excluded from summaries (cancelled, returned, failed, refunded) is **not available** in the three provided files. Returned and refunded financials (potential material revenue reversals) are not separately summarised in the pivot sheets. |

---

## 10. Screenshots

---

### Screenshot 1 — Raw Dataset Before Cleaning (`raw_orders.xlsx → raw_orders`)

![Main Dashboard](screenshots/raw_data_preview.png)

---

### Screenshot 2 — Cleaned Dataset With Calculated Columns (`cleaned_orders.xlsx → raw_orders`)

![Main Dashboard](screenshots/cleaned_data_preview.png)

---

### Screenshot 3 — Pivot: Sales by Category (`pivot_summary.xlsx → sales_by_category`)

![Main Dashboard](screenshots/pivot_summary_1.png)

---

### Screenshot 4 — Pivot: Monthly Sales Trend (`pivot_summary.xlsx → monthly_sales_trend`)

![Main Dashboard](screenshots/pivot_summary_2.png)

---