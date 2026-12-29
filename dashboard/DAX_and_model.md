# Power BI model and DAX

This file supersedes any earlier relationship or measure guidance.
DAX was written to mirror the Day 3 / Day 4 notebooks. It was **not executed** by the author: verify with the reconciliation table at the end.

---
## 1. Tables to load (Import mode)
| Table | File |
|---|---|
| fact_orders | data/processed/fact_orders.csv |
| dim_date | data/processed/dim_date.csv |
| dim_customer | data/processed/dim_customer.csv |
| dim_category | data/processed/dim_category.csv |
| dim_category_group | data/processed/dim_category_group.csv |
| fact_targets | data/processed/fact_targets.csv |
| cohort_retention | data/analysis/d3_cohort_retention.csv |

**Power Query steps**
- fact_orders: remove `sku`, `sales_commission_code`, `mv`, `bi_status` (if present). Types: `order_date`, `order_month` = Date; `order_id` = Text; every `is_*` column = True/False.
- fact_targets: `target_month` = Date.
- cohort_retention: select the `cohort` column, then **Transform > Unpivot Other Columns**. Rename Attribute to `months_since` (Whole number) and Value to `retention` (Decimal). Filter `months_since >= 1`.
- Create a blank table with **Enter Data** named `_Measures` and keep all measures there.

---
## 2. Relationships (exactly six, all one-to-many, single direction)
| # | One side | Many side |
|---|---|---|
| 1 | dim_date[date] | fact_orders[order_date] |
| 2 | dim_date[date] | fact_targets[target_month] |
| 3 | dim_customer[customer_id] | fact_orders[customer_id] |
| 4 | dim_category_group[category_group] | fact_orders[category_group] |
| 5 | dim_category_group[category_group] | fact_targets[category_group] |
| 6 | dim_category[category_name] | fact_orders[category_name] |

- **Do NOT** relate dim_category_group to dim_category (it would create two filter paths).
- Mark `dim_date` as the date table (Table tools > Mark as date table > `date`).
- "One side" columns must be unique, so category_group cannot be the key of dim_category.

**Hide (Model view > select the field > Properties > Is hidden = Yes)**
`fact_orders[category_group]`, `fact_orders[customer_id]`, `fact_orders[fiscal_year]`, `fact_orders[order_month]`, `fact_targets[target_month]`, `fact_targets[category_group]`.
Hiding does not remove the relationships.

**Slicer / axis rules (this keeps targets filtering correctly)**
| Need | Use this field |
|---|---|
| Fiscal year | dim_date[fiscal_year] |
| Month axis | dim_date[month_start] |
| Category group | dim_category_group[category_group] |
| Category | dim_category[category_name] |
| Payment method | fact_orders[payment_group] |

---
## 3. Calculated columns

### fact_orders
```dax
payment_group =
IF (
    fact_orders[payment_method]
        IN { "cod", "Payaxis", "Easypay", "easypay_voucher", "jazzwallet", "bankalfalah" },
    fact_orders[payment_method],
    "Other methods"
)
```

```dax
Order Value =
CALCULATE (
    SUM ( fact_orders[gross_revenue_capped] ),
    ALLEXCEPT ( fact_orders, fact_orders[order_id] )
)
```
(Slow to calculate on 584k rows: allow a minute.)

```dax
Order Value Band =
SWITCH (
    TRUE (),
    fact_orders[Order Value] <= 0, "No value",
    fact_orders[Order Value] < 1000, "<1K",
    fact_orders[Order Value] < 2500, "1K-2.5K",
    fact_orders[Order Value] < 5000, "2.5K-5K",
    fact_orders[Order Value] < 10000, "5K-10K",
    fact_orders[Order Value] < 25000, "10K-25K",
    "25K+"
)
```

```dax
Order Value Band Sort =
SWITCH (
    TRUE (),
    fact_orders[Order Value] <= 0, 0,
    fact_orders[Order Value] < 1000, 1,
    fact_orders[Order Value] < 2500, 2,
    fact_orders[Order Value] < 5000, 3,
    fact_orders[Order Value] < 10000, 4,
    fact_orders[Order Value] < 25000, 5,
    6
)
```
Then select `Order Value Band` > Column tools > **Sort by column** > `Order Value Band Sort`.

```dax
Discount Level Sort =
SWITCH (
    fact_orders[discount_level],
    "No discount", 1, "Up to 10%", 2, "10-25%", 3, "25-50%", 4, "Over 50%", 5,
    6
)
```
Then sort `discount_level` by `Discount Level Sort`.

### dim_category
```dax
Category Type =
IF ( dim_category[category_name] IN { "Others", "Unknown" }, "Residual", "Named" )
```
Use `Category Type` as the legend or colour on category charts, so residual buckets are shown in grey and not ranked.

---
## 4. Measures (put all in `_Measures`)

### 4.1 Core KPIs (order level)
```dax
Revenue = SUM ( fact_orders[completed_revenue] )
Net Revenue = SUM ( fact_orders[net_revenue] )

Orders =
CALCULATE ( COUNTROWS ( fact_orders ), fact_orders[is_first_line_in_order] = TRUE () )

Completed Orders = CALCULATE ( [Orders], fact_orders[is_completed] = TRUE () )
Cancelled Orders = CALCULATE ( [Orders], fact_orders[is_cancelled] = TRUE () )
Refunded Orders  = CALCULATE ( [Orders], fact_orders[is_refunded] = TRUE () )

AOV = DIVIDE ( [Revenue], [Completed Orders] )
Cancellation Rate = DIVIDE ( [Cancelled Orders], [Orders] )
Refund Rate = DIVIDE ( [Refunded Orders], [Orders] )
Completion Rate = DIVIDE ( [Completed Orders], [Orders] )
Non-completion Rate = [Cancellation Rate] + [Refund Rate]
```

### 4.2 Order value lost
```dax
Placed Value = SUM ( fact_orders[gross_revenue_capped] )
Cancelled Value = CALCULATE ( [Placed Value], fact_orders[is_cancelled] = TRUE () )
Refunded Value  = CALCULATE ( [Placed Value], fact_orders[is_refunded] = TRUE () )
Value Lost % = DIVIDE ( [Cancelled Value] + [Refunded Value], [Placed Value] )
Value Completed % = DIVIDE ( [Revenue], [Placed Value] )
```

### 4.3 Line-level rates (use for CATEGORY and DISCOUNT visuals, as in Day 3)
```dax
Lines = COUNTROWS ( fact_orders )

Line Cancel Rate =
DIVIDE (
    CALCULATE ( COUNTROWS ( fact_orders ), fact_orders[is_cancelled] = TRUE () ),
    COUNTROWS ( fact_orders )
)

Line Cancel Rate (priced lines) =
VAR priced = CALCULATE ( COUNTROWS ( fact_orders ), fact_orders[gross_revenue] > 0 )
VAR canc =
    CALCULATE (
        COUNTROWS ( fact_orders ),
        fact_orders[gross_revenue] > 0,
        fact_orders[is_cancelled] = TRUE ()
    )
RETURN DIVIDE ( canc, priced )
```
- Category chart: `Line Cancel Rate` by `dim_category[category_name]`, titled "(order-line level)".
- Discount chart: `Line Cancel Rate (priced lines)` by `discount_level`.

### 4.4 Benchmark (assumed +10% YoY; exists from Jul 2017; group x month only)
```dax
Benchmark = SUM ( fact_targets[target_revenue_adj] )

Benchmark Valid =
NOT ISFILTERED ( dim_category[category_name] )
    && NOT ISFILTERED ( fact_orders[payment_group] )
    && NOT ISFILTERED ( fact_orders[payment_method] )
    && NOT ISFILTERED ( dim_customer[customer_id] )

Benchmark (display) = IF ( [Benchmark Valid], [Benchmark] )

Vs Benchmark =
IF (
    [Benchmark Valid],
    VAR bm = [Benchmark]
    VAR rev =
        SUMX ( VALUES ( dim_date[month_start] ), IF ( [Benchmark] > 0, [Revenue] ) )
    RETURN DIVIDE ( rev, bm )
)
```
Label this on every visual as "assumed +10% benchmark".

### 4.5 Customers (purchase-day definition, Day 3 v2)
```dax
Buyers =
COUNTROWS (
    FILTER (
        VALUES ( fact_orders[customer_id] ),
        NOT ISBLANK ( fact_orders[customer_id] )
            && CALCULATE ( COUNTROWS ( fact_orders ), fact_orders[is_completed] = TRUE () ) > 0
    )
)

Repeat Buyers =
COUNTROWS (
    FILTER (
        VALUES ( fact_orders[customer_id] ),
        NOT ISBLANK ( fact_orders[customer_id] )
            && CALCULATE (
                DISTINCTCOUNT ( fact_orders[order_date] ),
                fact_orders[is_completed] = TRUE ()
            ) >= 2
    )
)

Repeat Rate = DIVIDE ( [Repeat Buyers], [Buyers] )
```
Do not use dim_customer's repeat flag (it counts orders: 35.3%, not purchase days: 27.4%).

### 4.6 What-if: cancellation reduction
1. **Modeling > New parameter > Numeric range**: Name `Cancel Reduction`, min 0, max 0.5, increment 0.01, default 0.2, tick "Add slicer".
   It creates the measure `Cancel Reduction Value`. Format it as a percentage.
2. Add:
```dax
Orders Avoided =
SUMX ( VALUES ( fact_orders[payment_group] ), [Cancel Reduction Value] * [Cancelled Orders] )

Recovered Completed Orders =
SUMX (
    VALUES ( fact_orders[payment_group] ),
    VAR canc = [Cancelled Orders]
    VAR p = COALESCE ( DIVIDE ( [Completed Orders], [Orders] - canc ), 0 )
    RETURN [Cancel Reduction Value] * canc * p
)

Recovered Revenue (Base) =
SUMX (
    VALUES ( fact_orders[payment_group] ),
    VAR canc = [Cancelled Orders]
    VAR p = COALESCE ( DIVIDE ( [Completed Orders], [Orders] - canc ), 0 )
    VAR aovC = COALESCE ( DIVIDE ( [Revenue], [Completed Orders] ), 0 )
    VAR aovX = COALESCE ( DIVIDE ( [Cancelled Value], canc ), 0 )
    RETURN [Cancel Reduction Value] * canc * p * ( aovC + aovX ) / 2
)

Recovered Revenue (Low) =
SUMX (
    VALUES ( fact_orders[payment_group] ),
    VAR canc = [Cancelled Orders]
    VAR p = COALESCE ( DIVIDE ( [Completed Orders], [Orders] - canc ), 0 )
    VAR aovC = COALESCE ( DIVIDE ( [Revenue], [Completed Orders] ), 0 )
    VAR aovX = COALESCE ( DIVIDE ( [Cancelled Value], canc ), 0 )
    RETURN [Cancel Reduction Value] * canc * p * MIN ( aovC, aovX )
)

Recovered Revenue (High) =
SUMX (
    VALUES ( fact_orders[payment_group] ),
    VAR canc = [Cancelled Orders]
    VAR p = COALESCE ( DIVIDE ( [Completed Orders], [Orders] - canc ), 0 )
    VAR aovC = COALESCE ( DIVIDE ( [Revenue], [Completed Orders] ), 0 )
    VAR aovX = COALESCE ( DIVIDE ( [Cancelled Value], canc ), 0 )
    RETURN [Cancel Reduction Value] * canc * p * MAX ( aovC, aovX )
)

Revenue After Scenario = [Revenue] + [Recovered Revenue (Base)]
Scenario Uplift % = DIVIDE ( [Recovered Revenue (Base)], [Revenue] )
```
Always show Low and High next to Base. Label the page: "Scenario, not a forecast".

---
## 5. Reconciliation (all slicers cleared; must match the notebooks)
| Measure | Expected |
|---|---|
| Orders | 408,782 |
| Completed Orders | 205,934 |
| Revenue | PKR 1,335.5M (1,335,522,019) |
| AOV | 6,485 |
| Cancellation Rate | 36.4% (36.37%) |
| Refund Rate | 13.0% |
| Value Completed % | 33.7% |
| Value Lost % | about 66% |
| Repeat Rate | 27.4% |
| Vs Benchmark (overall) | about 237% |
| Cancel Reduction = 20%: Recovered Revenue (Low / Base / High) | 274.1M / 332.7M / 391.4M |
| Cancel Reduction = 20%: Orders Avoided / Recovered Completed Orders | about 29,733 / 25,729 |

Tolerances: Value Lost % and line-level figures can differ from the notebooks by a few thousand PKR because a handful of orders have mixed line statuses.
Model sanity check: a table of `dim_category_group[category_group]`, `[Revenue]`, `[Benchmark]` should total 1,335.5M, show a blank benchmark before Jul 2017, and respond to a group slicer.

---
## 6. Page plan (3 pages, 5-7 visuals each, takeaway titles)
**Page 1: Executive overview.** Cards: Revenue, Orders, AOV, Cancellation Rate. Monthly revenue (column) + completed orders (line) by `month_start`. Revenue vs `Benchmark (display)`, labelled assumed. Revenue by category group. Note: Aug 2018 is a partial month; Nov 2017 = 26% of revenue.
**Page 2: Cancellation and discount drivers.** Outcomes by payment method (completed / cancelled / refunded rates). `Line Cancel Rate` by category (grey residual). `Line Cancel Rate (priced lines)` by discount level. `Cancellation Rate` by `Order Value Band`. Card: Repeat Rate; retention matrix from `cohort_retention`. Text box with the Day 4 verdict.
**Page 3: What-if.** Cancel Reduction slider. Cards: Orders Avoided, Recovered Revenue Base (with Low and High). Revenue now vs After Scenario. Cancelled + Refunded Value by payment method. Disclaimer text.
Slicers on all pages: fiscal year, category group, payment group (category on Page 2 only). Palette: #1F4E79, #E4572E, #2E8B57, #F2A541.

---
## 7. Display names used in the dashboard
Measures were given plain-language names. If you renamed them in Power BI, the formulas above are unchanged.

| Measure in this file | Name shown on the dashboard |
|---|---|
| Orders Avoided | Cancelled Orders Prevented |
| Recovered Completed Orders | Extra Completed Orders |
| Recovered Revenue (Low) | Extra Revenue (Conservative) |
| Recovered Revenue (Base) | Extra Revenue (Expected) |
| Recovered Revenue (High) | Extra Revenue (Optimistic) |
| Revenue After Scenario | Revenue If Cancellations Fall |
