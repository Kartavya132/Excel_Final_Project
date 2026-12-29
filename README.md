<div align="center">

<img src="assets/banner.svg" alt="Customer Sales Dashboard animated banner" width="100%">

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Final_Project-38bdf8?style=for-the-badge)

[Overview](#-overview) • [Insights](#-key-insights) • [Features](#-excel-features) • [How to use](#-how-to-use)

</div>

---

## 🚀 Overview

An Excel project that turns **250 sales transactions** (April 2024 to April 2025) from **50 customers** and **10 products** into an interactive dashboard.

<img src="assets/kpis.svg" alt="Revenue 229,192; 250 transactions; 753 units; average sale 916.77" width="100%">

## 🗂️ Workbook Structure

| Sheet | What it does |
|---|---|
| 📊 **Dashboard** | Headline figures, charts, region slicer and date timeline |
| 🎯 **Scenario Summary** | Compares revenue scenarios for May to August |
| 🧾 **Main data** | Transaction records, calculated columns and analysis |

```mermaid
flowchart LR
    A[🧾 Raw transactions] --> B[🧮 Calculated columns]
    B --> C[🔄 PivotTables]
    C --> D[📊 Dashboard]
    B --> E[📈 Regression]
    B --> F[🎯 Scenarios]
```

## 💡 Key Insights

<img src="assets/region.svg" alt="Revenue by region: East leads with 59,288" width="100%">

<img src="assets/category.svg" alt="Revenue by category: Electronics leads with 171,756" width="100%">

- 💻 **Electronics** brings in about **75%** of revenue.
- 🌍 **East** is the top region, while **South** is the lowest.
- 🏆 **Laptop** is the top product by revenue (67,499), just ahead of Smartphone (67,199).
- 📚 **Bookshelf** is the most frequently purchased product (35 transactions).
- 👑 **Mark Carter** is the top customer by revenue (15,660).
- 💳 **Credit Card** earns the most revenue, but **Cash** is used most often.
- ⭐ **70** sales are flagged as high-value.

## ✨ Excel Features

| Feature | Use in this project |
|---|---|
| `DATEDIF` + `TODAY` | Customer age in months |
| `IF` + `FILTER` + `AVERAGE` | High-value sale flag |
| `INDEX` + `MATCH` + `MODE` | Most purchased product and most frequent customer |
| `SLOPE` + `INTERCEPT` | Predict sale amount from quantity |
| Scenario Manager | May to August what-if analysis |
| Slicer + Timeline | Filter by region and date |

<details>
<summary><b>📈 Click to see the regression model</b></summary>

<br>

**Total Amount ≈ 353.79 × Quantity − 148.85**

For a quantity of 4, the predicted sale is about **1,266**. This is a simple one-variable estimate, so treat it as a rough guide.

</details>

## 🛠️ How to Use

1. Download `Final_Project.xlsx`.
2. Open it in **Microsoft Excel 365** and enable editing.
3. Go to the **Dashboard** sheet.
4. Pick a region or date range to filter the view.

## 👨‍💻 Author

**Kartavya Patel**

<div align="center">

⭐ **If you like this project, give it a star!** ⭐

</div>
