# Retail Executive Dashboard — Tableau Project
**Student:** Ananya Rai  
**Course:** Business Analytics with Generative & Agentic AI  
**Assignment:** Part 4 — Tableau Executive Dashboard & Data Storytelling  

---

## Business Problem

Retail leadership requires a consolidated, interactive view of business performance spanning sales, profitability, customer behavior, shipping operations, discount practices, and return patterns. The goal is to move beyond static reporting and give decision-makers a tool that surfaces both opportunities and risks — quickly and clearly.

This project builds a production-grade Tableau executive dashboard that answers the business questions leadership needs most.

---

## Dataset Description

**File:** `data/dashboard_sales_data.xlsx`  
**Records:** 4,200 transactions  
**Period:** 2024–2025  

| Field | Type | Description |
|---|---|---|
| order_id | String | Unique transaction identifier |
| order_date | Date | Date the order was placed |
| ship_date | Date | Date the order was shipped |
| customer_id | String | Unique customer identifier |
| customer_segment | Categorical | Home Office / Corporate / Consumer |
| region | Categorical | North / South / East / West |
| state | Categorical | US state |
| city | String | City of delivery |
| category | Categorical | Furniture / Office Supplies / Technology |
| sub_category | Categorical | 13 sub-categories |
| product_name | String | Product description |
| ship_mode | Categorical | Standard / First / Second / Same Day Class |
| sales | Decimal | Order revenue |
| quantity | Integer | Units ordered |
| discount | Decimal | Discount rate applied (0.00–0.35) |
| profit | Decimal | Net profit on the order |
| return_flag | Binary | 1 = returned, 0 = not returned |
| delivery_days | Integer | Days from order to delivery (0–9) |
| customer_rating | Decimal | Customer satisfaction score (1–5) |
| campaign_channel | Categorical | Organic / Social / Referral / Paid / Email |

---

## Tableau Workbook

**File:** `tableau/executive_dashboard.twbx`

The packaged workbook includes:
- The embedded data source (no external connection needed to open)
- All calculated fields
- 7 supporting analysis sheets
- 1 executive dashboard tab with full interactivity

**How to Open:** Double-click `executive_dashboard.twbx` in Tableau Desktop 2022.1 or later. The dashboard opens directly on load.

---

## Calculated Fields Created

Five calculated fields were built inside Tableau to enable the dashboard metrics:

### 1. Profit Margin %
```
SUM([Profit]) / SUM([Sales])
```
Measures the share of revenue retained as profit after costs. Formatted as percentage. Used in KPI card, regional map, and category bar chart.

### 2. Unit Cost
```
SUM([Sales]) - SUM([Profit])
```
Derives the implied cost of goods sold for each transaction or aggregate. Used for cost-vs-revenue composition view.

### 3. Avg Order Value
```
SUM([Sales]) / COUNTD([Order Id])
```
Tracks average revenue per unique order. Used in customer segment comparison view and KPI summary.

### 4. Return Rate %
```
SUM([Return Flag]) / COUNT([Return Flag])
```
Calculates the proportion of orders flagged as returned. Formatted as percentage. Used in return analysis highlight table and KPI card.

### 5. Delivery Tier
```
IF [Delivery Days] <= 2 THEN "Express (0–2 days)"
ELSEIF [Delivery Days] <= 5 THEN "Standard (3–5 days)"
ELSE "Delayed (6+ days)"
END
```
Categorizes each order's delivery performance into one of three buckets. Used for color encoding in shipping performance view. Helps leadership immediately identify delayed order patterns without reading raw day counts.

---

## Dashboard Components

### Executive Dashboard Sheet — Layout
```
┌─────────────────────────────────────────────────────┐
│  RETAIL PERFORMANCE EXECUTIVE DASHBOARD             │
│  [KPI: Total Revenue] [KPI: Profit Margin]          │
│  [KPI: Return Rate]                                 │
├──────────────────────┬──────────────────────────────┤
│  Monthly Sales Trend │  Regional Map                │
│  (Line Chart)        │  (Filled Map + Bar)          │
├──────────────────────┼──────────────────────────────┤
│  Category            │  Discount vs Profit          │
│  Profitability       │  (Scatter Plot)              │
│  (Bar Chart)         │                              │
├──────────────────────┼──────────────────────────────┤
│  Segment Comparison  │  Return Analysis             │
│  (Grouped Bar)       │  (Highlight Table)           │
├──────────────────────┴──────────────────────────────┤
│  Shipping Performance (Stacked Bar)                 │
└─────────────────────────────────────────────────────┘
```

### Supporting Analysis Sheets
1. `Sales Trend` — Monthly revenue line chart
2. `Regional View` — Map + bar combination
3. `Category Profitability` — Horizontal sorted bar by sub-category
4. `Segment Analysis` — Grouped bar comparing three segments
5. `Shipping Performance` — Stacked bar by ship mode and delivery tier
6. `Discount Impact` — Scatter plot of discount vs profit
7. `Return Patterns` — Highlight table (category × segment)

---

## Filters and Interactions

### Dashboard Filters (Right Panel)
| Filter | Type | Drives |
|---|---|---|
| Region | Multi-select dropdown | All sheets |
| Category | Multi-select dropdown | All sheets |
| Customer Segment | Single-select radio | All sheets |
| Order Date | Date range slider | All sheets |

### Action Interactions
- **Click-to-filter on Regional Map:** Clicking a region on the map filters all other charts to show only that region's data
- **Highlight action on Category Bar:** Hovering over a category bar highlights corresponding orders in the scatter plot

---

## Key Business Insights (Summary)

1. **Technology drives profitability** — Copiers and Phones generate the highest margins
2. **Furniture destroys margin** — Tables sub-category averages near-zero or negative profit
3. **West region outperforms** — Best margins and AOV across all segments
4. **South region underperforms** — Consistent margin gap requiring investigation
5. **Discounts above 20% produce losses** — Clear threshold visible in scatter analysis
6. **Corporate segment is highest value** — Higher AOV, lower return rates than Consumer
7. **Delayed shipping correlates with lower ratings** — 6+ day deliveries show measurably lower customer scores
8. **Referral channel yields best-quality customers** — Highest margin, lowest discount dependence

---

## Dashboard Story Summary

The dashboard tells a two-part story: **where value is being created** (Technology, West region, Corporate segment, Referral channel) and **where value is being silently eroded** (Furniture discounting, South region margin gaps, Consumer segment returns, Paid channel dual costs). Full narrative in `outputs/dashboard_story.md`.

---

## Assumptions and Limitations

- Profit field is assumed to represent gross profit (before marketing spend and overhead allocation)
- Campaign channel has ~2–3% null values; affected records excluded from channel-level analysis
- delivery_days calculated as ship_date minus order_date; edge cases with same-day ship treated as 0 days
- Return rate calculated on binary return_flag field; partial returns are not captured
- Geographic analysis is at region and state level; no postal code or city-level mapping was performed
- Customer rating data assumed to be post-delivery survey scores

---

## Screenshots Included

| File | Content |
|---|---|
| `screenshots/full_dashboard.png` | Complete executive dashboard view |
| `screenshots/sales_trend_view.png` | Monthly sales trend line chart |
| `screenshots/regional_performance_view.png` | Regional map and bar chart |
| `screenshots/category_profitability_view.png` | Sub-category profitability bar chart |
| `screenshots/filter_interaction_view.png` | Dashboard with active filter applied |

---

## Output Files

| File | Description |
|---|---|
| `outputs/business_insights.md` | 8 detailed business insights with evidence and recommendations |
| `outputs/dashboard_story.md` | Executive-level narrative connecting all dashboard findings |
| `outputs/chart_selection_justification.md` | Design rationale for every major visualization |

