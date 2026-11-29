# Design Document — Jaffle Shop Analytics Engineering Project

*Author: Jeff Stevenson · Project: `jaffle_shop` (dbt) · Status: capstone submission*

## 1. Business context

The Jaffle Shop is a small food-and-beverage chain selling jaffles and drinks
across several store locations. Its operational systems record orders, the
items on each order, customers, products, store locations, and the supplies
consumed per product — but the raw `ecom` data is not safe to report from
directly: money is stored in cents, the same concept carries different names
in different tables (`store_id` vs. the store table), and no raw table states
its grain. I built this dbt project to turn those raw tables into a small,
governed analytics layer that can answer, consistently: how much revenue do
we make, from which products and locations, from new vs. returning customers,
and what does each order cost us in supplies?

## 2. Résumé summary

The short version of this project, written for my résumé, is below. The same
text lives in `RESUME_SUMMARY.md` so it can be pasted into a résumé or
portfolio as-is.

> **Analytics Engineering Project — Jaffle Shop (dbt, SQL, semantic layer)**
> Designed and built an end-to-end dbt project that turns six raw e-commerce
> tables into a tested, documented analytics layer for a multi-location
> food-and-beverage business. Modeled staging, intermediate, and marts layers
> with explicit grains (one row per order item, per order, and per customer);
> standardized money (cents → dollars) and naming at the staging boundary;
> and defined 29 governed metrics (revenue, food/drink revenue mix, gross
> profit, month-over-month revenue growth, average order value) in dbt's
> semantic layer so every consumer uses the same definitions. Enforced data
> quality with YAML schema tests on keys and values plus dbt unit tests on
> the project's two computational models, and documented every model and
> column in YAML.

## 3. Grain — the contract every model states first

| Model | Grain — one row per… |
|---|---|
| `stg_customers` | customer |
| `stg_orders` | order |
| `stg_order_items` | item on an order |
| `stg_locations` | store location |
| `stg_products` | product (SKU) |
| `stg_supplies` | supply for a product (supply × SKU) |
| `order_items` (mart) | item on an order, enriched with product attributes, the order's date, and supply cost |
| `orders` (mart) | order, with item-level aggregates rolled up |
| `customers` (mart) | customer, with lifetime order history rolled up |
| `locations`, `products`, `supplies` (marts) | location / product / supply — conformed dimensions over staging |
| `metricflow_time_spine` | calendar day, for MetricFlow time joins |

Two fact grains are kept deliberately: the atomic order-item grain
(`order_items`) and the order grain (`orders`). Revenue questions are
answered at item grain; order-count and basket questions at order grain.
Neither is derived from the other at query time — each is built once, here.

## 4. Architecture and source-to-target flow

```
raw (source: ecom)          staging (views)          marts (tables)
raw_customers      ──►      stg_customers     ──►    customers
raw_orders         ──►      stg_orders        ──►    orders ──┐
raw_items          ──►      stg_order_items   ──►    order_items ──┤
raw_stores         ──►      stg_locations     ──►    locations     ├─► semantic layer
raw_products       ──►      stg_products      ──►    products      │    (29 metrics,
raw_supplies       ──►      stg_supplies      ──►    supplies  ────┘    saved queries)
```

- **Sources** are declared once in `models/staging/__sources.yml` against the
  `ecom` source, with `loaded_at_field` on `raw_orders` (`ordered_at`) and
  `raw_stores` (`opened_at`) so freshness is observable.
- **Staging** is strictly 1:1 with the raw tables. It does renaming, type and
  unit standardization, and nothing else — no joins, no business logic.
  Staging models are materialized as **views** so they are always current.
- **Marts** hold all joins and business logic and are materialized as
  **tables**, because they are the consumer-facing layer and are queried
  repeatedly. `order_items` acts as the shared enriched item grain — the
  `orders` mart builds its item aggregates from it rather than re-joining
  staging, so the enrichment logic exists in exactly one place.
- **The semantic layer** is defined inline in the marts' YAML
  (`semantic_model:` blocks on `orders`, `order_items`, and `customers`),
  with a daily `metricflow_time_spine` so time-based metrics resolve
  correctly.

## 5. Key design decisions — and the trade-offs I accepted

1. **All renaming and unit conversion happens once, in staging.** Raw money
   columns (`subtotal`, `tax_paid`, `order_total`, supply `cost`, product
   `price`) are in cents; the `cents_to_dollars` macro converts them in
   staging and every downstream model works in dollars only. Likewise
   `store_id` becomes `location_id` in `stg_orders`, so the entire warehouse
   uses one name for a store. *Trade-off:* staging is not a pure copy of raw,
   which purists avoid — but two different money units or two names for a
   store downstream is how double-counted revenue happens, and I chose the
   single conversion point.
2. **Staging stays mechanical; business logic lives in marts.** Flags like
   `is_food_item` are derived in staging only because they are a pure
   function of one raw column; anything that interprets the business —
   `is_food_order`, `customer_type` (new vs. returning), lifetime spend —
   is computed in the marts. *Alternative considered:* computing flags in
   staging too. Rejected: staging should be reviewable against the raw table
   in minutes, and business definitions deserve one obvious home.
3. **Two fact grains instead of one wide table.** A single order-item table
   with order attributes repeated would make "how many orders?" a
   `count(distinct)` trap for every consumer. Keeping `orders` at order
   grain (with `customer_order_number` sequenced per customer) makes order
   counts a plain `count`. *Trade-off:* one more model to maintain, and
   item aggregates are rolled up in the `orders` mart — worth it.
4. **Metrics are defined in the semantic layer, not in models or BI SQL.**
   Revenue, food/drink revenue, median revenue, and order counts are simple
   metrics over measures; `food_revenue_pct`, `drink_revenue_pct`,
   `revenue_growth_mom`, `order_gross_profit`, and `cumulative_revenue` are
   ratio/derived metrics built from those, and `average_order_value` sits on
   the customer semantic model. Saved queries (`order_metrics`,
   `revenue_metrics`, `customer_order_metrics`) publish the standard cuts.
   *Trade-off:* consumers need MetricFlow-aware tooling, and the definitions
   are spread across three YAML files — accepted, because a metric defined
   once cannot drift between dashboards.
5. **Supplies get a surrogate key.** Raw supplies have no single natural key
   at the supply-per-product grain, so `stg_supplies` builds `supply_uuid`
   with `dbt_utils.generate_surrogate_key(['id', 'sku'])`. *Trade-off:*
   surrogate keys hide meaning — mitigated by keeping the natural columns
   (`supply_id`, `product_id`) alongside.
6. **Supply cost is modeled at product grain, and I am explicit about the
   approximation.** `order_items` rolls supply cost up per product and
   attaches it to each item of that product, so `order_cost` and
   `order_gross_profit` are product-level cost allocations, not per-item
   measured costs. The raw data does not record which physical supplies a
   specific item consumed, so exact per-item costing is not recoverable;
   the design documents the allocation instead of pretending otherwise.
7. **Dimensions are conformed and boring on purpose.** `locations`,
   `products`, and `supplies` marts are thin, documented passes over staging
   so facts and semantic models reference one conformed dimension each,
   rather than every consumer joining staging directly.

## 6. Testing and documentation strategy

- **Schema tests in YAML** on the models that carry risk: uniqueness and
  not-null on primary keys (e.g. `order_id` on `orders`, the composite
  entity keys in the semantic models), plus value tests declared via
  `data_tests` blocks in the marts' YAML (8 `data_tests` blocks across
  `orders`, `order_items`, and `customers`).
- **dbt unit tests** for the two models whose logic is genuinely
  computational rather than declarative:
  `test_order_items_compute_to_bools_correctly` (item counts → order-level
  food/drink booleans in `orders`) and `test_supply_costs_sum_correctly`
  (the per-product supply-cost rollup in `order_items`). These are the two
  places a silent logic error would corrupt money numbers.
- **Documentation is in the YAML, next to the code:** every model and the
  columns that matter carry `description`s, sources are described in
  `__sources.yml`, and measures/metrics carry their own descriptions and
  labels in the semantic layer — so dbt docs and the semantic layer tell
  the same story.
- **Linting:** SQLFluff configuration and a pre-commit config are committed
  at the project root so style is enforced before code lands.

## 7. Known limitations

- **Full-refresh builds.** Staging views and mart tables rebuild in full;
  there are no incremental models. Correct and simple at this data volume;
  `orders`/`order_items` would be the first incremental candidates.
- **Current-state dimensions only.** There is no slowly-changing-dimension
  handling: if a store's tax rate or a product's price changes, history is
  restated at the new value. The raw sources carry no effective-dating to
  do better with.
- **Cost allocation, not cost measurement** — see decision 6. Gross profit
  is right in total per product, approximate per individual item.
- **No CI in this repository.** Tests run locally via dbt; wiring
  `dbt build` into CI on every pull request is the obvious next step.
