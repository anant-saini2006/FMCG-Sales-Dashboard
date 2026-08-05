<!-- PROJECT BANNER -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a1a2e,100:0f3460&height=120&text=🏪%20FMCG%20Sales%20Dashboard&fontSize=32&fontColor=e0e0e0&fontAlignY=50" width="100%" />
</div>

<div align="center">

<!-- BADGES -->
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Data_Analysis-FMCG-FF6F00?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

**Excel-based interactive dashboard for FMCG sales analysis and growth strategy — category performance, regional trends, and dynamic reporting with pivot tables and slicers.**

[Dashboard Preview](#-dashboard) · [Key Findings](#-key-insights) · [Business Recommendations](#-business-recommendations)

</div>

---

## 📋 Table of Contents

- [Business Problem](#-business-problem)
- [Objectives](#-objectives)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [KPIs Tracked](#-kpis-tracked)
- [Dashboard](#-dashboard)
- [Key Insights](#-key-insights)
- [Business Recommendations](#-business-recommendations)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Future Improvements](#-future-improvements)
- [License](#-license)
- [Contact](#-contact)

---

## 🎯 Business Problem

FMCG companies operate on **thin margins** where small differences in category-level performance compound into significant revenue impact. Without a unified analytical view, brand managers make **inventory allocation, pricing, and marketing decisions** without understanding:

- Which categories are growing vs. declining?
- Which regions outperform or underperform benchmarks?
- How do seasonal patterns affect different product lines?
- Where should the company focus its growth investments?

This dashboard provides **a single-pane-of-glass view** of FMCG sales metrics for strategic decision-making using Microsoft Excel — the most accessible BI tool in the enterprise.

---

## 🎯 Objectives

- ✅ Build an interactive Excel dashboard with pivot tables and slicers
- ✅ Analyze category-level sales performance and contribution margins
- ✅ Identify regional and seasonal patterns in FMCG sales
- ✅ Calculate growth rates and trend indicators
- ✅ Deliver a board-ready presentation with actionable recommendations

---

## 📊 Dataset

| Property | Detail |
|----------|--------|
| **Source** | FMCG Sales Dataset |
| **Records** | *Update with your actual record count* |
| **Features** | *Update with your actual column count* |
| **Scope** | Multi-category, multi-region |

<details>
<summary>📌 Key Columns (click to expand)</summary>

| Column | Type | Description |
|--------|------|-------------|
| `Product_Category` | String | FMCG product category |
| `Region` | String | Sales region |
| `Sales_Amount` | Float | Revenue from transactions |
| `Units_Sold` | Integer | Quantity sold |
| `Date` | Date | Transaction date |
| `Profit` | Float | Profit amount |

*Update columns to match your actual dataset.*

</details>

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Analysis** | Microsoft Excel | Data analysis and dashboard |
| **Features Used** | Pivot Tables | Dynamic data summarization |
| | Pivot Charts | Interactive visualizations |
| | Slicers | User-friendly filtering |
| | Conditional Formatting | Visual data highlighting |
| | XLOOKUP / INDEX-MATCH | Advanced data retrieval |
| | Named Ranges | Clean formula references |
| **Version Control** | Git, GitHub | Source control |

### Why Excel?

Excel remains the **most widely used analytics tool in the corporate world**. Demonstrating advanced Excel skills (pivot tables, DAX-like formulas, interactive dashboards) is directly relevant for Data Analyst roles at consulting firms (Deloitte, EY, KPMG, Accenture) and financial institutions (JP Morgan, Goldman Sachs) where Excel proficiency is a **must-have**.

---

## 📏 KPIs Tracked

| KPI | Description |
|-----|-------------|
| **Total Revenue** | Aggregate sales across all categories |
| **Total Units Sold** | Volume metric across products |
| **Revenue Growth Rate** | Period-over-period revenue change |
| **Category Contribution %** | Each category's share of total revenue |
| **Regional Performance** | Sales breakdown by geography |
| **Top Products** | Highest revenue-generating SKUs |
| **Seasonal Index** | Monthly/quarterly demand patterns |

---

## 📊 Dashboard

> **📸 Add your Excel dashboard screenshots here.**
>
> **How to capture:**
> 1. Open the `.xlsx` file in Excel
> 2. Navigate to the Dashboard sheet
> 3. Take a full-screen screenshot (Win+Shift+S / Cmd+Shift+4)
> 4. Crop to show only the dashboard area
> 5. Save to `docs/images/` folder
> 6. Uncomment the image tags below

<!-- UNCOMMENT AFTER ADDING SCREENSHOTS:

<div align="center">
  <img src="docs/images/fmcg-dashboard-main.png" alt="FMCG Dashboard" width="85%" />
  <br/>
  <em>Main Dashboard — Category Performance, Revenue Trends, and Regional Distribution</em>
</div>

<br/>

<div align="center">
  <img src="docs/images/fmcg-pivot-analysis.png" alt="Pivot Table Analysis" width="85%" />
  <br/>
  <em>Pivot Analysis — Dynamic Category and Region Drill-Down</em>
</div>

-->

**📸 Screenshots coming soon** — Open the Excel file to explore the interactive dashboard with slicers and pivot charts.

---

## 💡 Key Insights

### 1. Category Concentration
The top 3 FMCG categories drive the majority of total revenue, but the fastest-growing categories are in the mid-tier — suggesting investment opportunities in emerging segments.

### 2. Regional Disparities
Significant performance variations exist across regions. The highest-performing region outpaces the lowest by a substantial margin, indicating untapped potential.

### 3. Seasonal Demand Patterns
Sales show clear seasonality with peak demand in specific quarters, enabling better inventory planning and promotional timing.

### 4. Growth vs. Profitability Tradeoff
Some high-growth categories show declining margins, suggesting that pricing strategies need adjustment to maintain profitability alongside volume growth.

> **Note:** Replace these with specific numbers from your actual analysis.

---

## 📋 Business Recommendations

| # | Recommendation | Expected Impact | Priority |
|---|---------------|----------------|----------|
| 1 | **Invest in high-growth mid-tier categories** | Diversified revenue base | 🔴 High |
| 2 | **Optimize pricing in margin-declining categories** | Improved profitability | 🔴 High |
| 3 | **Align inventory with seasonal patterns** | Reduced stockouts and overstock | 🟡 Medium |
| 4 | **Investigate underperforming regions** — root cause analysis | Targeted improvement | 🟡 Medium |
| 5 | **Implement monthly performance reporting** | Continuous monitoring | 🟢 Low |

---

## 📁 Project Structure

```
FMCG-Sales-Dashboard/
│
├── 📂 data/
│   └── fmcg_sales_data.xlsx           # Raw FMCG sales dataset
├── 📂 docs/
│   └── images/                        # Dashboard screenshots
├── FMCG_Sales_Dashboard.xlsx          # Interactive Excel dashboard
├── LICENSE                            # MIT License
└── README.md                          # This file
```

> **Note:** Move all files from the nested `FMCG-Sales-Dashboard/` subfolder to the repository root.

---

## 🚀 Getting Started

### Prerequisites

- Microsoft Excel 2016+ (or Microsoft 365)

### Usage

```bash
# 1. Clone the repository
git clone https://github.com/anant-saini2006/FMCG-Sales-Dashboard.git
cd FMCG-Sales-Dashboard

# 2. Open the Excel dashboard
# Double-click FMCG_Sales_Dashboard.xlsx

# 3. Enable macros (if prompted)
# Click "Enable Content" when the security bar appears

# 4. Interact with the dashboard
# Use slicers to filter by category, region, and time period
# Pivot tables auto-update based on slicer selections
```

---

## 🔮 Future Improvements

- [ ] Migrate to Power BI for richer interactivity
- [ ] Add forecasting using Excel's FORECAST function
- [ ] Implement VBA macros for automated data refresh
- [ ] Create supplier performance tracking sheet
- [ ] Add market share comparison against competitors
- [ ] Build a companion Python analysis notebook

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 📬 Contact

**Anant Saini** — Data Analyst · Final-Year B.Tech IT

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR-LINKEDIN)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:duanantsaini2006@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-000?style=flat-square&logo=vercel&logoColor=white)](https://YOUR-PORTFOLIO-URL)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/anant-saini2006)

---

<div align="center">

⭐ If you found this project useful, please consider giving it a star!

</div>
