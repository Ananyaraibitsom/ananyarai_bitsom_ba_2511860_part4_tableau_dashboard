# Chart Selection Justification
## Visual Design Decisions for the Retail Executive Dashboard
**Author:** Ananya Rai  
**Dashboard:** Retail Performance Executive Dashboard (executive_dashboard.twbx)

---

## Design Philosophy

Every chart in this dashboard was chosen to answer a specific business question — not to fill space or demonstrate technical capability. The guiding principle was: *if a viewer cannot extract a decision-relevant insight from a visual within 10 seconds, the chart needs to be redesigned or replaced.*

Color is used sparingly and consistently: a single accent color (blue-teal) for primary metrics, orange for warnings and negative indicators, and neutral gray for supporting context. Chart backgrounds are white with minimal grid lines.

---

## Chart 1 — Monthly Sales Trend (Line Chart)

**Business Question:** How has revenue evolved over the two-year period, and are there seasonal patterns leadership needs to plan around?

**Why Line Chart:** Line charts are the canonical tool for time-series visualization. Connecting data points across a continuous time axis makes trend direction, acceleration, and cyclical patterns immediately legible. Bar charts applied to monthly time series would fragment the visual and obscure the trend shape.

**Field Mapping:**
- X-axis: Order Date (Month, Year granularity)
- Y-axis: SUM([Sales])
- Color: None (single series for clarity)
- Reference line: Annual average to contextualize peaks and troughs

**Design Principle Applied:** Clarity over decoration. No background fills, no area shading, minimal gridlines. The line itself carries the message.

**Mistake Avoided:** Dual-axis overplotting. Profit was not overlaid on the same axis as Sales — the scale difference between the two measures would distort both series. Profit trend is shown on a dedicated supporting sheet instead.

---

## Chart 2 — Regional Sales & Profit Map (Filled Map + Bar Chart Combo)

**Business Question:** Which geographic regions are driving the most revenue and profit? Are there regional outliers that deserve immediate leadership attention?

**Why Filled Map:** A geographic map creates instant spatial intuition — viewers do not need to read region labels to understand North/South/East/West performance because the visual matches mental geography. Color saturation encodes performance level, making the regional story self-evident.

**Why Supporting Bar Chart:** The map shows relative magnitude but makes precise comparison difficult. A side-by-side bar chart for region is placed adjacent to the map to allow accurate comparison of both revenue and margin.

**Field Mapping:**
- Map: State dimension → geographic role; Color = Profit Margin % (diverging palette: red-negative, blue-positive)
- Bar: Region on rows; SUM([Sales]) and SUM([Profit]) on columns
- Label: Profit Margin % displayed on bars

**Design Principle Applied:** Redundant encoding — both geographic position (map) and bar length encode the same performance signal, reinforcing the message for viewers who process visuals differently.

**Mistake Avoided:** Using a single large map without anchoring numbers. Maps are vivid but imprecise; the bar chart provides the numerical grounding.

---

## Chart 3 — Category and Sub-Category Profitability (Horizontal Bar Chart)

**Business Question:** Which product categories and sub-categories are profit contributors, and which are profit destroyers that require intervention?

**Why Horizontal Bar Chart:** When comparing many named categories (13 sub-categories), horizontal bars are superior to vertical bars because labels are read left-to-right without rotation. Bar length encodes magnitude naturally. Sorting from highest to lowest profit makes the ranking immediately scannable.

**Field Mapping:**
- Rows: Sub-Category
- Columns: SUM([Profit])
- Color: Profit value — orange/red for negative, blue for positive (diverging from zero)
- Label: Profit Margin % per sub-category

**Design Principle Applied:** Sort by measure, not alphabetically. Alphabetical sorting forces viewers to scan the entire list to find best and worst performers. Sorted by profit, the message — Tables and Bookcases are problems — is visible in under 3 seconds.

**Mistake Avoided:** Using a pie chart or treemap for this view. Pie charts cannot show negative values, and treemaps make comparison of nearly-equal-sized segments difficult. Bar charts are the correct tool for categorical ranking.

---

## Chart 4 — Discount vs. Profit Scatter Plot

**Business Question:** Is the business's discounting practice generating enough volume lift to justify the margin sacrifice? At what discount threshold does profitability collapse?

**Why Scatter Plot:** The relationship between two continuous variables — Discount rate and Profit amount — is best explored as a scatter plot. Each point represents a transaction, and the pattern of points reveals whether correlation exists, whether it is linear or curved, and where the distribution changes character.

**Field Mapping:**
- X-axis: Discount (continuous, 0–35%)
- Y-axis: Profit
- Color: Category (Technology, Furniture, Office Supplies) — allows cross-category pattern comparison within a single view
- Reference line: Profit = 0 (horizontal), marking the break-even threshold

**Design Principle Applied:** Reference line to anchor meaning. Without the zero-profit reference line, viewers must mentally locate the break-even point. The line makes the "danger zone" visible instantly.

**Mistake Avoided:** Aggregating this view into averages by discount bucket. Aggregation would hide the variance — some high-discount orders are profitable (bulk Technology deals) while some low-discount orders are unprofitable (discounted Furniture). The scatter preserves this nuance.

---

## Chart 5 — Customer Segment Comparison (Grouped Bar Chart)

**Business Question:** How do the three customer segments differ in terms of sales volume, average order value, and return rates? Which segment deserves the most investment?

**Why Grouped Bar Chart:** Comparing three segments across two or three metrics benefits from a grouped bar structure. Each group represents a segment, and bars within the group represent different measures. This allows both within-segment balance and cross-segment comparison in one view.

**Field Mapping:**
- Rows: Customer Segment
- Columns: SUM([Sales]), AVG([Avg Order Value]), AVG([Return Rate %])
- Color: Measure name (using the Measure Names / Measure Values pattern)

**Design Principle Applied:** Limit to three measures maximum. Adding more metrics to a grouped bar chart creates visual clutter that defeats comprehension. Three measures are sufficient to tell the segment story: volume, value, and risk.

**Mistake Avoided:** Using a pie chart to show segment revenue share. Pie charts invite "who has the biggest slice" thinking and suppress the per-segment metric detail that leadership needs for decisions.

---

## Chart 6 — Shipping Performance (Bar Chart with Color by Delivery Tier)

**Business Question:** Which shipping modes are associated with delays, and is there a pattern between ship mode and customer satisfaction ratings?

**Why Bar Chart:** Shipping mode is a categorical variable (4 values). Bar charts are the clearest tool for comparing counts or averages across a small number of categories. Stacked bars show the composition of delivery tier (Express, Standard, Delayed) within each ship mode.

**Field Mapping:**
- Rows: Ship Mode
- Columns: COUNT([Order Id])
- Color: Delivery Tier (calculated field) — green for Express, gray for Standard, orange for Delayed
- Secondary reference: Average Customer Rating per shipping mode (displayed as a dot/reference mark)

**Design Principle Applied:** Color encodes urgency. Green-to-orange palette for delivery performance aligns with intuitive traffic light logic — no legend reading required.

**Mistake Avoided:** Using a line chart for this view. Ship Mode is nominal (unordered) — connecting nominal categories with a line implies a sequence that does not exist and misleads the viewer.

---

## Chart 7 — Return Analysis (Highlight Table)

**Business Question:** Where are returns concentrated — by category, by segment, or by region? Which intersection has the highest return risk?

**Why Highlight Table (Heat Map):** Return rate is a proportion across two categorical dimensions (Category × Segment, or Category × Region). A highlight table — also called a cross-tab heat map — encodes the return rate as color intensity at each cell intersection. This makes high-risk intersections immediately visible without requiring viewers to read every number.

**Field Mapping:**
- Rows: Category
- Columns: Customer Segment (or Region for the regional variant)
- Color: Return Rate % (calculated field) — white for zero, deep orange for high return concentration
- Label: Return Rate % value displayed in each cell

**Design Principle Applied:** Use color as the primary encoding, not as decoration. The color gradient carries the message; the numbers provide precision for viewers who need it.

**Mistake Avoided:** Using a bar chart with many small bars for this view. A 3×3 or 3×4 grid of bars would require extensive scanning to identify high-return intersections. The heat map collapses the scanning effort into a single visual impression.

---

## KPI Cards Design Rationale

Three summary KPI cards anchor the top of the executive dashboard:

1. **Total Revenue** — Large number display with period-over-period delta arrow
2. **Overall Profit Margin %** — Single number with color-coded performance indicator (green if above target threshold)
3. **Return Rate %** — Single number with red highlight if above acceptable threshold

**Design Rationale:** KPI cards give executives immediate situational awareness before they engage with any detailed chart. Numbers must be large, labels must be clear, and the cards must be positioned at the top-left following natural reading order (F-pattern eye movement).

---

## Filter Design Rationale

Four interactive filters are placed on the right panel of the dashboard:

- **Region** (Multi-select) — Allows regional leadership to focus the entire dashboard on their geography
- **Category** (Multi-select) — Lets category managers see only their product lines
- **Customer Segment** (Single-select toggle) — Enables segment-specific analysis
- **Order Date Range** (Date slider) — Supports time-bounded analysis for quarterly reviews

**Design Principle:** Filters are right-aligned and clearly labeled. They are not floating over chart content. Each filter drives all sheets simultaneously via dashboard-level filter actions, so the entire dashboard updates cohesively when a filter changes — avoiding partial views that contradict each other.

---

*All visual design decisions align with Tableau best practices and Edward Tufte's principle of maximizing the data-to-ink ratio.*
