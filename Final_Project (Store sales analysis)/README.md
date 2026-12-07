# 📊 Rossmann Sales Intelligence

**An interactive 7-page Power BI dashboard built on 1,017,209 daily store records.**

Team 1 · Digital Egypt Pioneers Initiative (DEPI) / ITC · Graduation Project · December 2026

---

## 📝 Project Overview

Rossmann sales sit in millions of daily store records, and it is hard to see what really drives them. This project turns that raw data into one interactive Power BI dashboard a manager can actually use: cleaned and explored in Python, modeled in SQL Server as a Snowflake schema, measured with DAX, and delivered as 7 dashboard pages.

The dashboard covers **$5.9bn in total sales** across **1,115 stores** and **644M customers**, with sales up **62.4% year over year**. It shows a **promo lift of 11.88%** and a **school holiday lift of 15.2%**, and it adds a forecast and outlier view plus a final page of insights and recommended actions.

## ❓ The Problem

Nobody can see what drives Rossmann sales from the raw records alone. Managers need a single place to answer three questions:

- **Promotions:** do they really lift sales?
- **Holidays:** when does demand move?
- **Stores:** does store type or competition matter?

## 🎯 Key Objectives

- Clean and explore the raw data in Python without losing any records.
- Build a reliable SQL data model as a Snowflake schema.
- Define every business measure once in DAX, so every page shows the same numbers.
- Deliver one interactive Power BI dashboard where every business question is answered in one place.
- Add a forecast, outlier checks, and a page of insights and recommended actions.

## 📂 Dataset

The Rossmann Store Sales dataset, in three files.

| File | Rows | Notes |
| --- | --- | --- |
| `train.csv` | 1,017,209 | 1 Jan 2013 to 31 Jul 2015, 1,115 stores, 942 distinct dates. Has `Sales` and `Customers`. |
| `test.csv` | 41,088 | Same structure, no `Sales` column. |
| `store.csv` | 1,115 | Store attributes: type, assortment, competition, Promo2. |

Data quality notes: the training file had no missing values. The 11 missing `Open` values in the test file were flagged and kept, and the Promo2 and competition gaps in the store file were kept as they are rather than filled in. Outliers were kept. The findings below are associations, not proof of cause.

## 🛠️ Tools & Technologies

| Technology | Used for |
| --- | --- |
| **Python** (Pandas, NumPy, Matplotlib, Seaborn) | Data cleaning and EDA, run in Google Colab |
| **SQL Server** (SSMS) | Staging tables, the Snowflake schema and six analysis queries |
| **DAX** | 44 business measures, in one table named `Dax Measures` |
| **Power BI** | The interactive 7-page dashboard, the custom theme, the Python visual and the forecast |

## 🗂️ Repository Structure

```
Data-Analysis-Team1-Projects/
├── Mini_Project (Retail sales)/
└── Final_Project (Store sales analysis)/
    ├── Dashboard/                  # Power BI file, page screenshots, animated cover
    ├── Data Cleaning/              # Python notebook, cleaned and merged CSVs, figures, reports
    ├── Data Modeling/              # Snowflake schema, create_star_schema.sql, queries.sql
    ├── Dax_Measures/               # DAX model, measures, Python visual
    ├── Final Deliverables/         # Infographic
    ├── Rossman Store Sales Data/   # Raw train, test and store files
    └── README.md
```

### How to explore the work

1. **Dashboard:** open `Dashboard/Rossmann Store Sales Dashboard.pbix` in Power BI Desktop, or browse the page screenshots in the same folder.
2. **Data preparation:** `Data Cleaning/Rossmann_Store_Sales_Data_Preparation_and_EDA.ipynb` runs in Google Colab. Upload `train.csv`, `test.csv` and `store.csv` from the data folder first.
3. **Data model:** run `Data Modeling/create_star_schema.sql` in SQL Server (SSMS) to build the schema, then `queries.sql` for the six analysis queries.
4. **DAX:** `Dax_Measures/Dax_Measures.pbix` holds the measure layer.

## 📈 The Dashboard: 7 Pages

Every page shares the same layout: navigation dock on the left, filters under it, KPI cards with trend lines across the top, and the charts below. Each page answers one business question.

| # | Page | What it shows |
| --- | --- | --- |
| 1 | **Executive Command Center** | KPI cards, monthly trend with peaks, top stores, sales by store type and assortment share |
| 2 | **Promotion Command Hub** | Promo lift, promo and non-promo sales, sales drivers breakdown, competition distance |
| 3 | **Forecast Intelligence Hub** | Total sales by month with forecast, sales distribution with outliers, deviation by month |
| 4 | **YoY Growth Hub** | Sales and customers against the previous year, YoY by store type and assortment |
| 5 | **School Holiday Hub** | School holiday and non-holiday sales, holiday lift by month and store type |
| 6 | **Store Performance Hub** | Top 5 stores, store type ranking, customers against sales, store type mix |
| 7 | **Insights and Actions Hub** | Key analytical findings and three strategic recommendations |

Behind the pages: an animated cover page with a single **EXPLORE DASHBOARD** button, a persistent seven-button navigation dock, a one-click Clear All Slicers reset on every analytical page, and a hidden 400 x 300 report page used as the hover tooltip.

**Data model.** A Snowflake schema: one fact table, `FactSales` (1,017,209 rows, keyed on Store and Date), and seven dimensions. `DimStore` (1,115), `DimDate` (942) and `DimFlags` (26) link straight to the fact table, and four small dimensions are split out of `DimStore`: `DimStoreType` (4), `DimAssortment` (3), `DimPromoInterval` (3) and `DimCompetitionDistance` (3). All relationships are many-to-one.

**Design.** A dark navy and teal identity carried by one custom Power BI JSON theme, drawn on a fixed 1920 x 1080 canvas so the dashboard projects without scaling or scrolling.

**Power BI features used.** Embedded Python visual (a matplotlib boxplot for the sales distribution), an AI decomposition tree for sales drivers, an AppSource lollipop chart for store type comparison, a dynamic metric switcher on the monthly trend, custom report page tooltips, and a 10-point forecast with a 95% confidence interval.

## 🔍 Key Results

| Metric | Value |
| --- | --- |
| Total sales | **$5.9bn** (5,873,180,623) |
| Sales previous year | $3.6bn |
| Year over year | **+62.4%** |
| Promo lift | **11.88%** ($3.1bn promo against $2.8bn non-promo) |
| School holiday lift | **15.2%** |
| Customers | 644M (644,041,755) |
| Stores | 1,115 |
| Average sales per open store-day | 6,955.51 |
| Average sales per customer | 9.12 |

**Findings**

- **Growth:** sales grew 62.4% year over year, from $3.6bn to $5.9bn. Sales peak in March, July and December.
- **Promotions:** promo sales are $3.1bn against $2.8bn without a promotion, a promo lift of 11.88%.
- **School holidays:** an average sales lift of 15.2%. Store type b stays steady (-0.7%).
- **Stores:** store 262 is the top store at $19.5M (+63.8% year over year). Two core assortments bring 98.8% of sales, and a 1.21% niche segment is untapped.
- **Volatility:** daily sales range from $97.2K to $15.6M. Monthly deviation dips as low as -5.1% in January.

## ✅ Recommended Actions

| # | Action |
| --- | --- |
| 1 | **Target holiday and peak promos.** Focus promo spend on store types a, c and d before school holidays and Q4 peaks. |
| 2 | **Stabilize off-peak months.** Launch bundles in January, April and June to close the monthly dips of -4% to -5.1%. |
| 3 | **Scale the top-store playbook.** Replicate store 262 practices and test a specialty assortment in store type b. |

**Validation.** Row counts are preserved from the source files to the model (1,115 stores, 1,017,209 sales rows, 942 dates), with no duplicate Store and Date pairs, no duplicate store IDs, and no unmatched store IDs. All six dashboard test cases (T1 to T6) passed: KPI values, data load and date range, slicers, navigation, the two lift measures, and the tooltip and forecast chart.

## 📦 Deliverables

| Deliverable | Where |
| --- | --- |
| Power BI dashboard (.pbix) and page screenshots | [`Dashboard/`](https://github.com/ayahisham800-ux/Data-Analysis-Team1-Projects/tree/main/Final_Project%20(Store%20sales%20analysis)/Dashboard) |
| Notebook, cleaned data, figures and reports | [`Data Cleaning/`](https://github.com/ayahisham800-ux/Data-Analysis-Team1-Projects/tree/main/Final_Project%20(Store%20sales%20analysis)/Data%20Cleaning) |
| Snowflake schema and SQL scripts | [`Data Modeling/`](https://github.com/ayahisham800-ux/Data-Analysis-Team1-Projects/tree/main/Final_Project%20(Store%20sales%20analysis)/Data%20Modeling) |
| DAX measures and Python visual | [`Dax_Measures/`](https://github.com/ayahisham800-ux/Data-Analysis-Team1-Projects/tree/main/Final_Project%20(Store%20sales%20analysis)/Dax_Measures) |
| Project infographic | [`Final Deliverables/`](https://github.com/ayahisham800-ux/Data-Analysis-Team1-Projects/tree/main/Final_Project%20(Store%20sales%20analysis)/Final%20Deliverables) |
| All deliverables (Drive) | [Final Deliverables folder](https://drive.google.com/drive/folders/1LWXWH2E1AMcL0uC9Jf_NTSOUym8E6AHI?usp=sharing) |
| Infographic (Drive) | [Infographic folder](https://drive.google.com/drive/folders/1RT_wwZNVAj54cWjlXvnJzMVoVsS4s5da?usp=drive_link) |
| Presentation | [Presentation folder](https://drive.google.com/drive/folders/1tCZnAbE84wJ9ptBupgRfbimynhCHt5C2?usp=drive_link) |
| Demo video (3 minutes) | [Video folder](https://drive.google.com/drive/folders/1ct7ikIeU02DEkdYBewp1itDMQjD2dbwx?usp=drive_link) |

## 👥 Team Members & Roles

| Member | Role | Part of the project |
| --- | --- | --- |
| **Aya Hisham** | Team Leader | Project planning, requirements and analysis, database and UI/UX design with Ahmed, dashboard build, testing and results, conclusion, presentation and infographic |
| **Ahmed Maher** | Dashboard & Design | UI/UX design, dashboard build, the added DAX measures with Aya Hisham , demo video With Aya Hisham |
| **Rayan Mohamed** | Data Preparation | Python cleaning and EDA |
| **Shorouk Soliman** | Data Engineering | SQL Server model, the Snowflake schema and its diagram |
| **Aya Anwar** | Analytics | The 14 base DAX measures, the Python visual and the forecast |

## 📚 References

- Rossmann Store Sales dataset (train, test and store files).
- Digital Egypt Pioneers Initiative (DEPI) training material, Data Analysis track.

