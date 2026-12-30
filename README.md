# Adventureworks-Sales-Bi-Sql-Powerbi

# AdventureWorks Sales BI | SQL Server & Power BI

An end-to-end Business Intelligence and Data Analytics project built from scratch using **SQL Server Management Studio (SSMS)** and **Power BI (DAX)** on the `AdventureWorks_BI` dataset (2015–2017). The project connects relational database validation directly with an interactive 4-page executive dashboard[cite: 18, 19, 20, 21, 22].

---

## Key Metrics (Validated via SQL & DAX)
- **Total Revenue:** `$24.91M` (`24,914,586.93`)
- **Total Cost:** `$14.46M` (`14,456,871.55`)
- **Total Profit:** `$10.46M` (`10,457,715.38`) — **42% Profit Margin**
- **Total Units Sold:** `84,174`
- **Total Orders:** `25,164`
- **Total Returns:** `1,828` (**2% Return Rate**)

---

## Dashboard Pages (Power BI)

| Sales & Profit Overview | Returns Analysis |
| :---: | :---: |
| ![Sales & Profit Overview](images/Sales%20%26%20Profit%20Overview.png) | ![Returns Analysis](images/Returns%20Analysis.png) |

| Actual vs Target | Customers & Orders |
| :---: | :---: |
| ![Actual vs Target](images/Actual%20vs%20Target.png) | ![Customers & Orders](images/Customers%20%26%20Orders.png) |

1. **Sales & Profit Overview (`Sales & Profit Overview.png`):** High-level KPIs, profit by category, revenue by country, monthly revenue vs. profit trend, and category-to-subcategory profitability matrix[cite: 20].
2. **Returns Analysis (`Returns Analysis.png`):** Return rate and total returns tracked by country, top 10 returned subcategories, and monthly return trends[cite: 21].
3. **Actual vs Target (`Actual vs Target.png`):** Revenue and profit variance and attainment (`90.91%`) tracked against baseline/illustrative portfolio modeling targets[cite: 22].
4. **Customers & Orders (`Customers & Orders.png`):** Unique customers (`18K`), order volume by category/subcategory, monthly order trends, top products by orders (`Water Bottle - 30 oz.`) and profit (`Mountain-200 Black, 46`), and customer breakdown by gender[cite: 19].

---

## Data Cleaning & Integrity Decision
During exploratory checks in SQL Server, **380 sales rows** were found linked to customers with `Gender = 'NA'` (and `NULL` prefixes). Instead of deleting these records—which would distort total orders, revenue, and profit—they were **retained in `Fact_Sales`** and standardized for display as **`Not Specified`** (`123` unique customers, `170` orders)[cite: 17, 19].

---

## SQL Validation & Analytics (`6` Core Queries)
All dashboard metrics were independently verified in SSMS against source tables[cite: 18]:

![SQL Queries 01 - 02](images/sql_queries_01_02.png)
![SQL Queries 03 - 04](images/sql_queries_03_04.png)
![SQL Queries 05 - 06](images/sql_queries_05_06.png)

1. **KPI Validation Against Power BI DAX:** Verifies `TotalUnitSold`, `TotalOrders`, `TotalRevenue`, `TotalCost`, and `TotalProfit`.
2. **Top Products by Revenue & Profit:** Ranks products by total profit alongside revenue and units sold.
3. **Revenue & Orders by Country:** Identifies top-performing markets (`United States`, `Australia`, `United Kingdom`, `Germany`, `France`, `Canada`).
4. **Annual Revenue & Profit Evolution:** Tracks year-over-year orders, revenue, and profit across `2015–2017`.
5. **Top 10 Most Profitable Products:** Highlights highest-profit items led by `Mountain-200 Black, 46` (`$571,632.58` profit, `606` units).
6. **Unique Customers & Orders by Gender:** Segments customers and orders while categorizing `NULL`/`NA` values as `Not Specified`.

---

## Tools & Technologies
- **Database & Querying:** SQL Server Management Studio (SSMS), T-SQL (`INNER JOIN`, `GROUP BY`, `CASE WHEN`, `COUNT(DISTINCT)`)
- **BI & Visualization:** Power BI Desktop, Power Query, DAX
- **Data Modeling:** Star Schema (`Fact_Sales`, `Products`, `Customers`, `Territories`)

---

## Repository Structure
```text
adventureworks-sales-bi-sql-powerbi/
├── images/
│   ├── Sales & Profit Overview.png
│   ├── Returns Analysis.png
│   ├── Actual vs Target.png
│   ├── Customers & Orders.png
│   ├── sql_queries_01_02.png
│   ├── sql_queries_03_04.png
│   └── sql_queries_05_06.png
├── sql/                 # SQL validation & analytics scripts (Queries 01–06)
├── powerbi/             # AdventureWorks Power BI report (.pbix)
└── README.md            # Project documentation
