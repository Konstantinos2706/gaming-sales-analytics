# Gaming Sales Analytics

I built this project to analyze gaming sales across different
regions, platforms and customer segments using Excel, Power Query
and Power BI.

The dataset includes sales transactions for 2025 and 2026,
product information, customer data and monthly revenue targets.

![Sales Overview](Screenshots/01-Executive-Overview.png)

## 1. Data Cleaning – Power Query

I started by combining the 2025 and 2026 sales tables using
Append Queries. I then cleaned the data by removing unnecessary
spaces, standardizing text, correcting data types and replacing
missing discount values with zero.

I also used Merge Queries to bring information from related
tables and Unpivot to restructure the monthly targets.

![Power Query](Screenshots/10-Power-Query.png)

## 2. Excel Analysis

I used SUMIFS and COUNTIFS to calculate sales metrics based on
different criteria, XLOOKUP to retrieve product information
and IF to compare actual revenue against targets.

I also created Pivot Tables with slicers to explore sales
performance across different regions.

- [Monthly Growth](Screenshots/06-Excel-Monthly-Growth.png)
- [Monthly Targets](Screenshots/07-Excel-Monthly-Targets.png)
- [Product Explorer](Screenshots/08-Excel-Product-Explorer.png)
- [Regional Performance](Screenshots/09-Excel-Regional-Performance.png)

## 3. Data Modeling

I organized the data into a star schema with two fact tables
(Sales and Targets) and four dimension tables
(Date, Customer, Product and Region).

![Star Schema](Screenshots/05-Data-Model-Star-Schema.png)

## 4. Power BI & DAX

I created DAX measures to calculate total revenue, units sold,
unique orders, average order value and revenue variance.

I used CALCULATE and FILTER to analyze specific groups of
transactions and added slicers and drill-through functionality
to make the report interactive.

The report consists of four pages:

- [Executive Sales Overview](Screenshots/01-Executive-Overview.png)
- [Game & Customer Analysis](Screenshots/02-Game-Customer-Analysis.png)
- [Game Performance Details](Screenshots/03-Game-Details.png)
- [Revenue Target Performance](Screenshots/04-Revenue-Targets.png)

![Game Analysis](Screenshots/02-Game-Customer-Analysis.png)

![Revenue Targets](Screenshots/04-Revenue-Targets.png)

## Key Findings

- Total revenue reached €742K across 11,735 orders.
- Console was the leading platform, generating €353K.
- North America generated the highest revenue (€234K)
  but finished €17K below its target.
- Asia Pacific exceeded its target by €18K.
- Overall, sales reached 99.3% of the revenue target.

## Files

- [Excel Workbook](Excel/Gaming-Sales-Analysis.xlsx)
- [Power BI Report](Power%20BI/Gaming-Sales.pbix)

The dataset is synthetic and was used for this portfolio project.
