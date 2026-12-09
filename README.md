# Dawaya Pharmacy Operations KPI Dashboard

This Power BI Desktop report replaces Dawaya Pharmacy's manual three-day Excel board pack with an automated two-page dashboard tracking revenue, gross margin, year-over-year growth, target attainment, top products, and product returns across all seven branches.

## How to Open and Run

1. Open `dawaya_kpi.pbix` in Power BI Desktop. All cleaned data is embedded in the model, so no external CSV files or database connections are required to view, filter, or drill through the report.
2. To refresh the report from updated CSV exports, place all six starter files in a single local directory, open **Home > Transform data**, select the `pFolder` parameter query, replace `"C:\DA-S3\"` with your local folder path (ending with a backslash), and click **Home > Close & Apply**.

## Data Sources

All source files are UTF-8 encoded without BOM (File Origin `65001`) and represent a 1-in-50 random sample of invoice lines from 1 January 2025 to 31 October 2026 alongside matching sample-scale monthly targets for 2025–2026:

| File | Grain (What One Row Is) | Raw Rows |
|---|---|---:|
| `sales_lines_2025_2026.csv` | One invoice line (a sale when `quantity > 0`, or a return when `quantity < 0`) | 19,877 |
| `products.csv` | One pharmacy product SKU | 94 |
| `branches.csv` | One Dawaya Pharmacy branch | 7 |
| `pharmacists.csv` | One pharmacist or pharmacy assistant | 36 |
| `monthly_targets.csv` | One branch and one calendar year, with monthly net revenue targets (Jan–Dec) and `FY_total` | 14 |
| `data_dictionary.md` | Field definitions, known data issues, and reconciliation check numbers | — |

## Cleaning Steps Summary

All transformations are implemented in Power Query M with explicit data types and **0 errors** across every column:

* **`sales_lines_2025_2026.csv` (`Sales` query):**
  * Stripped `"EGP"`, commas, spaces, and non-breaking spaces from `unit_price_egp` and `net_amount_egp` across **693** text-formatted rows from old till exports (BR-05 Smouha and BR-06 Mansoura, Jan–Apr 2025) before deduplication.
  * Removed **32** exact duplicate rows using `Table.Distinct`, reducing the table from 19,877 to **19,845** rows.
  * Mapped all 35 raw branch spellings to official `branch_code` IDs via `BranchMapping` with a null-check guard confirming **0** unmapped rows.
  * Added `line_type` classifying **19,337** `"Sale"` lines (`quantity > 0`) and **508** `"Return"` lines (`quantity < 0`).
* **`monthly_targets.csv` (`Targets` query):**
  * Dropped `FY_total` to avoid double counting, unpivoted the 12 month columns, created `month_start` dates, and removed the 2 pre-opening blank cells for BR-07 Dawaya Sheikh Zayed (Jan–Feb 2025), yielding **166** target rows.
* **`products.csv`, `branches.csv`, `pharmacists.csv`:**
  * Loaded directly with explicit column types; `Pharmacists[left_on]` converts empty strings for active staff (35 of 36 rows) to `null` dates with 0 errors.

## Branch Mapping Table

The merge between `Sales` and `BranchMapping` is performed on the **raw** `branch` column before trimming or case normalization. Trimming spaces and applying proper case first collapses the 35 distinct raw values into 26 values (because 9 variants differ only by casing or trailing spaces, such as `"Dawaya Maadi "`, `"Dawaya Nasr City "`, and `"Dawaya Mansoura "`), which would leave 9 rows in a 35-row lookup table unmatched.

| # | `branch_as_typed` (Raw Value) | Raw Line Count | `branch_code` |
|---:|---|---:|---|
| 1 | `Dawaya Heliopolis` | 3,149 | BR-01 |
| 2 | `Heliopolis` | 136 | BR-01 |
| 3 | `Dawaya Helioplis` | 118 | BR-01 |
| 4 | `dawaya heliopolis` | 109 | BR-01 |
| 5 | `Dawaya Heliopolis (Masr El Gedida)` | 107 | BR-01 |
| 6 | `Dawaya Maadi` | 2,626 | BR-02 |
| 7 | `DAWAYA MAADI` | 126 | BR-02 |
| 8 | `Dawaya Maadi ` *(trailing space)* | 113 | BR-02 |
| 9 | `Dawaya El Maadi` | 103 | BR-02 |
| 10 | `Maadi` | 103 | BR-02 |
| 11 | `Dawaya Nasr City` | 3,049 | BR-03 |
| 12 | `Dawaya Nasr-City` | 134 | BR-03 |
| 13 | `Nasr City` | 121 | BR-03 |
| 14 | `Dawaya Nasr City ` *(trailing space)* | 110 | BR-03 |
| 15 | `DAWAYA NASR CITY` | 108 | BR-03 |
| 16 | `Dawaya Dokki` | 2,667 | BR-04 |
| 17 | `Dokki` | 116 | BR-04 |
| 18 | `Dawaya Dokki Branch` | 109 | BR-04 |
| 19 | `dawaya dokki` | 109 | BR-04 |
| 20 | `Dawaya Doqqi` | 89 | BR-04 |
| 21 | `Dawaya Smouha` | 2,009 | BR-05 |
| 22 | `Dawaya Smouha - Alex` | 91 | BR-05 |
| 23 | `DAWAYA SMOUHA` | 75 | BR-05 |
| 24 | `Dawaya Smoha` | 75 | BR-05 |
| 25 | `Smouha` | 66 | BR-05 |
| 26 | `Dawaya Mansoura` | 1,714 | BR-06 |
| 27 | `Mansoura` | 87 | BR-06 |
| 28 | `Dawaya Mansoura ` *(trailing space)* | 71 | BR-06 |
| 29 | `Dawaya El Mansoura` | 65 | BR-06 |
| 30 | `dawaya mansoura` | 61 | BR-06 |
| 31 | `Dawaya Sheikh Zayed` | 1,958 | BR-07 |
| 32 | `Dawaya Zayed` | 79 | BR-07 |
| 33 | `Sheikh Zayed` | 79 | BR-07 |
| 34 | `Dawaya El Sheikh Zayed` | 74 | BR-07 |
| 35 | `Dawaya Sh. Zayed` | 71 | BR-07 |

## Data Model

The model uses a star schema with **two fact tables** (`Sales`, `Targets`), **four dimension tables** (`Date`, `Branches`, `Products`, `Pharmacists`), a calculated `Measures` table, and a `Checks` audit table. All relationships are **many-to-one (`*:1`)** with **single** cross-filter direction:

| From (Fact Column) | To (Dimension Column) | Cardinality | Cross-Filter Direction |
|---|---|---|---|
| `Sales[invoice_date]` | `Date[Date]` | Many-to-one (`*:1`) | Single |
| `Sales[branch_code]` | `Branches[branch_code]` | Many-to-one (`*:1`) | Single |
| `Sales[product_id]` | `Products[product_id]` | Many-to-one (`*:1`) | Single |
| `Sales[pharmacist_id]` | `Pharmacists[pharmacist_id]` | Many-to-one (`*:1`) | Single |
| `Targets[month_start]` | `Date[Date]` | Many-to-one (`*:1`) | Single |
| `Targets[branch_code]` | `Branches[branch_code]` | Many-to-one (`*:1`) | Single |

**Why `Pharmacists` is not related to `Branches`:** `Pharmacists[branch_code]` reflects a staff member's current or latest posting rather than the branch where every historical transaction occurred, and relating `Pharmacists` to `Branches` would create an ambiguous second filter path between `Branches` and `Sales`. A transaction's branch is always determined directly from `Sales[branch_code]`.

## DAX Measures

All 13 measures reside in the `Measures` table:

1. **`Revenue`** (`"EGP "#,##0`)

       Revenue = SUM ( Sales[net_amount_egp] )

2. **`Gross Sales`** (`"EGP "#,##0`)

       Gross Sales = CALCULATE ( [Revenue], Sales[line_type] = "Sale" )

3. **`Returns Value`** (`"EGP "#,##0`)

       Returns Value = - CALCULATE ( [Revenue], Sales[line_type] = "Return" )

4. **`Returns Rate %`** (`0.0%`)

       Returns Rate % = DIVIDE ( [Returns Value], [Gross Sales] )

5. **`Cost`** (`"EGP "#,##0`)

       Cost = SUMX ( Sales, Sales[quantity] * Sales[unit_cost_egp] )

6. **`Margin`** (`"EGP "#,##0`)

       Margin = [Revenue] - [Cost]

7. **`Margin %`** (`0.0%`)

       Margin % = DIVIDE ( [Margin], [Revenue] )

8. **`Revenue LY`** (`"EGP "#,##0`)

       Revenue LY = CALCULATE ( [Revenue], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )

9. **`YoY Growth %`** (`0.0%`)

       YoY Growth % =
       VAR LY = [Revenue LY]
       RETURN
           IF ( NOT ISBLANK ( LY ) && LY <> 0, DIVIDE ( [Revenue] - LY, LY ) )

10. **`Target`** (`"EGP "#,##0`)

        Target = SUM ( Targets[target_egp] )

11. **`Target (Comparable)`** (`"EGP "#,##0`)

        Target (Comparable) =
        VAR MonthsWithSales =
            CALCULATETABLE (
                VALUES ( 'Date'[Year-Month] ),
                FILTER ( ALLSELECTED ( 'Date' ), NOT ISBLANK ( CALCULATE ( [Revenue] ) ) )
            )
        RETURN
            CALCULATE ( [Target], KEEPFILTERS ( MonthsWithSales ) )

12. **`Target Attainment %`** (`0.0%`)

        Target Attainment % =
        VAR Rev = [Revenue]
        VAR Tgt = [Target (Comparable)]
        RETURN
            IF ( NOT ISBLANK ( Rev ) && NOT ISBLANK ( Tgt ) && Tgt <> 0, DIVIDE ( Rev, Tgt ) )

13. **`Product Rank`** (`0`)

        Product Rank = RANKX ( ALLSELECTED ( Products[product_name] ), [Revenue], , DESC, DENSE )

## Check Numbers Reconciliation

| Check | `data_dictionary.md` | Model Value |
|---|---:|---:|
| Sales lines after removing exact duplicates | 19,845 | 19,845 |
| Duplicate lines removed | 32 | 32 |
| Return lines (`quantity < 0`) | 508 | 508 |
| Target rows after unpivoting (empty cells dropped) | 166 | 166 |
| Net revenue 2025 (sales minus returns, after discounts) | EGP 1,953,609.28 | EGP 1,953,609.28 |
| Net revenue 1 Jan to 31 Oct 2025 | EGP 1,610,649.75 | EGP 1,610,649.75 |
| Net revenue 1 Jan to 31 Oct 2026 | EGP 2,019,465.53 | EGP 2,019,465.53 |
| 2025 returns value | EGP 64,432.50 | EGP 64,432.50 |
| 2025 gross sales | EGP 2,018,041.78 | EGP 2,018,041.78 |

## Three Hand Checks

1. **Branch Revenue Check (`Dawaya Heliopolis`):** Filtered `Sales` to `branch_code = "BR-01"` outside Power BI and summed `net_amount_egp` = **EGP 735,847.09**; confirmed the **Revenue and attainment by branch** visual on `Overview` displays `EGP 736K` (and `EGP 735,847` when unrounded in a detail table).
2. **Single-Month Attainment Check (`2026-02`):** Summed February 2026 `net_amount_egp` (**EGP 169,593.49**) divided by February 2026 `target_egp` (**EGP 210,200.00**) = **80.7%**; confirmed the **Revenue against target by month** visual on `Overview` shows `EGP 169.6K` vs `EGP 210.2K` (`80.7%`) for `2026-02`.
3. **Top Product Revenue Check (`SKU-1012`):** Filtered `Sales` to `product_id = "SKU-1012"` (`Lantus SoloStar Pen`) for Jan–Oct 2026 and summed `net_amount_egp` = **EGP 120,525.00** (all-time **EGP 239,148.45**); confirmed row 1 of **Top 10 products by revenue** on `Overview` matches this exact figure when filtered to 2026.

## Design Choices Made

* **Duplicates removed before branch mapping:** Standardizing text amounts first and running `Table.Distinct` before joining `BranchMapping` ensures exact duplicate rows are stripped cleanly without multiplication.
* **`Target (Comparable)` as a DAX measure rather than a page filter:** Restricting target comparisons dynamically to months with recorded sales excludes November and December 2026 (`EGP 389,800.00` of future target) from 2026 attainment while preserving the full `Target` measure and full 2025–2026 calendar axis.
* **Single multi-value KPI card (`Card (new)`):** Grouping the five headline KPIs into one visual keeps Page 1 at 7 objects total, staying within the 8-visual limit per page.
* **Date slicer at `Date[Year-Month]` grain:** Slicing at the month grain aligns directly with `Targets[month_start]`, preventing partial-month selections from dropping monthly targets.
* **Month names forced to English (`"en-US"`):** Explicitly passing `"en-US"` inside `FORMAT` prevents Windows regional locale settings from rendering Arabic or non-English month labels.
* **Returns chart ranked by `Returns Value` rather than `Returns Rate %`:** Ranking the top 10 returned products by EGP value avoids surfacing low-volume items with a single return and a misleading 50%–100% rate.

## Where AI Help Was Used

AI assistance was used to structure the Power Query M cleaning steps (including the non-breaking space removal helper and raw-string branch join logic), draft the `Target (Comparable)` and `YoY Growth %` DAX patterns, and organize the documentation layout. Every query, relationship, DAX measure, and reported figure was independently executed and verified against the six source files and `data_dictionary.md`.