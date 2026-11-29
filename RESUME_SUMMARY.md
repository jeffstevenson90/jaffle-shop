# Résumé Summary — Jaffle Shop Analytics Engineering Project

*Paste-ready. The design reasoning behind this work is in `DESIGN.md`.*

**Analytics Engineering Project — Jaffle Shop (dbt, SQL, semantic layer)**

Designed and built an end-to-end dbt project that turns six raw e-commerce
tables into a tested, documented analytics layer for a multi-location
food-and-beverage business.

- Modeled staging, intermediate, and marts layers with explicit grains —
  one row per order item, per order, and per customer — over six raw source
  tables (orders, order items, customers, products, store locations,
  supplies).
- Standardized the warehouse at the staging boundary: money converted from
  cents to dollars in exactly one place via a reusable macro, and source
  naming conformed (`store_id` → `location_id`) so every downstream model
  uses one vocabulary.
- Built the consumer marts: an enriched order-item fact, an order-grain
  mart with basket composition and per-customer order sequencing, and a
  customer mart with lifetime spend and new-vs.-returning segmentation.
- Defined 29 governed metrics in dbt's semantic layer (MetricFlow) —
  revenue, food/drink revenue mix, order gross profit, month-over-month
  revenue growth, average order value — with saved queries for the standard
  cuts, so every consumer reports the same numbers.
- Enforced data quality with YAML schema tests (unique / not-null on keys,
  `data_tests` on the marts) and dbt unit tests covering the project's two
  computational models; documented every model, column, source, and metric
  in YAML.

**Stack:** dbt · SQL · dimensional modeling (staging → marts) · dbt
semantic layer / MetricFlow · YAML schema & unit testing · SQLFluff
