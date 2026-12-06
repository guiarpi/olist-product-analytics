**Part 4 of 6 in the [Olist data portfolio](https://guiarpi.github.io/olist-portfolio/)** · [Platform](https://github.com/guiarpi/olist-data-platform) → [Governance](https://github.com/guiarpi/olist-data-governance) → [Business case](https://github.com/guiarpi/olist-business-case) → **Product analytics** → Power BI (in progress) → [Overview](https://guiarpi.github.io/olist-portfolio/)

# olist-product-analytics

Product analytics on the [Olist Brazilian e-commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce):
- customer segmentation
- engagement and retention
- the design of an A/B test
- regional delivery health

It runs on the marts built by [olist-data-platform](https://github.com/guiarpi/olist-data-platform)
(dbt + DuckDB). Every notebook is executed and committed with its outputs, so you can read the results
on GitHub without running anything.

## Notebooks

| Notebook | Question | Methods |
|---|---|---|
| [01-customer-segmentation](01-customer-segmentation.ipynb) | Who holds the value, and does a bad first experience stop customers coming back? | RFM segments (repeat vs one-time first), two-proportion tests with CIs, opportunity sizing |
| [02-engagement-metrics](02-engagement-metrics.ipynb) | How often do customers come back, and when? | Monthly active buyers, repeat rate, time between orders, monthly cohort retention |
| [03-experiment-design](03-experiment-design.ipynb) | How would we test a second-order nudge, and can we afford to? | Forward-looking baseline, MDE from break-even, power analysis, hash-based randomisation, SRM check, CI-based decision rule |
| [04-geographic-analysis](04-geographic-analysis.ipynb) | Where does delivery break, and why? | Order-weighted state metrics, weighted correlations, seller footprint, priority matrix |

## Key findings

**Customers (01, 02)**
- **97% of customers buy once.** Repeat buyers are 2,801 people: 3.0% of customers and 5.6% of spend.
  Only 2.16% ordered on two separate days, and orders per active buyer is 1.01 in every month.
- **The value sits with one-time buyers.** `recent_one_time` holds 38.5% of all spend and
  `lapsed_high_value` 27.5%. The sharpest target is 14,413 recent, high-spend one-time buyers.
- **A bad first experience isn't why they don't return.** A late first order goes with a 90-day return rate
  of 1.02% vs 1.32%, and a 1–2 star first review with 1.02% vs 1.34% (95% CI −0.52 to −0.09 pp). These are
  real but small effects on a tiny base. Better delivery alone won't create repeat buyers.
- **Real returns take a median 69 days.** That excludes the 28.5% of "next orders" that are same-day split
  checkouts. 56.5% of real returns happen within 90 days. Month-1 cohort return is 0.48%, and retention stays
  flat near zero: the repeat habit never forms.

**Experiment design (03)**
- **Baseline:** 1.30% of first-time buyers place a second order within 90 days.
- **Break-even:** an extra second order is worth R$ 22.28 at an *assumed* 15% margin.
  - A reminder email breaks even at **+17%** relative lift.
  - A R$ 10 voucher needs **+113%**, because it is also paid to customers who would have ordered anyway.
- **Feasibility is the finding.** Detecting the reminder's break-even lift needs **68,202 customers**. That's
  more than today's 36,141-customer pool, or about 11 months of new first-time buyers. The brief lays out the
  options and fixes a CI-based decision rule before launch.

**Geography (04)**
- **Lateness tracks transit time, not distance as such.**
  - Actual transit time is the strongest correlate of a state's late rate (weighted r = 0.81).
  - MG and PR get about 85% of their orders from other states and are still on time (4–4.6%).
  - Outside São Paulo, states whose estimated dates leave less slack are later (r = −0.74): the promise isn't
    calibrated to the lane.
- **Six big, late states hold 41.8% of all late orders:** RJ, SC, BA, ES, PE and CE.
- **Sellers' own late rates are similar wherever they're based** (SP 7.2%, RJ 7.1%). The regional gap is in
  where orders travel to.
- **States that score late score lower** (weighted r = −0.96 between state late rate and average review).

## Definitions

These follow [olist-data-platform](https://github.com/guiarpi/olist-data-platform#metric-definitions):
- **Customer:** a real person (`customer_unique_id`).
- **GMV:** items + freight.
- **Late:** delivered on a day after the estimated date.
- **Rates are order-weighted.** The national late rate is 6.77% of delivered orders, not an average of states.
- **Second order:** a delivered order placed on a *later day* than the first. Same-day orders are split
  checkouts of one basket.

## Run it

Requires a built [olist-data-platform](https://github.com/guiarpi/olist-data-platform) checkout (`dbt build`
produces `data/olist.duckdb`). By default the notebooks look for it next to this repo; set `OLIST_DB_PATH`
to point elsewhere.

```bash
git clone https://github.com/guiarpi/olist-product-analytics.git
cd olist-product-analytics
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# execute all notebooks in place (regenerates outputs and plots/)
jupyter nbconvert --to notebook --execute --inplace 0*.ipynb
```

## Roadmap

- **CI** that executes the notebooks against the platform's sample data on every push.
- **Survival analysis** of time to second order (Kaplan-Meier), to replace the fixed 90-day window.
- **Uplift targeting:** once an experiment has run, model who responds, rather than treating every
  one-time buyer alike.
- **Lane-level delivery estimates:** predict transit time per seller-state → customer-state lane and compare
  it with Olist's promise.

## See also

[ga4-product-analytics](https://github.com/guiarpi/ga4-product-analytics): a funnel and retention study on Google's public GA4 BigQuery export.

## Olist portfolio

| Part | Repo | What it is |
|---|---|---|
| 1 | [olist-data-platform](https://github.com/guiarpi/olist-data-platform) | ELT pipeline and dbt project (DuckDB) that builds the marts |
| 2 | [olist-data-governance](https://github.com/guiarpi/olist-data-governance) | Data contracts enforced in CI, generated dictionary, quality scorecard, LGPD privacy notes |
| 3 | [olist-business-case](https://github.com/guiarpi/olist-business-case) | Seller growth case study: SQL, deck, executive summary, [live dashboard](https://guiarpi.github.io/olist-business-case/deck/dashboard.html) |
| 4 | **olist-product-analytics** (this repo) | Segmentation, engagement, A/B test design, regional delivery |
| 5 | Power BI dashboard | Power BI dashboard on the same marts (in progress) |
| 6 | [olist-portfolio](https://github.com/guiarpi/olist-portfolio) | [Landing page](https://guiarpi.github.io/olist-portfolio/): how the projects connect and what they found |

## License

Code: MIT (see [LICENSE](LICENSE)). The Olist dataset and data derived from it are under the dataset's license,
[CC BY-NC-SA 4.0](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).
