# Pizza Sales Analysis using SQL

An end-to-end SQL analysis of a year of pizza restaurant orders (Jan-Dec 2015) in **MySQL**. The project answers 13 business questions about revenue, best sellers, order timing and category performance.

## Dataset

Four related tables (CSV files included):

| Table | Rows | Key columns |
|---|---|---|
| `pizza_types` | 32 | `pizza_type_id` (PK), `name`, `category`, `ingredients` |
| `pizzas` | 96 | `pizza_id` (PK), `pizza_type_id` (FK), `size`, `price` |
| `orders` | 21,350 | `order_id` (PK), `order_date`, `order_time` |
| `order_details` | 48,620 | `order_details_id` (PK), `order_id` (FK), `pizza_id` (FK), `quantity` |

```
pizza_types 1--N pizzas 1--N order_details N--1 orders
```

> The `orders.csv` headers are `date` and `time`. The queries use `order_date` and `order_time`, so name the columns that way when creating the table.

## Questions answered (`Pizza_Sales_Project.sql`)

1. Total number of orders placed
2. Total revenue from pizza sales
3. Highest-priced pizza
4. Most common pizza size ordered
5. Top 5 most ordered pizza types by quantity
6. Total quantity ordered per pizza category
7. Distribution of orders by hour of the day
8. Number of pizza types per category
9. Average number of pizzas ordered per day
10. Top 3 pizza types by revenue
11. Percentage contribution of each category to total revenue
12. Cumulative revenue over time
13. Top 3 pizza types by revenue within each category

## SQL concepts used

`SELECT`, `WHERE`, `ORDER BY`, `LIMIT`, aggregate functions (`COUNT`, `SUM`, `AVG`, `ROUND`), `GROUP BY`, `JOIN` (up to 3 tables), subqueries (scalar and derived tables), window functions (`SUM() OVER`, `RANK() OVER (PARTITION BY ...)`), and the `HOUR()` date/time function.

## Key results (calculated from the data)

| KPI | Value |
|---|---|
| Total revenue | $817,860.05 |
| Total orders | 21,350 |
| Total pizzas sold | 49,574 |
| Average order value | $38.31 |
| Average pizzas per order | 2.32 |

- **Best seller by units:** The Classic Deluxe Pizza (2,453), with the top 5 separated by only 82 units.
- **Top revenue pizza:** The Thai Chicken Pizza ($43,434.25). The top 3 revenue spots are all Chicken pizzas.
- **Category revenue:** Classic 26.9%, Supreme 25.5%, Chicken 24.0%, Veggie 23.7%.
- **Size:** Large (L) leads with 18,526 order lines and about 45.9% of revenue.
- **Peak hours:** 12-2 pm and 5-7 pm account for 45.5% of all orders.

## Extra KPI queries

These three KPIs are not in the original SQL file; they use the same tables:

```sql
-- Total pizzas sold
SELECT SUM(quantity) AS total_pizzas_sold FROM order_details;

-- Average order value
SELECT ROUND(SUM(order_details.quantity * pizzas.price) / COUNT(DISTINCT order_details.order_id), 2) AS avg_order_value
FROM order_details JOIN pizzas ON pizzas.pizza_id = order_details.pizza_id;

-- Average pizzas per order
SELECT ROUND(SUM(quantity) / COUNT(DISTINCT order_id), 2) AS avg_pizzas_per_order FROM order_details;
```

## How to run

1. Create a MySQL database and the four tables.
2. Import the CSV files (e.g. MySQL Workbench's Table Data Import Wizard).
3. Run `Pizza_Sales_Project.sql`.

## Repository contents

```
.
├── Pizza_Sales_Project.sql
├── data/            # pizza_types.csv, pizzas.csv, orders.csv, order_details.csv
├── presentation/    # Pizza_Sales_Analysis_SQL.pptx, .pdf
└── README.md
```

## Author

**Krish Mohe**
[LinkedIn](https://linkedin.com/in/krishmohe)
[GitHub](https://github.com/iam-Krrish)
