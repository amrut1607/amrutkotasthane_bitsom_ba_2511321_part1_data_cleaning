# Data Cleaning Log - Part 1
**Student Name:** Amrut Kotasthane  
**Student ID:** bitsom_ba_2511321  
## Data Profile Summary
- **Initial Records:** 932
- **Initial Columns:** 21
### Duplication Analysis
- **Exact Duplicates Removed:** 20
- **Conflicting Order ID Records Flagged:** 24
### Date Validation
- **Missing Order Dates:** 688
- **Missing Ship Dates:** 702
- **Date Sequence Violations (Ship Date < Order Date):** 2
### Missing Values & Imputation
- **Missing Region Values Imputed:** 25
- **Missing Ship Mode Values Imputed:** 21
### Discount Validation
- **Missing Discounts Imputed:** 26
- **Inconsistent Missing Discounts (Set to 0):** 0
- **Negative Discounts Flagged:** 15
- **High Discounts (>85%) Flagged:** 0
### Order Status Analysis
- **Completed Orders:** 604
- **Non-Completed Orders (Excluded from completed-sales summaries):** 145
### Calculated vs Original Sales Mismatch
- **Mismatched Sales Records Flagged:** 42
## Final Data Quality Report Summary
- **Clean Records (Passes all checks):** 47 (5.15%)
- **Flagged Records (Has anomalies):** 865 (94.85%)

### Detailed Issue Distribution
| Issue Type                             |   Occurrence Count |
|:---------------------------------------|-------------------:|
| Invalid/Missing date                   |                859 |
| Original vs Calculated Sales Mismatch  |                 42 |
| Missing region (imputed as Unknown)    |                 25 |
| Conflicting Order ID duplicate         |                 24 |
| Missing ship_mode (imputed as Unknown) |                 21 |
| Negative discount value                |                 15 |
| Ship date earlier than order date      |                  2 |

## Business Assumptions & Rules Implemented
1. **Missing Regions/Ship Modes:** Imputed as `'Unknown'` to keep the orders in analysis but categorized as un-attributed.
2. **Missing Discounts:** Inferred as `0.0` when sales matches standard pricing (`quantity * unit_price`), preventing data loss.
3. **Inconsistent Sales & Profit:** Re-calculated sales and profit to establish mathematical integrity based on quantity, unit price, and discount. The original fields are preserved for audit purposes.
4. **Out-of-Sequence Dates:** Orders with `ship_date` before `order_date` are flagged, representing systematic logistics errors.
5. **Exclusion Mask:** Only orders with status `'Completed'` should be summarized for sales revenue reporting. Failed, Cancelled, and Refunded sales are excluded from sales totals.
