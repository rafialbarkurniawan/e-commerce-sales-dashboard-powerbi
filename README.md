# E-Commerce Sales Performance Dashboard (Olist)

## Business Context

An e-commerce organization wants to evaluate sales performance across **products**, **customers**, and **transaction timestamps** using relational CSV tables from the Olist dataset. A core part of this project is **data modeling and relationships in Power BI**: assigning clear roles to each table, connecting tables via primary and foreign keys, distinguishing between order-level and order-item-level grain, and building a clean model that supports multiple visuals reliably.

## Business Questions Addressed

1. How does sales value evolve over time?
2. Which product categories generate the highest sales value?
3. How are orders distributed across order statuses?
4. Which states have the highest number of orders?
5. What is the average sales value per order (Average Order Value)?

## Dashboard & Model Overview

![e-commerce-sales-dashboard](/screenshots/e-commerce-sales-dashboard.png)
Based on inspection of `e-commerce-sales-dashboard.pbix`, the report (`Page 1`) is organized around the following entities and visuals:

- **Entities present in the PBIX layout/visuals:** `Orders`, `OrderItems`, `Products`, `CategoryTranslation`, and `Customers`.
- **KPI Summary Card:** Displays `Total Sales`, `Total Orders`, `Average Order Value`, and `Total Customers`.
- **Sales Trend Over Time (Line Chart):** Plots `Total Sales` along the `Orders.order_purchase_timestamp` date hierarchy (`Year` and `Month`).
- **Sales by Product Category (Clustered Bar Chart):** Sorts `Products.product_category_name` descending by `Total Sales`.
- **Order Distribution by Status (Clustered Column Chart):** Sorts `Orders.order_status` descending by `Total Orders` (with logarithmic value-axis scaling enabled in the visual configuration).
- **Orders by Customer State (Clustered Bar Chart):** Sorts `Customers.customer_state` descending by `Total Orders`.

## Key Insights to Examine

- **Temporal Patterns:** Are there clear growth phases, seasonal spikes, or drops across 2016–2018?
- **Category Concentration:** Is sales revenue concentrated in a few leading product categories?
- **Order Completion:** Do order statuses reveal notable volumes of unfulfilled, canceled, or in-progress orders?
- **State-Level Distribution:** How evenly or unevenly are orders distributed across Brazilian states?
- **Filter Impact on AOV:** Does Average Order Value change substantially when filtering by category or state?

> **Analytical Guardrail:** Avoid jumping to causal conclusions from charts alone. Higher sales or order counts in a given state or category do not automatically imply higher profitability, as operating expenses, logistics costs, and margins are outside the scope of this sales view.

## Dataset Source & License

- **Dataset:** _Brazilian E-Commerce Public Dataset by Olist_ (~100,000 orders from 2016–2018 across multiple CSV files), available on **Kaggle**.
- **License:** **CC BY-NC-SA 4.0** — attribution is required, commercial use is restricted, and derivative works shared under similar terms must follow ShareAlike requirements. Review the full license terms before publishing outputs.
- **Repository Note:** Raw CSV files from Olist are **not** committed to this repository; obtain them directly from Kaggle and follow the Olist schema documentation to reproduce the model locally.
