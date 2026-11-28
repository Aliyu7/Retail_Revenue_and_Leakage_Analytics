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


