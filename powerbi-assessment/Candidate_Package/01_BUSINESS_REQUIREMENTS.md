# Business brief and assessment tasks

**Role:** BI/Data Analyst (experienced, approximately 4–5 years)  
**Company:** Northstar Retail, a fictional omnichannel retailer  
**Reporting period:** Jan 2024–Dec 2025; return events through Jan 31, 2026  
**Currency:** USD  
**Audience:** VP of Sales, Regional Managers, Finance, Inventory Operations

## Business problem

Leadership wants one interactive reporting solution to assess revenue, profitability, sales target performance and inventory availability. Finance is concerned that duplicate records and multi-event returns could inflate or distort KPIs. Regional managers need to identify underperforming stores and product categories and act on stockouts. Build the model and report from the provided exports. The reporting solution should be usable without additional data requests.

## 1. Prepare and validate the data (Power Query)

- Import all nine supplied CSVs. Set types explicitly (IDs as text; dates as dates; amounts as fixed decimal currency, quantities as integers).
- Normalize `StoreID` and `ProductID` in sales with trim and uppercase; normalize `Channel` with trim and title case. Match `Store`, `Online` to their canonical values. Customer IDs can be blank for anonymous shoppers: retain their sales and map blank to an explicit Unknown/Anonymous customer or leave them unmatched with a clearly documented policy.
- Remove exact duplicate sale records by `SaleLineID` and exact duplicate return records by `ReturnID`. If a nonidentical duplicate ever appears, do not arbitrarily select a row; flag it for review. None are needed for this assessment.
- Quarantine sales with quantity <= 0, unmatched store/product keys, or invalid required amounts (unit price/unit cost < 0, discount < 0 or discount greater than gross line sales). Only `Completed` sales enter the reporting fact; exclude `Cancelled` without counting them as invalid. Keep counts of each exclusion. Maintain valid completed transactions even if a full return reduces net revenue to zero.
- Exclude returns without a valid completed sale line; check valid returns do not exceed the original line's quantity or pretax after-discount revenue. Flag and exclude any invalid or over-returned group rather than silently capping it. For the assessment, returns on valid sale lines are complete; they are processed up to Jan 31, 2026.
- Aggregate returns by `SaleLineID` BEFORE joining to sales, or demonstrate an equivalent relationship/measure strategy that cannot multiply sales. Retain sale lines with no returns. Return reporting is attributed to original order date, store, product and channel (not refund processing date).
- Preserve the data sources. Use query names and meaningful applied-step labels. Submit a reconciliation of raw, duplicate, excluded and final rows for both sales and returns, plus key/relationship checks for the other tables.

## 2. Design a semantic model

- Build a star schema with Sales, Monthly Targets and Inventory Snapshot as separate facts, and appropriate shared Date, Store, Product and Customer dimensions. The returns source may remain a staging query or a separate fact with correct filtering. The target grain is month/store; inventory is month-end/store/product. Never join targets directly to individual sales lines.
- Use 1-to-many single-direction relationships wherever suitable. Mark the supplied continuous calendar as the date table, sort Month Name by Month Number and YearMonth by YearMonthSort. Sales uses OrderDate; targets uses MonthStart; inventory uses SnapshotDate. You may instead implement a dedicated Month dimension, provided the final results reconcile and comparisons work for whole months.
- Document table grain, keys, relationships/filter directions, and any disconnected helper table. Use explicit measures for report KPIs. Hide technical IDs from the report field list when they are not intended for users.
- Configure row-level security (RLS) for the four regions using `regional_access.csv`. Dynamic security via UPN is preferred; static region roles may be used for partial credit. Test all four sample users/roles using View as within Desktop. Restrict access through Store so that all three reporting facts are filtered. A region must never see a different region's sales, target or stock records. No publication is required.

## 3. Required calculations and definitions

Use these definitions, including exclusions. Keep intermediate measures where useful; report whole currency or cents as appropriate. Use full source precision in computations.

| KPI | Definition |
|---|---|
| Gross sales | Sum Quantity × UnitPriceUSD for eligible completed sales |
| Discounts | Sum line-level DiscountAmountUSD, not percentage |
| Refund amount | Sum eligible RefundAmountUSD, recognized against original OrderDate |
| Net sales | Gross sales − discounts − refunds |
| Units sold | Sum Quantity before returns |
| Returned units | Sum eligible ReturnedQuantity |
| Net units sold | Units sold − returned units |
| Net COGS | Sum (Quantity − returned units for that line) × UnitCostUSD; returned goods assumed fully recoverable at original unit cost |
| Gross profit | Net sales − net COGS |
| Gross margin % | Gross profit ÷ net sales; blank at zero denominator |
| Orders | Distinct count of eligible completed OrderID, including fully returned orders |
| Known customers | Distinct count of nonblank CustomerID on eligible completed sales; exclude any synthetic Unknown/Anonymous key |
| Average order value | Net sales ÷ orders |
| Return rate % | Returned units ÷ units sold, not return event count ÷ orders |
| Net sales target | Sum monthly net sales targets at store/month grain |
| Target variance | Net sales − target |
| Target attainment % | Net sales ÷ target; blank at zero denominator |
| Previous-year net sales | Same dates one calendar year earlier, blank if no comparable period |
| YoY net sales change % | (Net sales − previous-year net sales) ÷ previous-year net sales; blank if no prior value or prior value is zero |
| MoM net sales change % | (Net sales − previous month's net sales) ÷ previous month's net sales at month grain; blank if no previous month exists |
| Ending inventory units | Sum OnHandUnits at the latest available snapshot in the selected reporting interval; blank if no snapshot in interval (not sum over months) |
| Ending inventory value | Sum OnHandUnits × UnitInventoryCostUSD at that same snapshot |
| Stockout locations/SKUs | Count snapshot rows where OnHandUnits = 0 at that same snapshot (one record per physical store and SKU) |
| Below-reorder locations/SKUs | Count snapshot rows where OnHandUnits < ReorderPointUnits at that same snapshot |
| Stockout rate % | Stockout snapshot rows ÷ all eligible snapshot rows for that snapshot and selected store/product scope |

Target comparisons are meaningful only at a whole calendar month or multi-month scope and for all products/customers, with store/region/channel filters only. Do not repeat or allocate store-wide targets to individual products or loyalty tiers. Show blank/not applicable under unsupported product/customer filtering or keep target visuals on a separate page without those filters and explicitly label their scope. For a channel filter on target or inventory, use Store[DefaultChannel]; every store belongs to one channel. Virtual stores have no inventory snapshots, so inventory is blank rather than zero there. Date filters on target and inventory pages must offer month or year selection, not partial days.

## 4. Build an interactive report

At least four substantive report pages. Choose suitable visuals with the user journey below, and make the page readable at normal desktop size. Include data labels/units, dynamic context, consistent styles, and clear error/blank behavior. Do not hardcode totals as cards or text.

### Page 1 — Executive overview
Show net sales, gross profit, gross margin, orders, average order value, returns rate, YoY growth and target attainment. Show monthly net sales trend with prior year comparison, net sales against target, and regions by net sales or target variance. Year, month, region and channel slicers; no unsupported product/customer filtering on target visuals. CEO can identify strongest and weakest regions.

### Page 2 — Sales and profitability
Analyze net sales and gross margin by product category/subcategory and store. Show top 10 products by net sales, with filters respected by the ranking. Show discounts, refunds and returns rate alongside revenue and profit. Provide drill-through to a store or product detail page and a report tooltip with useful related KPIs. Include year/month, region, category and channel filters that work as expected.

### Page 3 — Targets and regional performance
Compare actual and target net sales by month, region and store; show target variance and attainment. Provide a store-level matrix with conditional formatting, and a top/bottom store comparison. Require a single month or whole year/month selection; no product/customer filters. Illustrate performance across both years. Use totals that reconcile to the target table, not targets duplicated across sales lines.

### Page 4 — Inventory and availability
Show latest selected month-end units/value, stockout rate, count of stockout and below-reorder SKU-store combinations. Compare regions or stores, show product categories with most stockouts, and show monthly stockout-rate trend (each point uses its respective month-end). Include a store/SKU exception table with OnHandUnits, ReorderPointUnits and status for the latest selected snapshot. Physical stores only; clearly label the snapshot date.

### Drill-through detail page
Accept a store or product drill-through filter from Page 2. Show appropriate detail and totals, include a back button, and demonstrate that filter context is preserved. A separate tooltip page or built-in report tooltip may be used. Include a reset-filters bookmark or another working reset mechanism for the main report.

## 5. Analysis and performance

Submit a short insights memo with at least five quantified findings (include filters/period, values and business implications). Include one target variance finding, one margin/returns finding, one stockout finding, one YoY finding, and one practical recommendation. Do not speculate about causal relationships that the data cannot establish.

Demonstrate optimization: inspect Performance Analyzer on a populated report page; document the slowest visual observed, its duration under a specified filter state, and one justified optimization or design choice. Refresh the model once from the extracted data. Note the method for changing the local base folder if moved. No external data sources, premium licenses or deployment are needed. Advanced bonus: what-if discount sensitivity or disconnected KPI selector, provided assumptions and limitations are explicit.

## 6. Deliverables

Create a folder named `Northstar_Submission_<YourName>` containing:

1. `Northstar_Retail_Report.pbix` — working report with imported data, data model, DAX, formatting and interactions. Do not submit only screenshots.
2. `Model_and_Refresh_Notes.md` or PDF — data lineage, grain/relationships, key measures/definitions, base folder refresh instructions, model/refresh limitations and any assumptions. Include a model-view screenshot.
3. `QA_Reconciliation.csv` (or Excel equivalent) — raw row counts, removed duplicates, invalid/cancelled/orphan counts, cleaned counts, primary key uniqueness, foreign key test results, and independent KPI checks for all dates and Dec 2025 for at least one region. Record RLS checks for all four regions and report interaction checks.
4. `Business_Insights.md` or PDF — five quantified findings and recommendations, with report page/filter context.
5. `Evidence` folder — screenshots of RLS View as for at least two sample users, Performance Analyzer, and any additional verification. A live demonstration may replace screenshots if the evaluator agrees.

During the 20-minute walkthrough, be ready to explain data cleaning, the return fan-out problem, why targets use a different grain, DAX filter context and time intelligence, inventory semi-additivity, RLS, and troubleshooting. Be prepared to change a visual/filter or add a measure live. Explain what you did yourself; distinguish any tools or assistance used. The evaluation prioritizes correct results, sound reasoning, and working interactions over decoration. Ask questions only if a genuine ambiguity remains after reading the supplied files; otherwise document reasonable decisions.
