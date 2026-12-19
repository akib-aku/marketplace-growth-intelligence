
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
