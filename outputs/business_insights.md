# Business Insights Report
## Retail Executive Performance Analysis
**Prepared by:** Ananya Rai  
**Dataset:** dashboard_sales_data.xlsx — 4,200 transactions across 2024–2025  
**Purpose:** Surface actionable intelligence for retail leadership decision-making

---

## Calculated Fields Reference

The following calculated fields were created inside Tableau to power the dashboard:

| Field Name | Formula Logic | Purpose |
|---|---|---|
| **Profit Margin %** | `SUM([Profit]) / SUM([Sales])` | Measures overall profitability efficiency |
| **Unit Cost** | `SUM([Sales]) - SUM([Profit])` | Derives cost of goods from sales and profit |
| **Avg Order Value** | `SUM([Sales]) / COUNTD([Order Id])` | Tracks revenue generated per unique transaction |
| **Return Rate %** | `SUM([Return Flag]) / COUNT([Return Flag])` | Quantifies what share of orders are returned |
| **Delivery Tier** | `IF [Delivery Days] <= 2 THEN "Express (0–2 days)" ELSEIF [Delivery Days] <= 5 THEN "Standard (3–5 days)" ELSE "Delayed (6+ days)" END` | Buckets delivery performance into tiers |

---

## Insight 1 — Sales Trend: Revenue Growth Concentrated in Q4

**Observation:** Sales volumes show a pronounced surge in Q4 each year, with November and December accounting for disproportionately high revenue relative to other months.

**Data Evidence:** Monthly aggregates reveal Q4 months average nearly 1.4× the mid-year monthly average. January and February consistently register the lowest order volumes of any given year.

**Business Interpretation:** The business is highly seasonal. Leadership currently benefits from holiday-driven demand, but this creates vulnerability: a weak Q4 could meaningfully dent annual targets.

**Recommended Action:** Initiate off-season promotional campaigns in Q1 and Q2 using targeted email and paid channels to flatten the revenue curve and reduce dependence on seasonal spikes.

---

## Insight 2 — Regional Performance: West Region Leads, South Region Underperforms

**Observation:** The West region generates the highest total sales and maintains competitive profit margins. The South region, despite reasonable order volume, consistently posts the lowest profit margins across all three product categories.

**Data Evidence:** West region profit margin exceeds the company average by approximately 3–5 percentage points. South region margin trails the average by a similar magnitude, with Furniture sub-categories in the South showing negative or near-zero profitability.

**Business Interpretation:** Regional cost structures, pricing strategies, or discount policies differ significantly across geographies. The South may be over-discounting to acquire customers, or facing higher logistics costs that compress margins.

**Recommended Action:** Conduct a discount audit for the South region. Benchmark South region operational costs against the West. Consider a pricing review for Furniture lines sold in Southern states.

---

## Insight 3 — Category Profitability: Technology Drives Margin; Furniture Destroys It

**Observation:** Technology is the highest-margin category across all regions and segments. Office Supplies delivers consistent, mid-tier profitability. Furniture is the weakest performer, with several sub-categories — particularly Tables — posting negative profit.

**Data Evidence:** Tables sub-category shows negative average profit across the dataset. Copiers within Technology consistently shows the highest profit per order. Bookcases also trend toward marginal or negative profitability in certain regions.

**Business Interpretation:** Furniture profitability is being structurally eroded — likely by a combination of high shipping costs, high return rates, and aggressive discounting. The business may be selling Furniture at a loss to drive customer acquisition, which is unsustainable.

**Recommended Action:** Immediately review the Tables and Bookcases product lines. Options include: price increases, reduced discount ceilings, or discontinuation of lowest-margin SKUs. Invest resources toward Technology upselling where margin is strongest.

---

## Insight 4 — Customer Segment Behavior: Corporate Buyers Deliver Best Value

**Observation:** Corporate segment customers generate significantly higher average order values than Consumer or Home Office segments. Home Office customers place smaller, more frequent orders while Consumer customers show the highest return rates.

**Data Evidence:** Corporate segment AOV consistently ranks highest among the three segments. Consumer segment return_flag rates are visibly elevated compared to Corporate and Home Office.

**Business Interpretation:** Corporate clients are higher-value, lower-risk customers. Home Office represents a growing remote-work driven segment worth nurturing. Consumer segment high return rates are creating hidden costs.

**Recommended Action:** Prioritize account management investment in Corporate clients for retention. For Consumer segment, implement stricter return-eligibility policies or strengthen product descriptions to reduce return-driving mismatches.

---

## Insight 5 — Discount Impact: Heavy Discounting Consistently Destroys Profit

**Observation:** Orders with discount rates above 20% show near-zero or negative profit across all categories. Even moderate discounts of 10–15% sharply compress margins in Furniture.

**Data Evidence:** Scatter analysis of Discount vs. Profit reveals a clear negative correlation, steepest for Furniture and Office Supplies. Technology shows more resilience but still reflects margin compression at higher discount tiers.

**Business Interpretation:** The business is trading margin for volume in a way that may not generate long-term value. High-discount orders bring revenue but reduce or eliminate the profit that funds operations and growth.

**Recommended Action:** Implement a discount approval workflow for any order exceeding 15%. Set hard caps at 20% for Furniture. Introduce minimum margin guardrails into the sales process to prevent unprofitable order acceptance.

---

## Insight 6 — Shipping Performance: Standard Class Dominates; Same Day Is Underutilized

**Observation:** Standard Class is the most frequently used shipping mode and handles the majority of total order volume. Same Day delivery sees very low utilization despite being the premium option. First Class usage is moderate.

**Data Evidence:** Delivery day distribution shows most orders fall in the 3–5 day "Standard" tier. Delayed orders (6+ days) represent a notable minority but show elevated negative customer rating correlation.

**Business Interpretation:** Customers default to Standard Class due to cost, but delayed shipments damage satisfaction. Same Day is available but not being effectively promoted to high-value segments where speed may drive loyalty.

**Recommended Action:** For Corporate and high-AOV orders, proactively offer First Class or Same Day with cost offset. Investigate root causes of the 6+ day delivery tier — identify if specific regions, carriers, or product types are driving delays.

---

## Insight 7 — Return Patterns: Furniture Returns Carry Highest Financial Impact

**Observation:** While return_flag rates are distributed across categories, Furniture returns have the highest financial impact per returned order due to larger order sizes and negative profitability of returned items.

**Data Evidence:** Furniture has the highest per-order average sales value among returned items. Technology returns, while expensive per unit, are less frequent. Office Supplies return rates are low and financially immaterial.

**Business Interpretation:** A Furniture return often results in recovering revenue that was already at thin or negative margin, creating a double loss — the profit erosion of the original sale plus the reversal of any revenue recovered.

**Recommended Action:** Introduce size/fit guidance and enhanced product photography for Furniture online listings. Consider a restocking fee for Furniture returns to partially offset recovery costs. Track return reasons systematically to identify correctable root causes.

---

## Insight 8 — Business Risk: Dependence on Paid and Email Channels for Margin-Thin Orders

**Observation:** Campaign channel analysis reveals that Paid and Email channel orders tend to carry higher discount rates compared to Organic and Referral channel orders. Referral-acquired customers show higher AOV and better margin profiles.

**Data Evidence:** Average discount rate is measurably higher for Paid channel orders. Organic and Referral orders show the healthiest profit margin percentages. Social channel orders are volume-light but growing.

**Business Interpretation:** Paid acquisition is being funded partly by offering discounts, creating a dual cost burden: acquisition spend plus margin sacrifice. This could be masking the true customer acquisition cost (CAC) of the Paid channel.

**Recommended Action:** Run a fully-loaded CAC analysis by channel including both marketing spend and discount value given. Invest in scaling Referral programs, which appear to attract high-value, low-discount customers. Re-evaluate Paid channel ROI with margin-adjusted metrics rather than revenue alone.

---

*Report generated from Tableau dashboard analysis of dashboard_sales_data.xlsx*
