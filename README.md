# Order Leakage: Why Half of E-Commerce Orders Never Complete

**Revenue, cancellation and customer-retention analysis of 408,782 orders from Pakistan's largest public e-commerce dataset (Jul 2016 – Aug 2018).**
Python (ETL, statistics, regression) · Excel (targets and assumptions) · Power BI (3-page dashboard)

![Executive overview](docs/images/dashboard_page1_overview.png)

> **One-page summary for non-technical readers:** [`docs/Order_Leakage_Executive_Summary.pdf`](docs/Order_Leakage_Executive_Summary.pdf)
> **3–5 minute walkthrough video:** [add link]  ·  **Live dashboard (optional):** [add Power BI link]

---

## The question
*Which customers, categories and payment methods drive revenue, why do so many orders fail to complete, and how can the business improve retention and profit?*

## The answer in brief
Only **50.4%** of orders were completed; **36.4%** were cancelled and **13.0%** refunded. Because the lost orders were the large ones, **66% of the value customers tried to spend (PKR 2.6B of 4.0B) never became revenue**. The cause is not discounting. It is *how people pay* and *how big the basket is*.

| # | Finding | Evidence |
|---|---|---|
| 1 | **Half of orders fail** | 50.4% completed, 36.4% cancelled, 13.0% refunded (408,782 orders) |
| 2 | **Big baskets fail most** | Median cancelled order is 3.6x a completed one (PKR 5,500 vs 1,525); orders of PKR 25K+ cancel 62% of the time vs 22% under PKR 1K |
| 3 | **Payment method is the strongest driver** | Cramér's V = 0.55. Online methods (Payaxis, Easypay, bankalfalah) cancel 65–73%; cash on delivery cancels 8% but is **refunded 24%**. After controlling for basket size, discount, category and period, Payaxis orders still have about 35x the odds of cancelling vs COD (95% CI 32.6–38.5) |
| 4 | **Discounts are not the problem** | Lines discounted over 50% cancel at 25% vs 30% undiscounted; adjusted odds ratio 0.28 |
| 5 | **Growth hides the leak** | Revenue grew 2.8x (FY17 to FY18), but completed orders were flat (~100K each year). Growth came from basket size (+183%) while the completion rate fell from 54.6% to 47.6% |
| 6 | **Few customers return** | 27.4% of buyers purchase on 2+ days; average month-1 retention is 8.3% |

### What it is worth (what-if, not a forecast)
Cutting cancellations by **20%** would avoid about 29,700 cancelled orders and add roughly **PKR 333M** of revenue (range **274M–391M**, +25%). Prioritised levers, each assuming a 20% reduction in that segment's failure rate (they overlap and must not be added):

| Priority | Lever | Expected extra revenue (base) |
|---|---|---|
| 1 | Verification step (call / SMS, early stock reservation) for orders of PKR 25K+ | PKR 204M (186–221M) |
| 2 | Fix the Payaxis checkout / payment flow (retry, resume, failure logging) | PKR 101M (85–117M) |
| 3 | Reduce COD refunds (phone confirmation before dispatch, record return reasons) | PKR 36M |

---

## Dashboard
| Page 1: Executive overview | Page 2: Cancellation & discount drivers | Page 3: What-if scenario |
|---|---|---|
| ![p1](docs/images/dashboard_page1_overview.png) | ![p2](docs/images/dashboard_page2_drivers.png) | ![p3](docs/images/dashboard_page3_whatif.png) |

The `.pbix` is in [`dashboard/`](dashboard/). Model and every DAX measure: [`dashboard/DAX_and_model.md`](dashboard/DAX_and_model.md).

## Architecture
```mermaid
flowchart LR
    A["Kaggle raw orders CSV<br/>1,048,575 rows"] --> C
    B["targets.xlsx<br/>category groups, assumptions,<br/>assumed +10% benchmark"] --> C
    C["ETL: etl/etl.py<br/>clean, derive, validate<br/>34+ automated checks"] --> D[("data/processed<br/>star schema")]
    D --> E["Notebook 03<br/>descriptive + diagnostic"]
    D --> F["Notebook 03b<br/>data audit"]
    D --> G["Notebook 04<br/>statistical tests + scenarios"]
    E --> H[("data/analysis<br/>result tables + key numbers")]
    F --> H
    G --> H
    D --> I["Power BI model<br/>6 relationships, DAX measures"]
    H -.reconcile.-> I
    I --> J["3-page dashboard"]
    H --> K["Executive summary + README"]
```

**Star schema:** `fact_orders` (584,524 order lines; 408,782 orders) with `dim_customer` (115,326 customers), `dim_category`, `dim_category_group`, `dim_date` and `fact_targets`.

## Method
| Step | What was done | Why |
|---|---|---|
| **ETL** (`etl/etl.py`) | Removed 464,051 blank padding rows and junk columns, replaced `\N` / `#REF!`, parsed dates and the `MV` column, mapped 16 statuses to completed / cancelled / refunded / other, flagged one row per order, capped line revenue at PKR 101,699 (99.9th percentile), built the star schema, ran 34+ automated checks (row reconciliation, uniqueness, referential integrity, revenue tie-out) | A reproducible pipeline: the same numbers every run |
| **Descriptive and diagnostic** (notebook 03) | KPIs, trends, category and payment mix, order outcomes, actual vs benchmark, cancellation by segment with 95% confidence intervals, repeat-customer cohorts | Establish what happened and where |
| **Data audit** (notebook 03b) | Tested four results that looked too extreme before trusting them: the catch-all category, "repeat" customers, payment vs basket size, growth drivers | Catching distortions before they reach a dashboard |
| **Statistics** (notebook 04) | Chi-square + Cramér's V, Mann-Whitney U, Kruskal-Wallis, Spearman, logistic regression (customer-clustered errors, held-out AUC 0.85) | Is each pattern real, and how big is it? |
| **Scenarios** | Recovered-order revenue with a low / base / high valuation, discount-cap break-even, revenue-at-risk ranking | Turn findings into money and priorities |

### Data decisions worth knowing
- **Orders vs lines.** `grand_total` repeats on every line of an order, so orders are counted once (`is_first_line_in_order`) and `grand_total` is never summed.
- **"Repeat customer" = 2+ distinct purchase days.** Counting orders gave 35.3%, but 36% of second orders were placed the same day as the first (split baskets / voucher redemptions). By purchase days the rate is 27.4%.
- **Residual categories.** `Others` (a catch-all label, 5% of lines) and `Unknown` (missing label, 1.4%) stay in every total but are reported separately and never ranked as best or worst.
- **No real targets exist.** The benchmark is an assumed +10% on the same month last year, so "237% of benchmark" means "grew far faster than 10%", not "beat a plan".
- **Outliers** are capped, flagged and never deleted.

## Repository structure
```
ecommerce-order-leakage-analysis/
├─ README.md
├─ requirements.txt
├─ etl/etl.py                      # raw data -> clean star schema
├─ notebooks/
│  ├─ 02_etl_run_log.ipynb         # ETL run with logged checks
│  ├─ 03_descriptive_diagnostic.ipynb
│  ├─ 03b_data_audit.ipynb
│  └─ 04_statistical_tests_scenarios.ipynb
├─ dashboard/
│  ├─ Order_Leakage_Dashboard.pbix
│  └─ DAX_and_model.md
├─ data/  (see data/README.md)
│  ├─ raw/targets.xlsx
│  └─ analysis/                    # result tables + key numbers (committed)
├─ docs/
│  ├─ Order_Leakage_Executive_Summary.pdf
│  ├─ walkthrough_script.md
│  └─ images/                      # charts + dashboard screenshots
└─ tools/clean_notebook_metadata.py
```

## How to run
```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/ecommerce-order-leakage-analysis.git
cd ecommerce-order-leakage-analysis
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 1. Download the dataset from Kaggle (see data/README.md) into:
#    data/raw/Pakistan Largest Ecommerce Dataset.csv
# 2. Build the clean tables
python etl/etl.py
# 3. Run the notebooks in order: 03, 03b, 04 (jupyter lab)
```
**Google Colab:** upload the project folder to Drive and set `PROJECT_ROOT` (or use the default `My Drive/portfolio project`); the notebooks detect Colab automatically.
**Power BI:** open the `.pbix`, then *Transform data > Data source settings > Change source* and point the CSV sources at your local `data/processed/` and `data/analysis/` folders.

## Limitations
- One retailer, one 26-month window; August 2018 is partial. FY19 contains only two months.
- Associations, not causes: the data has **no cancellation-reason field**, no costs or margins, and no customer demographics.
- Scenarios assume recovered orders behave like the segment's completed (low) or cancelled (high) orders; real uplift needs an A/B pilot.
- The +10% benchmark is an assumption, not a management target.

## Credits
Data: [Pakistan's Largest E-Commerce Dataset](https://www.kaggle.com/datasets/zusmani/pakistans-largest-ecommerce-dataset) by Zeeshan-ul-hassan Usmani (Kaggle). Check the licence on the dataset page before reuse.

## Author
**[Your Name]** · Data Analyst · [LinkedIn URL] · [email]
Open to freelance and contract work in e-commerce analytics: revenue leakage, cancellations, retention and dashboards.
