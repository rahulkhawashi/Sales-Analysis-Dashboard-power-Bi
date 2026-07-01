<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,8,30&height=200&section=header&text=📊%20Sales%20Analysis%20Dashboard&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Interactive%20Power%20BI%20Dashboard%20for%20End-to-End%20Sales%20Intelligence&descAlignY=58&descAlign=50" width="100%"/>

<br/>

[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/dax/)
[![Star Schema](https://img.shields.io/badge/Star%20Schema-Data%20Architecture-6C3483?style=for-the-badge&logo=databricks&logoColor=white)]()
[![Status](https://img.shields.io/badge/Status-Complete-28B463?style=for-the-badge)]()

<br/>

> **"Turn raw sales data into boardroom-ready insights."**
> An interactive Power BI dashboard delivering KPI tracking, geographic analysis, revenue trends, category performance, and manufacturer benchmarking — all in one view.

</div>

---

## 📚 Table of Contents

- [🎯 Project Overview](#-project-overview)
- [✨ Dashboard Features](#-dashboard-features)
- [🗂️ Data Architecture](#️-data-architecture)
- [📐 DAX Measures](#-dax-measures)
- [📊 Dashboard Pages](#-dashboard-pages)
- [🖼️ Screenshots](#️-screenshots)
- [⚙️ Tech Stack](#️-tech-stack)
- [🚀 How to Open](#-how-to-open)
- [📁 Project Structure](#-project-structure)
- [🔮 Future Enhancements](#-future-enhancements)
- [👨‍💻 Author](#-author)

---

## 🎯 Project Overview

The **Sales Analysis Dashboard** is a fully interactive business intelligence solution built in **Power BI**. It transforms raw transactional sales data into actionable insights, enabling business stakeholders to:

- Monitor **real-time KPIs** at a glance
- Drill down into **regional sales performance**
- Identify **top-performing products, categories, and manufacturers**
- Track **month-over-month and year-over-year trends**
- Make **data-driven decisions** without touching a spreadsheet

```
Raw Sales Data  →  Star Schema Model  →  DAX Calculations  →  Interactive Dashboard  →  Business Insights
```

---

## ✨ Dashboard Features

| Feature | Description |
|---|---|
| 📌 **KPI Cards** | Revenue, Units Sold, Profit Margin, Orders — live at the top |
| 🗺️ **Geographic Map** | Sales distribution by region, state, and city |
| 📈 **Sales Trends** | Monthly & yearly revenue trend lines with YoY comparison |
| 🗂️ **Category Analysis** | Performance breakdown by product category and sub-category |
| 🏭 **Manufacturer Performance** | Side-by-side manufacturer revenue and units comparison |
| ⭐ **Star Schema Model** | Clean relational data model for fast, accurate queries |
| 🧮 **DAX Measures** | Custom calculations for YTD, MTD, growth %, margins |
| 🔍 **Slicers & Filters** | Interactive filters for date range, region, category, brand |
| 📊 **Drill-Through Pages** | Click any visual to explore detailed sub-reports |

---

## 🗂️ Data Architecture

The dashboard is built on a **Star Schema** — the gold standard for BI data modeling, optimized for Power BI's in-memory engine (VertiPaq).

```
                        ┌─────────────────┐
                        │   FACT TABLE    │
                        │  fact_Sales     │
                        │─────────────────│
                        │ Order ID        │
                        │ Date Key   ─────┼──────► dim_Date
                        │ Product Key ────┼──────► dim_Product
                        │ Customer Key ───┼──────► dim_Customer
                        │ Geography Key ──┼──────► dim_Geography
                        │ Manufacturer ───┼──────► dim_Manufacturer
                        │ Revenue         │
                        │ Units Sold      │
                        │ Cost            │
                        │ Profit          │
                        └─────────────────┘

    dim_Date          dim_Product       dim_Customer      dim_Geography
  ┌──────────┐      ┌─────────────┐   ┌─────────────┐   ┌────────────┐
  │ Date Key │      │ Product Key │   │Customer Key │   │ Geo Key    │
  │ Year     │      │ Name        │   │ Name        │   │ Country    │
  │ Month    │      │ Category    │   │ Segment     │   │ State      │
  │ Quarter  │      │ Sub-Cat     │   │ Region      │   │ City       │
  │ Week     │      │ Brand       │   └─────────────┘   └────────────┘
  └──────────┘      └─────────────┘
```

**Why Star Schema?**
- ⚡ Faster query performance vs flat tables
- 🧹 Cleaner DAX formulas with clear relationships
- 📦 Reduced data redundancy
- 🔗 Easier to extend with new dimensions

---

## 📐 DAX Measures

Key custom measures powering the dashboard:

```dax
-- Total Revenue
Total Revenue = SUM(fact_Sales[Revenue])

-- Total Profit
Total Profit = SUM(fact_Sales[Profit])

-- Profit Margin %
Profit Margin % = DIVIDE([Total Profit], [Total Revenue], 0)

-- Year-to-Date Revenue
Revenue YTD = TOTALYTD([Total Revenue], dim_Date[Date])

-- Month-to-Date Revenue
Revenue MTD = TOTALMTD([Total Revenue], dim_Date[Date])

-- Year-over-Year Growth %
YoY Growth % =
VAR CurrentYear = [Total Revenue]
VAR PreviousYear = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(dim_Date[Date]))
RETURN DIVIDE(CurrentYear - PreviousYear, PreviousYear, 0)

-- Top N Products by Revenue
Top Product Revenue =
CALCULATE([Total Revenue],
    TOPN(10, ALL(dim_Product[Product Name]), [Total Revenue]))
```

---

## 📊 Dashboard Pages

The report is organized into **5 focused pages**:

### 1. 🏠 Executive Summary
> High-level KPI cards — Total Revenue, Profit, Orders, Units Sold, Margin %
> Period-over-period comparisons with conditional formatting (green/red indicators)

### 2. 🗺️ Geographic Analysis
> Interactive map visual showing sales by country → state → city
> Regional performance ranking table with drill-down capability

### 3. 📈 Sales Trends
> Line chart — monthly revenue with trend line
> Bar chart — quarterly comparison across years
> YoY growth % sparklines per category

### 4. 🗂️ Category & Product Analysis
> Treemap of revenue by category and sub-category
> Top 10 products bar chart
> Category profit margin comparison

### 5. 🏭 Manufacturer Performance
> Manufacturer revenue ranking
> Market share donut chart
> Units sold vs revenue scatter plot per manufacturer

---

## 🖼️ Screenshots

> 📁 Screenshots are available in the [`/screenshots`](./screenshots) folder of this repository.

| Page | Preview |
|---|---|
| Executive Summary | `screenshots/executive_summary.png` |
| Geographic Map | `screenshots/geographic_analysis.png` |
| Sales Trends | `screenshots/sales_trends.png` |
| Category Analysis | `screenshots/category_analysis.png` |
| Manufacturer View | `screenshots/manufacturer_performance.png` |

---

## ⚙️ Tech Stack

<div align="center">

| Tool | Purpose |
|---|---|
| ![Power BI](https://img.shields.io/badge/-Power%20BI-F2C811?logo=powerbi&logoColor=black) | Dashboard creation & visualization |
| ![DAX](https://img.shields.io/badge/-DAX-0078D4?logo=microsoft&logoColor=white) | Custom KPI calculations & time intelligence |
| ![Power Query](https://img.shields.io/badge/-Power%20Query-217346?logo=microsoft&logoColor=white) | Data transformation & ETL |
| ![Star Schema](https://img.shields.io/badge/-Star%20Schema-6C3483?logo=databricks&logoColor=white) | Relational data modeling |
| ![Excel](https://img.shields.io/badge/-Excel-217346?logo=microsoftexcel&logoColor=white) | Source data preparation |

</div>

---

## 🚀 How to Open

### Prerequisites
- **Power BI Desktop** (free) — [Download here](https://powerbi.microsoft.com/en-us/desktop/)

### Steps

```bash
# 1. Clone this repository
git clone https://github.com/rahulkhawashi/Sales-Analysis-Dashboard-power-Bi.git

# 2. Navigate to the folder
cd Sales-Analysis-Dashboard-power-Bi
```

3. Open **`sale_analysis.pbix`** in Power BI Desktop
4. If prompted for data source credentials, update the path to your local data file
5. Click **Refresh** to load latest data
6. Explore all dashboard pages using the navigation tabs at the bottom

> 💡 **Tip:** Use `Ctrl + Shift + F` in Power BI Desktop to enter full-screen presentation mode — great for demos!

---

## 📁 Project Structure

```
Sales-Analysis-Dashboard-power-Bi/
│
├── 📊 sale_analysis.pbix        ← Main Power BI report file
│                                   (Data model + All visuals + DAX)
│
├── 📁 screenshots/              ← Dashboard page previews
│   ├── executive_summary.png
│   ├── geographic_analysis.png
│   ├── sales_trends.png
│   ├── category_analysis.png
│   └── manufacturer_performance.png
│
└── 📄 README.md                 ← You are here!
```

---

## 🔮 Future Enhancements

- [ ] 🌐 **Publish to Power BI Service** — Share live dashboard via web link
- [ ] 🔄 **Scheduled Data Refresh** — Auto-refresh from connected data source
- [ ] 📱 **Mobile Layout** — Optimized view for Power BI mobile app
- [ ] 🤖 **AI Visuals** — Add Q&A visual and Key Influencers analysis
- [ ] 🔗 **SQL Server Integration** — Connect directly to a live database
- [ ] 📧 **Automated Reports** — Email PDF snapshots to stakeholders weekly
- [ ] 🎯 **Forecasting** — Power BI built-in analytics for sales prediction

---

## 👨‍💻 Author

<div align="center">

**Rahul Khawashi**

[![GitHub](https://img.shields.io/badge/GitHub-rahulkhawashi-181717?style=for-the-badge&logo=github)](https://github.com/rahulkhawashi)

*Built with 📊 Power BI · DAX · Star Schema*

</div>

---

<div align="center">

⭐ **If this dashboard helped you or inspired your own project, please star the repo!** ⭐

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,8,30&height=100&section=footer" width="100%"/>

</div>
