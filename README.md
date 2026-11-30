# SaaS Analytics

[![dbt CD](https://github.com/AnilaJG/saas-analytics/actions/workflows/cd.yml/badge.svg?branch=main)](https://github.com/AnilaJG/saas-analytics/actions/workflows/cd.yml)

A dbt project that models subscription billing data in Snowflake and produces the standard SaaS metrics: MRR and ARR, MRR movements, revenue retention, churn and cohort retention.

## Overview

The project takes three raw tables (customers, subscriptions and invoices) and builds them up through staging, intermediate and mart layers. The marts answer the questions a SaaS finance or growth team asks every month: how much recurring revenue there is, how it changed since last month, and how many customers are being kept.

As of 31 October 2026, the last date in the data, MRR is $23,757.50 (ARR $285,090) from 90 paying customers.

The project has 11 models, 79 tests and 3 seeds. Changes go through pull requests. GitHub Actions builds and tests every pull request before it can be merged, and deploys to production after each merge.

## Tech stack

- dbt (Fusion engine)
- Snowflake
- GitHub Actions

## Data

The three seed files contain synthetic data from January 2024 to October 2026.

| Seed | Rows | Description |
|---|---|---|
| `customers` | 130 | One row per customer: signup date and the plan chosen at signup |
| `subscriptions` | 147 | One row per subscription: monthly recurring revenue, billing interval, start and end dates |
| `invoices` | 1,118 | One row per invoice: amount due, amount paid, status and dates |

Of the 130 customers, 114 have at least one subscription and 16 never subscribed. 117 subscriptions are billed monthly and 30 annually. Customers upgrade, downgrade, cancel and sometimes return. About 3.5% of invoices are failed payments.

### Conventions used in the data

- The reporting date is a dbt variable, `as_of_date`, set to 2026-10-31 in `dbt_project.yml`. No model uses `current_date()`, so results do not change from day to day.
- A subscription is active on a given day if its `start_date` is on or before that day and its `end_date` is empty or after that day.
- `mrr_amount` is the monthly recurring revenue of a subscription. Annual subscriptions are invoiced once a year for 12 times that amount. In this dataset, annual plans are priced 10% below monthly plans.
- MRR is calculated from subscriptions, not invoices. Invoices are used for billing and collections only. There is no proration.
- A plan change ends the old subscription and starts a new one on the same day, so a canceled subscription does not always mean a churned customer. Churn is measured per customer: the customer's MRR falls to zero.

## Models

| Layer | Model | Grain | Description |
|---|---|---|---|
| Staging | `stg_customers` | customer | Typed and renamed customers seed |
| Staging | `stg_subscriptions` | subscription | Typed and renamed subscriptions seed |
| Staging | `stg_invoices` | invoice | Typed and renamed invoices seed |
| Intermediate | `int_customer_metrics` | customer | Subscription count, lifetime billing totals and customer status as of `as_of_date` |
| Intermediate | `int_invoice_payments` | invoice | Invoices with customer details, unpaid balance and payment status |
| Intermediate | `int_customer_mrr_monthly` | customer, month | Month-end MRR and its change from the previous month (new, expansion, contraction, churn, reactivation) |
| Marts | `dim_customers` | customer | Customer profile, billing totals and status (active, churned or prospect) |
| Marts | `fct_invoices` | invoice | Billing amounts, dates and payment status |
| Marts | `fct_mrr_monthly` | customer, month | MRR and MRR movements, with an `is_paying` flag |
| Marts | `rpt_saas_metrics_monthly` | month | MRR, ARR, paying customers, ARPA, retention and churn |
| Marts | `rpt_cohort_retention` | signup quarter, months since start | Share of each cohort still paying |

The month-by-month logic lives in `int_customer_mrr_monthly`. For each customer and month it adds up the MRR of the subscriptions active on the last day of the month, then compares it with the previous month to label the change. The marts are thin selects and aggregations on top of it.

## Metric definitions

All metrics are in `rpt_saas_metrics_monthly`, one row per month. Retention and churn rates are ratios, so 1.0 means 100%.

| Metric | Definition |
|---|---|
| MRR | Sum of `mrr_amount` for subscriptions active on the last day of the month |
| ARR | MRR x 12 |
| Paying customers | Customers with MRR above 0 at the end of the month |
| ARPA | MRR divided by paying customers |
| New MRR | MRR from a customer paying for the first time |
| Reactivation MRR | MRR from a customer who paid before, stopped, and came back |
| Expansion MRR | Increase in MRR from a customer who paid in both months |
| Contraction MRR | Decrease in MRR from a customer who still pays |
| Churned MRR | Previous month's MRR from a customer whose MRR dropped to 0 |
| Net new MRR | New + reactivation + expansion - contraction - churned |
| Gross revenue retention | (Starting MRR - contraction - churned) / starting MRR. Cannot exceed 1 |
| Net revenue retention | (Starting MRR + expansion - contraction - churned) / starting MRR. Reactivation is not included |
| Logo churn rate | Customers whose MRR dropped to 0 / customers paying at the start of the month |

Starting MRR is the previous month's MRR.

`rpt_cohort_retention` groups customers by the quarter of their first paid month. For each cohort and each number of months since that first month, it shows how many customers could be observed, how many were still paying, and the share still paying. Early cohorts are small (the first has 2 customers), so their rates change a lot with a single customer.

## Testing

The project has 79 tests: 74 column-level tests (`unique`, `not_null`, `accepted_values` and `relationships`) and 5 singular tests that check the numbers add up.

| Singular test | What it checks |
|---|---|
| `assert_mrr_monthly_grain_is_unique` | Each customer has one row per month |
| `assert_mrr_movements_reconcile` | This month's MRR equals last month's MRR plus new, reactivation and expansion, minus contraction and churn |
| `assert_fct_mrr_monthly_matches_subscriptions` | MRR in the mart equals MRR calculated directly from the subscriptions |
| `assert_saas_metrics_net_new_adds_up` | Net new MRR summed over all months equals the latest month's MRR |
| `assert_cohorts_cover_all_paying_customers` | The customers across all cohorts equal the customers who ever paid |

## CI/CD

Three environments, each in its own Snowflake database:

| Environment | Database and schema | Built by | When |
|---|---|---|---|
| Development | `SAAS_ANALYTICS_DEV` | The developer, locally | On demand |
| CI | `SAAS_ANALYTICS_CI`, schema `dbt_pr_<number>` | GitHub Actions (`ci.yml`) | On every pull request to `main` |
| Production | `SAAS_ANALYTICS_PROD`, schema `ANALYTICS` | GitHub Actions (`cd.yml`) | On every push to `main` |

- **CI:** installs dbt, connects to Snowflake with a key pair, and runs `dbt build` into a schema named after the pull request. A pull request cannot be merged until this check passes.
- **CD:** after a merge, runs `dbt build --target prod`, which rebuilds production from `main`.
- **Access:** CI and production use separate Snowflake roles and warehouses. The CI role can only write to the CI database, and the production role can only write to the production database.
- **Branch protection:** `main` requires a pull request and a passing CI check. Direct pushes are blocked.
- **Secrets:** the Snowflake account, user and private key are stored as GitHub Actions secrets.
- **Profile:** `ci/profiles.yml` holds the connection profiles used by both workflows. It reads credentials from environment variables.

## Repository structure

```
.github/workflows/   CI and CD workflows
ci/                  dbt profile used by GitHub Actions
models/
  staging/
  intermediate/
  marts/
seeds/               Source data (CSV)
tests/               Singular tests
dbt_project.yml
```

## Running the project

You need a Snowflake account and dbt installed. Create a profile named `saas_analytics` in `~/.dbt/profiles.yml`:

```yaml
saas_analytics:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: <account>
      user: <user>
      password: <password>
      role: <role>
      database: <database>
      warehouse: <warehouse>
      schema: <schema>
      threads: 4
```

Then:

```
dbt build
```

This loads the seeds, builds all models and runs all tests.

## Results

| Month | MRR | Paying customers | Net new MRR | Net revenue retention | Gross revenue retention | Logo churn |
|---|---|---|---|---|---|---|
| Aug 2026 | $21,942.40 | 85 | -$4.90 | 96.8% | 96.8% | 5.9% |
| Oct 2026 | $23,757.50 | 90 | $1,717.10 | 102.5% | 100.0% | 0.0% |

In the cohort table, the 8 customers who first paid in Q3 2024 show 87.5% still paying one month after they started, and the same 87.5% after twelve months.

## Limitations

- The data is synthetic, and the first cohorts are small.
- There is no marketing or sales spend, so customer acquisition cost and LTV:CAC cannot be calculated.
- Invoices are not prorated, and annual billing is simplified.
- The seeds stand in for a source system. In a real warehouse, the raw tables would be declared as dbt sources.
- All layers are built into one schema in production.
