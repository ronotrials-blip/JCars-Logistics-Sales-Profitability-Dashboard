Project Objective

JCars Logistics imports, sells, and delivers cars across Kenya. This project cleans a raw sales/logistics dataset, models it in Power BI, and builds an interactive dashboard to help management track revenue, profitability, and operational performance — and flag orders/customers that need closer review.

How I Imported the Data into Aiven
Created a PostgreSQL service on Aiven.
Installed and configured DBeaver as the SQL client to manage the Aiven database.
In DBeaver, created a new connection to the Aiven PostgreSQL service using the host, port, database name, username, and password from the Aiven console, with SSL enabled using the Aiven-issued SSL certificate.
Created a table matching the JCars Logistics flat-file schema (Order ID, Order Date, Customer Name, Car Make, Units Sold, Unit Selling Price, Unit Cost, Revenue Recorded, etc.).
Imported the raw CSV into the table using DBeaver's data import tool (right-click table → Import Data → CSV).
Verified row counts and spot-checked a few records in DBeaver against the source file.

How I Connected Power BI to the Database

Downloaded the Aiven SSL certificate (ca.pem) from the Aiven console.
Installed the certificate into Windows via Manage User Certificates → Trusted Root Certification Authorities, so it would be trusted and verified automatically by any application on the machine, including Power BI.
With the certificate trusted, opened Power BI Desktop and selected Get Data → PostgreSQL database.
Entered the same Aiven host, port, and database name used in the DBeaver connection.
Enabled the encrypted connection option — since the certificate was already trusted at the OS level, Power BI verified it automatically without needing a separate certificate file path.
Authenticated with the Aiven database credentials and loaded the table into Power BI.
Used DBeaver alongside Power BI during development to query and verify the table directly at the source when troubleshooting data issues.

Measures and Calculations Created

Total Revenue
Total No of Cars Sold
Total Orders
Total COGS (Cost of Goods Sold)
Gross Profit
Gross Profit Margin %
Average Delivery Days
Average Customer Rating

Data cleaning performed in Power Query:
Standardized currency fields (Revenue Recorded, Unit Cost, Unit Selling Price, Logistics Cost) by stripping "KSh"/"KES" prefixes and commas, converting to numeric type.
Parsed inconsistent date formats (text dates + Excel serial numbers) in Order Date and Delivery Date into proper Date columns.
Corrected duplicate/misspelled category values (e.g. Toyota/Toyta, VW/Volkswagen) for accurate grouping.
Flagged data quality errors (negative revenue, discounts over 100%, cost exceeding selling price) for review rather than silently altering them.


Visuals Included in the Dashboard

KPI Cards: Total Revenue, Total No of Cars Sold, No of Orders, Gross Profit, Average Delivery Time, Average Rating

Main Page:

Trend line chart — Revenue, Total COGS, and Gross Profit by Month (also serves as the revenue-vs-cost-vs-profit comparison)
Total Revenue by Car Make (ranking bar chart)
Total Revenue by Region (treemap — regional performance visual)
Average Delivery Time by Region, Branch, and Car Make (stacked bar)
Total Revenue by Customer Type (treemap)
Total Revenue by Lead Source (donut chart)

Slicers: Region/Branch, Month/Payment Status, Car Make/Car Model

Additional pages: Branch/County/Sales Rep performance, Payment Method, Delivery Status, Discount vs Revenue, Customer Rating, Top Customers, Returned/Cancelled orders, Vehicle Year performance



