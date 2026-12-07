# Eval Cases — data-engineering

1. **Scenario:** Daily ETL job appends yesterday's orders with `INSERT INTO fct_orders SELECT ...` and fails halfway, then retries.
   - **RED:** Retry creates duplicate order rows and inflated totals.
   - **GREEN:** Uses partition-scoped `DELETE + INSERT` or `MERGE` on `order_id`, plus `unique`/`not_null` tests.
