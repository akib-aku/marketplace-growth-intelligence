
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
