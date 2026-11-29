# Retail Revenue & Leakage Analytics Engine

An end-to-end SQLite commercial analytics project examining gross attempted transaction volume, settled net revenue, and revenue lost to cancellations and refunds across months, product categories, and customer segments.

## Dataset Schema (`retail_transactions`)
* `transaction_id` — Unique transaction identifier
* `customer_id` — Unique customer identifier
* `category` — Product category
* `amount` — Transaction value
* `status` — Order outcome (`COMPLETED`, `REFUNDED`, `CANCELLED`)
* `transaction_date` — Timestamp of the transaction

---

## Module 1: Monthly Revenue & Leakage Summary

**Business Objective:** Track monthly attempted spend against settled revenue and value lost to refunds or cancellations to measure revenue retention over time.

**SQL Techniques:** Time-series grouping (`strftime`), conditional aggregation (`SUM(CASE WHEN ...)`), floating-point percentage division, and zero-division protection (`NULLIF`).

```sql
SELECT 
    strftime('%Y-%m', transaction_date) AS month,
    SUM(amount) AS attempted_volume,
    SUM(CASE WHEN status = 'COMPLETED' THEN amount ELSE 0 END) AS net_revenue,
    SUM(CASE WHEN status IN ('REFUNDED', 'CANCELLED') THEN amount ELSE 0 END) AS leaked_value,
    ROUND(
        100.0 * (
            SUM(CASE WHEN status IN ('REFUNDED', 'CANCELLED') THEN amount ELSE 0 END)
            / NULLIF(SUM(amount), 0)
        ),
        2
    ) AS leakage_rate_pct
FROM retail_transactions
GROUP BY strftime('%Y-%m', transaction_date)
ORDER BY 1;
```


## Module 2: Category Performance & Share of Net Revenue

**Business Objective:** Evaluate each product category's contribution to total company net revenue alongside its order leakage rate to identify revenue concentration and operational friction.

**SQL Techniques:** Nested window aggregation (`SUM(SUM(...)) OVER ()`), conditional counting and summation (`COUNT(CASE WHEN ...)`, `SUM(CASE WHEN ...)`), and `NULLIF` division safety.

```sql
Select Category,
count(case when status = 'COMPLETED' then 1 end) as completed_orders,
sum(case when status = 'COMPLETED' then amount else 0 end) as net_revenue,
sum(case when status in ('CANCELLED', 'REFUNDED') then amount else 0 end) as leaked_value,
Round( 100.0 *(Sum(case when status in ('REFUNDED','CANCELLED') then amount else 0 end)/nullif(sum(amount),0)), 2) as leakage_rate_pct,

Round( 100.0 * Sum(case when status = 'COMPLETED' then amount else 0 end)/nullif(sum(sum(case when status = 'COMPLETED' then amount else 0 end)) over(),0),2) as revenue_share_pct

From retail_transactions
Group by category 
Order by net_revenue desc
```


## Module 3: Customer Value & Retention Segmentation

**Business Objective:** Profile individual customer purchasing behaviour, average order value, order leakage counts, and dual-axis value/retention tiers.

**SQL Techniques:** Common Table Expression (`WITH customer_retention AS (...)`), conditional aggregation, `NULLIF` and `COALESCE` for safe average order value calculation, and multi-condition `CASE WHEN` segmentation.

```sql
With customer_retention as (SELECT customer_id,
count(case when status = 'COMPLETED' then 1 end) as completed_orders,
Count(case when status in ('CANCELLED', 'REFUNDED') then 1 end) as leaked_orders,
sum(case when status = 'COMPLETED' then amount else 0 end) as net_spend

FROM retail_transactions
Group by customer_id
                            )

SELECT customer_id,
completed_orders,
leaked_orders,
net_spend,
Coalesce(Round(1.0 * net_spend/nullif(completed_orders,0), 2), 0) as avg_order_value,
(Case 
     when completed_orders < leaked_orders then 'At-Risk'
    when completed_orders = 1 then 'One-time'
     when completed_orders >= 2 then 'Repeat Buyer' end) as customer_level,


(Case when net_spend >= 200000 then 'VIP'
Else 'Standard'end) as customer_type
FROM customer_retention
order by net_spend desc
```
