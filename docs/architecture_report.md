# Architecture — NYC Yellow Taxi Analytics

> **NYC TLC Yellow Taxi Trip Records · January 2024 · End-to-End Analytics Pipeline**
> Stack: Python · PostgreSQL · dbt · Power BI

---

## 🎯 Architecture Objective

Designed to demonstrate scalable analytics engineering principles including data validation, SQL-based transformation, dbt modeling, and BI-ready mart design on a multi-million row dataset.

This architecture prioritizes reproducibility, low memory usage, and clear separation of validation, transformation, and analytics layers.

---

## Architecture Diagram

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

## Architecture Highlights

- ~2.96M raw trip records for January 2024, ~91.5% retained after cleaning
- PostgreSQL as the single warehouse for raw, cleaned, staging, and mart data
- SQL-only cleaning layer — zero Python memory overhead (`CREATE TABLE AS SELECT`)
- dbt-managed staging/mart layer with 14 schema tests, all passing
- 29 standalone assumption tests against raw data, logged to JSON per run
- 3 pre-aggregated mart tables purpose-built for Power BI consumption
- Statistical validation layer (SciPy) run separately in notebooks, outside the pipeline
- Fully reproducible via Conda environment + deterministic SQL rules

---

## Architecture Summary

Raw NYC TLC trip and zone-lookup data is loaded into PostgreSQL via pandas, profiled and validated against 29 business rules, then cleaned through a single SQL `CREATE TABLE AS SELECT` statement that filters bad records without ever loading the dataset into Python memory. dbt builds a thin staging view on top of the cleaned table and three aggregated mart tables for analysis. Jupyter notebooks query the marts directly for statistical testing and visualization, and a Power BI dashboard connects to the same mart tables for the final BI layer.

This design ensures a clear separation between validation (raw data integrity), transformation (dbt modeling), and consumption (Power BI and notebooks), while keeping compute entirely local and reproducible.

---

## Architecture Principles

- **Single source of truth** — PostgreSQL holds raw, cleaned, staging, and mart data; no data is duplicated into a separate serving database
- **SQL owns cleaning, dbt owns transformation** — `clean.py` only orchestrates one SQL statement; all downstream business logic (renaming, aggregation, ranking) lives in dbt
- **Zero-RAM filtering** — cleaning is expressed entirely as a `WHERE` clause executed inside Postgres; Python never holds the 3M-row dataset in memory
- **No imputation** — invalid records are filtered, never corrected; this avoids introducing assumed values into a financial dataset
- **Validate before and after transformation** — assumption tests run against raw data pre-cleaning; dbt schema tests run against staging/marts post-transformation
- **Analytical marts optimized for BI** — each mart is pre-aggregated at the grain a specific business question needs, keeping Power BI queries fast
- **Reproducible environment** — Conda `environment.yml` pins dependencies; all cleaning rules are deterministic SQL, not manual edits

---

## Overview

This project is an end-to-end analytics pipeline covering ~2.96 million NYC Yellow Taxi trip records for January 2024. Raw Parquet and CSV data is ingested into PostgreSQL, validated against business rules, cleaned via a single deterministic SQL pass, and transformed through a dbt-managed staging and mart layer. Statistical analysis runs in Jupyter notebooks against the mart tables, and a Power BI dashboard provides the final reporting layer. There is no orchestration tool or containerization — the pipeline is run as a sequence of Python and dbt commands from the command line.

---

## Tech Stack

| Layer                     | Tool                           | Role                                                      |
| ------------------------- | ------------------------------ | --------------------------------------------------------- |
| Language                  | Python                         | Ingestion, cleaning orchestration, validation, notebooks  |
| Database                  | PostgreSQL                     | Single warehouse for raw, clean, staging, and mart tables |
| Transformation            | dbt-core + dbt-postgres        | Staging and mart layer, schema testing                    |
| ORM / DB Driver           | SQLAlchemy                     | Python ↔ PostgreSQL connection layer                      |
| Data Loading              | pandas                         | Parquet/CSV ingestion into PostgreSQL via `to_sql`        |
| Statistical Analysis      | SciPy                          | Pearson correlation, Shapiro-Wilk, Welch's t-test         |
| Visualization (Notebooks) | Plotly Express / Graph Objects | Exploratory and statistical charts                        |
| Visualization (Dashboard) | Power BI Desktop               | Final 5-page reporting dashboard                          |
| Environment               | Conda                          | Local development environment                             |

---

## Scale

| Metric               | Value        |
| -------------------- | ------------ |
| Raw Trip Records     | 2,964,624    |
| Cleaned Trip Records | 2,713,563    |
| Retention Rate       | ~91.5%       |
| Taxi Zones           | 265          |
| Period Covered       | January 2024 |
| Mart Tables          | 3            |
| dbt Schema Tests     | 14           |
| Assumption Tests     | 29           |

---

## Data Quality Results

| Check                                             | Result                                                                                 |
| ------------------------------------------------- | -------------------------------------------------------------------------------------- |
| PULocationID / DOLocationID referential integrity | 100% (0 broken FKs)                                                                    |
| Null LocationID / Borough / Zone / service_zone   | 0 (after patch)                                                                        |
| Duplicate LocationID (taxi_zones)                 | 0                                                                                      |
| payment_type outside accepted range (0–6)         | 0                                                                                      |
| Fully duplicate trip rows                         | 413 (0.014% — WARN, not dropped)                                                       |
| Assumption Tests                                  | 9 Pass / 9 Fail / 1 Warn (failures are expected raw-data issues, resolved by cleaning) |
| dbt Schema Tests                                  | 14 Pass / 0 Fail                                                                       |

> Note: the 9 "FAIL" results in assumption testing are not pipeline defects — they are the expected discovery of dirty raw data (negative fares, null passenger counts, etc.) that the cleaning layer subsequently filters out. See the Data Quality Documentation report for full detail.

---

## Data Modeling Strategy

The warehouse follows a layered analytics architecture, entirely within a single PostgreSQL database:

| Layer              | Tables                    | Description                                                         |
| ------------------ | ------------------------- | ------------------------------------------------------------------- |
| Raw Layer          | `trips_raw`, `taxi_zones` | Raw ingested data — no transformations                              |
| Cleaned Layer      | `trips_clean`             | SQL-filtered, derived-column-enriched table (Python-built, not dbt) |
| Staging Layer      | `stg_trips`               | dbt view — renamed columns, standardized interface for marts        |
| Presentation Layer | `mart_*`                  | dbt tables — pre-aggregated, BI-ready                               |

Unlike a star-schema project with separate dimension and fact tables, this pipeline uses a single denormalized cleaned table (`trips_clean`) with zone names joined in directly via `LEFT JOIN`. This is appropriate at this scale (2,713,563 rows, one dataset) — a full dimensional model would add join complexity without a performance or modeling benefit here.

---

## High-Level Data Flow

```
NYC TLC Open Data
  (Yellow Taxi Parquet · Zone Lookup CSV)
         │
         │  src/ingest/load_raw.py  (pandas → to_sql, chunksize=50000)
         ▼
   PostgreSQL          ← trips_raw (2,964,624 rows), taxi_zones (265 rows)
         │
         │  src/validation/assumption_test.py
         ▼
   Validation Log       ← logs/assumption_tests/run_*.json (29 checks)
         │
         │  src/preprocess/clean.py  (single CREATE TABLE AS SELECT)
         ▼
   PostgreSQL          ← trips_clean (~2.6–2.71M rows, derived columns added)
         │
         │  dbt staging layer
         ▼
   PostgreSQL          ← stg_trips (view — renamed, standardized columns)
         │
         │  dbt marts layer
         ▼
   PostgreSQL          ← mart_hourly_trips, mart_zone_performance, mart_tip_analysis
         │
         ├──────────────────────────────┐
         ▼                              ▼
   Jupyter Notebooks              Power BI Desktop
   (statistical testing,          (5-page dashboard,
    Plotly visualizations)         imported/refreshed from marts)
```

---

## Data Sources

| Source                                       | Format  | Table Created | Notes                                                                       |
| -------------------------------------------- | ------- | ------------- | --------------------------------------------------------------------------- |
| NYC TLC — Yellow Taxi Trip Records, Jan 2024 | Parquet | `trips_raw`   | 2,964,624 rows; loaded in 50,000-row chunks                                 |
| NYC TLC — Taxi Zone Lookup                   | CSV     | `taxi_zones`  | 265 zones; LocationIDs 264/265 are TLC placeholders, patched to `'Unknown'` |

---

## Ingestion Layer (`src/ingest/load_raw.py`)

The trip Parquet file is loaded via pandas (`pd.read_parquet`) and written to PostgreSQL with `to_sql(..., chunksize=50000)` to bound memory use during the write. The zone lookup CSV is small enough to load in a single `to_sql` call. The script first checks for and creates the target database (`nyc_taxi_db`) if it does not already exist, using a separate "default" engine connection so the create-database statement is not run inside a transaction block.

Raw tables are not transformed at this stage — `trips_raw` and `taxi_zones` are loaded as-is, including all known data quality issues (negative fares, stale timestamps, null passenger counts).

---

## Validation Layer (`src/validation/assumption_test.py`)

Before any cleaning happens, 29 business-rule checks run directly against `trips_raw` and `taxi_zones` over a live PostgreSQL connection (SQLAlchemy `text()` queries). Checks are grouped into sections: date range, fare/amount sign and zero checks, passenger count completeness, distance range, zone referential integrity, taxi zone table integrity, payment type domain, and duplicate detection.

Each check is logged with a PASS/FAIL/WARN/INFO status and saved to a timestamped JSON file under `logs/assumption_tests/`. This script never writes to the database — it is purely observational, mirroring what a tool like Great Expectations or Soda would do in a more mature setup.

**Result of the most recent run:** 9 PASS, 9 FAIL, 1 WARN, plus informational stats (row counts, date range, averages). The 9 failures are the expected discovery of the data quality issues that `clean.py` subsequently filters — they confirm the raw data is dirty, not that the pipeline is broken.

---

## Cleaning Layer (`src/preprocess/clean.py`)

`trips_clean` is built with a single `CREATE TABLE AS SELECT` statement executed entirely inside PostgreSQL — no row of trip data is ever loaded into Python memory during cleaning. This is the key design decision behind the "zero RAM" claim: filtering, derived-column computation, and zone-name joins all happen in one SQL pass.

**Filtering rules applied in the `WHERE` clause:**

| Rule                                   | Rationale                                                                                    |
| -------------------------------------- | -------------------------------------------------------------------------------------------- |
| `tpep_pickup_datetime` within Jan 2024 | Excludes 18 stale/out-of-window timestamp records                                            |
| `fare_amount > 0`                      | Excludes negative and zero fares (non-positive is not a valid metered charge)                |
| `total_amount > 0`                     | Excludes negative totals                                                                     |
| `tip_amount >= 0`                      | Tips are non-negative by definition                                                          |
| `passenger_count IS NOT NULL AND > 0`  | Null/zero occupancy is unusable for passenger-level analysis                                 |
| `trip_distance > 0 AND <= 200`         | Excludes zero-distance meter errors and GPS-rollover outliers (max raw value: 312,722 miles) |
| `trip_duration_min BETWEEN 1 AND 300`  | Excludes instant trips and trips over 5 hours                                                |
| `speed_mph <= 100`                     | Excludes physically implausible speeds for NYC traffic                                       |

**Derived columns computed in the same statement:** `trip_duration_min`, `hour_of_day`, `day_of_week`, `day_num`, `trip_date`, `speed_mph`, `is_airport_trip`, `tip_pct`, plus `pu_borough`/`pu_zone`/`do_borough`/`do_zone` via `LEFT JOIN` to `taxi_zones`.

A second statement (`FIX_ZONES_SQL`) patches LocationIDs 264 and 265 to `'Unknown'` for Zone/Borough, and patches any null `service_zone` values, so all zone joins resolve cleanly downstream.

No imputation is applied anywhere in this layer — invalid records are excluded, not corrected, to avoid injecting assumed values into a dataset used for revenue analysis.

---

## dbt Transformation Layer

dbt owns all transformation logic from `trips_clean` onward. Python's role ends at producing a clean, filtered table; renaming, standardization, and business aggregation all live in version-controlled dbt models.

### Materialization Strategy

| Layer                 | Materialization | Reason                                                         |
| --------------------- | --------------- | -------------------------------------------------------------- |
| Staging (`stg_trips`) | View            | No storage cost; always reflects the latest `trips_clean` data |
| Marts (`mart_*`)      | Table           | Pre-computed and stored for fast Power BI reads                |

### Staging Layer

`stg_trips` is the single staging model. It selects from `trips_clean` via `source()`, renames columns to consistent snake_case (`VendorID` → `vendor_id`, `PULocationID` → `pu_location_id`, `Airport_fee` → `airport_fee`, etc.), and passes all derived and zone-name columns through unchanged. It is materialized as a view, so it carries no storage cost and always reflects the latest cleaned data without a rebuild.

**Schema tests (`stg_trips.yml`):** `not_null` on `pickup_datetime`, `fare_amount`, `payment_type`, `pu_location_id`, `do_location_id`; `accepted_values` on `payment_type` (0–6).

### Marts Layer

All three marts are built from `stg_trips` via `ref()` and materialized as tables.

| Model                   | Grain                                           | Rows    | Business Question                                                                                  |
| ----------------------- | ----------------------------------------------- | ------- | -------------------------------------------------------------------------------------------------- |
| `mart_hourly_trips`     | hour of day                                     | 24      | How do trip volume and revenue vary by hour, and what's the running cumulative total?              |
| `mart_zone_performance` | pickup zone                                     | ~251    | Which zones generate the most pickups and revenue, and how do they rank?                           |
| `mart_tip_analysis`     | hour × day-of-week × payment_type × pickup zone | ~46,723 | How does tipping behavior vary by time, payment method, and zone, relative to each zone's average? |

**Window functions used:**

- `mart_hourly_trips.running_revenue` — `SUM(SUM(total_amount)) OVER (ORDER BY hour_of_day)`, a running cumulative revenue total across the day
- `mart_zone_performance.revenue_rank` / `pickup_rank` — `RANK() OVER (ORDER BY ... DESC)`, independent rankings by revenue and by pickup volume
- `mart_tip_analysis.tip_pct_vs_zone_avg` — each hour/payment/zone combination's average tip percentage compared against a per-zone average computed in a CTE, surfacing over- and under-tipping segments relative to zone norms

### dbt Tests

14 schema tests across staging and marts, all passing.

**Staging (`stg_trips.yml`):** 5 `not_null` tests, 1 `accepted_values` test (payment_type 0–6).

**Marts (`marts.yml`):** `not_null` + `unique` on `mart_hourly_trips.hour_of_day`; `not_null` + `unique` on `mart_zone_performance.pu_location_id`; `not_null` on `mart_tip_analysis.hour_of_day`.

No custom SQL-based dbt tests are used in this project — all validation is schema-test based, with the heavier business-rule checking handled separately by `assumption_test.py` against raw data.

---

## Statistical Analysis Layer (Notebooks)

Seven Jupyter notebooks form the analytical narrative, run in sequence and reading from PostgreSQL (raw tables for exploration, `stg_trips` and `mart_*` for downstream analysis):

| Notebook                      | Focus                                                                            |
| ----------------------------- | -------------------------------------------------------------------------------- |
| 00_explore.ipynb              | Initial schema exploration, null/distribution overview                           |
| 01_profile.ipynb              | Deep column profiling, source for the data quality report                        |
| 02_cleaning.ipynb             | Documents and validates the cleaning rules applied in `clean.py`                 |
| 03_revenue_analysis.ipynb     | Overall revenue and trip volume KPIs                                             |
| 04_time_analysis.ipynb        | Hourly/daily demand patterns, peak vs. off-peak speed                            |
| 05_zone_analysis.ipynb        | Borough and zone-level pickup/revenue performance                                |
| 06_tip_analysis.ipynb         | Tipping behavior by hour, zone, and payment type                                 |
| 07_statistical_analysis.ipynb | Hypothesis testing — Pearson correlation, Shapiro-Wilk normality, Welch's t-test |

Statistical testing uses SciPy; all charts use Plotly Express and Plotly Graph Objects. Key statistical finding: airport trips carry a statistically significant fare premium over regular trips (Welch's t-test, p < 0.05), and fare/distance distributions are confirmed non-normal (right-skewed), which informs why medians and IQR-based outlier detection are preferred over means and Z-scores throughout the analysis.

---

## Visualization Layer (Power BI)

The Power BI dashboard (`nyc-taxi-analysis.pbix`) connects to the three PostgreSQL mart tables (`mart_hourly_trips`, `mart_zone_performance`, `mart_tip_analysis`) rather than to raw or staging data, keeping the dashboard's data volume small (24 + ~251 + ~46,723 rows total, versus 2,713,563 at the trip grain).

**Dashboard pages** (per `dashboard/images/`):

| Page                     | Likely Mart(s) Used                      |
| ------------------------ | ---------------------------------------- |
| 01 — Revenue Overview    | mart_hourly_trips, mart_zone_performance |
| 02 — Time Patterns       | mart_hourly_trips                        |
| 03 — Zone Analysis       | mart_zone_performance                    |
| 04 — Tip Analysis        | mart_tip_analysis                        |
| 05 — Statistical Summary | mart_hourly_trips, mart_tip_analysis     |

A `.pbit` template file is also maintained alongside the `.pbix` for distribution without embedded data, and a PDF export of the dashboard is kept under `dashboard/` for sharing outside Power BI.

---

## Non-Functional Characteristics

- **Reproducible** — deterministic SQL filtering rules produce identical `trips_clean` output on every run from the same raw data
- **Idempotent cleaning** — `clean.py` drops and recreates `trips_clean` each run (`DROP TABLE IF EXISTS` + `CREATE TABLE AS`), so re-running never accumulates duplicate or stale data
- **Memory efficient** — the 2.96M-row cleaning pass runs entirely inside PostgreSQL; Python's peak memory footprint stays flat regardless of dataset size
- **Auditable** — raw data (`trips_raw`) is never modified or overwritten by cleaning; every transformation step is inspectable in SQL or dbt model files
- **Testable at two layers** — assumption tests catch raw data issues before cleaning; dbt schema tests catch structural issues after transformation
- **Local-first** — entire stack (PostgreSQL, dbt, notebooks, Power BI) runs on a single Windows machine with no cloud dependency
- **No orchestration layer** — pipeline stages are run manually/sequentially via Python scripts and dbt CLI commands; there is no Airflow, cron, or scheduler in this project

---

## Running the Pipeline

```bash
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
dbt docs generate   # optional — view lineage graph

# 5. Open notebooks/*.ipynb for statistical analysis,
#    or refresh nyc-taxi-analysis.pbix in Power BI Desktop
```

There is no single entry-point command (e.g. a Makefile target or Airflow DAG) — each stage is run independently in sequence, which is appropriate at this project's scale (single monthly dataset, no scheduled re-runs).

---

## Key Design Decisions

**PostgreSQL as the only database.** Unlike a multi-database setup with a separate analytical warehouse and serving layer, this project keeps raw, cleaned, staging, and mart tables in a single PostgreSQL instance. At 2,713,563 rows this is well within Postgres's comfortable operating range, and it avoids the operational overhead of running and syncing two database systems for a single-month dataset.

**SQL-based set operations in PostgreSQL are used for cleaning to avoid Python-side memory overhead and to leverage in-database processing at scale (~2.96M rows).** Filtering 2.96M rows in pandas would require loading the full dataset into Python memory. Expressing every filtering rule as a SQL `WHERE` clause inside a single `CREATE TABLE AS SELECT` lets Postgres do the work, keeping Python's memory footprint flat regardless of row count — the explicit motivation noted in `clean.py`'s own comments.

**No imputation, ever.** Every cleaning rule in this pipeline removes invalid rows rather than correcting them (e.g. null passenger counts are dropped, not filled with a mode or mean). For a revenue and tipping analysis, injecting assumed values risks quietly biasing financial metrics; the ~13% of rows excluded are documented and accepted as an acceptable retention trade-off.

**Lightweight denormalized model instead of full star schema.** `trips_clean` joins zone names directly via `LEFT JOIN` rather than maintaining separate dimension tables. Since the dataset is single-domain (NYC taxi trips for one month) and does not require conformed dimensions across multiple fact tables, a full star schema would add unnecessary complexity without analytical benefit. Zone enrichment is applied in the cleaning layer to keep downstream queries simple and performant.

**Duplicate rows monitored, not dropped.** 413 rows (0.014%) share an identical composite key but cannot be deduplicated with certainty because the TLC dataset has no unique trip identifier. Since all downstream marts aggregate at hour/zone grain, row-level duplication has no material effect on results — so the decision is to warn and retain rather than risk dropping legitimate trips on an ambiguous key.

**Assumption testing runs against raw data, dbt tests run against transformed data.** This two-layer validation approach catches different failure classes: `assumption_test.py` answers "is the source data itself trustworthy?" while dbt schema tests answer "did the transformation logic preserve the invariants it's supposed to?" Keeping them separate means a dbt test failure always points to a transformation bug, never a raw data quality issue.

---

## Repository Structure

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
└── docs/
    ├── requirements.md
    ├── technical_overview.md
    ├── architecture_report.md
    ├── business_insights_report.md
    ├── data_dictionary_report.md
    └── data_quality_report.md

```
