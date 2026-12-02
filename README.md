# # Retail Revenue & Leakage Analytics Engine

An end-to-end SQLite commercial analytics project examining gross attempted transaction volume, settled net revenue, and revenue lost to cancellations and refunds across months, product categories, and customer segments.

## Key Highlights
* **Monthly Momentum:** Settled net revenue grew from `308200.0` in `2026-08` to `397200.0` in `2026-10`, while the leakage rate improved from `33.86%` to `29.35%`.
* **Category Concentration:** `Electronics` accounts for `54.0%` (`546000.0`) of net revenue, while `Home & Kitchen` records the highest leakage rate at `38.35%` (`104500.0` leaked value).
* **VIP Customer Base:** `CUST-01` (`219500.0`) and `CUST-02` (`207800.0`) meet the `200000.0` VIP net spend threshold as `Repeat Buyer` accounts.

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

### Results

| Month | Attempted Volume | Net Revenue | Leaked Value | Leakage Rate (%) |
| :--- | :---: | :---: | :---: | :---: |
| `2026-08` | `466000.0` | `308200.0` | `157800.0` | `33.86` |
| `2026-09` | `461700.0` | `305700.0` | `156000.0` | `33.79` |
| `2026-10` | `562200.0` | `397200.0` | `165000.0` | `29.35` |

### Key Takeaways
* **Strong October Expansion:** Attempted volume rose to `562200.0` in `2026-10` and net revenue reached `397200.0`, up from `308200.0` in `2026-08` and `305700.0` in `2026-09`.
* **Lower Leakage Rate Despite Higher Volume:** Although leaked value edged up to `165000.0` in `2026-10`, the leakage rate dropped by `4.51` percentage points from `33.86%` in `2026-08` to `29.35%` in `2026-10`.

---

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

### Results

| Category | Completed Orders | Net Revenue | Leaked Value | Leakage Rate (%) | Revenue Share (%) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `Electronics` | `7` | `546000.0` | `293000.0` | `34.92` | `54.0` |
| `Apparel` | `7` | `175500.0` | `60000.0` | `25.48` | `17.36` |
| `Home & Kitchen` | `4` | `168000.0` | `104500.0` | `38.35` | `16.62` |
| `Groceries` | `8` | `121600.0` | `21300.0` | `14.91` | `12.03` |

### Key Takeaways
* **High Concentration in Electronics:** `Electronics` generates `54.0%` (`546000.0`) of net revenue across `7` completed orders, out-earning `Apparel` (`17.36%`), `Home & Kitchen` (`16.62%`), and `Groceries` (`12.03%`).
* **Order Volume vs. Ticket Size:** `Groceries` has the most completed orders (`8`) with `121600.0` net revenue and the lowest leakage rate (`14.91%`), whereas `Home & Kitchen` posts the highest leakage rate (`38.35%`) across `4` completed orders and `Electronics` carries the largest leaked value (`293000.0` at `34.92%`).

---

## Module 3: Customer Value & Retention Segmentation

**Business Objective:** Profile individual customer purchasing behavior, average order value, order leakage counts, and dual-axis value/retention tiers.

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

### Results

| Customer ID | Completed Orders | Leaked Orders | Net Spend | Avg Order Value | Customer Level | Customer Type |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `CUST-01` | `6` | `2` | `219500.0` | `36583.33` | `Repeat Buyer` | `VIP` |
| `CUST-02` | `5` | `2` | `207800.0` | `41560.0` | `Repeat Buyer` | `VIP` |
| `CUST-05` | `4` | `1` | `175400.0` | `43850.0` | `Repeat Buyer` | `Standard` |
| `CUST-03` | `5` | `1` | `163900.0` | `32780.0` | `Repeat Buyer` | `Standard` |
| `CUST-06` | `3` | `2` | `126000.0` | `42000.0` | `Repeat Buyer` | `Standard` |
| `CUST-04` | `3` | `2` | `118500.0` | `39500.0` | `Repeat Buyer` | `Standard` |

### Key Takeaways
* **Two VIP Repeat Buyers:** `CUST-01` (`219500.0`) and `CUST-02` (`207800.0`) cross the `200000.0` net spend cutoff while maintaining `Repeat Buyer` status.
* **High-AOV Growth Candidates:** `CUST-05` leads all customers in average order value at `43850.0` (`175400.0` net spend across `4` completed orders), followed by `CUST-06` at `42000.0`.
* **Leakage Across Repeat Accounts:** Every customer in this top group has between `1` and `2` leaked orders, and `completed_orders < leaked_orders` reserves `'At-Risk'` strictly for accounts whose leaked orders exceed completed orders.