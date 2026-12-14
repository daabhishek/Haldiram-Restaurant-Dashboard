<div align="center">

<img src="Haldiram_Logo.svg" alt="Haldiram Logo" width="140"/>

# 🍽️ Haldiram Restaurant Sales Report 2026

### Interactive Sales Analytics Dashboard built with Excel, Power Query & Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-FF6F00?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

[📄 View Dashboard PDF](dashboard/Haldiram_Restaurant_Sales_Dashboard_2026.pdf) •
[📊 Download Power BI File](dashboard/Haldiram_Restaurant_Sales_Dashboard_2026.pbix) •
[🗂️ Cleaned Dataset](data/Haldiram_Restaurant_Sales_Data_2026_Cleaned.xlsx) •
[📁 Raw Dataset](data/Haldiram_Restaurant_Sales_Data_2026_RAW_Data.xlsx)

</div>

---

## 🖼️ Dashboard Preview

<p align="center">
  <img src="screenshots/HR_dashboard_01.jpg" alt="Haldiram Dashboard Main View" width="95%"/>
</p>

---

## 📌 Project Overview

This project turns raw restaurant sales data into an **interactive, decision-ready dashboard** for Haldiram Restaurant. The data was cleaned and prepared with **Excel and Power Query**, modeled in **Power BI**, and presented through a visual report covering revenue, order volume, top-selling items, ordering channels and menu categories.

The goal is simple: help management see **what sells, when it sells, and where the revenue comes from**, so they can make faster, data-driven decisions.

---

## 🎯 Business Objectives

- 📈 Track **total revenue, orders and average order value**
- 🥇 Identify **top-performing menu items**
- 📅 Understand **monthly revenue and order-volume trends**
- 🛵 Compare **sales performance by ordering channel**
- 🍛 Analyze **revenue by menu category**
- ✅ Monitor **order fulfillment performance**
- 💡 Support decisions on **pricing, inventory and promotions**

---

## 🛠️ Tools & Technologies

| Tool | Used For |
|------|----------|
| **Microsoft Excel** | Raw data, initial exploration, data checks |
| **Power Query** | Data cleaning and transformation |
| **Power BI Desktop** | Data modeling, visuals, slicers, dashboard design |
| **DAX** | Calculated measures and KPIs |
| **Git & GitHub** | Version control and project publishing |

---

## 🔄 Project Workflow

```
Raw Data (Excel) → Power Query Cleaning → Cleaned Data → Data Modeling → DAX Measures → Dashboard → Insights
```

1. **Data Collection:** restaurant sales data stored in Excel (`RAW_Data.xlsx`)
2. **Data Cleaning:** removed duplicates, handled null values, fixed data types and standardized columns in Power Query, producing `Cleaned.xlsx`
3. **Data Modeling:** created clean tables and relationships (including a date table)
4. **DAX Measures:** built KPIs such as total revenue, total orders, average order value and fulfillment rate
5. **Visualization:** designed an interactive report with slicers and cross-filtering
6. **Insight Generation:** summarized findings into business recommendations

---

## 🗂️ Dataset

| File | Description |
|------|-------------|
| [`RAW_Data.xlsx`](data/Haldiram_Restaurant_Sales_Data_2026_RAW_Data.xlsx) | Original, uncleaned restaurant sales data |
| [`Cleaned.xlsx`](data/Haldiram_Restaurant_Sales_Data_2026_Cleaned.xlsx) | Cleaned dataset used to build the dashboard |

- **Records:** ~30.7K orders
- **Key columns:** Order ID, Date, Item Name, Category, Ordering Channel, Quantity, Price, Revenue, Order Status

> ✏️ Edit the key columns above to match your actual column names.

---

## 📊 Key KPIs

> ✏️ Verify these against your dashboard before publishing.

| 💰 Total Revenue | 🧾 Total Orders | 🛒 Avg. Order Value | ✅ Fulfillment Rate |
|:---:|:---:|:---:|:---:|
| **6.93M** | **30.7K** | **247.28** | **93.97%** |

---

## 📈 Dashboard Visuals

The report includes:

- **Monthly Revenue & Order Volume:** column and line combination showing the monthly trend
- **Top Items by Sales Revenue:** ranked bar chart of best-selling menu items
- **Sales Performance by Ordering Channel:** revenue split by channel
- **Revenue by Menu Category:** which categories drive the most income
- **Order Fulfillment Breakdown:** donut chart of order outcomes
- **Interactive slicers:** filter the whole report and see the KPIs update instantly

---

## 🖼️ Screenshots

### 🏠 Main Dashboard
<p align="center">
  <img src="screenshots/HR_dashboard_01.jpg" alt="Main Dashboard" width="95%"/>
</p>

### 🥇 Top States by Sales Revenue
<p align="center">
  <img src="screenshots/HR_dashboard_02.jpg" alt="Top Items by Sales Revenue" width="95%"/>
</p>

### 📅 Monthly Revenue & Order Volume
<p align="center">
  <img src="screenshots/HR_dashboard_03.jpg" alt="Monthly Revenue and Order Volume" width="95%"/>
</p>

### 🎛️ Interactive Filtering in Action
The dashboard responds to slicers and cross-filters. Every KPI and chart updates together.

| View 1 | View 2 |
|:---:|:---:|
| <img src="screenshots/HR_dashboard_04.png" width="100%"/> | <img src="screenshots/HR_dashboard_05.png" width="100%"/> |

| View 3 | View 4 |
|:---:|:---:|
| <img src="screenshots/HR_dashboard_06.png" width="100%"/> | <img src="screenshots/HR_dashboard_07.png" width="100%"/> |

---

## 🧹 Data Preparation

### Power Query: Data Cleaning & Transformation
<p align="center">
  <img src="screenshots/HR_powerquery_01.png" alt="Power Query Cleaning Steps" width="95%"/>
</p>

### Excel: Source Data
<p align="center">
  <img src="screenshots/HR_sheet_01.png" alt="Excel Source Data" width="95%"/>
</p>

---

## 💡 Key Insights

> ✏️ Replace these with your real findings from the dashboard.

- 🥇 **[Item name]** is the top revenue-generating item, contributing **[X%]** of total sales
- 📅 Revenue peaks in **[month]** and dips in **[month]**
- 🛵 **[Channel name]** is the strongest ordering channel with **[X%]** of revenue
- 🍛 **[Category name]** is the highest-earning menu category
- ✅ Order fulfillment stands at about **94%**, leaving room to reduce cancelled or failed orders

---

## ✅ Recommendations

- 🎯 Promote top-selling items through combo offers and featured menu placement
- 📦 Plan inventory and staffing around peak months
- 🛵 Invest more in the best-performing ordering channel and review weaker ones
- 🔍 Investigate the reasons behind unfulfilled orders to improve the fulfillment rate
- 💸 Review low-performing items for repricing, bundling or removal

---

## 📁 Repository Structure

```
Haldiram-Restaurant-Dashboard/
│
├── 📂 dashboard/
│   ├── Haldiram_Restaurant_Sales_Dashboard_2026.pbix   → Power BI report
│   └── Haldiram_Restaurant_Sales_Dashboard_2026.pdf    → PDF export of the dashboard
│
├── 📂 data/
│   ├── Haldiram_Restaurant_Sales_Data_2026_RAW_Data.xlsx   → Original data
│   └── Haldiram_Restaurant_Sales_Data_2026_Cleaned.xlsx    → Cleaned data
│
├── 📂 screenshots/      → Dashboard, Power Query and data screenshots
├── 🖼️ Haldiram_Logo.svg → Project logo
├── ⚙️ .gitattributes    → Git configuration
└── 📄 README.md         → Project documentation
```

---

## ▶️ How to Explore This Project

1. **Quick look:** open the [Dashboard PDF](dashboard/Haldiram_Restaurant_Sales_Dashboard_2026.pdf) or scroll through the screenshots above
2. **Full interactive experience:**
   - Clone or download this repository
     ```bash
     git clone https://github.com/YOUR-USERNAME/Haldiram-Restaurant-Dashboard.git
     ```
   - Open the `.pbix` file in **Power BI Desktop** (free from Microsoft)
   - Use the slicers and click on charts to explore the data
3. **See the data:** compare the raw and cleaned Excel files in the `data/` folder to understand the cleaning steps

---

## 🚀 Skills Demonstrated

`Data Cleaning` • `Power Query` • `Data Modeling` • `DAX` • `Dashboard Design` • `Data Visualization` • `Excel` • `Business Analysis` • `Data Storytelling`

---

## 👤 Author

**Abhishek Dwivedi**
Aspiring Data Analyst

📧 [abhidwwork@gmail.com](mailto:abhidwwork@gmail.com)
💼 [LinkedIn](https://www.linkedin.com/in/daabhishek/)
🐙 [GitHub](https://github.com/daabhishek)
---

<div align="center">

⭐ **If you liked this project, please give it a star!** ⭐

*Built with 💛 using Excel & Power BI*

</div>