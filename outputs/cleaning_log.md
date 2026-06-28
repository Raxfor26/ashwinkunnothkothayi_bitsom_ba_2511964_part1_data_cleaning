# Data Cleaning Log

**Project:** Orders Dataset Cleaning  
**Source Files:**
- `cleaned_orders.xlsx` — primary cleaned dataset (sheets: `raw_orders`, `business_rules`)
- `data_quality_report.xlsx` — quality audit records (sheets: `missing_values`, `duplicate_values`, `invalid_discount`, `date_issue`, `order_status_issue`, `sales,profit_mismatch`, `clean_vs_flagged`, `Complete_Summary`)
- `pivot_summary.xlsx` — aggregated summaries of cleaned data (sheets: `sales_by_region`, `sales_by_category`, `orders_by_shipmode`, `profitmargin_by_segment`, `excluded_orders_by_region`, `monthly_sales_trend`)

**Dataset:** Order records covering 2024–2025  
**Raw Row Count:** 932 rows  
**Final Row Count (after cleaning):** 912 rows

---

## 1. List of Issues Found

The following issues were identified across the dataset prior to cleaning. All counts are sourced from `data_quality_report.xlsx → Complete_Summary` and corroborated by individual issue sheets.

### 1.1 Missing Values

| Column | Missing Count | Source |
|--------|--------------|--------|
| `region` | 25 rows | `data_quality_report.xlsx → missing_values` |
| `ship_mode` | 21 rows | `data_quality_report.xlsx → missing_values` |
| `discount` | 18 rows | `data_quality_report.xlsx → missing_values` |

> **Note:** The 18 missing `discount` rows were merged with existing zero-discount records in the final dataset. They are therefore not separately listed as a distinct group in the `missing_values` worksheet (noted in the `Listed in worksheet` column as: *"No (missing rows merged with other 0 discount values)"*).
> One record (`ORD-2024-10113` in the `missing_values` preview) had both a missing region and other co-occurring issues; it appears in combined flag strings in `raw_orders → data_quality_flag`.

### 1.2 Duplicate Records

| Metric | Count | Source |
|--------|-------|--------|
| Total rows in raw file | 932 | `data_quality_report.xlsx → duplicate_values` |
| Exact duplicate rows found | 40 | `data_quality_report.xlsx → duplicate_values` |
| Exact duplicate rows removed | 20 | `data_quality_report.xlsx → duplicate_values` |
| `order_id`s with conflicting data | 12 unique IDs (24 rows) | `data_quality_report.xlsx → duplicate_values` |
| Rows retained and flagged (conflicting duplicates) | 24 | `data_quality_report.xlsx → clean_vs_flagged` |

> **Note:** The 40 exact duplicate rows represent 20 duplicate pairs (one copy of each pair was removed, yielding 20 removals). The 12 `order_id`s with conflicting data had their rows **retained** but **flagged** rather than removed.

### 1.3 Invalid Discount Values

| Issue | Count | Source |
|-------|-------|--------|
| Negative discount values | 15 | `data_quality_report.xlsx → invalid_discount` |
| Discounts above allowed range | 15 | `data_quality_report.xlsx → invalid_discount` |

> The discount values above the allowed range observed in the data are **0.55** and **0.65** (i.e., 55% and 65%), visible in `cleaned_orders_AutoRecovered_.xlsx → raw_orders → discount` column.

### 1.4 Date Sequence Issues

| Issue | Count | Source |
|-------|-------|--------|
| `ship_date` before `order_date` (before duplicate removal) | 95 | `data_quality_report.xlsx → date_issue` |
| `ship_date` before `order_date` (after duplicate removal) | 91 | `data_quality_report.xlsx → date_issue` |
| Mixed date formats in raw file | 4 | `data_quality_report.xlsx → date_issue` |

> Examples from `data_quality_report.xlsx → date_issue`: `ORD-2024-10003` (order_date: 2024-08-06, ship_date: 2024-06-15) and `ORD-2025-10007` (order_date: 2025-10-04, ship_date: 2025-04-16). The `data_check` column in `raw_orders` marks these as `"ERROR: Shipped Before Ordered"`.

### 1.5 Order & Payment Status Issues

| Issue | Count | Source |
|-------|-------|--------|
| Cancelled orders | 145 | `data_quality_report.xlsx → order_status_issue` |
| Returned orders | 163 | `data_quality_report.xlsx → order_status_issue` |
| Failed payment | 69 | `data_quality_report.xlsx → Complete_Summary` |
| Refunded payment | 71 | `data_quality_report.xlsx → Complete_Summary` |

### 1.6 Sales & Profit Calculation Mismatches

| Issue | Count | Source |
|-------|-------|--------|
| `sales` mismatches vs. `calculated_sales` | 51 | `data_quality_report.xlsx → sales,profit_mismatch` |
| `profit` mismatches vs. `calculated_profit` | 54 | `data_quality_report.xlsx → sales,profit_mismatch` |
| Records with both mismatches | 35 | `data_quality_report.xlsx → sales,profit_mismatch` |

> The mismatch is computed by comparing the original `sales` and `profit` columns against the derived `calculated_sales` and `calculated_profit` columns in `cleaned_orders_AutoRecovered_.xlsx → raw_orders`.

---

## 2. Cleaning Actions Performed

All actions below are sourced from `data_quality_report.xlsx` (individual issue sheets and `clean_vs_flagged`).

### 2.1 Raw File Preservation
The original raw file (`raw_orders.xlsx`) was **not overwritten**. A separate cleaned file (`cleaned_orders.xlsx`) was created. *(Source: `cleaned_orders_AutoRecovered_.xlsx → business_rules`, Rule: "Raw file")*

### 2.2 Missing Value Imputation

| Column | Action | Source |
|--------|--------|--------|
| `region` (25 rows) | Filled with `"Unknown"` | `data_quality_report.xlsx → missing_values` |
| `ship_mode` (21 rows) | Filled with `"Unknown"` | `data_quality_report.xlsx → missing_values` |
| `discount` (18 rows) | Filled with `0` | `data_quality_report.xlsx → missing_values` |

These imputed records are also reflected in `pivot_summary.xlsx → sales_by_region` (where `Unknown` appears as a region with total sales of ₹2,94,896.50 and profit of ₹99,905.37) and `pivot_summary.xlsx → orders_by_shipmode` (where `Unknown` accounts for 20 orders).

### 2.3 Duplicate Removal and Flagging

- **Exact duplicates (40 rows → 20 removed):** One copy of each exact duplicate pair was removed, retaining 20 rows. The 20 retained copies are included in the cleaned dataset.
- **Conflicting duplicates (24 rows across 12 `order_id`s):** All 24 rows were **retained** in the cleaned file and marked in the `data_check` column. The `data_quality_flag` column was updated to indicate the conflict.

*(Source: `data_quality_report.xlsx → duplicate_values`)*

### 2.4 Discount Cleaning

- **Negative discounts (15 rows):** The `cleaned_discount` column was set to `0`. The original `discount` value was retained as-is in the `discount` column. Records were flagged as `"Negative discount"` in `data_quality_flag`.
- **Discounts above allowed range (15 rows):** The `cleaned_discount` column was set to `0`. Records were flagged as `"Discount above allowed range"` in `data_quality_flag`.

*(Source: `data_quality_report.xlsx → invalid_discount`)*

### 2.5 Date Standardisation

- **Mixed date formats (4 rows):** All date fields were standardised to `dd-mm-yyyy` format. *(Source: `data_quality_report.xlsx → date_issue`, action taken: "changed to dd-mm-yyyy")*
- **Ship date before order date (91 rows after deduplication):** Records were **not corrected** (dates were left as-is). The `data_check` column was set to `"ERROR: Shipped Before Ordered"` and `shipping_delay_days` reflects a negative value.

### 2.6 Derived / Calculated Columns Added

The following columns were computed and added to the cleaned dataset (`cleaned_orders_AutoRecovered_.xlsx → raw_orders`):

| Column | Description |
|--------|-------------|
| `order_month` | Extracted from `order_date` |
| `order_year` | Extracted from `order_date` |
| `shipping_delay_days` | Computed as `ship_date − order_date` (negative = shipped before ordered) |
| `calculated_sales` | Re-derived sales figure (formula-based) |
| `calculated_profit` | Re-derived profit figure (formula-based) |
| `profit_margin` | Computed as `calculated_profit / calculated_sales` |
| `data_quality_flag` | Composite flag field combining all issue labels per row |
| `data_check` | Binary check field: `"No duplicate"` or `"ERROR: Shipped Before Ordered"` |
| `cleaned_discount` | Corrected discount value (negatives and out-of-range values set to 0) |

*(Source: `cleaned_orders_AutoRecovered_.xlsx → business_rules`, Rule: "Calculated fields")*

### 2.7 Order / Payment Status Flagging

| Status | Action | Count |
|--------|--------|-------|
| Cancelled orders | Flagged as `"Order cancelled"` in `data_quality_flag` | 145 |
| Returned orders | Not flagged on the basis of return alone; other co-occurring issues (payment failed, refund) were flagged separately | 163 |
| Failed payment | Flagged as `"Payment failed"` in `data_quality_flag` | 69 |
| Refunded payment | Flagged as `"Payment refund"` in `data_quality_flag` | 71 |

*(Source: `data_quality_report.xlsx → order_status_issue`)*

### 2.8 Sales & Profit Mismatch Flagging

- Rows where `sales ≠ calculated_sales`: flagged as `"Sales calculation mismatch"` — 51 rows.
- Rows where `profit ≠ calculated_profit`: flagged as `"Profit calculation mismatch"` — 54 rows.
- 35 rows had both mismatches and received both flags.

*(Source: `data_quality_report.xlsx → sales,profit_mismatch`)*

---

## 3. Business Rules Applied

All rules are sourced directly from `cleaned_orders_AutoRecovered_.xlsx → business_rules` sheet.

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

---

## 4. Assumptions Made

The following assumptions were made during the cleaning process, inferred from the three source files. Where a rule was ambiguous, the observed treatment in the data is noted.

1. **Discount threshold for "unusually high":** The business rule (`business_rules`, Rule 5) states to flag "unusually high discounts" without specifying an explicit numeric cutoff. Based on the observed data in `raw_orders → discount`, the threshold was applied at **above 50% (i.e., discount > 0.50)**. Discount values of 0.55 and 0.65 were the only values above 0.50 in the dataset and were both flagged and cleaned to 0 in `cleaned_discount`.

2. **Missing discount treated as zero:** Per business rule 4, missing `discount` values (18 rows) were filled with `0`, on the assumption that all other sales fields for those rows were valid. Because these rows now appear identical in the `discount` column to genuine zero-discount records, they were **not separately listed** in the `missing_values` worksheet (noted as: *"No (missing rows merged with other 0 discount values)"*).

3. **Returned orders not flagged as a primary issue:** The `order_status_issue` sheet records that returned orders (163 rows) were *"not flagged on the basis of returned"*. The assumption is that returned orders are a normal business outcome and are handled at the reporting stage (excluded from sales summaries) rather than being a data quality issue requiring a flag.

4. **Negative `shipping_delay_days` = data error, not business rule:** Where `ship_date` precedes `order_date`, the computed `shipping_delay_days` is negative (e.g., −52, −171, −323 days). These are treated as data entry errors and flagged via `data_check = "ERROR: Shipped Before Ordered"`. No correction of the underlying dates was applied — the original date values were left unchanged.

5. **`cleaned_discount` replaces invalid discounts with 0:** For both negative discounts and discounts above the allowed range, `cleaned_discount` was set to `0`. The original `discount` column was not altered, preserving the raw value for audit purposes.

6. **Conflicting duplicate `order_id`s retained:** When the same `order_id` appeared multiple times with differing field values (12 `order_id`s, 24 rows), **all rows were retained** and flagged rather than selecting one version. The assumption is that the correct record cannot be determined programmatically and requires human review.

7. **Pending payment status not flagged:** Records with `payment_status = "Pending"` (86 rows) were not assigned a specific flag in `data_quality_flag`. The assumption is that "Pending" is an in-progress state rather than an error condition.

8. **Pivot summaries cover completed orders only:** The `pivot_summary.xlsx` aggregations (sales by region, category, segment, monthly trend) are based exclusively on `order_status = "Completed"` records (604 rows), consistent with business rule 6. Cancelled (145), Returned (163), Failed (69), and Refunded (71) records are excluded from sales summaries or summarised separately.

---

## 5. Records Removed

| Removal Reason | Records Removed | Source |
|----------------|-----------------|--------|
| Exact duplicate rows | **20 rows** | `data_quality_report.xlsx → duplicate_values` |
| **Total removed** | **20 rows** | |

- The raw file contained **932 rows**. After removing 20 exact duplicate rows (one copy from each of 20 duplicate pairs), the cleaned file contains **912 rows**.
- No other records were deleted. Records with data quality issues (missing values, invalid discounts, date errors, order status issues, calculation mismatches) were **retained and flagged** rather than removed.

*(Source: `data_quality_report.xlsx → duplicate_values` and `clean_vs_flagged`)*

---

## 6. Records Flagged

A total of **311 rows** carry at least one flag in `data_quality_flag`. **114 rows** carry more than one flag simultaneously. The remaining **601 rows** are marked `"Clean"`.

*(Source: `data_quality_report.xlsx → clean_vs_flagged`)*

### 6.1 Flag Summary

| Flag | Flagged Row Count | Source |
|------|-------------------|--------|
| `Order cancelled` | 145 | `data_quality_report.xlsx → order_status_issue` |
| `Profit calculation mismatch` | 54 | `data_quality_report.xlsx → sales,profit_mismatch` |
| `Sales calculation mismatch` | 51 | `data_quality_report.xlsx → sales,profit_mismatch` |
| `Missing region` (imputed to "Unknown") | 25 | `data_quality_report.xlsx → missing_values` |
| `Missing ship mode` (imputed to "Unknown") | 21 | `data_quality_report.xlsx → missing_values` |
| `Missing discount` (imputed to 0) | 18 | `data_quality_report.xlsx → missing_values` |
| `Negative discount` | 15 | `data_quality_report.xlsx → invalid_discount` |
| `Discount above allowed range` | 15 | `data_quality_report.xlsx → invalid_discount` |
| `Ship date before order date` | 91 | `data_quality_report.xlsx → date_issue` |
| `Payment failed` | 69 | `data_quality_report.xlsx → Complete_Summary` |
| `Payment refund` | 71 | `data_quality_report.xlsx → Complete_Summary` |
| **Total flagged instances (across all flags)** | **575** | `data_quality_report.xlsx → clean_vs_flagged` |

> The total flagged instances (575) exceeds flagged row count (311) because many rows carry multiple flags simultaneously (114 rows have more than one flag).

### 6.2 Flagging Approach for Conflicting Duplicates

| Detail | Count |
|--------|-------|
| `order_id`s with conflicting data | 12 unique IDs |
| Rows retained and flagged (conflicting duplicates) | 24 rows |

*(Source: `data_quality_report.xlsx → duplicate_values` and `clean_vs_flagged`)*

### 6.3 Records Excluded from Sales Summaries

Per business rule 6, the following records were excluded from completed-sales pivot summaries in `pivot_summary.xlsx`:

| Exclusion Category | Count | Source |
|--------------------|-------|--------|
| Cancelled orders | 145 | `pivot_summary.xlsx → excluded_orders_by_region` |
| Returned orders | 163 | `pivot_summary.xlsx → excluded_orders_by_region` |
| **Total excluded (Cancelled + Returned)** | **308** | `pivot_summary.xlsx → excluded_orders_by_region` |
| Failed payment | 69 | `pivot_summary.xlsx → excluded_orders_by_region` |
| Refunded payment | 71 | `pivot_summary.xlsx → excluded_orders_by_region` |
| **Total excluded (Failed + Refunded)** | **140** | `pivot_summary.xlsx → excluded_orders_by_region` |
| **Total rows excluded from sales summary** | **377** | `data_quality_report.xlsx → clean_vs_flagged` |
| Payment refunded summarised separately | 71 | `data_quality_report.xlsx → clean_vs_flagged` |
| **Rows in completed-sales summary** | **604** | `data_quality_report.xlsx → clean_vs_flagged` |

> **Note:** The overlap between exclusion categories (e.g., a row that is both cancelled and has a failed payment) means the sum of individual exclusion counts (308 + 140 = 448) exceeds the total 377 unique rows excluded. The figure 377 reflects unique rows after deduplication across statuses.

---

## 7. Limitations of the Cleaning Process

1. **No explicit discount threshold documented:** The business rule defines "unusually high discounts" without specifying a numeric cutoff value. The threshold of >50% was inferred from the data itself (the only out-of-range values were 0.55 and 0.65). If the intended business threshold differs, re-classification may be needed.

2. **Date errors not corrected:** The 91 records where `ship_date` precedes `order_date` were flagged but not corrected. The root cause (data entry error vs. system issue) is unknown, and no corrected date values are available in any of the three source files. These records remain in the dataset with negative `shipping_delay_days`.

3. **4 mixed-format date records:** Date standardisation was applied to 4 records with mixed formats. The original raw date values (before standardisation) are not retained in the cleaned file, so the exact nature of the format inconsistency cannot be audited from the three provided files alone.

4. **Conflicting duplicate rows unresolved:** 24 rows (12 `order_id`s) with conflicting field values were retained and flagged but not resolved. The correct version of each conflicting record is not determinable from the data provided. These rows require manual review by a domain expert before they can be used in analysis.

5. **Returned orders not flagged:** 163 returned orders carry no specific return-related flag in `data_quality_flag`. They are excluded from sales summaries but are indistinguishable from clean records within the `data_quality_flag` column alone. Analysis relying solely on `data_quality_flag = "Clean"` would inadvertently include some returned orders.

6. **Pending payment status unaddressed:** 86 records with `payment_status = "Pending"` are not flagged in `data_quality_flag`. Their treatment in downstream analysis (include or exclude) is not specified in any of the three source files.

7. **Sales and profit mismatches not corrected:** 51 sales and 54 profit mismatches were flagged but left uncorrected. The discrepancy between `sales` and `calculated_sales` (and `profit` vs. `calculated_profit`) is preserved in both columns. The correct values cannot be determined without access to source transaction records.

8. **38 trailing unnamed columns in `raw_orders`:** The file `cleaned_orders.xlsx` contains 38 trailing empty columns (`Unnamed: 31` through `Unnamed: 68`) — likely an artefact of the AutoRecovery process. These columns contain no data and were not present in the business rules or quality report. Their presence does not affect data values but adds noise to the schema.

9. **Missing discount merged with zero-discount rows:** The 18 missing `discount` rows were filled with `0` and are no longer distinguishable from genuine zero-discount records in the `discount` column. The `data_quality_flag` column records `"Missing discount"` for these rows, but if the flag is disregarded, no column-level indicator remains.

10. **Scope of pivot summaries is limited:** The `pivot_summary.xlsx` aggregations cover only `order_status = "Completed"` records. Returned and refunded order financials (which may represent material revenue reversals) are **not summarised** in the provided pivot sheets. The total value of cancelled (145), returned (163), or refunded (71) orders is not available in the three provided files.

---

*This log was compiled from data contained exclusively within the three provided files: `cleaned_orders.xlsx`, `data_quality_report.xlsx`, and `pivot_summary.xlsx`. Any items marked as "Data not available" reflect the absence of that information within these files.*
