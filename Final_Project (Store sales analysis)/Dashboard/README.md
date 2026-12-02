# Rossmann Store Sales — Interactive Power BI Dashboard

An interactive, executive-ready Business Intelligence dashboard built in **Microsoft Power BI** to explore Rossmann store sales, promotional effectiveness, school holiday impact, year-over-year growth, store-level performance, and sales anomalies.

**Dashboard Authors:** **Ahmed Maher** & **Aya Hisham**

---

## Table of Contents

1. [Project Scope & Role](#project-scope--role)
2. [Design & Build Workflow](#design--build-workflow)
3. [UI/UX Architecture & Visual Identity](#uiux-architecture--visual-identity)
4. [DAX Extension & Visual Calculations](#dax-extension--visual-calculations)
5. [Dashboard Pages & Business Questions](#dashboard-pages--business-questions)
6. [Key Analytical Findings & Strategic Recommendations](#key-analytical-findings--strategic-recommendations)
7. [Notable Power BI Features Implemented](#notable-power-bi-features-implemented)
8. [Tools & Technologies](#tools--technologies)

---

## Project Scope & Role

This project was delivered starting from a **pre-cleaned dataset, a pre-built data model, and 14 baseline DAX measures**. Our work focused exclusively on the **end-to-end dashboard engineering, UI/UX design, custom visual calculations, interactive navigation, and executive storytelling**—transforming the underlying model into a cohesive, decision-ready analytics application.

---

## Design & Build Workflow

Our development process followed a clear, structured workflow from layout wireframing to final executive insights:

1. **Layout Structuring with Shapes:**
   - Started by laying out the `1920 × 1080` canvas using **Rectangle Shapes** to establish clear visual containers (header zone, filter panel, KPI ribbon, and chart cards) so the background layout and visual hierarchy were defined before adding data visuals.
   - Used **Line Shapes** as clean dividers to separate sections and align visual blocks smoothly.
2. **UI/UX System & Brand Integration:**
   - Applied a cohesive dark visual identity (**Rossmann Dark Teal** custom JSON theme) paired with a custom dark gradient canvas background.
   - Integrated the official **Rossmann SVG logo** across all analytical views.
   - Selected and placed **dedicated custom icons** tailored to every page header, KPI card, and filter control for faster visual scanning.
3. **Dynamic Welcome Screen (`Cover Page`):**
   - Designed an animated welcome page (`rossmann_cover.gif`) harmonized with the dashboard's dark-teal color palette, featuring an interactive **`EXPLORE DASHBOARD`** button that leads directly into the Executive Overview.
4. **Extending DAX for Specific Visuals:**
   - Built upon the **14 pre-existing DAX measures** we received and created additional custom calculations specifically tailored to the requirements of our charts, comparative analyses, peak callouts, and anomaly views.
5. **Question-Driven Analytical Pages (6 Analytical Hubs + 1 Insights Hub):**
   - Framed targeted retail business questions for each analytical angle and let the charts answer them across **6 dedicated analysis pages**, culminating in a final **Insights & Actions** page that synthesizes every major finding.
6. **Navigation & Tailored Filtering:**
   - Implemented a consistent **Page Navigation** bar across all analytical views for seamless switching.
   - Configured **page-specific filters** matched to each view's exact analytical needs, supported by a one-click **Clear All Slicers** reset control.

---

## UI/UX Architecture & Visual Identity

| Element | Implementation Details |
| :--- | :--- |
| **Canvas Resolution** | `1920 × 1080` (Full HD 16:9 widescreen layout) |
| **Custom Theme** | `Rossmann Dark Teal` (custom Power BI JSON theme) |
| **Color Palette** | Background `#0B1220` · Foreground `#E5EAF3` · Primary Teal Accent `#2DE1C2` · Supporting Accents `#4C9AFF` (Blue), `#FFB020` (Amber), `#FF6B6B` (Coral), `#A78BFA` (Violet) |
| **Structural Elements** | Layered **Rectangle Shapes** for KPI containers, filter panels, and chart cards + **Line Shapes** as subtle dividers |
| **Branding & Iconography** | Official **Rossmann SVG Logo** + custom PNG icons matched to every page title, KPI metric, and filter panel |
| **Navigation System** | Persistent 7-button **Page Navigation** dock across all analytical views + `EXPLORE DASHBOARD` launch button on the Cover Page |
| **Filter Controls** | Dedicated `FILTERS` section customized per page + one-click **Clear All Slicers** reset button |

---

## DAX Extension & Visual Calculations

- We received **14 pre-built DAX measures** alongside the prepared dataset and model.
- To meet the analytical depth of our dashboard—and to support specialized visuals requiring dedicated logic—we authored **additional custom DAX calculations** covering:
  - Prior-year and month-over-month comparative growth tracking
  - Promotional lift and trend peak highlighting
  - Fair, normalized comparisons between school holiday and non-holiday performance
  - Store-level efficiency, daily range tracking, and monthly variance/deviation analysis

---

## Dashboard Pages & Business Questions

The dashboard comprises **8 visible pages** (1 Dynamic Cover Page + 6 Analytical Hubs + 1 Insights & Actions Summary) and **1 hidden Custom Tooltip page**:

### 1. Cover Page (Dynamic Welcome Screen)
- **Purpose:** Provides a polished, animated entry experience aligned with the dashboard's dark-teal aesthetic.
- **Components:** Animated dark-teal cover visual and an interactive **`EXPLORE DASHBOARD`** navigation button.

### 2. Executive Overview (`EXECUTIVE COMMAND CENTER`)
- **Business Questions Answered:** What is Rossmann's overall sales and customer scale? How does revenue distribute across store types and assortments? Which individual stores lead overall performance?
- **Visual Highlights:**
  - Executive KPI cards paired with compact monthly **Line Charts**
  - Store-type revenue comparison using a custom **Lollipop Chart**
  - Interactive monthly trend **Area Chart** powered by a dynamic metric switcher
  - Revenue share by assortment (**Donut Chart**)
  - Top-performing stores summary (**Table**)
- **Tailored Filters:** Year, Store Type, Assortment, dynamic metric selector, and Clear Filters button.

### 3. Promotions & Strategy (`PROMOTION COMMAND HUB`)
- **Business Questions Answered:** How effective are promotional campaigns compared to non-promotional periods? Which operational factors drive sales the most? How does competitor proximity affect average store sales?
- **Visual Highlights:**
  - Promotional KPI cards paired with monthly **Line Charts**
  - **AI Decomposition Tree** for interactive root-cause exploration of sales drivers
  - Monthly promotional vs. non-promotional trend (**Area Chart** with peak highlighting)
  - Store-type promotional comparison (**Line & Clustered Column Combo Chart**)
  - Average store sales by competition distance (**Clustered Bar Chart**)
- **Tailored Filters:** Year, Store Type, Promo status, and Clear Filters button.

### 4. Forecast & Outliers (`FORECAST INTELLIGENCE HUB`)
- **Business Questions Answered:** How volatile are daily and monthly sales? Which months deviate negatively from expected performance? Which stores behave as statistical outliers in revenue vs. customer spend?
- **Visual Highlights:**
  - Volatility and daily-range KPI cards paired with monthly **Line Charts**
  - **Embedded Python (`matplotlib`) Boxplot** styled transparently to match the Dark Teal palette for sales distribution and outlier detection
  - Monthly sales trend (**Line Chart**) and monthly deviation breakdown (**Column Chart**)
  - Store revenue vs. customer spend outlier view (**Scatter Chart**)
- **Tailored Filters:** Year, Store Type, Competition Distance Category, and Clear Filters button.

### 5. YoY Growth (`YOY GROWTH HUB`)
- **Business Questions Answered:** How do current-year sales and customer volumes compare against the prior year? Which store types and assortments are driving or lagging in annual growth?
- **Visual Highlights:**
  - Growth KPI cards paired with monthly **Line Charts**
  - Current vs. prior-year monthly sales comparison (**Dual Line Chart**)
  - Current vs. prior-year monthly customer traffic (**Clustered Column Chart**)
  - Year-over-year growth breakdown by Store Type & Assortment (**Matrix**)
  - Store-type growth ranking (**Clustered Bar Chart**) & revenue share (**Donut Chart**)
- **Tailored Filters:** Year, Store Type, Promo Interval, and Clear Filters button.

### 6. School Holiday (`SCHOOL HOLIDAY HUB`)
- **Business Questions Answered:** Do school holidays genuinely boost average store revenue on a fair, normalized basis? Which store types capture the strongest holiday lift?
- **Visual Highlights:**
  - School holiday KPI cards paired with monthly **Line Charts**
  - Monthly holiday vs. non-holiday average sales (**Area Chart**)
  - Monthly school holiday volume alongside holiday lift (**Line & Clustered Column Combo Chart**)
  - Holiday lift comparison across store types (**Funnel Chart** & **Clustered Column Chart**)
  - Holiday vs. non-holiday revenue split (**Donut Chart**)
- **Tailored Filters:** Year, Store Type, School Holiday status, and Clear Filters button.

### 7. Store Performance (`STORE PERFORMANCE HUB`)
- **Business Questions Answered:** Which individual stores lead total sales? How do store-type rankings shift across months? How does assortment mix vary across store types?
- **Visual Highlights:**
  - Store-level KPI cards paired with monthly **Line Charts**
  - Monthly store-type ranking shifts (**Ribbon Chart**)
  - Assortment composition across store types (**100% Stacked Column Chart**)
  - Customer traffic vs. sales correlation across stores (**Scatter Chart**)
  - Top 5 stores & store-type revenue rankings (**Clustered Bar Charts**)
- **Tailored Filters:** Year, Store Type, Promo status, and Clear Filters button.

### 8. Insights & Actions (`Insights & Actions HUB`)
- **Purpose:** Summarizes the key analytical takeaways from all 6 analysis pages alongside high-level KPI cards (paired with monthly **Line Charts**) and prioritized business recommendations.

### 9. Custom Report Tooltip (`Tooltip` — Hidden Page)
- **Purpose:** A dedicated `400 × 300` dark-themed hover tooltip displaying contextual sales, customer, and average spend figures on hover without cluttering the main canvas.

---

## Key Analytical Findings & Strategic Recommendations

### Key Analytical Findings
- **Growth & Seasonality:** **+62.4% YoY surge** reaching **$5.9bn** in total sales, with seasonal peaks in **March, July, and December**; Store Types **a** and **d** drive overall volume.
- **School Holiday Impact:** **+15.2% average sales lift** during school holidays, led by Store Types **a (+17.2%)**, **c (+15.1%)**, and **d (+13.0%)**, while Type **b** remains steady (**-0.7%**).
- **Store & Assortment Mix:** **Store 262** leads performance at **$19.5M (+63.8%)**; **98.8%** of total revenue comes from 2 core assortments, leaving a **1.21%** niche segment largely untapped.
- **Forecast & Volatility:** Daily sales range from **$97.2K to $15.6M**, with early-year dips up to **-5.1% (January)** before strong **Q4** performance recovers annual targets.

### Strategic Recommendations
1. **Target Holiday & Peak Promos:** Focus promotional spend on Store Types **a, c, and d** ahead of school holidays and Q4 seasonal peaks.
2. **Scale Top-Store Playbook:** Replicate operational best practices from **Store 262** across comparable outlets and test specialty assortment expansion in Store Type **b**.
3. **Stabilize Off-Peak Months:** Launch targeted product bundles in **January, April, and June** to close recurring **-4% to -5.1%** monthly dips.

---

## Notable Power BI Features Implemented

- **Embedded Python Visual (`matplotlib`):** Custom-styled transparent boxplot inside Power BI for statistical sales distribution and outlier detection.
- **AI Visual Integration:** Interactive **Decomposition Tree** for multi-dimensional sales driver exploration.
- **Custom AppSource Visual:** Integrated **Lollipop Chart** for clean categorical comparisons.
- **Dynamic Metric Switcher:** Interactive parameter control on the Executive Overview allowing users to switch monthly trend views on the fly.
- **KPI-Paired Monthly Line Charts:** Compact monthly **Line Charts** placed alongside KPI cards across all analytical hubs to show trend direction at a glance.
- **Custom Report Page Tooltip:** Dedicated `400 × 300` dark-themed hover card for deeper contextual drill-down.
- **One-Click Filter Reset:** Built-in **Clear All Slicers** button on every analytical page.

---

## Tools & Technologies

- **Microsoft Power BI Desktop** (Dashboard Design, UI/UX, Custom JSON Theme, Page Navigation, Dynamic Parameters)
- **DAX (Data Analysis Expressions)** (Extended custom visual and analytical calculations built on top of 14 baseline measures)
- **Python (`matplotlib`)** (Embedded outlier boxplot visual)
- **Custom Visuals & Design Assets** (Lollipop Chart, Animated GIF Cover, Rossmann SVG Logo, Custom Icons)

---

*Designed & built by **Ahmed Maher** & **Aya Hisham**.*
