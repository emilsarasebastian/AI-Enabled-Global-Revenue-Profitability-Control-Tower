# AI Enabled Global Revenue and Profitability Control Tower

An interactive Tableau-based Business Intelligence project designed to analyze global sales performance, monitor profitability, evaluate regional and product performance, and support business decision-making through interactive dashboards.

---

## 📊 Dashboard Preview

The following images provide a visual preview of the Tableau dashboards developed for this project. Click any image to view it in full size.

### 1. Global Sales Overview

[![Global Sales Overview](Images/Global_Sales_Overview.png)](Images/Global_Sales_Overview.png)

### 2. Geographical Sales Analysis

[![Geographical Sales Map](Images/Geographical_Sales_Map.png)](Images/Geographical_Sales_Map.png)

### 3. Sales Performance by Region

[![Sales by Region](Images/Sales_by_Region.png)](Images/Sales_by_Region.png)

### 4. Profitability by Region

[![Profit by Region](Images/Profit_by_Region.png)](Images/Profit_by_Region.png)

---

## 📌 Project Overview

The Global Revenue and Profitability Control Tower is an interactive data visualization project developed using Tableau.

The project transforms sales transaction data into meaningful business insights through KPI monitoring, geographical analysis, product performance analysis, regional comparisons, and discount What-If analysis.

It helps users understand business performance, identify profitability patterns, and explore the impact of discount adjustments on profit.

## 🎯 Project Objectives

- Analyze overall sales and profit performance.
- Monitor important financial and business KPIs.
- Compare sales and profitability across regions.
- Evaluate product category performance.
- Analyze customer segment performance.
- Understand monthly sales trends.
- Explore the impact of discount adjustments on profitability.
- Support data-driven business decisions.

## ⭐ Key Features

- Interactive Global Sales and Profitability Dashboard.
- KPI monitoring for sales, profit, profit margin, and average order value.
- Regional sales and profit comparisons.
- Geographical sales visualization.
- Product category performance analysis.
- Customer segment analysis.
- Monthly sales trend analysis.
- Interactive Region, Year, and Product Category filters.
- Dashboard filter and highlight actions.
- Discount What-If parameter analysis.

## 📈 Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Sales | $699,643 |
| Total Profit | $134,980 |
| Profit Margin | 19.29% |
| Average Order Value | $1,399.29 |

## 📊 Worksheets Developed

1. Sales by Region
2. Profit by Region
3. KPI - Total Sales
4. KPI - Total Profit
5. KPI - Profit Margin
6. KPI - Average Order Value
7. Monthly Sales Trend
8. Sales by Product Category
9. Sales by Customer Segment
10. Profit by Product Category
11. Geographical Sales Map
12. Discount What-If Analysis

## 🔍 Business Analysis Focus

The project focuses on the following business intelligence areas:

- **Sales Analysis:** Understanding revenue trends and overall sales performance.
- **Profitability Analysis:** Monitoring profit and profit margins.
- **Regional Performance:** Comparing business performance across geographical regions.
- **Product Performance:** Identifying product categories contributing to sales and profit.
- **Margin Analysis:** Evaluating profitability relative to revenue.
- **Discount Impact:** Exploring how discount adjustments may affect profit.
- **Revenue Leakage:** Supporting the identification of potential revenue and margin improvement areas.
- **Market Comparison:** Comparing performance across regions and customer segments.

## 🛠️ Tools and Technologies

- Tableau Desktop
- Microsoft Excel
- CSV Dataset
- Git
- GitHub

## 📂 Dataset Information

The project uses a synthetic global sales dataset containing 500 transaction records.

**Dataset details:**

- Records: 500
- Time period: 2022–2025
- Currency: USD
- Data type: Synthetic sales transaction data

### Dataset Columns

| Column | Description |
|---|---|
| Order_ID | Unique transaction identifier |
| Order_Date | Date of the transaction |
| Region | Geographical sales region |
| Country | Country of the transaction |
| Product_Category | Product category |
| Product_Name | Product name |
| Sales | Revenue generated |
| Profit | Profit earned |
| Quantity | Units sold |
| Discount | Discount applied |
| Customer_Segment | Customer classification |

## 🎛️ Interactive Dashboard Features

### Filters

- Region
- Year
- Product Category

### Dashboard Actions

- Interactive filtering across charts.
- Highlighting related data points.
- Dynamic comparison of business performance.

### Discount What-If Analysis

A parameter named **Discount Adjustment** allows users to explore different discount scenarios.

The analysis uses the following calculated field:

`SUM([Profit]) - ([Discount Adjustment] * SUM([Sales]))`

This provides a simplified scenario estimate of how an additional discount adjustment could affect current profit.

## 📁 Project Structure

```text
AI-Enabled Global Revenue & Profitability Control Tower/
│
├── Data/
│   └── Global_Sales_Performance_Dataset.csv
│
├── Documentation/
│   ├── Data-Dictionary.md
│   └── Project-Overview.md
│
├── Images/
│   ├── Global_Sales_Overview.png
│   ├── Geographical_Sales_Map.png
│   ├── Sales_by_Region.png
│   └── Profit_by_Region.png
│
├── Tableau Workbook/
│   ├── AI-Enabled Global Revenue & Profitability Control Tower.twb
│   └── AI-Enabled Global Revenue & Profitability Control Tower.twbx
│
├── .gitattributes
├── .gitignore
└── README.md
```

## 📚 Project Documentation

- [Project Overview](Documentation/Project-Overview.md)
- [Data Dictionary](Documentation/Data-Dictionary.md)

## 📂 Tableau Workbook

The Tableau Workbook folder contains:

- **TWB:** Tableau workbook file.
- **TWBX:** Packaged Tableau workbook file.

## 💡 Learning Outcomes

Through this project, I developed practical experience in:

- Data visualization and business intelligence.
- Creating interactive Tableau dashboards.
- Designing and monitoring financial KPIs.
- Performing sales and profitability analysis.
- Building calculated fields and parameters.
- Creating dashboard filters and interactive actions.
- Developing business insights from structured datasets.
- Managing project files using Git and GitHub.

## 👩‍💻 Author

**Emil Sara Sebastian**
# AI Enabled Global Revenue and Profitability Control Tower

An interactive Tableau-based Business Intelligence project designed to analyze global sales performance, monitor profitability, evaluate regional and product performance, and support business decision-making through interactive dashboards.

---

## 📊 Dashboard Preview

The following images provide a visual preview of the Tableau dashboards developed for this project. Click any image to view it in full size.

### 1. Global Sales Overview

[![Global Sales Overview](Images/Global_Sales_Overview.png)](Images/Global_Sales_Overview.png)

### 2. Geographical Sales Analysis

[![Geographical Sales Map](Images/Geographical_Sales_Map.png)](Images/Geographical_Sales_Map.png)

### 3. Sales Performance by Region

[![Sales by Region](Images/Sales_by_Region.png)](Images/Sales_by_Region.png)

### 4. Profitability by Region

[![Profit by Region](Images/Profit_by_Region.png)](Images/Profit_by_Region.png)

---

## 📌 Project Overview

The Global Revenue and Profitability Control Tower is an interactive data visualization project developed using Tableau.

The project transforms sales transaction data into meaningful business insights through KPI monitoring, geographical analysis, product performance analysis, regional comparisons, and discount What-If analysis.

It helps users understand business performance, identify profitability patterns, and explore the impact of discount adjustments on profit.

## 🎯 Project Objectives

- Analyze overall sales and profit performance.
- Monitor important financial and business KPIs.
- Compare sales and profitability across regions.
- Evaluate product category performance.
- Analyze customer segment performance.
- Understand monthly sales trends.
- Explore the impact of discount adjustments on profitability.
- Support data-driven business decisions.

## ⭐ Key Features

- Interactive Global Sales and Profitability Dashboard.
- KPI monitoring for sales, profit, profit margin, and average order value.
- Regional sales and profit comparisons.
- Geographical sales visualization.
- Product category performance analysis.
- Customer segment analysis.
- Monthly sales trend analysis.
- Interactive Region, Year, and Product Category filters.
- Dashboard filter and highlight actions.
- Discount What-If parameter analysis.

## 📈 Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Sales | $699,643 |
| Total Profit | $134,980 |
| Profit Margin | 19.29% |
| Average Order Value | $1,399.29 |

## 📊 Worksheets Developed

1. Sales by Region
2. Profit by Region
3. KPI - Total Sales
4. KPI - Total Profit
5. KPI - Profit Margin
6. KPI - Average Order Value
7. Monthly Sales Trend
8. Sales by Product Category
9. Sales by Customer Segment
10. Profit by Product Category
11. Geographical Sales Map
12. Discount What-If Analysis

## 🔍 Business Analysis Focus

The project focuses on the following business intelligence areas:

- **Sales Analysis:** Understanding revenue trends and overall sales performance.
- **Profitability Analysis:** Monitoring profit and profit margins.
- **Regional Performance:** Comparing business performance across geographical regions.
- **Product Performance:** Identifying product categories contributing to sales and profit.
- **Margin Analysis:** Evaluating profitability relative to revenue.
- **Discount Impact:** Exploring how discount adjustments may affect profit.
- **Revenue Leakage:** Supporting the identification of potential revenue and margin improvement areas.
- **Market Comparison:** Comparing performance across regions and customer segments.

## 🛠️ Tools and Technologies

- Tableau Desktop
- Microsoft Excel
- CSV Dataset
- Git
- GitHub

## 📂 Dataset Information

The project uses a synthetic global sales dataset containing 500 transaction records.

**Dataset details:**

- Records: 500
- Time period: 2022–2025
- Currency: USD
- Data type: Synthetic sales transaction data

### Dataset Columns

| Column | Description |
|---|---|
| Order_ID | Unique transaction identifier |
| Order_Date | Date of the transaction |
| Region | Geographical sales region |
| Country | Country of the transaction |
| Product_Category | Product category |
| Product_Name | Product name |
| Sales | Revenue generated |
| Profit | Profit earned |
| Quantity | Units sold |
| Discount | Discount applied |
| Customer_Segment | Customer classification |

## 🎛️ Interactive Dashboard Features

### Filters

- Region
- Year
- Product Category

### Dashboard Actions

- Interactive filtering across charts.
- Highlighting related data points.
- Dynamic comparison of business performance.

### Discount What-If Analysis

A parameter named **Discount Adjustment** allows users to explore different discount scenarios.

The analysis uses the following calculated field:

`SUM([Profit]) - ([Discount Adjustment] * SUM([Sales]))`

This provides a simplified scenario estimate of how an additional discount adjustment could affect current profit.

## 📁 Project Structure

```text
AI-Enabled Global Revenue & Profitability Control Tower/
│
├── Data/
│   └── Global_Sales_Performance_Dataset.csv
│
├── Documentation/
│   ├── Data-Dictionary.md
│   └── Project-Overview.md
│
├── Images/
│   ├── Global_Sales_Overview.png
│   ├── Geographical_Sales_Map.png
│   ├── Sales_by_Region.png
│   └── Profit_by_Region.png
│
├── Tableau Workbook/
│   ├── AI-Enabled Global Revenue & Profitability Control Tower.twb
│   └── AI-Enabled Global Revenue & Profitability Control Tower.twbx
│
├── .gitattributes
├── .gitignore
└── README.md
```

## 📚 Project Documentation

- [Project Overview](Documentation/Project-Overview.md)
- [Data Dictionary](Documentation/Data-Dictionary.md)

## 📂 Tableau Workbook

The Tableau Workbook folder contains:

- **TWB:** Tableau workbook file.
- **TWBX:** Packaged Tableau workbook file.

## 💡 Learning Outcomes

Through this project, I developed practical experience in:

- Data visualization and business intelligence.
- Creating interactive Tableau dashboards.
- Designing and monitoring financial KPIs.
- Performing sales and profitability analysis.
- Building calculated fields and parameters.
- Creating dashboard filters and interactive actions.
- Developing business insights from structured datasets.
- Managing project files using Git and GitHub.

## 👩‍💻 Author

**Emil Sara Sebastian**

B.Com Final Year Student

Interested in Finance, Accounting, Business Intelligence, and Data Analytics.

---

⭐ If you find this project interesting, feel free to explore the repository and its Tableau workbook.

Interested in Finance, Accounting, Business Intelligence, and Data Analytics.

---

⭐ If you find this project interesting, feel free to explore the repository and its Tableau workbook.