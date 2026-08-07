SuperMart Analytics — SQL Capstone Project

A 10-question PostgreSQL capstone simulating a Nigerian retail chain with 800 customers, 2,000 orders, 68 products, and 35 employees across 6 regions. The project moves through nine progressively advanced question sets — foundational SELECTs, aggregation, pattern matching, joins, CASE logic, subqueries, and CTEs — culminating in a multi-CTE Employee Sales Performance Dashboard.

Skills demonstrated: PostgreSQL query design, filtering & sorting, GROUP BY / HAVING, window functions, pattern matching, multi-table joins, CASE-based segmentation, correlated & nested subqueries, CTEs.

Dataset
Entity	Count
Customers	800
Orders	2,000
Products	68
Employees	35
Regions	6

Core tables: customers, orders, order_items, products, categories, employees, regions.

Project Structure
supermart_sql/
├── 1a.sql – 1e.sql   # Foundational SELECTs
├── 2a.sql – 2d.sql   # Aggregation
├── 3a.sql – 3e.sql   # Aggregation with HAVING
├── 4a.sql – 4e.sql   # Pattern matching (LIKE / ILIKE)
├── 5a.sql – 5e.sql   # Joins
├── 6a.sql – 6d.sql   # CASE logic & conditional aggregation
├── 7a.sql – 7e.sql   # Subqueries
├── 8a, 8b, 8d, 8e.sql # CTEs
└── 9.sql             # Capstone: Employee Sales Performance Dashboard
Question Breakdown
1. Foundational Queries

Basic SELECT, WHERE, ORDER BY, and LIMIT — filtering customers by city, listing distinct shipping cities, top 10 priciest products, recent hires, December orders.

2. Aggregation

GROUP BY, window functions (SUM(...) OVER ()), and revenue calculations — order status breakdown with percentage of total, price ranges by category, total/avg/max/min line revenue, average orders per customer.

3. Aggregation with HAVING

Filtered aggregates — customer registrations by year, cities with 10+ delivered orders, products selling 50+ units, employees handling 20+ orders, yearly order/customer trends.

4. Pattern Matching

LIKE / ILIKE filtering — customers with Gmail addresses, products with "set" in the name, surnames starting with "Ad", bundle/kit/combo products, cities containing "an".

5. Joins

INNER JOIN and LEFT JOIN across the schema — recent orders with customer & employee names, order counts per customer (including zero-order customers), full order-item line details, employee performance by region, product popularity by category.

6. CASE Logic

Conditional categorization — product price tiers (Budget / Mid-Range / Premium), employee pay bands, order value tiers, and conditional aggregation (COUNT(CASE WHEN...)) for price-tier counts per category.

7. Subqueries

Scalar, IN, NOT EXISTS, derived table, and nested subqueries — above-average-priced products, customers who've ordered, never-ordered products, top 5 customers by revenue, customers earning above-average revenue.

8. CTEs

Common Table Expressions for cleaner multi-step logic — top 10 customers by revenue, best-selling product per category (CTE + correlated subquery), customer segmentation by order frequency (High Frequency / Regular / Occasional / Inactive), yearly delivered revenue.

9. Capstone: Employee Sales Performance Dashboard

A multi-CTE report combining order-level revenue calculation, employee-level aggregation (total orders, revenue, average and best order value) filtered to delivered orders in a date range, and a CASE-based performance band (Elite / Strong / Developing / Inactive) — joined against all employees via LEFT JOIN so non-performers still appear with COALESCE-defaulted zeros.

Sample Query — Capstone Dashboard (9.sql)
sql
WITH order_totals AS (
    -- CTE 1: calculate each order's total revenue from its line items
    SELECT
        order_id,
        SUM(quantity * unit_price * (1 - discount / 100.0)) AS order_revenue
    FROM order_items
    GROUP BY order_id
),
employee_stats AS (
    -- CTE 2: aggregate delivered order metrics per employee
    SELECT
        o.employee_id,
        COUNT(o.order_id)                AS total_delivered_orders,
        ROUND(SUM(ot.order_revenue), 2)  AS total_revenue,
        ROUND(AVG(ot.order_revenue), 2)  AS avg_order_value,
        ROUND(MAX(ot.order_revenue), 2)  AS best_single_order
    FROM orders o
    JOIN order_totals ot ON o.order_id = ot.order_id
    WHERE o.status = 'Delivered'
      AND o.order_date BETWEEN '2021-01-01' AND '2024-06-30'
    GROUP BY o.employee_id
)
SELECT
    e.first_name || ' ' || e.last_name AS employee_name,
    e.role,
    r.region_name,
    COALESCE(es.total_delivered_orders, 0) AS total_delivered_orders,
    COALESCE(es.total_revenue, 0)          AS total_revenue,
    COALESCE(es.avg_order_value, 0)        AS avg_order_value,
    COALESCE(es.best_single_order, 0)      AS best_single_order,
    CASE
        WHEN COALESCE(es.total_revenue, 0) > 5000000 THEN 'Elite'
        WHEN COALESCE(es.total_revenue, 0) BETWEEN 1000000 AND 5000000 THEN 'Strong'
        WHEN COALESCE(es.total_revenue, 0) BETWEEN 100000 AND 999999 THEN 'Developing'
        ELSE 'Inactive'
    END AS performance_band
FROM employees e
JOIN regions r ON e.region_id = r.region_id
LEFT JOIN employee_stats es ON e.employee_id = es.employee_id
ORDER BY total_revenue DESC, employee_name ASC;
