# 📊 Superstore Sales Analysis Dashboard
### 🚀 [View Live Interactive Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNTMxYjZmY2EtZGJlYi00NDIzLWI5NGMtOGNjZmVhMGU5ZDBmIiwidCI6IjJiYjZlNWJjLWMxMDktNDdmYi05NDMzLWMxYzZmNGZhMzNmZiIsImMiOjl9)
> **Quick Share Link:** https://tinyurl.com/superstoredepi
An interactive, multi-page **Power BI** business intelligence solution designed to analyze sales performance, product profitability, shipping operations, and customer retention for the Superstore retail dataset.

> **Project Context:** Developed as part of the **Digital Egypt Pioneers Initiative (DEPI - رواد مصر الرقمية)** Data Analysis track.

---

## 📂 Repository Contents
* **Power BI Report:** [`suparstore project.pbix`](power%20bi%20project/Dashboard/suparstore%20project.pbix)
* **Project Presentation:** [PDF Version](power%20bi%20project/Presentation/Project_Presentation.pdf) | [PowerPoint Version](power%20bi%20project/Presentation/Project_Presentation.pptx)
* **Dashboard Screenshots:** Available in [`power bi project/Screenshots/`](power%20bi%20project/Screenshots)

---

## 🎯 Business Questions Answered
This report provides stakeholders with clear answers to four core operational questions:
1. **Sales & Geographic Trends:** How do sales fluctuate throughout the year, and which cities, states, and customer segments drive the highest revenue?
2. **Product Performance:** Which categories, sub-categories, and individual SKUs generate the most sales?
3. **Shipping & Logistics:** How long does order fulfillment take on average, and which shipping modes are utilized most frequently?
4. **Customer Retention & Growth:** What is the repeat purchase rate, and how much revenue does each customer generate on average?

---

## 📈 Key Performance Indicators (KPIs) & Executive Summary

| Metric | Value | Definition |
| :--- | :--- | :--- |
| **Total Sales** | **$2.26M** ($2,261,255.41) | Total gross revenue across all orders |
| **Total Orders** | **4,922** (~5K) | Total distinct customer orders placed |
| **Total Customers** | **793** | Total unique active buyers |
| **Avg Order Value (AOV)** | **$459.42** | $\text{Total Sales} \div \text{Total Orders}$ |
| **Sales per Customer** | **$2.85K** | $\text{Total Sales} \div \text{Total Customers}$ |
| **Orders per Customer** | **6.21** | $\text{Total Orders} \div \text{Total Customers}$ |
| **Repeat Customer Rate** | **98.4%** (780 Customers) | Share of customers with more than one order |
| **Avg Shipping Days** | **3.96 Days** | Average fulfillment duration from order to ship date |
| **Fast Shipping %** | **32%** | Share of orders shipped within the fast-shipping threshold |

---

## 💡 Key Analytical Insights

* **Seasonality & Q4 Surge:** Revenue peaks sharply in **Q4**, led by **November (~$0.35M)** and **December (~$0.32M)**, alongside a secondary spike in **September (~$0.30M)**, whereas **February** records the lowest monthly volume.
* **Segment Dominance:** The **Consumer** segment accounts for more than half of total revenue (**$1.15M | 50.77%**), followed by **Corporate** (**$0.69M | 30.45%**) and **Home Office** (**$0.42M | 18.78%**).
* **Geographic Concentration:** **New York City (~$250K)** and **Los Angeles (~$170K)** lead all cities in total revenue, with California and New York standing out as the top-performing states.
* **Product & Category Leaders:** **Technology** is the top-performing category, driven primarily by **Phones** and **Chairs** at the sub-category level. The **Canon imageCLASS 2200 Advanced Copier** is the #1 best-selling individual product (**$61,599.82** across 5 orders).
* **Shipping Operations:** **Standard Class** handles the vast majority of order volume (~3K orders) with an average delivery window of ~5 days, while overall order fulfillment peaks at **4 days** (~1,400 orders).

---

## 🖥️ Dashboard Architecture & Screenshots

The report features custom navigation buttons, an interactive **Filters** panel (Region, Category, Year, and Segment), and five dedicated views:

### 1. Landing Interface
Central navigation hub allowing users to jump directly into any analytical module.
![Landing Interface](power%20bi%20project/Screenshots/1-Interface.png)

### 2. About & KPI Documentation
Outlines the dataset scope, business questions, page directory, and DAX KPI formulas.
![About Dashboard](power%20bi%20project/Screenshots/2-About.png)

### 3. Executive Overview
High-level summary tracking monthly revenue trends, top 10 cities, segment breakdown, and state-level performance.
![Executive Overview](power%20bi%20project/Screenshots/3-Superstore%20Executive%20Overview.png)

### 4. Products & Operations
Deep dive into sub-category sales, top 10 best-selling products, and order volume vs. shipping speed across ship modes.
![Products and Operations](power%20bi%20project/Screenshots/4-Products%20%26%20Operations.png)

### 5. Customers & Growth
Tracks quarterly/monthly growth, customer lifetime metrics, repeat buyer rate, and shipping-day distribution.
![Customers and Growth](power%20bi%20project/Screenshots/5-Customers%20%26%20Growth.png)

---

## 🛠️ Tools & Techniques Used
* **Power BI Desktop:** Data modeling, custom dark-teal UI/UX theme design, interactive slicers, and bookmark/page navigation.
* **Power Query:** Data cleaning, type formatting, and transformation prior to modeling.
* **DAX (Data Analysis Expressions):** Custom calculated measures for AOV, Repeat Customer Rate, Fast Shipping %, and dynamic averages.

---

## 🚀 How to Use
1. Clone or download this repository.
2. Open `power bi project/Dashboard/suparstore project.pbix` using **Microsoft Power BI Desktop**.
3. Use the navigation buttons on the home screen or the left sidebar to switch between pages, and click the **Filters** icon to slice data by **Region, Category, Year, or Segment**.
