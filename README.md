# 📊 Olist Marketplace — Power BI Dashboard

> **Educational project** | Power BI | DAX | Data Modeling | UX/UI  
> Dataset: Brazilian e-commerce platform Olist, 2016–2018 | 100K+ orders

![Dashboard Preview](screenshots/Sales.png)

---

## 🗂 Table of Contents
- [Project Overview](#project-overview)
- [Dashboards](#dashboards)
- [Key Insights](#key-insights)
- [Technical Implementation](#technical-implementation)
- [Data Model](#data-model)
- [Project Structure](#project-structure)
- [How to Open](#how-to-open)

---

## Project Overview

This is a final capstone project for a Power BI course. The goal was to act as a hired data analyst who received raw datasets and a technical specification, then built a complete 4-dashboard analytical report from scratch.

**Business context:** Olist is a Brazilian marketplace aggregator connecting small sellers to major e-commerce platforms. The dataset covers over 100,000 orders across sales, logistics, payments, and customer reviews.

**Tools used:** Power BI Desktop, DAX, Power Query (M), Bing Maps

---

## Dashboards

### 1. 🛒 Sales
Covers revenue performance, customer acquisition, conversion funnel, and category breakdown.

| KPI | Value |
|-----|-------|
| Revenue | € 8.45M |
| AVG Check | € 160.74 |
| Active Customers | 51.6K |
| Conversion | 97.73% |
| Repeat Rate | 2.10% |

**Visuals:** Revenue vs LY by month (combo chart), Sales Funnel (Created → Approved → Shipped → Delivered), Revenue by Category (bar), Sales Performance by Category (matrix with hierarchy + YoY%), New Customers & Repeat Rate KPI cards with tooltip drill-through to Top 5 Products.

![Sales — Tooltip: Top 5 Products](screenshots/Sales_TT.png)

---

### 2. 🚚 Logistics
Covers delivery timing, geographic performance, freight costs, and late delivery patterns.

| KPI | Value |
|-----|-------|
| AVG Full Cycle Time | 12.06 days |
| AVG Processing Time | 3.01 days |
| AVG Freight | € 23.37 |
| On-Time Delivery Rate | 92.27% |
| Late Delivery Rate | 7.73% |

**Visuals:** Top 5 Late Delivery States (bar), Late Deliveries by Month (area), Seller Logistics Performance (map with bubble size = revenue, color = late delivery rate), Delivery Performance by State (scatter plot: AVG Full Cycle Time × Late Delivery Rate), Late Delivery Rate by Category (bar) — with dynamic metric switcher (AVG Freight / On-Time Rate / Total Freight). Drill-through to Logistic Detailisation page (matrix with sparklines).

![Logistics Dashboard](screenshots/Logistics.png)
![Logistics — Metric Switcher](screenshots/Logistics_2.png)
![Logistics — Drill-through Detail](screenshots/LogisticDetalisation.png)

---

### 3. 💳 Payments
Covers payment method distribution, installment behavior, and geographic payment patterns.

| KPI | Value |
|-----|-------|
| Total Payments | € 8.70M |
| AVG Payment | € 155.31 |
| Credit Card Rate | 77.45% |
| Installments Rate | 49.63% |
| AVG Installments | 4.60 |

**Visuals:** Payment Orders by Month (stacked bar by type), Orders by Payment Type (donut), Total Payments by Customer State (bubble map), Payment Details table (YoY%, AVG Payment, Installments % per type).

![Payments Dashboard](screenshots/Payments.png)

---

### 4. ⭐ Feedback
Covers review scores, delivery impact on satisfaction, negative review patterns, and comment behavior.

| KPI | Value |
|-----|-------|
| Total Reviews | 53.51K |
| AVG Review Score | 4.09 |
| Negative % (1–2 stars) | 14.88% |
| Positive % (4–5 stars) | 77.64% |
| Comment Rate | 40.84% |

**Visuals:** Positive vs Negative Reviews Trend (line), Review Score vs Delay Days (horizontal bar), Review Score Distribution (column), Negative Reviews % by Category (bar) with tooltip Top 5 Negative SubCategories, Delivery Impact on Reviews (KPI cards: On-Time 4.30 vs Late 2.24), Text Review Rate by Score (stacked 100% bar).

![Feedback Dashboard](screenshots/Feedback.png)
![Feedback — Tooltip: Top 5 Negative SubCategories](screenshots/Feedback_2.png)

---

## Key Insights

1. **Repeat Rate is critically low at 2.1%** — nearly every customer buys only once. Customer retention strategy is the top growth lever.

2. **Late delivery directly drives negative reviews** — Score 1 correlates with 11.9 avg delay days vs 6.2 days for Score 5. Orders delivered on time score 4.30 avg vs 2.24 for late deliveries.

3. **Northeast Brazil is a systemic logistics problem** — Alagoas (22.2%), Maranhão (19.9%), Ceará (19.1%) have the highest late delivery rates, all geographically distant from the São Paulo logistics hub.

4. **June is the peak month for both revenue and delivery delays** — 13 avg days late. The platform doesn't scale logistics capacity to match seasonal demand.

5. **49.6% of orders use installment payments** averaging 4.6 payments — financial risk with upfront fulfillment costs.

6. **"Unknown" category has the highest negative review rate (20.78%)** — poor product categorization affects customer expectations and satisfaction.

---

## Technical Implementation

### DAX Measures (selected)
- `Revenue` — CALCULATE with FILTER on delivered status
- `Pipeline Value` — excludes cancelled and unavailable orders
- `Conversion` — Sales_CNT / Leads
- `Repeat Rate` — Repeat Customers / Active Customers
- `On Time Delivery Rate` — DIVIDE with date comparison logic
- `AVG Delay Days` — average of (actual delivery − estimated delivery) for late orders only
- `YoY %` — CALCULATE with SAMEPERIODLASTYEAR
- `Logistics Dynamic Switch` — SWITCH on disconnected parameter table for metric toggling
- `Dynamic Title / Dynamic Title2` — context-aware chart titles

![DAX Measures Structure](screenshots/Measures_example.png)

### Power Query
- Merged `product_category_name_translation` into products table (EN names)
- Created calculated column for macro product categories (7 custom categories)
- Data type corrections, null handling, date parsing

### Features used
- Drill-through pages (Logistic Detailisation)
- Tooltip pages (Top 5 Products, Top 5 Negative SubCategories, Payment Type details)
- Dynamic metric switcher via bookmarks + DAX SWITCH
- Hierarchies (Macro Category → SubCategory)
- Cross-filter interaction management
- Navigation panel with page buttons
- Year slicer + Month dropdown + Category + Customer State filters on each page

---

## Data Model

8 source tables connected in a star/snowflake schema:

```
olist_orders_dataset (fact)
    ├── olist_customers_dataset
    ├── olist_order_items_dataset
    │       ├── olist_products_dataset
    │       │       └── product_category_name_translation
    │       └── olist_sellers_dataset
    ├── olist_order_payments_dataset
    └── olist_order_reviews_dataset
```

The orders table contains multiple date fields (purchase date, approval date, carrier date, estimated delivery, actual delivery) — each funnel stage metric is connected to its corresponding date field in the data model.

---

## Project Structure

```
olist-powerbi-dashboard/
│
├── README.md                          ← this file (EN)
├── README_RU.md                       ← Russian version
│
├── PBI_Project_Marketplace.pbix       ← Power BI project file
│
└── screenshots/
    ├── Sales.png
    ├── Sales_TT.png                   ← tooltip example
    ├── Logistics.png
    ├── Logistics_2.png                ← metric switcher state
    ├── LogisticDetalisation.png       ← drill-through page
    ├── Payments.png
    ├── Feedback.png
    ├── Feedback_2.png                 ← tooltip example
    └── Measures_example.png           ← DAX measures structure
```

---

## How to Open

1. Download `PBI_Project_Marketplace.pbix`
2. Open with **Power BI Desktop** (free, Windows only)
3. No data refresh needed — data is embedded in the file

> **Note:** Map visuals require an internet connection to render (Bing Maps).

---

*Project completed as part of a Power BI course (2025). Dataset source: [Olist Brazilian E-Commerce on Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)*
