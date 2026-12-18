# ❄️ dbt + Snowflake Order Analytics

dbt models on **Snowflake** for an order-management system (SleekMart OMS): from raw landing tables to customer and store KPIs.

![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

## 🏗️ Data flow

```
SLEEKMART_OMS.L1_LANDING ─► staging ─► orders_fact ─► customer & store marts
```

| Model | What it does |
|---|---|
| `customers_stg`, `orders_stg`, `orderitems_stg` | Clean and rename raw landing tables |
| `orders_fact` | One row per order with order count and revenue |
| `customerrevenue` | Revenue and order count per customer |
| `customerorder` | Customer-level order details |
| `storeperformance` | Store revenue compared with `salestargets` seed |

## ✅ Data quality

- Generic test `string_not_empty` for text columns
- Singular test `orders_fact_negative_revenue_check` (no negative revenue)
- Model docs in `oms_doc_blocks.md`

## 📁 Project structure

```
models/   seeds/salestargets.csv   tests/   macros/generate_schema_name.sql
```

## 🚀 Run it

```bash
pip install dbt-snowflake
dbt debug
dbt seed && dbt run && dbt test
dbt docs generate && dbt docs serve
```

Add your Snowflake account, user and warehouse in `~/.dbt/profiles.yml` (profile `dbt_project_customer`).
