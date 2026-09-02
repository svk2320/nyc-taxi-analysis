# NYC Yellow Taxi Analytics (January 2024)

![Python](https://img.shields.io/badge/Python-3.11-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Warehouse-336791)
![dbt](https://img.shields.io/badge/dbt-core-orange)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-red)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811)
![SciPy](https://img.shields.io/badge/SciPy-Statistics-8CAAE6)

> End-to-end analytics pipeline on ~2.96M NYC Yellow Taxi trip records — SQL-based cleaning with zero Python memory overhead, dbt-modeled staging/marts, statistical hypothesis testing, and a Power BI dashboard surfacing demand, revenue, and tipping patterns.

---

## Project Objective

This project builds a production-style analytics pipeline for NYC Yellow Taxi trip data using a layered data engineering approach (PostgreSQL → dbt → BI).

The primary objective is to transform ~2.96M raw trip records into reliable, analytics-ready datasets using SQL-first processing, and then use statistical analysis and BI modeling to uncover demand patterns, revenue drivers, tipping behavior, and operational inefficiencies.

Unlike traditional notebook-only analysis, this project emphasizes:

- database-first cleaning (zero-RAM SQL filtering inside PostgreSQL)
- modular transformation using dbt (staging + marts)
- dual-layer data validation (raw assumption tests + dbt schema tests)
- BI-optimized modeling for fast dashboard performance
- statistical validation of business insights using hypothesis testing

The final goal is to support data-driven decisions for driver positioning, revenue optimization, and demand forecasting using reproducible and auditable data pipelines.

---

## Quick Summary

|                 |                                                                                                 |
| --------------- | ----------------------------------------------------------------------------------------------- |
| 📊 **Dataset**  | NYC TLC Yellow Taxi Trip Records — January 2024                                                 |
| 🏢 **Scope**    | 2,964,624 raw trips · 2,713,563 cleaned trips · 265 taxi zones · ~91.5% retained after cleaning |
| ⚙️ **Stack**    | PostgreSQL · dbt-core · SQLAlchemy · Python · Power BI                                          |
| 🧠 **Analysis** | Revenue & demand trends · zone performance · tip behavior · hypothesis testing                  |
| 📈 **Output**   | 5-page Power BI dashboard · 3 dbt marts · 7 analysis notebooks                                  |

> Built as a production-style analytics pipeline simulating real taxi operations intelligence system with layered validation, dbt modeling, and BI delivery.

---

## 📏 Project Scale

| Metric               | Value     |
| -------------------- | --------- |
| Raw trip records     | 2,964,624 |
| Cleaned trip records | 2,713,563 |
| Retention rate       | ~91.5%    |
| Taxi zones           | 265       |
| dbt models           | 4         |
| dbt schema tests     | 14        |
| Assumption tests     | 29        |
| Analytical marts     | 3         |
| Power BI pages       | 5         |
| Analysis notebooks   | 7         |

---

## 🏗️ Architecture

```text
   Source
   (NYC TLC — Parquet + CSV)
                 │
                 ▼
   PostgreSQL Raw Layer
   (trips_raw, taxi_zones)
                 │
                 ▼
   Assumption Testing
   (assumption_test.py)
                 │
                 ▼
   SQL Cleaning Layer
   (clean.py → trips_clean)
                 │
                 ▼
   dbt Staging Layer
   (stg_trips — view)
                 │
                 ▼
   dbt Mart Layer
   (mart_* — tables)
                 │
                 ▼
   Power BI Desktop
   (.pbix dashboard)
```

**Pipeline sequence**

```text
load_raw.py → assumption_test.py → clean.py → dbt run → dbt test → Power BI refresh
```

---

## 📌 Quick Navigation

- 🎯 [What This Project Demonstrates](#-what-this-project-demonstrates)
- 💡 [Key Insights](#-key-insights)
- 📊 [Key Outcomes](#-key-outcomes)
- 🚀 [Impact](#-impact)
- 🖼️ [Dashboard Preview](#-dashboard-preview)
- ▶️ [Pipeline Overview](#-pipeline-overview)
- ⚙️ [Tech Stack](#-tech-stack)
- 📂 [Repository Structure](#-repository-structure)
- 🚀 [Setup](#-setup--running-the-pipeline)
- 📄 [Documentation](#-documentation)
- 🔍 [How to Explore This Project](#-how-to-explore-this-project)

---

## 🎯 What This Project Demonstrates

- Designed an end-to-end analytics pipeline across ingestion, SQL-based validation, dbt modeling, and BI delivery
- Built a zero-RAM cleaning layer that filters ~2.96M rows entirely inside PostgreSQL via a single `CREATE TABLE AS SELECT`
- Authored 29 standalone assumption tests against raw data and 14 dbt schema tests against transformed data — two independent validation layers
- Modeled 3 BI-ready dbt marts using window functions (running totals, ranking, zone-relative comparisons)
- Performed statistical validation of fare and distance patterns using Pearson correlation, Shapiro-Wilk normality testing, and Welch's t-test
- Delivered a 5-page Power BI dashboard built entirely on pre-aggregated marts, keeping dashboard query volume in the thousands of rows instead of millions

---

> For the business problem, findings, and recommendations, see the [root README](../README.md). This document covers technical implementation only.

---

## 💡 Key Insights

1. **Demand swings more than 5× between peak and trough** — the evening peak generates over five times the trip volume of the early-morning quiet hours (~4–5 AM).
2. **Manhattan dominates Yellow Taxi activity** — it accounts for the overwhelming majority of both pickups and revenue, with Queens a distant second driven largely by JFK and LaGuardia airport traffic.
3. **Airport trips are a statistically distinct, higher-value segment** — they run longer, cost more, and tip better than regular trips; Welch's t-test confirms the fare premium is significant (p < 0.05).
4. **Speed and demand move inversely by hour** — the busiest hours are also the slowest (most congested), directly affecting driver revenue per hour worked.
5. **Fare and distance distributions are right-skewed and non-normal** (Shapiro-Wilk, p < 0.05) — median and percentile metrics are more reliable than averages for benchmarking.
6. **Tip data only reflects credit card trips** — cash tips are not captured by the TLC system, so all tip-percentage analysis is implicitly credit-card-only.
7. **High-volume zones are not always high-revenue zones** — some zones earn more revenue than their pickup rank predicts (longer/airport routes), while others are high-volume but lower fare per trip.

---

## 📊 Key Outcomes

- Built an end-to-end analytics pipeline processing ~2.96M raw trip records with zero Python memory overhead during cleaning
- Implemented 29 standalone assumption tests + 14 dbt schema tests, validating data at both the raw and transformed layers
- Designed 3 pre-aggregated dbt marts (hourly trips, zone performance, tip analysis) purpose-built for BI consumption
- Ran 7 sequential Jupyter notebooks covering profiling, cleaning validation, revenue, time, zone, tip, and statistical analysis
- Confirmed the airport fare premium and distance non-normality using SciPy hypothesis tests
- Delivered a 5-page Power BI dashboard connected directly to the dbt mart tables

---

## 🚀 Impact

This project simulates a real Yellow Taxi operations analytics platform, enabling:

- **Driver positioning strategy** — evidence-based guidance on when and where to position ahead of demand spikes
- **Revenue segmentation** — treating airport trips as a distinct, higher-value segment for shift planning
- **Zone-level benchmarking** — separating high-volume zones from high-revenue zones to guide wait-vs-move decisions
- **Tipping behavior insight** — zone- and time-relative tip benchmarks (`mart_tip_analysis`) for driver incentive design
- **Data-quality-aware decision-making** — every metric is traceable to a documented cleaning rule, avoiding silent bias from unvalidated raw data

---

> Recommendations are in the [root README](../README.md#so-what-should-the-fleet-actually-do).

---

## 🖼️ Dashboard Preview

The Power BI dashboard covers 5 pages, built on the three dbt mart tables:

![Revenue Overview](dashboard/images/01_revenue_overview.png)
_01 — Revenue Overview: Total trips, total revenue, average fare/tip, airport trip share_

![Time Patterns](dashboard/images/02_time_patterns.png)
_02 — Time Patterns: Hourly demand curve, running cumulative revenue, peak vs. quiet hour_

![Zone Analysis](dashboard/images/03_zone_analysis.png)
_03 — Zone Analysis: Top zones by pickups and revenue, revenue rank vs. pickup rank_

![Tip Analysis](dashboard/images/04_tip_analysis.png)
_04 — Tip Analysis: Tip percentage by hour, payment type, and zone, vs. zone average_

![Statistical Summary](dashboard/images/05_statistical_summary.png)
_05 — Statistical Summary: Percentile benchmarks, correlation highlights, airport fare premium_

> Dashboard files: `dashboard/nyc-taxi-analysis.pbix` (workbook) · `dashboard/nyc-taxi-analysis.pbit` (template) · `dashboard/nyc-taxi-analysis.pdf` (static export) · screenshots in `dashboard/images/`

---

## ▶️ Pipeline Overview

End-to-end pipeline from raw NYC TLC Parquet/CSV data through PostgreSQL, dbt, and Power BI. There is no orchestration tool — each stage runs as a sequential Python or dbt CLI command.

See the Architecture section above for the full data flow.

---

## ⚙️ Tech Stack

| Layer                     | Tool                                                                   |
| ------------------------- | ---------------------------------------------------------------------- |
| Database                  | PostgreSQL — single warehouse for raw, clean, staging, and mart tables |
| Transformation            | dbt-core + dbt-postgres — staging and mart layer, schema testing       |
| ORM / DB Driver           | SQLAlchemy — Python ↔ PostgreSQL connection layer                      |
| Data Loading              | pandas — Parquet/CSV ingestion via `to_sql`                            |
| Statistical Analysis      | SciPy — Pearson correlation, Shapiro-Wilk, Welch's t-test              |
| Visualization (Notebooks) | Plotly Express / Graph Objects                                         |
| Visualization (Dashboard) | Power BI Desktop — 5-page reporting dashboard                          |
| Environment               | Conda                                                                  |

Full design rationale → [`docs/architecture_report.md`](docs/architecture_report.md)

---

## 🧠 Skills Demonstrated

- Designing zero-RAM SQL cleaning pipelines that filter multi-million-row datasets entirely inside the database
- Two-layer data validation strategy — assumption testing on raw data, dbt schema testing on transformed data
- dbt modeling with `source()`/`ref()` lineage, view vs. table materialization strategy, and window-function-driven marts
- Statistical hypothesis testing for business decision-making (Pearson correlation, Shapiro-Wilk, Welch's t-test)
- Optimizing BI performance using pre-aggregated marts (Power BI reads thousands of rows, never millions)
- Reproducible, deterministic SQL-based cleaning with no imputation — invalid records are filtered, not corrected

---

## 📂 Repository Structure

```
nyc-taxi-analysis/
│
├── .env                          ← PostgreSQL connection config
├── environment.yml               ← Conda environment definition
├── requirements.txt              ← pip dependencies
├── Makefile                      ← command shortcuts
│
├── data/
│   ├── yellow_tripdata_2024-01.parquet   ← NYC TLC raw trip data
│   └── taxi_zone_lookup.csv              ← NYC TLC zone reference table
│
├── src/
│   ├── config.py                 ← get_engine() / get_default_engine() — SQLAlchemy connections
│   ├── ingest/load_raw.py        ← Loads Parquet + CSV into PostgreSQL (trips_raw, taxi_zones)
│   ├── preprocess/clean.py       ← Single CREATE TABLE AS SELECT → trips_clean; zone patching
│   ├── validation/assumption_test.py  ← 29 business rule tests, saves JSON log to logs/
│   └── tests/test_connection.py  ← Basic DB connectivity check
│
├── dbt/nyc_taxi/
│   ├── dbt_project.yml           ← Staging: view | Marts: table
│   ├── models/
│   │   ├── staging/
│   │   │   ├── sources.yml       ← Declares trips_clean, taxi_zones as sources
│   │   │   ├── stg_trips.sql     ← Renames columns from trips_clean
│   │   │   └── stg_trips.yml     ← 5 not_null tests + 1 accepted_values test
│   │   └── marts/
│   │       ├── mart_hourly_trips.sql       ← Hourly volume/revenue + running total
│   │       ├── mart_zone_performance.sql   ← Zone-level pickups/revenue + rankings
│   │       ├── mart_tip_analysis.sql       ← Tip behavior by hour/day/payment/zone
│   │       └── marts.yml                   ← not_null + unique tests
│   └── target/                   ← dbt-generated compiled SQL, docs, manifest
│
├── notebooks/
│   ├── 00_explore.ipynb
│   ├── 01_profile.ipynb
│   ├── 02_cleaning.ipynb
│   ├── 03_revenue_analysis.ipynb
│   ├── 04_time_analysis.ipynb
│   ├── 05_zone_analysis.ipynb
│   ├── 06_tip_analysis.ipynb
│   └── 07_statistical_analysis.ipynb
│
├── logs/
│   └── assumption_tests/         ← JSON run logs from validation/assumption_test.py
│
├── dashboard/
│   ├── nyc-taxi-analysis.pbix    ← Power BI workbook
│   ├── nyc-taxi-analysis.pbit    ← Power BI template (no embedded data)
│   ├── nyc-taxi-analysis.pdf     ← Static dashboard export
│   ├── dashboard notes.txt
│   └── images/                   ← 5 dashboard page screenshots
│
├── annotations/                  ← dbt learning summary, Power BI guide, project notes
│
└── docs/
    ├── requirements.md
    ├── technical_overview.md
    ├── architecture_report.md
    ├── business_insights_report.md
    ├── data_dictionary_report.md
    └── data_quality_report.md
```

---

## 🚀 Setup & Running the Pipeline

**Prerequisites:** Python 3.11 (Miniconda) · PostgreSQL · Power BI Desktop

```bash
git clone https://github.com/<your-username>/nyc-taxi-analysis.git
cd nyc-taxi-analysis
conda env create -f environment.yml
conda activate nyc-taxi
cp .env.example .env                    # add PostgreSQL credentials

# 1. Load raw data into PostgreSQL
python -m src.ingest.load_raw

# 2. Validate raw data against 29 business rules
python -m src.validation.assumption_test

# 3. Clean data (single SQL pass, builds trips_clean)
python -m src.preprocess.clean

# 4. Build and test the dbt staging + mart layer
cd dbt/nyc_taxi
dbt run
dbt test
dbt docs generate     # optional — view lineage graph

# 5. Open notebooks/*.ipynb for statistical analysis,
#    or refresh nyc-taxi-analysis.pbix in Power BI Desktop
```

There is no single entry-point command — each stage is run independently in sequence, which is appropriate at this project's scale (single monthly dataset, no scheduled re-runs).

---

## 📄 Documentation

| Document                                               | Description                                                                           |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| [Requirements](docs/requirements.md)                   | Stakeholder ask, scope boundaries, and success criteria defined before analysis began |
| [Architecture](docs/architecture_report.md)            | End-to-end data flow, layered table design, design decisions                          |
| [Data Dictionary](docs/data_dictionary_report.md)      | Every column across raw, cleaned, staging, and mart tables                            |
| [Data Quality](docs/data_quality_report.md)            | Null analysis, cleaning rules, 29 assumption test results, known issues               |
| [Business Questions](docs/business_insights_report.md) | 27 analytical findings mapped to notebooks and statistical tests                      |

---

## 🔍 How to Explore This Project

1. **Read `docs/requirements.md`** — the stakeholder ask and scope agreed before analysis began
2. **Start with Key Insights** — business findings at a glance
3. **Read `docs/business_insights_report.md`** — 27 findings with statistical evidence and interpretation
4. **Open `notebooks/03` → `07`** — revenue, time, zone, tip, and statistical analysis in full
5. **Review `dbt/nyc_taxi/models/`** — staging and mart modeling logic
6. **Open the Power BI dashboard** (`dashboard/nyc-taxi-analysis.pbix`) — final BI output

---

## Data Sources

| Dataset                                     | Source                                                                                   |
| ------------------------------------------- | ---------------------------------------------------------------------------------------- |
| NYC TLC Yellow Taxi Trip Records (Jan 2024) | [NYC TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) |
| NYC TLC Taxi Zone Lookup Table              | [NYC TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) |

---

## Lessons Learned

- **SQL-side filtering eliminates the memory ceiling that pandas-based cleaning runs into** — a single `CREATE TABLE AS SELECT` filters ~2.96M rows with Python's memory footprint staying flat
- **Two independent validation layers catch different failure classes** — assumption tests answer "is the raw data trustworthy?" while dbt schema tests answer "did the transformation preserve its invariants?"
- **No imputation is the safer default for financial data** — filtering invalid rows rather than guessing values avoids quietly biasing revenue and tipping metrics
- **Pre-aggregating to mart tables before connecting a BI tool is what actually makes dashboards fast** — Power BI reads thousands of rows across 3 marts, never the 2,713,563-row trip grain
- **Median and percentile metrics tell a more honest story than averages** for right-skewed fare and distance data
- **A dataset without a unique row identifier forces pragmatic tradeoffs** — composite-key duplicate detection can flag but not safely resolve ambiguous duplicates

---

<details>
<summary>🔧 Extension Opportunities</summary>

- Extend the analysis window beyond a single month to study seasonal and year-over-year demand trends
- Add a weather data join to test correlation between precipitation/temperature and trip demand or duration
- Build a demand-forecasting model (e.g. Prophet or gradient boosting) on the hourly mart for short-term positioning predictions
- Introduce a lightweight orchestration layer (cron or Airflow) for recurring monthly TLC data drops
- Resolve duplicate-row ambiguity by sourcing or reconstructing a unique trip identifier where TLC metadata allows

</details>

---

## Notes on Repository Scope

This repository contains the dbt models, notebooks, and full documentation for this project.

The following are intentionally excluded from this public repository:

- **Pipeline scripts** (`src/ingest`, `src/preprocess`, `src/validation`) — kept private; the logic, design decisions, and results they produce are fully documented in [`docs/architecture_report.md`](docs/architecture_report.md) and [`docs/data_quality_report.md`](docs/data_quality_report.md)
- **Raw data files** (`data/*.parquet`, `data/*.csv`) — not committed due to file size and NYC TLC's data redistribution terms
- **Local environment credentials** (`.env`) — never committed for security

The dbt models, all 7 analysis notebooks, and every business/technical finding are fully available in this repository.
