# Northstar Retail — Power BI practical assessment

This is a fictional US retail business, not a real employer or real customer dataset. All files are synthetic. Your assignment is to solve the business problem as a BI analyst. Do not assume the raw exports are clean.

## Start here

1. Extract this ZIP into a local folder. Keep the `data` subfolder together.
2. Read `01_BUSINESS_REQUIREMENTS.md` and `02_DATA_DICTIONARY.md` in full.
3. Use Power BI Desktop to import the included UTF-8 CSV files. No external source, paid connector, database credentials, Power BI Service or gateway are required.
4. Work in Import mode. Submit your `.pbix`, the notes and the reconciliation specified in the brief. Do not modify the original CSVs. Record any decisions you make.

Recommended time: 6 hours for the practical exercise, followed by a 20-minute live walkthrough. Report unfinished items rather than claiming they work. The report must work in Power BI Desktop without network access.

## File inventory

| Raw source file | Data rows (header excluded) |
|---|---:|
| `calendar.csv` | 731 |
| `customers.csv` | 12,000 |
| `inventory_month_end.csv` | 57,600 |
| `products.csv` | 120 |
| `regional_access.csv` | 4 |
| `returns.csv` | 7,221 |
| `sales_lines.csv` | 93,282 |
| `sales_targets.csv` | 576 |
| `stores.csv` | 24 |

Total: **171,558 source records** across 9 CSVs. Rows include deliberately duplicated and invalid records in some extracts. The row counts shown are raw counts, not the cleaned model counts.

The reporting period is January 1, 2024 – December 31, 2025. Returns processed up to January 31, 2026 are supplied for complete return-adjusted sales by original order date. All currency is USD.
