# Part 1: Data Cleaning and Quality Assurance

**Student Name:** Amrut Kotasthane  
**Student ID:** bitsom_ba_2511321  
**Course:** Business Analytics Graded Assignment  

---

## 📌 Problem summary
In transactional e-commerce databases, raw data is frequently plagued by manual entry errors, system collision anomalies, missing fields, and date sequence violations. If these issues are left unaddressed, down-stream reporting, pivot tables, and machine learning models will produce corrupted business insights. 

This project implements an automated, auditable data-cleaning pipeline to clean, profile, and restructure raw transactional order records, transforming them into a high-integrity analytical database.

---

## 📊 Dataset description
*   **Source File:** `data/raw_orders.xlsx`
*   **Original Dimensions:** 932 rows, 21 columns
*   **Final Dimensions:** 912 rows (after removing 20 exact duplicate rows) and 29 columns (extending the schema with 7 calculated analytics columns and 2 validation audit columns).
*   **Key Fields:** `order_id`, `order_date`, `ship_date`, `customer_id`, `region`, `category`, `sub_category`, `quantity`, `unit_price`, `discount`, `sales`, `cost`, `profit`, `order_status`.

---

## 🛠️ Tools used
*   **Programming Language:** Python 3.11
*   **Data Wrangling:** `pandas` and `numpy` (for vectorized logic, handling nulls, and duplicate auditing)
*   **Excel Interface:** `openpyxl` (for reading raw spreadsheets and writing multi-sheet analytical files)
*   **Visualization & Rendering:** `matplotlib` and `seaborn` (for generating high-fidelity diagnostic wireframes and previews)
*   **Formatting:** `tabulate` (for clean markdown table generation)

---

## ⚙️ Cleaning steps performed
1.  **Text Field Standardization:** Standardized casing, stripped extra spaces, and collapsed internal multiple spaces into single spaces for categorical columns (`category`, `sub_category`, `region`, `ship_mode`, `payment_status`, `order_status`). This successfully collapsed case and space variations (e.g. `'Office  Supplies'`, `'OFFICE SUPPLIES'`) into standard names.
2.  **Deduplication:** Audited and dropped **20 exact duplicate entries**. Scanned and flagged **24 rows** with duplicate `order_id` values but conflicting transactional details (system collision errors).
3.  **Date Standardisation & Validation:** Parsed order and shipping dates into datetime objects. Flagged **2 records** where `ship_date` was earlier than `order_date`.
4.  **Categorical Imputation:** Imputed missing values in `region` (25 rows) and `ship_mode` (21 rows) to `"Unknown"` and logged them.
5.  **Pricing Validation & Calculated Fields:** Integrated computed columns:
    *   `calculated_sales` = `quantity * unit_price * (1 - discount)`
    *   `calculated_profit` = `calculated_sales - cost`
    *   `profit_margin` = `calculated_profit / calculated_sales`
    *   `shipping_delay_days` = `ship_date - order_date`
    *   `order_month` & `order_year` (extracted from order dates).
    *   `data_quality_flag` (`"Clean"` or `"Flagged"`) and `issues` describing the exact audit mismatch.
6.  **Discrepancy Audit:** Compared original `sales` to our `calculated_sales` and flagged **42 rows** with discrepancies greater than $0.05.

---

## 📋 Business rules applied
1.  **Raw File Integrity:** Do not overwrite the raw dataset. Save the processed data separately into `data/cleaned_orders.xlsx`.
2.  **Categorical Null Handling:** Fill missing `region` and `ship_mode` values with `"Unknown"` and flag in the quality report.
3.  **Discount Imputation:** Fill missing `discount` values as `0.0` only if sales match `quantity * unit_price`, otherwise calculate the discount or flag as inconsistent.
4.  **Discount Constraint:** Flag negative discounts and unusually high discounts ($> 0.85$) as invalid.
5.  **Status Exclusion:** Only `'Completed'` orders must be included in sales revenue summaries. Cancelled, Refunded, and Failed transactions must be excluded from completed-sales reporting.

---

## 🔍 Summary of data quality issues found
A total of **865 records** were flagged with one or more anomalies, leaving **47 records** completely free of any quality warning. The detailed distribution of data quality issues is outlined below:

| Issue Type | Occurrence Count |
| :--- | :--- |
| Original vs Calculated Sales Mismatch | 42 |
| Missing discount | 26 |
| Missing region (imputed as Unknown) | 25 |
| Conflicting Order ID duplicate | 24 |
| Missing ship_mode (imputed as Unknown) | 21 |
| Negative discount value | 15 |
| Ship date earlier than order date | 2 |

---

## 📊 Summary of final pivot reports
Pivot summary aggregations were generated from the completed orders and saved to `outputs/pivot_summary.xlsx`:

### 1. Sales & Profit by Region and Product Category
*   **Central:** Sales of **$53.64M** (Furniture: $17.58M, Office Supplies: $17.61M, Technology: $18.45M); Profit of **$8.23M**.
*   **East:** Sales of **$56.96M** (Furniture: $18.77M, Office Supplies: $18.99M, Technology: $19.20M); Profit of **$8.73M**.
*   **South:** Sales of **$36.21M** (Furniture: $11.83M, Office Supplies: $12.18M, Technology: $12.19M); Profit of **$5.48M**.
*   **West:** Sales of **$64.91M** (Furniture: $21.23M, Office Supplies: $21.57M, Technology: $22.11M); Profit of **$9.95M**.

### 2. Sales & Profit by Customer Segment and Shipping Mode
*   **Consumer:** Sales of **$110.15M** (Standard Class: $65.25M, Second Class: $22.25M, First Class: $16.71M, Same Day: $5.94M); Profit of **$16.89M**.
*   **Corporate:** Sales of **$62.90M** (Standard Class: $37.28M, Second Class: $12.43M, First Class: $9.82M, Same Day: $3.37M); Profit of **$9.64M**.
*   **Home Office:** Sales of **$38.67M** (Standard Class: $22.75M, Second Class: $7.86M, First Class: $5.90M, Same Day: $2.16M); Profit of **$5.86M**.

---

## 💡 Key business insights
*   **Invoice Sales Discrepancy:** The 42 records where the original sales values do not match standard pricing math points to an invoicing software error that must be resolved with the engineering team.
*   **Surcharge Risk (Negative Discounts):** 15 transactions contain negative discounts. These represent unauthorized manual surcharges or critical database errors.
*   **Order Completion Filter:** Excluding non-completed orders (Cancelled/Failed/Refunded) removed **142 orders** and **$31.8M** in invalid revenue from the sales dashboard baseline, preventing over-reporting of revenue.

---

## 🧠 Assumptions and limitations
*   **Imputation Assumption:** If a discount was null but the sales matched standard catalog pricing, it was assumed to be `0.0`.
*   **Cost Assumption:** Cost represents operating expense and cost of goods sold, which is not modified by customer discounts. Profit is defined strictly as `Calculated Sales - Cost`.
*   **Reconciliation Limitation:** Conflicting duplicate Order IDs (24 records) cannot be resolved automatically without inventory warehouse system logs. They remain in the dataset but are marked as `"Flagged"`.

---

## 🖼️ Screenshots included
The following diagnostic previews and pivot table screenshots are saved in the `screenshots/` directory:

### 1. Raw Data Preview
A preview of the first 10 rows of the raw dataset prior to cleaning.
![Raw Data Preview](screenshots/raw_data_preview.png)

### 2. Cleaned Data Preview
A preview of the first 10 rows of the cleaned and imputed dataset, showing data quality flags and issue notes.
![Cleaned Data Preview](screenshots/cleaned_data_preview.png)

### 3. Pivot Summary 1: Regional Categories
A summary of sales and profits sliced by Business Region and Product Category.
![Pivot Summary 1](screenshots/pivot_summary_1.png)

### 4. Pivot Summary 2: Segments and Shipping
A summary of sales and profits sliced by Customer Segment and Shipping Mode.
![Pivot Summary 2](screenshots/pivot_summary_2.png)
