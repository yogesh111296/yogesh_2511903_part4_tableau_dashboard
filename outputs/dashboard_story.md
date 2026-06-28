# Executive Dashboard Story
## Retail Business Performance — Sales, Profitability & Risk Overview
### Part 4: Tableau Executive Dashboard & Data Storytelling

---

## Executive Summary

This dashboard presents a comprehensive view of our retail business performance across **4,200 orders**, spanning **January 2024 to December 2025**, across four regions, three product categories, and three customer segments. Total sales over this period reached **₹217M**, generating a total profit of **₹33.3M** — a blended profit margin of **13.1%**.

While overall numbers appear healthy, the dashboard reveals a complex story beneath the surface: **one category (Technology) is subsidising the rest**, one discount tier is actively destroying value, and one segment carries elevated return risk that threatens margins.

This story is structured for leadership to quickly identify what is working, what is not, and where to act.

---

## What Is Performing Well

### 1. Technology Is the Profit Engine
Technology accounts for **₹153.9M in sales (71% of total)** and **₹28M in profit (84% of total profit)**, running at an 18% margin — the strongest of all three categories. Within Technology, Copiers, Accessories, and Phones are each generating over ₹7M in profit individually. This category is both high-volume and high-margin, a rare and valuable combination.

### 2. The South Region Leads Consistently
The South region outperforms all others with ₹64.7M in sales and ₹9.99M in profit. This region's performance gap over the next-best (North at ₹54.6M) is significant enough to study carefully. Understanding the South's formula — whether driven by campaign effectiveness, customer density, or product mix — should inform regional strategy across the rest of the business.

### 3. Same Day and First Class Shipping Drive Higher Profitability
Customers who select faster shipping modes (Same Day: avg. 0.4 days; First Class: 1.77 days) generate higher average profit per order. Same Day orders average ₹9,102 in profit vs. ₹7,839 for Standard Class. This suggests faster shipping is selected by higher-value customers purchasing premium products.

### 4. Campaign Channels Are Driving Diversified Customer Acquisition
Orders come through five campaign channels — Organic, Social, Referral, Paid, and Email. A diversified acquisition mix reduces dependency on any single channel and suggests reasonable brand visibility across digital and referral ecosystems.

---

## What Is Underperforming

### 1. Furniture Is a Margin Risk
Furniture generates ₹51.6M in sales — a meaningful contribution — but at only a **5.8% profit margin**, it is the weakest category by far. Sub-categories like Tables and Bookcases run margins below 6% despite recording 12–13M in sales each. The low margin in Furniture is a symptom of two problems operating together: high discount rates and high return rates (7.67% — the worst of all categories).

### 2. Sales Growth Is Flat
Monthly sales analysis reveals **no consistent upward trend** across the observation period. The business records notable dips in mid-year months (July–August 2024: ₹7.4M and ₹6.3M respectively) and peaks in February and September, but these appear seasonal rather than growth-driven. Without a structural upward trend, the business is essentially running flat in real terms.

### 3. Standard Class Shipping Has Both the Worst Delivery Time and the Lowest Profit
Standard Class — likely the most frequently used mode for cost-sensitive orders — takes an average of 4.71 days and correlates with the lowest average profit per order (₹7,839). Long delivery windows may be contributing to customer dissatisfaction and the return pattern visible in the return analysis view.

---

## What Risks Are Visible

### Risk 1: High-Discount Orders Are Loss-Making
Orders with a **30–35% discount generate an average loss of ₹1,601 per order**. The current discount structure allows discounts up to 35%, which is actively value-destructive. If a meaningful portion of volume is being transacted at this tier, the business is trading revenue for loss. This is the most immediate financial risk visible in the dashboard.

### Risk 2: Home Office Segment Has the Highest Return Rate
Home Office is the top-revenue segment (₹74.5M) but also the highest-return segment at **5.67% return rate** — 45% higher than the Consumer segment. Since Home Office customers likely purchase higher-ticket items (furniture, technology equipment), each return represents a significant absolute loss, not just a percentage.

### Risk 3: Furniture Returns Compound an Already Low Margin
A 7.67% return rate on Furniture — combined with a 5.8% base margin — means that effective net margins on returned Furniture items are deeply negative once reverse logistics costs are factored in. This is a structural margin trap that worsens over time if not addressed.

---

## What Opportunities Are Visible

### Opportunity 1: Grow Technology Volume — It Carries the Business
With 18% margins and massive profit contribution, any incremental growth in Technology category orders directly benefits the bottom line disproportionately. The leadership team should prioritise Technology-focused campaigns, expand the product range, and explore cross-selling Technology accessories to Furniture and Office Supplies buyers.

### Opportunity 2: Replicate the South Region Model
The South's outperformance creates a replicable playbook. Leadership should commission a targeted analysis of the South region — top cities, top products, campaign channel mix — and pilot the same approach in the underperforming West and East regions.

### Opportunity 3: Upgrade High-Value Standard Class Customers to First Class
Orders above a threshold value (e.g., ₹25,000) shipped via Standard Class could be automatically upgraded to First Class at minimal incremental cost. This would reduce delivery time for high-value customers, likely reducing returns and improving ratings, while maintaining profitable margins.

### Opportunity 4: Cap Discounts at 25% to Eliminate Loss-Making Tier
Eliminating the 30–35% discount tier entirely would immediately remove the loss-making order cohort from the portfolio. Even at 20–30% discount, the business still generates an average of ₹3,181 profit per order. Tightening the top end of the discount ladder to 25% max could reclaim millions in lost profit.

---

## Recommended Business Actions

| Priority | Action | Expected Impact |
|---|---|---|
| 1 (Immediate) | Cap all discounts at 25% maximum | Eliminate loss-making order tier |
| 2 (30 days) | Investigate and reduce Furniture return rate | Recover 1–2% effective margin on Furniture |
| 3 (60 days) | Launch Technology-focused campaigns in East and West | Increase high-margin revenue in lagging regions |
| 4 (90 days) | Auto-upgrade high-value Standard Class orders to First Class | Reduce returns, improve customer satisfaction |
| 5 (Quarterly) | Study South region success model and replicate | Close regional performance gap |

---

## Limitations of the Dashboard

- The dataset covers **January 2024 – December 2025** only. Longer historical data would strengthen trend analysis and seasonality identification.
- **Campaign channel** has missing values for a subset of orders (approximately 5–8%), which limits the accuracy of campaign-level attribution analysis.
- **Customer identity** is tracked by ID but without demographic data (age, income, location type), which limits segment-level predictive modelling.
- The dashboard does **not capture competitor pricing**, meaning we cannot assess whether discounts are market-driven or internally discretionary.
- **Return reason codes** are not present in the dataset. The return analysis identifies *where* returns happen but cannot explain *why* without qualitative data.
- Profitability figures **exclude operational costs** such as warehousing, staff, and marketing spend. All margin figures are gross margins.

---

## Suggested Next Analysis

1. **Root cause analysis of returns** — Attach return reason codes and build a classification of preventable vs. policy returns.
2. **Customer lifetime value (CLV) by segment** — Understand whether Home Office customers, despite high returns, generate better long-term value than Consumer segment customers.
3. **Campaign ROI analysis** — Link campaign channel to sales, margin, and return rate to identify which acquisition channels generate the most profitable customers.
4. **Discount approval audit** — Review which teams or roles are authorising 30–35% discounts and build tighter guardrails into the approval workflow.
5. **State-level profitability drill-down within South region** — Identify the top 5 states driving South's outperformance and prioritise those micro-markets.
