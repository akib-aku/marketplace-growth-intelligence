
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

**Note:** These checks validate observed key relationships but do not establish database-level foreign key constraints.
