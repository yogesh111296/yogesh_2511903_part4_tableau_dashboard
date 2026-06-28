# Business Insights — Executive Dashboard
## Part 4: Tableau Executive Dashboard & Data Storytelling

---

## Calculated Fields Created in Tableau

| Calculated Field | Logic Used |
|---|---|
| **Profit Margin** | `SUM([Profit]) / SUM([Sales])` |
| **Cost** | `SUM([Sales]) - SUM([Profit])` |
| **Average Order Value** | `SUM([Sales]) / COUNT([Order ID])` |
| **Return Rate** | `SUM([Return Flag]) / COUNT([Order ID])` |
| **Shipping Delay Bucket** | `IF [Delivery Days] <= 1 THEN "Express (0–1 days)" ELSEIF [Delivery Days] <= 3 THEN "Standard (2–3 days)" ELSEIF [Delivery Days] <= 5 THEN "Slow (4–5 days)" ELSE "Delayed (6+ days)" END` |

These calculated fields power the KPI cards and several views in the executive dashboard.

---

## Business Insights

### Insight 1 — Sales Trend

**Observation:** Monthly sales fluctuate significantly between ₹6.3M (Aug 2024) and ₹10.5M (Feb 2024 and Sep 2024), with no consistent upward growth trajectory across the two-year period.

**Data Evidence:** The lowest monthly sales recorded were ₹6.3M in August 2024, while February 2024 and September 2024 both peaked at approximately ₹10.5M. Total annual sales in 2024 were ₹106M.

**Business Interpretation:** The business lacks a sustained growth curve and exhibits seasonal dips in mid-year months (July–August). This suggests either demand seasonality or a lack of active sales campaigns during those months.

**Recommended Action:** Investigate what drove peaks in February and September (promotions, campaigns, product launches?) and replicate those strategies during mid-year slumps. Launch targeted promotions in June–August to stabilise revenue.

---

### Insight 2 — Regional Performance

**Observation:** The South region leads in both total sales (₹64.7M) and profit (₹9.99M), while the East and West regions trail significantly behind with roughly ₹48.9M in sales each.

**Data Evidence:** Region-wise breakdown — South: ₹64.7M sales / ₹9.99M profit; North: ₹54.6M / ₹8.3M; East: ₹48.9M / ₹7.6M; West: ₹48.9M / ₹7.4M.

**Business Interpretation:** The South region consistently outperforms other regions in absolute revenue and profitability, suggesting stronger market penetration, better customer density, or more effective sales teams in that region.

**Recommended Action:** Conduct a root cause analysis of the South region's success — identify top-performing states, customer segments, and campaign channels — and apply those learnings to uplift performance in the East and West regions.

---

### Insight 3 — Category Profitability

**Observation:** Technology is by far the most profitable category with ₹28M in profit (84% of total profit), while Furniture generates the lowest margin at only 5.8% despite contributing ₹51.6M in sales.

**Data Evidence:** Technology: ₹153.9M sales, ₹28M profit (18% margin). Office Supplies: ₹11.5M sales, ₹1.7M profit (14% margin). Furniture: ₹51.6M sales, ₹3.6M profit (5.8% margin).

**Business Interpretation:** Furniture is a high-revenue but low-margin category. Resources invested in Furniture (logistics, shelf space, marketing) may yield better returns if redirected toward Technology. Furniture's margin pressure likely comes from high discounts and returns.

**Recommended Action:** Review discount strategy for Furniture. Analyse whether sub-categories like Tables and Bookcases can sustain reduced discounting. Consider increasing Technology product assortment and promotions to grow the highest-margin category further.

---

### Insight 4 — Sub-Category Deep Dive

**Observation:** Copiers (₹7.3M profit), Accessories (₹7.2M), and Phones (₹7.1M) are the top three profit drivers. Tables and Bookcases, despite significant sales, contribute disproportionately low profits (under ₹750K each).

**Data Evidence:** Copiers: ₹40.6M sales, ₹7.3M profit (18% margin). Tables: ₹12.9M sales, ₹731K profit (5.7% margin). Bookcases: ₹12.5M sales, ₹712K profit (5.7% margin).

**Business Interpretation:** Tables and Bookcases are likely being heavily discounted to move volume, severely compressing margins. These sub-categories represent margin leakage risk for the Furniture portfolio.

**Recommended Action:** Introduce margin floors for Tables and Bookcases — set minimum price thresholds and cap discounts at 10%. Consider bundling low-margin furniture items with high-margin accessories to improve average basket profitability.

---

### Insight 5 — Customer Segment Behaviour

**Observation:** Home Office is the most valuable customer segment with ₹74.5M in sales and ₹11.6M in profit, but also has the highest return rate at 5.67%.

**Data Evidence:** Home Office: ₹74.5M sales, ₹11.6M profit, 5.67% return rate. Consumer: ₹71.9M, ₹11M profit, 3.91% return rate. Corporate: ₹70.6M, ₹10.7M profit, 4.0% return rate.

**Business Interpretation:** The Home Office segment delivers the highest revenue but carries the highest return risk. This could indicate mismatched product expectations, delivery issues, or product quality concerns specific to this segment's purchasing patterns (likely higher-value furniture and tech items).

**Recommended Action:** Implement a post-purchase check-in for Home Office customers within 7 days of delivery. Investigate return reasons and reduce preventable returns through better product descriptions, unboxing guides, and easy setup support.

---

### Insight 6 — Discount Impact on Profitability

**Observation:** Profit per order drops sharply as discounts increase. Orders with 30–35% discounts average a loss of ₹1,601 per order, compared to an average profit of ₹11,643 at 0–10% discount.

**Data Evidence:** Average profit per order by discount bracket — 0–10%: ₹11,643; 10–20%: ₹6,336; 20–30%: ₹3,181; 30–35%: -₹1,601 (loss).

**Business Interpretation:** High-discount orders (30%+) are value-destroying. The business is essentially paying customers to buy products at 30–35% off, which suggests an unsustainable promotional strategy. This is the single clearest pricing risk visible in the dashboard.

**Recommended Action:** Immediately cap maximum discount at 25% across all categories. Identify which products or campaigns are driving 30–35% discounts and recalibrate the discount authority matrix. Build a discount approval workflow that requires manager sign-off above 20%.

---

### Insight 7 — Shipping & Delivery Performance

**Observation:** Same Day delivery achieves the highest average profit per order (₹9,102), while Standard Class — the most commonly used shipping mode — has the longest delivery time (4.71 days average) and the lowest average profit per order (₹7,839).

**Data Evidence:** Delivery averages — Same Day: 0.4 days; First Class: 1.77 days; Second Class: 2.68 days; Standard Class: 4.71 days. Average profit — Same Day: ₹9,102; Standard Class: ₹7,839.

**Business Interpretation:** Faster shipping correlates with higher per-order profitability, suggesting customers choosing Same Day or First Class tend to purchase higher-value Technology items. Standard Class delays may also be contributing to customer dissatisfaction and returns.

**Recommended Action:** Investigate whether Standard Class delays cause increased returns or lower customer ratings. Promote First Class shipping for Technology orders where margins can absorb the cost. For high-value orders above ₹20,000, consider upgrading shipping automatically.

---

### Insight 8 — Return Patterns & Business Risk

**Observation:** Furniture has a return rate of 7.67%, which is more than double the Technology category (3.03%). This represents a compounded risk — Furniture already has the lowest margin and now also has the highest return rate.

**Data Evidence:** Return rates — Furniture: 7.67%; Office Supplies: 3.65%; Technology: 3.03%. Overall return rate: 4.55%.

**Business Interpretation:** Furniture returns are a double margin hit: the product margin is already thin (~5.8%), and every return adds reverse logistics cost, reducing effective margin further. If a returned Furniture item cannot be resold, it likely results in a total loss on that order.

**Recommended Action:** Implement a strict no-return-without-inspection policy for Furniture items above ₹10,000. Add detailed measurement guides and AR product previews (if digital) to reduce returns due to size mismatch. Track return reasons monthly and escalate to product management if structural product issues are found.

---

## Summary of Calculated Fields Used in Dashboard

| Field | Formula | Used In |
|---|---|---|
| Profit Margin | `SUM([Profit]) / SUM([Sales])` | KPI card, category view |
| Cost | `SUM([Sales]) - SUM([Profit])` | Profitability views |
| Average Order Value | `SUM([Sales]) / COUNT([Order ID])` | KPI card, segment view |
| Return Rate | `SUM([Return Flag]) / COUNT([Order ID])` | KPI card, return analysis |
| Shipping Delay Bucket | Bucketed delivery days (4 tiers) | Shipping performance view |
