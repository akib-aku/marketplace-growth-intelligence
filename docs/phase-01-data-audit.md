
# Phase 01: Data Understanding & Audit

## Dataset
Brazilian E-Commerce Public Dataset by Olist

## Table Analyzed
Orders

## Initial Findings

- Missing order_id: 0
- Missing customer_id: 0
- Missing order_status: 0
- Missing purchase timestamp: 0
- Missing approval timestamp: 160
- Missing carrier delivery date: 1783
- Missing customer delivery date: 2965
- Duplicate full rows: 0

## Initial Interpretation

Missing delivery dates may be related to
order lifecycle status.

Missing values should not automatically
be deleted before investigating their causes.

## Next Investigation

- Analyze missing values by order status.
- Calculate missing value percentages.
- Verify order_id uniqueness.
- Validate date columns.
- Investigate potential data quality issues.

## Status
Initial audit completed.
Further validation in progress.

### Date Sequence Validation Findings

Three chronological validation rules were investigated:

| Validation Rule | Affected Orders |
|---|---:|
| Approval before purchase | 0 |
| Carrier date before approval date | 1,359 |
| Customer delivery before carrier date | 23 |
| Delivered orders with missing dates | 23 |

**Key findings:**

- 1,405 distinct orders (approximately 1.41% of all orders) were affected by at least one of the three investigated anomaly categories.
- No overlap was found between the three anomaly categories.
- Carrier-before-approval anomalies were concentrated in April, July, and August 2018.
- Monthly anomaly rates must be examined before concluding that these months had unusually poor data quality.

**Data treatment decision:** No records or timestamps have been deleted, replaced, or imputed. All identified anomalies are retained for further investigation.

### Monthly Carrier Date Anomaly Analysis

The monthly analysis identified a strong concentration of carrier-before-approval anomalies in 2018.

| Month | Total Approved-Date Orders | Anomalies | Anomaly Rate |
|---|---:|---:|---:|
| April 2018 | 6,778 | 393 | 5.80% |
| July 2018 | 6,176 | 565 | 9.15% |

April–August 2018 accounted for 1,236 of the 1,359 carrier-date anomalies (approximately 90.95%).

**Interpretation:**

The anomaly distribution suggests a possible time-specific data quality issue. However, the underlying cause has not been established. Further investigation would be required before attributing the pattern to a particular operational or technical problem.

**Denominator note:** Monthly rates use orders with non-null approval timestamps (99,281 records), rather than all 99,441 orders.

**Data treatment:** No timestamps were altered, and no anomalous records were removed.

### Foreign Key / Referential Integrity Audit

Seven candidate foreign key relationships were evaluated across the Olist dataset.

**Results:**
- Six relationships had zero missing and zero orphan foreign keys.
- The product category relationship had 610 missing category values and 13 orphan category records.
- The 610 missing categories are consistent with the previously identified products having incomplete descriptive attributes.
- The 13 orphan category records require further investigation because their category names are not present in the category translation table.

No records were modified, deleted, or imputed during this audit.

**Note:** These checks validate observed key relationships but do not establish database-level foreign key constraints.

**Orphan Category Investigation**

Further investigation identified two category names missing from the translation table:

| Category | Product Records |
|---|---:|
| `portateis_cozinha_e_preparadores_de_alimentos` | 10 |
| `pc_gamer` | 3 |
| **Total** | **13** |

All 13 product records contain non-null values for the four descriptive attributes and four physical attributes examined.

**Finding:** The observed issue is a translation-table coverage gap. There is insufficient evidence to classify these product records as invalid or corrupted.

No category translations were manually created, and no records were modified or deleted.

### Order Items Business Logic Audit

Total records: 112,650

**Price and Freight Validation**
- No negative product prices were found.
- No negative freight values were found.
- 383 records (approximately 0.34%) had zero freight value.
- These 383 records belonged to 339 distinct orders.
- The reason for zero freight values could not be established from the available data.

**Shipping Date Validation**
- No missing shipping limit dates.
- No unparseable shipping limit dates.
- All values were successfully converted to datetime.

**Order Item Sequence Validation**
- 98,666 distinct orders were identified in the Order Items table.
- No duplicate item IDs within an order were found.
- Every order's item numbering started at 1 and followed a continuous sequence.
- No sequence anomalies were detected.

**Conclusion:** The tested Order Items business rules passed. Zero freight records were retained for further business-context investigation. No records were modified or deleted.

### Payment Table Audit

**Table:** `olist_order_payments_dataset.csv`

**Record-level validation**
- Total records: 103,886
- Missing values: 0
- Exact duplicate rows: 0
- Candidate composite primary key: `order_id + payment_sequential`
- Negative payment values: 0
- Zero payment values: 9
- Negative installments: 0
- Zero installments: 2

**Payment type distribution**
- Credit card: 76,795 payment records
- Boleto: 19,784
- Voucher: 5,775
- Debit card: 1,529
- Not defined: 3

**Zero-value and installment observations**
- Nine records have zero payment value. Six use vouchers and three have `not_defined` payment type.
- Three `not_defined` records all have zero payment value.
- Two records have zero installments despite positive credit card payment values.
- These records were retained without modification because their underlying business explanations have not been established.

**Order-level payment aggregation**
- Orders with payment records: 99,440
- Orders with multiple payment records: 2,961
- Orders with multiple distinct payment methods: 2,246
- Maximum payment records for one order: 29

**Order Items vs Payment Reconciliation**

Order-level item totals were calculated as:

`order_total = total_price + total_freight`

The result was reconciled against aggregated payment values using an outer join.

| Reconciliation status | Orders |
|---|---:|
| Both tables | 98,665 |
| Payment only | 775 |
| Order Items only | 1 |

Among 98,665 matched orders:
- Exact matches: 98,284
- Mismatches: 381
- Mismatch rate: approximately 0.386%

**Mismatch characteristics**
- Payment higher than order total: 291
- Payment lower than order total: 90
- Maximum positive difference: R$182.81
- Maximum negative difference: -R$51.62

Difference magnitude:
- R$0.01–0.10: 122 orders
- R$0.11–1.00: 10 orders
- R$1.01–10.00: 151 orders
- R$10.01–50.00: 90 orders
- Above R$50.00: 8 orders

**Payment method analysis**

Debit card had the highest observed mismatch rate (0.589%), followed by credit card (0.451%). Credit card accounted for the largest number of mismatches (335).

Among mismatched orders, credit card payments had a mean absolute difference of R$9.55 and a maximum difference of R$182.81.

These are descriptive associations, not evidence that payment method causes reconciliation differences. Smaller payment-method groups require cautious


### Sellers Table Audit

**Table:** `olist_sellers_dataset.csv`

**Structural validation**
- Total records: 3,095
- Total columns: 4
- Missing values: 0
- Exact duplicate rows: 0
- Unique seller IDs: 3,095
- Duplicate seller IDs: 0
- Candidate primary key: `seller_id`

**Geographic distribution**
- Unique states: 23
- Unique cities: 611
- Unique ZIP prefixes: 2,246
- São Paulo (SP): 1,849 sellers (approximately 59.74%)
- Paraná (PR): 349 sellers
- Minas Gerais (MG): 244 sellers

Seller locations are concentrated in São Paulo, which accounts for more than half of all sellers.

**ZIP prefix consistency**
- 34 ZIP prefixes are associated with multiple cities.
- 17 ZIP prefixes are associated with multiple states.

ZIP prefix alone should not be treated as a unique geographic identifier.

**Seller activity analysis**

All 3,095 sellers have at least one associated order item.

| Metric | Mean | Median | Maximum |
|---|---:|---:|---:|
| Items per seller | 36.40 | 8 | 2,033 |
| Unique orders | 32.31 | 6 | 1,854 |
| Total item sales | R$4,391.48 | R$821.48 | R$229,472.63 |
| Total freight | R$727.60 | R$155.52 | R$51,612.55 |

The substantial difference between mean and median indicates a right-skewed seller activity distribution. Median and percentile-based metrics may therefore be more informative than the mean alone.

**Data integrity decision**

No seller records were deleted or modified. `seller_id` is a verified candidate primary key, and all seller IDs in Order Items were successfully matched to the Sellers table.

**Additional Data Type and Consistency Checks**

- 1,027 seller ZIP prefixes contain fewer than five digits when represented as integers.
- Converting ZIP prefixes to strings and applying five-character zero-padding (`zfill(5)`) produces five-digit values for all 3,095 records.
- This confirms that ZIP prefixes should be treated as string identifiers rather than numeric measurements to preserve leading zeros.
- Original unique city count: 611.
- Normalized unique city count after trimming whitespace and converting to lowercase: 611.
- Records with leading or trailing whitespace in city names: 0.
- No additional city-name variation was detected by this normalization test.

**Recommendation:** Preserve ZIP prefixes as five-character strings in the processed dataset. Keep the original raw dataset unchanged.


## Final Data Quality Assessment

### Dataset Overview

The Olist Brazilian E-Commerce dataset contains nine CSV tables with 1,610,787 total records.

### Key Integrity Findings

- Seven business tables have verified candidate primary keys.
- Reviews requires a composite key (`review_id`, `order_id`) because `review_id` alone is not unique.
- Geolocation does not yet have a verified unique key.
- Six major foreign key relationships were found to have zero missing or orphan references.
- Product category translation coverage has 610 missing category values and 13 untranslated category references.

### Major Data Quality Concerns

1. Chronological inconsistencies in order timestamps.
2. Missing product descriptive information.
3. Repeated review identifiers across different orders.
4. Exact duplicate geolocation records.
5. Payment-to-order-total reconciliation differences.
6. Zero payment values and zero installment records.
7. ZIP prefix representation requiring leading-zero preservation.

### Business Observations

- Approximately 96.88% of identified unique customers placed only one order.
- Approximately 3.12% placed multiple orders.
- Approximately 59.74% of sellers are located in São Paulo.
- Payment reconciliation matched exactly for approximately 99.61% of orders present in both Order Items and Payments.

### Data Handling Principles

- Original raw datasets remain unchanged.
- No records were deleted solely because of missing values, duplicate identifiers, or unusual numerical values.
- Potential anomalies are documented for investigation.
- Transformations will be applied in a separate processing layer.
- Business explanations and causal claims will only be made when supported by evidence.

### Phase 01 Conclusion

The initial data understanding and quality audit has established the dataset structure, candidate keys, major table relationships, data quality concerns, and preliminary business observations.

The dataset is suitable for proceeding to database development, provided that the identified limitations are documented and handled appropriately during subsequent analysis.

**Next Phase:** SQL and PostgreSQL Database Development.
