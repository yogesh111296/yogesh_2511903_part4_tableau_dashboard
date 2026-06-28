# Chart Selection Justification
## Part 4: Tableau Executive Dashboard & Data Storytelling

---

## Overview

Every chart in this executive dashboard was selected based on the business question it answers, the nature of the underlying data, and the audience (leadership team). Charts were not chosen for decoration — each visual earns its place by revealing a specific insight that would be harder to extract from a table or text.

The guiding principles applied throughout:

- **Match chart type to data type** (temporal → line; categorical → bar; geographic → map; correlation → scatter)
- **Minimise cognitive load** — one question per chart, with clear titles
- **Use colour purposefully** — not decoratively
- **Avoid misleading scales** — all axes start at zero unless explicitly justified
- **Sort meaningfully** — bars sorted descending by default, unless chronological order matters

---

## Chart 1: Sales Trend Over Time (Line Chart)

**Business Question Answered:** How are total sales changing month by month across the observation period?

**Why This Chart Type:** A line chart is the most natural and widely understood representation of a continuous metric (sales) over a continuous dimension (time). It makes it easy to identify trend direction, seasonality dips, and peak periods at a glance. A bar chart would work but adds visual noise for time series with many data points.

**Fields Used:**
- X-axis: Order Date (Month/Year)
- Y-axis: SUM([Sales])
- Colour: None (single metric; colour would add no information)

**Design Principle Applied:** The line uses a single, clear colour with circular markers at each data point to aid readability at executive zoom levels. The title reads "Monthly Sales Trend (2024–2025)" — not "Sales by Month" — to signal that the chart is about trend, not just comparison.

**Mistake Avoided:** Avoided using a dual-axis chart that overlays profit on the same line, which would have made the trend harder to read at a glance. Profit trend has its own dedicated view.

---

## Chart 2: Regional Performance (Geographic Map + Bar Chart)

**Business Question Answered:** Which regions and states generate the most sales and profit, and where are the geographic concentrations?

**Why This Chart Type:** A filled map (choropleth) allows leadership to instantly spot regional concentration without reading labels. Darker colour = higher value. A companion horizontal bar chart ranks regions explicitly for comparison. Together, they serve two different cognitive tasks: spatial recognition (map) and precise comparison (bar).

**Fields Used:**
- Map: State dimension → geographic role; Colour: SUM([Profit]) — green gradient
- Bar: Region on rows; SUM([Sales]) and SUM([Profit]) on columns
- Label: Sales value on bars

**Design Principle Applied:** Profit is used as the colour dimension on the map (not sales), because profit is the more strategically important metric — high-sales but low-profit states are visually differentiated from high-profit ones. A single gradient from light to dark green avoids misleading colour associations.

**Mistake Avoided:** Avoided using a pie chart for regional comparison, which would have made it impossible to rank regions accurately and would distort small differences (East vs. West are close in value).

---

## Chart 3: Category & Sub-Category Profitability (Bar Chart / Highlight Table)

**Business Question Answered:** Which product categories and sub-categories are driving profit, and which are underperforming?

**Why This Chart Type:** A horizontal bar chart sorted descending by profit makes ranking immediately clear. For sub-category detail, a highlight table (heat map of profit margin by sub-category) is used to show both relative magnitude and the intensity of margin across the product hierarchy in a compact space.

**Fields Used:**
- Category Bar: Category on rows; SUM([Profit]) on columns; Colour: category
- Sub-category Highlight Table: Sub-category on rows; Profit Margin (calculated field) as colour — red = low, green = high
- Label: Profit margin % on each cell

**Design Principle Applied:** Red-green diverging colour on the highlight table uses an industry-standard "danger vs. healthy" association. The midpoint of the colour scale is set at the overall average margin (13.1%), so any sub-category below that appears in the red family.

**Mistake Avoided:** Avoided a treemap here. Treemaps show relative size well but make it very hard to compare margins across sub-categories, which is the primary business question. Bar + highlight table is more precise for leadership decision-making.

---

## Chart 4: Discount vs Profit (Scatter Plot)

**Business Question Answered:** Is there a relationship between the discount given on an order and the resulting profit? At what discount level does the order become unprofitable?

**Why This Chart Type:** A scatter plot is the only chart type that shows the relationship between two continuous variables (discount % and profit) at the order level. A bar chart would only show averages; a scatter plot reveals the full distribution and the individual loss-making data points.

**Fields Used:**
- X-axis: Discount (individual order level)
- Y-axis: Profit (individual order level)
- Colour: Category (to see if the discount-profit relationship differs by category)
- Reference line: Profit = 0 (horizontal line to clearly delineate profitable from loss-making orders)

**Design Principle Applied:** The reference line at Profit = 0 is the most important design element — it creates a visual "danger zone" for all orders below the line, making the impact of high discounts immediately visible without any additional annotation.

**Mistake Avoided:** Avoided aggregating this view to average profit by discount bucket in a bar chart. While that view (included in business insights) is useful, the scatter plot shows the actual variance — some high-discount orders are still profitable, while some low-discount orders are unprofitable — which tells a more nuanced and accurate story.

---

## Chart 5: Customer Segment Comparison (Side-by-Side Bar Chart)

**Business Question Answered:** How do the three customer segments compare on sales, profit, and return rate?

**Why This Chart Type:** A grouped (side-by-side) bar chart allows direct visual comparison of multiple metrics (sales, profit, return rate) across the three segments simultaneously. Stacked bars would obscure individual metric comparison; lines don't apply to categorical segments.

**Fields Used:**
- X-axis: Customer Segment
- Y-axis: SUM([Sales]) and SUM([Profit]) on primary axis; Return Rate (calculated field) on secondary axis
- Colour: Metric type
- Label: Values on bars

**Design Principle Applied:** A secondary axis is used for Return Rate because it is a percentage (0–6%) and would be invisible on the same scale as Sales (₹70M+). Clear axis labels and a legend ensure the dual-axis does not confuse.

**Mistake Avoided:** Avoided a pie chart for segment share comparison. Pie charts cannot effectively show three metrics across three segments simultaneously and make it nearly impossible to compare absolute values.

---

## Chart 6: Shipping Performance View (Bar Chart + Calculated Bucket)

**Business Question Answered:** Which shipping modes cause the most delivery delays, and how does shipping mode impact profitability?

**Why This Chart Type:** A horizontal bar chart sorted by average delivery days makes the comparison between shipping modes immediately clear. A second bar chart shows average profit per order by shipping mode side-by-side. Both bars use the same X-axis categories so they can be read together.

**Fields Used:**
- Primary bars: Ship Mode on rows; AVG([Delivery Days]) on columns
- Secondary bars: Ship Mode on rows; AVG([Profit]) on columns
- Colour: Shipping Delay Bucket (calculated field: Express / Standard / Slow / Delayed)

**Design Principle Applied:** Using the Shipping Delay Bucket as colour ties back to the calculated field, making it a tangible analytical output rather than a decoration. The delay bucket encoding (green = express, amber = standard, red = delayed) communicates urgency without requiring labels.

**Mistake Avoided:** Avoided using a line chart for this comparison — shipping modes are categorical, not sequential. A line chart would imply an ordering or progression between modes that doesn't exist.

---

## Chart 7: Return Analysis (Bar Chart)

**Business Question Answered:** Which categories, sub-categories, and customer segments have the highest return rates, and where should the business focus its return reduction efforts?

**Why This Chart Type:** A horizontal bar chart sorted by return rate (highest to lowest) makes the rank order immediately clear. Since return rate is a small percentage (3–8%), a bar chart is far more readable than a map or treemap for this level of precision.

**Fields Used:**
- Rows: Category (and separately, Customer Segment)
- Columns: Return Rate (calculated field: SUM([Return Flag]) / COUNT([Order ID]))
- Colour: Return Rate — sequential blue scale (deeper blue = higher return risk)
- Reference line: Overall average return rate (4.55%) for context

**Design Principle Applied:** A reference line at the overall average return rate adds analytical context — viewers can immediately see which categories exceed the average, without needing to calculate the benchmark mentally.

**Mistake Avoided:** Avoided using absolute return counts instead of return rates. A category with 10x more orders will naturally have more returns in absolute terms. Rate normalisation is essential for a fair comparison and is the correct metric for a leadership audience.

---

## KPI Cards Design Rationale

Three KPI summary cards are displayed at the top of the executive dashboard:

| KPI Card | Metric | Rationale |
|---|---|---|
| Total Sales | SUM([Sales]) | Headline revenue metric — first thing leadership checks |
| Overall Profit Margin | Profit Margin calculated field | More meaningful than absolute profit alone — shows business health |
| Return Rate | Return Rate calculated field | Early warning risk metric — surfaces operational problems |

**Design Principle:** KPI cards use large font numbers with a single accent colour. No sparklines or secondary indicators are added to keep the cards scannable in under 3 seconds. Units (₹, %) are shown next to the metric label, not the number, to reduce clutter.

---

## Filters Applied to the Dashboard

| Filter | Type | Rationale |
|---|---|---|
| Region | Multi-select dropdown | Allows regional leadership to filter the entire dashboard to their territory |
| Category | Multi-select dropdown | Product managers can isolate their category's performance |
| Customer Segment | Single-select dropdown | Segment-level drill-down for sales and marketing teams |
| Order Date Range | Date slider | Enables period comparison (e.g., H1 vs. H2, 2024 vs. 2025) |
| Ship Mode | Multi-select dropdown | Logistics teams can isolate shipping-mode performance |

All filters are **dashboard-level actions**, meaning selecting a value in any filter updates all charts simultaneously. This was implemented using Tableau's "Apply to all worksheets using related data sources" setting.

---

## General Design Principles Applied Across All Charts

1. **No 3D charts** — 3D distorts visual comparisons and adds no information.
2. **No pie charts** — Used exclusively in situations where part-to-whole with 2 segments applies; otherwise bar charts are used for comparison.
3. **Consistent colour palette** — A 4-colour categorical palette (one per region/category) is maintained across all charts so the same colour always means the same thing.
4. **Titles are questions, not labels** — Chart titles are written as the business question answered (e.g., "Which regions generate the most profit?") rather than generic labels (e.g., "Sales by Region").
5. **Tooltips are enriched** — Each chart has customised tooltips that show contextual metrics beyond what is visible in the chart (e.g., hovering over a region bar also shows return rate and average discount).
6. **Axes always start at zero** — Except for the scatter plot's Y-axis (profit), which extends below zero to show loss-making orders. A reference line at zero is added to anchor the scale.
