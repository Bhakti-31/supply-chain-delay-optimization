# Supply Chain Bottleneck & Delivery Delay Optimization

![Executive Dashboard](Dashboard_Preview.png)

## Project Overview
An end-to-end global logistics and SLA performance audit built in **Microsoft Excel**, analyzing **180,519 supply chain orders (2015–2018)** representing **$33.05M in net sales** and **$3.97M in total profit**. The project diagnoses why more than half of all orders arrive late and pinpoints where fulfillment capacity and SLA recalibration can protect revenue-at-risk.

---

## Executive KPI Summary

| Metric | Value | Business Context |
| :--- | :---: | :--- |
| **Total Orders** | `180,519` | Full 2015–2018 global order volume across 5 markets |
| **Net Sales** | `$33.05M` | Total realized order-item revenue |
| **Total Profit** | `$3.97M` | Overall profit across all segments and categories |
| **Late Delivery Rate** | `54.8%` | Systemic SLA failure affecting over half of all shipments |
| **Avg Shipping Delay** | `0.57 Days` | Net schedule variance (~13.7 hours late on average) |

---

## Key Analytical Findings

1. **Premium Shipping SLAs Are Broken:**
   * **First Class (`95.32%` late)** and **Second Class (`76.63%` late)** fail their promised delivery windows drastically more often than **Same Day (`45.74%`)** and **Standard Class (`38.07%`)**.
   * Customers paying for expedited shipping face the worst reliability, creating immediate churn and brand-trust risk.

2. **Systemic Dispatch Bottleneck (Not a Regional Issue):**
   * Late delivery rates sit uniformly between **54.4% and 55.2%** across all 5 global markets (**Africa, Europe, LATAM, Pacific Asia, USCA**).
   * Monthly trend analysis (2015–2018) shows that even when order volume dropped sharply after late 2017, the late delivery line stayed flat near **~55%**, confirming a structural dispatch/carrier scheduling problem rather than seasonal demand spikes.

3. **Significant Revenue Exposed to SLA Failure:**
   * **47%** of net sales fall under **Minor Delay (1–2 Days)** and **8%** under **Severe Delay (3+ Days)**, putting **$18.08M** of revenue at risk.
   * **4%** of sales (**$1.41M**) are lost directly to order cancellations, while only **41%** of revenue is delivered on time or early.

4. **High Revenue Concentration in Top Categories:**
   * The top 10 product categories—led by **Fishing (`$6.23M`)**, **Cleats (`$3.98M`)**, **Camping & Hiking (`$3.70M`)**, and **Cardio Equipment (`$3.32M`)**—drive **90.2% (`$29.83M`)** of total net sales.

---

## Actionable Recommendations

* **Recalibrate Premium SLAs & Audit Express Carriers:** Immediately audit First Class and Second Class carrier handoffs; where 1–2 day physical transit cannot be met consistently, adjust customer-facing delivery promises to stop routine SLA breaches.
* **Fix Central Dispatch Workflows:** Because delay rates remain identical across all five global markets and independent of monthly volume, invest in root-cause process fixes at central order processing and dispatch rather than regional warehouse expansion.
* **Prioritize Top 10 Categories for Fulfillment:** Allocate priority picking, packing, and reliable carrier slots to the top 10 revenue-driving categories first to safeguard **$29.83M** in core sales and curb the **$1.41M** cancellation loss.

---

## Data Cleaning & Modeling Workflow

* **Schema & Integrity Audit:** Audited 50+ raw attributes, removed structurally blank columns that disrupted Pivot Table ranges, and standardized date/currency fields across 180,519 records.
* **Metric Isolation:** Separated `Shipping canceled` orders from active delivery buckets so canceled shipments do not distort schedule-variance and average-delay calculations.
* **Feature Engineering:** Created dynamic SLA Status buckets (`On Time / Early`, `Minor Delay (1-2 Days)`, `Severe Delay (3+ Days)`, `Canceled`) and net shipping delay metrics.
* **Interactive Architecture & Optimization:** Connected **9 Pivot Tables** to **5 formula-linked KPI cards**, **4 executive charts**, and **3 global slicers** (`Order Year`, `Market`, `Customer Segment`) using Pivot `Report Connections`. Optimized workbook performance by removing redundant Pivot Cache storage and compressing the file from ~109 MB to **19.5 MB** in Excel Binary format (`.xlsb`).

---

## Workbook Structure

| Sheet Name | Purpose |
| :--- | :--- |
| `Executive_Dashboard` | Interactive presentation layer with KPI cards, 2x2 visual grid, custom-styled slicers, and recommendations |
| `Pivot_Analysis` | 9 structured Pivot Tables powering KPIs, shipping modes, SLA share, monthly trends, and top categories |
| `Cleaned_Data` | Analysis-ready structured Excel Table with engineered SLA and delay helper columns |
| `Reference_Lookup` | Lookup reference tables used during standardization and validation |

---

## Tools & Skills Demonstrated
* **Microsoft Excel:** Pivot Tables, Pivot Charts (Clustered Bar, Doughnut, Dual-Axis Combo), Dynamic Slicers & Report Connections, Custom Number Formatting (`$0.00,,"M"`), Custom Slicer Styles, Lookup & Logical Formulas, Workbook Optimization (`.xlsb` & Pivot Cache management), Data Cleaning & Executive Dashboard Design.

---

## How to Use
1. Download `Supply_Chain_Bottleneck_Dashboard.xlsb` from this repository *(saved as an Excel Binary Workbook to keep all 180,519 cleaned records lightweight and fast without losing any features)*.
2. Open in **Microsoft Excel (Desktop)** and click **Enable Content** if prompted so Pivot Tables refresh automatically on open.
3. Use the left-hand **Order Year**, **Market**, and **Customer Segment** slicers to dynamically filter all KPIs and charts.

## Dataset Source
* **DataCo Smart Supply Chain for Big Data Analysis** (Public Kaggle Dataset, 2015–2018).