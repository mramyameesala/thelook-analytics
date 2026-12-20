# Source data dictionary

All data is fictional and created for this exercise. Files are UTF-8 comma-separated, with a header row. ISO dates are `YYYY-MM-DD`; monetary fields are USD decimal amounts (`.` is the decimal separator). Empty strings represent missing/not applicable values, never a numeric zero. IDs are text and must retain leading zeros. Refer to the business requirements for the cleaning and KPI rules.

## `sales_lines.csv`
Grain: source row for one order line. Primary key after cleaning: `SaleLineID`. An order may contain multiple lines (including the same product). A sale line belongs to exactly one order, store, product and customer (if identified). Raw data contains intentional duplicates, bad keys, zero quantities, inconsistent case/whitespace and cancelled orders.

| Column | Type | Meaning |
|---|---|---|
| SaleLineID | Text | Unique sale line identifier after deduplication |
| OrderID | Text | Order identifier shared by all lines of that order |
| OrderDate | Date | Original purchase date, reporting attribution date |
| StoreID | Text | Selling store or digital hub, FK to stores |
| ProductID | Text | Sold SKU, FK to products |
| CustomerID | Text, nullable | FK to customers; blank = anonymous shopper |
| Channel | Text | Store or Online; normalize to canonical values |
| OrderStatus | Text | Completed or Cancelled; cancelled excluded from reporting |
| Quantity | Integer | Units originally ordered on this line |
| UnitPriceUSD | Decimal | Actual unit price before line discount; excludes taxes |
| DiscountAmountUSD | Decimal | Total discount on this line, not per unit or percentage |
| UnitCostUSD | Decimal | Historical per-unit COGS at time of sale |

## `returns.csv`
Grain: return event for a sale line. Primary key: `ReturnID`. FK: `SaleLineID` → cleaned sales. Multiple return events can reference one sale line. Contains deliberate exact duplicates and orphan keys. No cancellation status is stored here. Every eligible return is accepted; no separate processing fee, tax or shipping charge applies. Refund values are already in USD and rounded by event.

| Column | Type | Meaning |
|---|---|---|
| ReturnID | Text | Unique return event identifier after deduplication |
| SaleLineID | Text | Original sale line being returned |
| ReturnDate | Date | Refund processing date; not revenue reporting date |
| ReturnedQuantity | Integer | Units in this event |
| RefundAmountUSD | Decimal | Actual total after-discount refund for this event |
| ReturnReason | Text | Reason category, e.g. Damaged or Changed Mind |

## `stores.csv`
Grain/PK: one row per `StoreID`. Twenty physical stores and four virtual digital hubs; virtual hubs have no city/state or inventory. Each store has a unique region and canonical channel assignment; no changes over the reporting period.

| Column | Type | Meaning |
|---|---|---|
| StoreID | Text | Unique ID |
| StoreName | Text | Store/digital hub name |
| Region | Text | Central, East, South or West |
| City | Text, nullable | Physical store city |
| State | Text, nullable | US state abbreviation for physical store |
| StoreType | Text | Physical or Virtual |
| DefaultChannel | Text | Store for physical, Online for virtual |

## `products.csv`
Grain/PK: one row per `ProductID`. Product descriptions and hierarchy are stable across the period. Reference prices and costs are informational; historical sales use the amounts recorded in the sales line.

| Column | Type | Meaning |
|---|---|---|
| ProductID | Text | Unique SKU identifier |
| ProductName | Text | Fictional SKU name |
| Category | Text | Retail category |
| Subcategory | Text | Product grouping within category |
| BrandTier | Text | Value, Core or Premium tier |
| ListPriceUSD | Decimal | Reference list price |
| StandardCostUSD | Decimal | Reference standard cost |

## `customers.csv`
Grain/PK: one row per identified `CustomerID`. No personal names, addresses or real contact details. HomeRegion describes customers, not selling stores or RLS region. Blank sales customer IDs do not appear as a customer row.

| Column | Type | Meaning |
|---|---|---|
| CustomerID | Text | Unique customer identifier |
| LoyaltyTier | Text | Standard, Silver, Gold |
| AgeBand | Text | Age grouping; Unknown is an explicit category |
| JoinDate | Date | Date enrolled in loyalty program, informational |
| HomeRegion | Text | Customer's home region, not sales region |

## `calendar.csv`
Grain/PK: one row per `Date` from Jan 1, 2024 to Dec 31, 2025 inclusive. This is the calendar for all required reporting. Return dates outside this period are retained only for matching to original order date. Calendar year, not fiscal year.

| Column | Type | Meaning |
|---|---|---|
| Date | Date | Unique calendar date |
| Year | Integer | Calendar year |
| Quarter | Text | Q1–Q4 |
| MonthNumber | Integer | 1–12 |
| MonthName | Text | Three-letter month abbreviation |
| MonthStart | Date | First day of corresponding month |
| YearMonth | Text | YYYY-MM display label |
| YearMonthSort | Integer | YYYYMM chronological sorting key |

## `sales_targets.csv`
Grain/PK: unique (`MonthStart`, `StoreID`) combination; each reporting month has one target per store. Targets are for net sales, not gross sales or gross profit. They apply to all product and customer categories together. Do not allocate to finer grains.

| Column | Type | Meaning |
|---|---|---|
| MonthStart | Date | First day of target month |
| StoreID | Text | FK to stores |
| NetSalesTargetUSD | Decimal | Approved net sales goal for the entire store-month |

## `inventory_month_end.csv`
Grain/PK: unique (`SnapshotDate`, `StoreID`, `ProductID`) combination. One record for every SKU at each physical store on the final calendar day of each month. No daily or virtual-store inventory exists. These are point-in-time balances, not flows.

| Column | Type | Meaning |
|---|---|---|
| SnapshotDate | Date | Last calendar day of reporting month |
| StoreID | Text | Physical store ID, FK to stores |
| ProductID | Text | SKU, FK to products |
| OnHandUnits | Integer | Units available at the end of the month; zero means out of stock |
| ReorderPointUnits | Integer | Replenishment threshold; strictly below = below reorder |
| UnitInventoryCostUSD | Decimal | Per-unit valuation basis for that snapshot |

## `regional_access.csv`
Grain/PK: one row per unique `UserPrincipalName`. All accounts are fictional `.example` domains. Do not attempt sign-in. Use Desktop's View as / Other user or demonstrate equivalent static role filtering.

| Column | Type | Meaning |
|---|---|---|
| UserPrincipalName | Text | Sample UPN for a regional manager |
| Region | Text | The only store region that user may see |

## Model handling summary

- Shared Date and Store dimensions filter Sales, Targets and Inventory; Product filters Sales and Inventory; Customer filters Sales only. Relationships must not cause sales fan-out or targets multiplied across order lines.
- Return quantities and refund amounts can be grouped by SaleLineID in Power Query and left-joined to valid completed sales. Replace null joined aggregate return quantities/amounts with zero. The original source return rows should still be available for reconciliation.
- Use historical UnitCostUSD for gross profit, not the reference product cost. Inventory valuation uses the inventory snapshot unit cost.
- This exercise excludes sales tax, shipping, operating expenses, inventory transfers, purchase orders and returns processed after the cutoff. No such information is required to complete the assessment. All necessary sources for the stated metrics are included.
