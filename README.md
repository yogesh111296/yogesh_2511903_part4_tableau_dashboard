# Part 4: Tableau Executive Dashboard & Data Storytelling

## Business Problem Summary

The retail leadership team requires an executive-level dashboard to monitor and act on key business metrics across sales performance, profitability, customer segments, category performance, shipping performance, discount impact, and return patterns.

The business problem being solved is: **How can leadership quickly identify which areas of the business are performing well, which are underperforming, and where the highest-priority risks and opportunities lie — without needing to run ad-hoc queries or read long reports?**

The dashboard is designed to answer this question at a glance, with interactive filters that allow drill-down by region, category, segment, time period, and campaign channel.

---

## Dataset Description

**File:** `data/dashboard_sales_data.xlsx`

| Property | Value |
|---|---|
| Total Records | 4,200 orders |
| Time Period | January 2024 – December 2025 |
| Regions | North, South, East, West |
| Categories | Furniture, Office Supplies, Technology |
| Sub-Categories | 13 (Tables, Chairs, Phones, Copiers, etc.) |
| Customer Segments | Consumer, Corporate, Home Office |
| Shipping Modes | Same Day, First Class, Second Class, Standard Class |
| Campaign Channels | Organic, Social, Referral, Paid, Email |

**Key Columns:**

| Column | Type | Description |
|---|---|---|
| order_id | String | Unique order identifier |
| order_date | Date | Date the order was placed |
| ship_date | Date | Date the order was shipped |
| customer_id | String | Unique customer identifier |
| customer_segment | Categorical | Consumer / Corporate / Home Office |
| region | Categorical | North / South / East / West |
| state | Categorical | Indian state |
| city | Categorical | City of delivery |
| category | Categorical | Product category |
| sub_category | Categorical | Product sub-category |
| product_name | String | Product name |
| ship_mode | Categorical | Shipping mode selected |
| sales | Float | Order revenue (₹) |
| quantity | Integer | Units ordered |
| discount | Float | Discount applied (0–0.35) |
| profit | Float | Order profit (₹) |
| return_flag | Binary | 1 = returned, 0 = not returned |
| delivery_days | Integer | Days from order to delivery |
| customer_rating | Float | Customer satisfaction rating (1–5) |
| campaign_channel | Categorical | Acquisition channel |

---

## Tableau Workbook Description

**File:** `tableau/executive_dashboard.twbx`

The packaged workbook includes:

- **7 supporting worksheets** (one per business question)
- **1 executive dashboard** combining key views with filters and actions
- **5 calculated fields** powering KPI cards and analysis views
- **3 dashboard-level filters** (Region, Category, Customer Segment)
- **2 additional filters** (Date Range, Ship Mode)
- **1 dashboard action** (clicking a region bar filters the category profitability and return analysis views)

---

## Calculated Fields Created

| Calculated Field | Tableau Formula | Purpose |
|---|---|---|
| **Profit Margin** | `SUM([Profit]) / SUM([Sales])` | Shows blended margin as a KPI and by category |
| **Cost** | `SUM([Sales]) - SUM([Profit])` | Enables cost analysis and cost-to-serve view |
| **Average Order Value** | `SUM([Sales]) / COUNT([Order ID])` | KPI card showing revenue efficiency per order |
| **Return Rate** | `SUM([Return Flag]) / COUNT([Order ID])` | Risk metric shown as KPI card and in return analysis |
| **Shipping Delay Bucket** | `IF [Delivery Days] <= 1 THEN "Express (0–1d)" ELSEIF [Delivery Days] <= 3 THEN "Standard (2–3d)" ELSEIF [Delivery Days] <= 5 THEN "Slow (4–5d)" ELSE "Delayed (6+ days)" END` | Categorises delivery speed into 4 meaningful tiers |

---

## Dashboard Components

### KPI Cards (Top Row)
- **Total Sales** — ₹217.0M
- **Total Profit** — ₹33.3M
- **Profit Margin** — 15.35% (calculated field)
- **Return Rate** — 4.55% (calculated field)

### Worksheets / Views

| Sheet | Chart Type | Business Question |
|---|---|---|
| Sales Trend View | Line chart | How are sales trending over time? |
| Regional Performance View | Bar chart + map | Which regions drive the most sales and profit? |
| Category Profitability View | Horizontal bar + highlight table | Which categories and sub-categories are most profitable? |
| Customer Segment View | Grouped bar chart | How do segments compare on sales, profit, and returns? |
| Shipping Performance View | Bar chart (colour: delay bucket) | Which shipping modes cause delays and affect profit? |
| Discount vs Profit View | Scatter plot | At what discount level do orders become unprofitable? |
| Return Analysis View | Horizontal bar chart | Which categories and segments have the highest return rates? |

---

## Filters and Interactions

### Dashboard Filters
| Filter | Type | Applies To |
|---|---|---|
| Region | Multi-select dropdown | All sheets |
| Category | Multi-select dropdown | All sheets |
| Customer Segment | Single-select dropdown | Segment, return, and shipping views |
| Order Date | Date range slider | Sales trend, regional, and category views |
| Ship Mode | Multi-select dropdown | Shipping performance view |

### Dashboard Action
- **Filter Action:** Clicking any region bar in the Regional Performance view filters the Category Profitability view and Return Analysis view to that region only.
- This allows leadership to drill down from "South region leads in sales" directly to "what categories and return rates are driving South's performance."

---

## Key Business Insights

1. **Technology drives 84% of total profit** at an 18% margin — the most critical category to grow and protect.
2. **South region outperforms all others** (₹64.7M sales, ₹9.99M profit) — a model worth replicating in East and West.
3. **Furniture has a 5.8% margin and 7.67% return rate** — a compounded risk that makes it the lowest value-generating category per ₹ of revenue.
4. **Orders with 30–35% discounts generate an average loss of ₹1,601 per order** — the discount ceiling must be reduced to 25%.
5. **Home Office segment has the highest return rate (5.67%)** despite being the highest-revenue segment (₹74.5M).
6. **Same Day shipping correlates with highest average profit per order (₹9,102)** vs. Standard Class (₹7,839).
7. **Copiers and Accessories are the most profitable sub-categories**, both exceeding ₹7M in profit each.
8. **Tables and Bookcases are margin traps** — high sales volume (~₹12–13M each) but under 6% profit margin.

---

## Dashboard Story Summary

The executive dashboard tells a story of **uneven performance** across the retail portfolio:

- **Technology is the profit engine** — it generates 84% of profit on 71% of revenue and must be prioritised.
- **Furniture is a margin risk** — low margins combined with high returns make it a structural drag on profitability.
- **The South region leads** — and its model should be systematically replicated in lagging regions.
- **High discounts are value-destructive** — the 30–35% discount tier generates net losses and must be eliminated.
- **Shipping improvements for Standard Class** can reduce returns and improve customer satisfaction at scale.

The dashboard is designed so that any member of the leadership team can open it, apply their regional or category filter, and within 60 seconds understand: what is performing, what is at risk, and what action to prioritise.

---

## Assumptions and Limitations

### Assumptions
- All monetary values are in Indian Rupees (₹).
- `profit` in the dataset represents gross profit (revenue minus cost of goods). It does not include marketing spend, warehousing, or operational overhead.
- `return_flag = 1` indicates a confirmed returned order. We assume this is recorded at time of return, not time of order.
- `delivery_days` represents calendar days from `order_date` to `ship_date`. We assume this is an accurate proxy for customer delivery experience.
- For calculating Return Rate, each order is treated as one unit regardless of quantity.
- Missing values in `campaign_channel` (~5%) are excluded from campaign-level analysis but included in all other views.
- `customer_rating` has 32 missing values — these are excluded from rating-based analysis only.

### Limitations
- The dataset covers only **2024–2025** — no historical baseline for trend comparison.
- **No return reason codes** are available. We can identify where returns happen but not why.
- **No customer-level lifetime data** — segment analysis is based on order-level aggregation, not true CLV.
- **No competitor pricing data** — we cannot determine if discounts are market-driven or discretionary.
- **Operational costs excluded** — all margins are gross margins. True net margins would be lower.
- The Tableau file (`executive_dashboard.twbx`) is the primary deliverable. Screenshots serve as static evidence of the dashboard views.

---

## Screenshots Included

| Screenshot | Description |
|---|---|
| `screenshots/full_dashboard.png` | Complete executive dashboard with KPI cards and all major views |
| `screenshots/sales_trend_view.png` | Monthly and quarterly sales trend analysis |
| `screenshots/regional_performance_view.png` | Sales, profit, and margin comparison by region |
| `screenshots/category_profitability_view.png` | Category and sub-category profitability deep-dive |
| `screenshots/filter_interaction_view.png` | Dashboard filtered to Region=South, Category=Technology showing live filter interactions |

---

## Repository Structure

```
part4_tableau_dashboard/
├── data/
│   └── dashboard_sales_data.xlsx          ← Dataset (4,200 orders, 2024–2025)
├── tableau/
│   └── executive_dashboard.twbx           ← Tableau packaged workbook
├── outputs/
│   ├── dashboard_story.md                 ← Executive narrative for leadership
│   ├── business_insights.md               ← 8 data-backed business insights
│   └── chart_selection_justification.md   ← Design rationale for each chart
├── screenshots/
│   ├── full_dashboard.png
│   ├── sales_trend_view.png
│   ├── regional_performance_view.png
│   ├── category_profitability_view.png
│   └── filter_interaction_view.png
└── README.md                              ← This file
```

---

## Tools Used

| Tool | Purpose |
|---|---|
| **Tableau Desktop** | Dashboard creation, calculated fields, interactivity |
| **Microsoft Excel / Python (openpyxl, pandas)** | Dataset inspection and validation |
| **GitHub** | Version control and submission |

---

*Submitted as Part 4 of the Business Analytics Capstone Assignment.*
