<div align="center">

# 📊 Sales Performance Analyzer
### *Excel-Powered Business Intelligence Dashboard*

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Data_Analysis-0078D4?style=for-the-badge&logo=databricks&logoColor=white)
![Statistics](https://img.shields.io/badge/Statistics-FF6B35?style=for-the-badge&logo=chartdotjs&logoColor=white)
![Dashboard](https://img.shields.io/badge/Dashboard-764ABC?style=for-the-badge&logo=grafana&logoColor=white)

> 🚀 **A comprehensive Excel-based Sales Analytics solution** featuring interactive dashboards, regression modeling, customer segmentation, and real-time monthly growth tracking — built entirely in Microsoft Excel with zero external tools.

</div>

---

## 🌟 Why This Project Stands Out

| 💡 Feature | 📌 Description |
|---|---|
| 📈 **Interactive Dashboard** | Multi-chart visual overview of FY 2024-25 sales data |
| 🔬 **Regression Analysis** | Predictive modeling with R² = 0.598 (59.8% variance explained) |
| 👥 **Customer Intelligence** | Top 10 customers ranked by revenue contribution |
| 📅 **Monthly Growth Tracker** | MoM delta with visual ▲▼ indicators |
| 📐 **Descriptive Statistics** | Full statistical summary (mean, SD, skewness, kurtosis) |
| 🗺️ **Regional Breakdown** | 5-region × 5-category sales cross-analysis |

---

## 🗂️ Project Structure

```
📦 Excel_Analyzer/
├── 📊 Sales_Performance_Analyzer.xlsx  ← Main Excel Workbook
├── 🖼️ screenshots/
│   ├── dashboard_overview.png       ← Sales Performance Dashboard
│   ├── top_10_customers.png         ← Customer Revenue Ranking
│   ├── regression_analysis.png      ← Statistical Regression Output
│   ├── descriptive_statistics.png   ← Summary Statistics Table
│   └── monthly_sales_growth.png     ← MoM Growth Tracker
└── 📄 README.md
```

---

## 🔄 Analysis Workflow

```mermaid
flowchart TD
    A([📥 Raw Sales Data\nInput]) --> B[🧹 Data Cleaning\n& Structuring]
    B --> C{Analysis Type}

    C --> D[📊 Pivot Tables\nAggregation]
    C --> E[🔬 Regression\nModeling]
    C --> F[📐 Descriptive\nStatistics]

    D --> G[🗺️ Regional Analysis\nWest · South · North · East · Central]
    D --> H[🏷️ Category Breakdown\nOffice · Furniture · Electronics · Clothing · Books]
    D --> I[👥 Customer\nSegmentation Top 10]

    E --> J[📉 Predictive\nModel R²=0.598]
    F --> K[📋 Summary Stats\nMean · SD · Skewness]

    G --> L([🎛️ Interactive\nDashboard])
    H --> L
    I --> L
    J --> L
    K --> L

    L --> M([💡 Business\nInsights & Decisions])

    style A fill:#1e3a5f,color:#fff,stroke:#4a90d9
    style M fill:#1a5c38,color:#fff,stroke:#27ae60
    style L fill:#5c1a5c,color:#fff,stroke:#9b59b6
    style C fill:#7d3c00,color:#fff,stroke:#e67e22
```

---

## 📸 Dashboard Preview

### 🎛️ Main Sales Performance Dashboard
![Sales Performance Dashboard](screenshots/dashboard_overview.png)
> *Multi-view dashboard covering regional sales, product category distribution, and monthly trends for FY 2024-25*

---

### 👥 Top 10 Customers by Revenue
![Top 10 Customers](screenshots/top_10_customers.png)
> *Customer-level revenue ranking — Grand Total: ₹92,291.08 | Top Customer: Linda Taylor (CUST015) at ₹11,611.06*

---

### 🔬 Regression Analysis Output
![Regression Analysis](screenshots/regression_analysis.png)
> *Linear regression on sales data: Multiple R = 0.7736 · R² = 0.598 · F-statistic = 293.54 · p-value < 0.001 (highly significant)*

---

### 📐 Descriptive Statistics Summary
![Descriptive Statistics](screenshots/descriptive_statistics.png)
> *Full statistical profile: Mean ₹975.79 · Median ₹973.26 · SD ₹299.99 · Range ₹1,665.15 (n = 199)*

---

### 📅 Monthly Sales & Growth Tracker
![Monthly Sales Growth](screenshots/monthly_sales_growth.png)
> *Month-over-month delta tracking from Apr 2024 to Apr 2025 | Grand Total: ₹1,95,217.76*

---

## 📊 Key Insights at a Glance

```
📦 TOTAL SALES (FY 2024-25)      ₹1,95,217.76
──────────────────────────────────────────────
🏆 TOP REGION     →  Central      ₹12,200.26 (Books)
🏆 TOP CUSTOMER   →  Linda Taylor  ₹11,611.06
📈 BEST MONTH     →  Sep 2024      ₹20,533.50
📉 WORST MONTH    →  Apr 2025       ₹3,212.17
──────────────────────────────────────────────
🔬 MODEL FIT      →  R² = 0.598  (Moderate-Strong)
📊 SAMPLE SIZE    →  n = 199 transactions
```

---

## 🧮 Statistical Highlights

| Metric | Value | Interpretation |
|--------|-------|----------------|
| **Multiple R** | 0.7736 | Strong positive correlation |
| **R Square** | 0.5984 | ~60% variance explained |
| **F-Statistic** | 293.54 | Model is highly significant |
| **p-value** | 6.88E-41 | Extremely significant (< 0.001) |
| **Slope (β)** | 0.3510 | ₹0.35 increase per unit |
| **Mean Sales** | ₹975.79 | Per-transaction average |
| **Std Deviation** | ₹299.99 | Moderate spread |
| **Skewness** | 0.1495 | Near-normal distribution |

---

## 🛠️ Tools & Techniques Used

```
🟢 Microsoft Excel          — Core platform
📊 Pivot Tables & Charts    — Data aggregation & visualization  
📉 Excel Regression (LINEST)— Predictive modeling
🎨 Conditional Formatting   — ▲▼ growth indicators
🔢 Statistical Functions    — STDEV, KURT, SKEW, VAR
📋 Data Validation          — Clean structured inputs
🎛️ Interactive Slicers      — Dashboard filtering
```

---

## 🚀 How to Use

```bash
# Step 1 — Clone the repository
git clone https://github.com/HarshalVara86/Excel_Analyzer.git

# Step 2 — Open the workbook
# Navigate to: Sales_Performance_Analyzer.xlsx
# Open with Microsoft Excel 2016 or later

# Step 3 — Explore the sheets
# → Dashboard      : Visual overview
# → Pivot Analysis : Regional & Category breakdown
# → Regression     : Predictive model output
# → Statistics     : Descriptive summary
# → Growth Tracker : Monthly MoM analysis
```

---

## 🗺️ Sales by Region Overview

```
Region      Books        Clothing     Electronics  Furniture    Office Supplies
──────────────────────────────────────────────────────────────────────────────
Central   ₹12,200.26   ₹11,297.15    ₹6,621.24   ₹4,876.96    ₹8,472.72
South     ₹11,989.07    ₹9,588.04    ₹8,393.63   ₹7,982.73    ₹2,295.32
West      ₹11,372.44   ₹10,509.43    ₹6,691.17   ₹9,182.78    ₹6,327.76
East      ₹11,389.09    ₹2,401.45    ₹2,869.54   ₹7,592.34    ₹8,189.22
North      ₹8,037.01    ₹8,422.82    ₹8,191.71   ₹6,978.08    ₹9,345.80
```

---

## 📁 Screenshot Upload Checklist for GitHub

> ⬇️ **Create a `/screenshots` folder in your repo and upload these 5 files:**

| # | New Filename | Source Screenshot | Sheet/Tab |
|---|---|---|---|
| 1️⃣ | `dashboard_overview.png` | Screenshot_2026-04-27_161225 | Dashboard |
| 2️⃣ | `top_10_customers.png` | Screenshot_2026-04-27_161237 | Pivot - Customers |
| 3️⃣ | `regression_analysis.png` | Screenshot_2026-04-27_161252 | Regression Output |
| 4️⃣ | `descriptive_statistics.png` | Screenshot_2026-04-27_161302 | Summary Stats |
| 5️⃣ | `monthly_sales_growth.png` | Screenshot_2026-04-27_161310 | Growth Tracker |

---

## 👤 About the Author

<div align="center">

**Harshal Vara**  
📍 Data Analyst | Excel & BI Enthusiast  
🔗 [GitHub Profile](https://github.com/HarshalVara86)

---

*⭐ If you found this project useful, please consider giving it a star!*

![Visitors](https://visitor-badge.laobi.icu/badge?page_id=HarshalVara86.Excel_Analyzer)

</div>

---

<div align="center">

*Made with ❤️ and lots of ₹ signs | © 2025 Harshal Vara*

</div>
