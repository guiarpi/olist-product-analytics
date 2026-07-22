# Olist Marketplace — Product Analytics

End-to-end product analytics project on the [Olist Brazilian e-commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), covering customer segmentation, engagement metrics, experiment design, and regional product health analysis.

Built on top of the data mart produced by [olist-data-platform](https://github.com/guiarpi/olist-data-platform) — a dbt + DuckDB ELT pipeline. The two repos together demonstrate the full analytics stack: raw ingestion → data modelling → business insight.

---

## What this project covers

| Notebook | Analysis | Skills demonstrated |
|---|---|---|
| `01-customer-segmentation` | RFM segmentation, lifecycle profiling, opportunity sizing | Behavioural segmentation, matplotlib, business narrative |
| `02-engagement-metrics` | Monthly active buyers, repeat purchase rate, cohort retention, stickiness | Time-series aggregation, cohort analysis, engagement metric design |
| `03-experiment-design` | A/B test design, power analysis, sample size calculation, decision criteria | Hypothesis formulation, statistical power, experiment documentation |
| `04-geographic-analysis` | Regional delivery health, supply-side coverage, priority matrix | Multi-metric scoring, geographic segmentation, prioritisation frameworks |

---

## How this complements [GA4 Funnel Analysis](https://github.com/guiarpi/funnel-analysis)

The GA4 project covers session-scoped funnels, cohort retention, device segmentation, and AI-generated briefs on BigQuery. This project covers what GA4 cannot:

| Capability | GA4 project | This project |
|---|---|---|
| Funnel analysis | ✅ | — |
| Cohort retention (time-based) | ✅ | ✅ (order-frequency dimension added) |
| User segmentation (behavioural) | — | ✅ RFM with lifecycle labels |
| Repeat purchase & stickiness | — | ✅ |
| A/B test experiment design | Identifies *what* to test | ✅ Designs *how* to test it with power analysis |
| Supply-side / seller analytics | — | ✅ |
| Geographic / regional analysis | — | ✅ |

Together the two projects cover the full product analytics skill set expected at a mid-level Product Analyst or Senior Data Analyst role.

---

## Key findings

*(Fill in once notebooks are run — structure below)*

**Customer segmentation**
- X% of customers are at-risk (previously loyal, now lapsing) — representing R$ Y in at-risk revenue
- Lost segment is Z% of customers but only W% of revenue — retention budget should prioritise at-risk, not lost
- Champions have significantly higher review scores, confirming delivery experience drives loyalty

**Engagement**
- Overall repeat purchase rate: X% (benchmark: 25–35% for mid-tier e-commerce)
- Median inter-order interval: Y days — this defines the optimal re-engagement window
- Month-1 cohort return rate: Z%

**Experiment design**
- At-risk pool of N customers supports a test with 5pp MDE at α=0.05, power=0.80
- Required sample: N per group — feasible / requires accumulation (fill in once run)

**Geographic**
- States with highest late delivery rate: [list from notebook]
- Strong negative correlation between late delivery rate and review score (r = X)
- [N] states are in the "Fix urgently" quadrant — high order volume, high late rate

---

## Setup

### Prerequisites
- Python 3.9+
- [olist-data-platform](https://github.com/guiarpi/olist-data-platform) with dbt run completed (produces `data/olist.duckdb`)

### Install dependencies

```bash
git clone https://github.com/guiarpi/olist-product-analytics.git
cd olist-product-analytics

python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
```

### Configure the DuckDB path

Each notebook has a `DB_PATH` variable at the top. Update to point at your local DuckDB file:

```python
DB_PATH = '../olist-data-platform/data/olist.duckdb'   # adjust relative path if needed
```

### Run notebooks in order

```
01-customer-segmentation.ipynb
02-engagement-metrics.ipynb
03-experiment-design.ipynb      # depends on outputs from 01 and 02
04-geographic-analysis.ipynb
```

---

## Skills demonstrated

| Area | Specifics |
|---|---|
| **Product Analytics** | RFM segmentation, cohort retention, engagement metrics, stickiness |
| **Experiment Design** | Hypothesis formulation, MDE reasoning, power analysis, decision criteria |
| **SQL** | Window functions, CTEs, percentile computation, multi-table joins in DuckDB |
| **Python** | pandas, scipy, matplotlib, seaborn |
| **Business Communication** | Opportunity sizing, priority matrices, actionable recommendations |
| **Data Engineering** | Queries dbt-modelled mart layer — end-to-end stack awareness |

---

## Related projects

- [olist-data-platform](https://github.com/guiarpi/olist-data-platform) — ELT pipeline + dbt models that power this analysis
- [funnel-analysis](https://github.com/guiarpi/funnel-analysis) — GA4 BigQuery funnel analysis with cohort retention and AI product brief
- [Fraud Detection](https://github.com/guiarpi/Fraud-Detection) — rule-based + ML fraud detection pipeline
