# Data Quality Documentation

**Project:** NYC Yellow Taxi Analytics  
**Dataset:** NYC TLC Yellow Taxi Trip Records, January 2024  
**Pipeline:** trips_raw → Python cleaning → dbt staging → dbt marts

---

## Data Quality Checks

| Check                             | Status  | Value        |
| --------------------------------- | ------- | ------------ |
| Trips outside Jan 2024            | ❌ FAIL | 18 rows      |
| Negative fare_amount              | ❌ FAIL | 37,448 rows  |
| Zero fare_amount                  | ❌ FAIL | 893 rows     |
| Negative total_amount             | ❌ FAIL | 35,504 rows  |
| Negative tip_amount               | ❌ FAIL | 102 rows     |
| Zero passenger_count              | ❌ FAIL | 31,465 rows  |
| Null passenger_count              | ❌ FAIL | 140,162 rows |
| passenger_count > 9               | ✅ PASS | 0 rows       |
| Zero trip_distance                | ❌ FAIL | 60,371 rows  |
| trip_distance > 200 miles         | ❌ FAIL | 31 rows      |
| PULocationID not in taxi_zones    | ✅ PASS | 0 rows       |
| DOLocationID not in taxi_zones    | ✅ PASS | 0 rows       |
| Null LocationID (taxi_zones)      | ✅ PASS | 0 rows       |
| Null Borough (taxi_zones)         | ✅ PASS | 0 rows       |
| Null Zone (taxi_zones)            | ✅ PASS | 0 rows       |
| Null service_zone (taxi_zones)    | ✅ PASS | 0 rows       |
| Duplicate LocationID (taxi_zones) | ✅ PASS | 0 rows       |
| payment_type not in (0–6)         | ✅ PASS | 0 rows       |
| Fully duplicate rows              | ⚠️ WARN | 413 rows     |

**Run date:** 2026-06-17 08:49 · **Total checks:** 29 · **PASS:** 9 · **FAIL:** 9 · **WARN:** 1

---

## 1. Profiling Summary

### 1.1 Row Counts — All Tables

| Table         | Rows                    |
| ------------- | ----------------------- |
| `trips_raw`   | 2,964,624               |
| `trips_clean` | ~2.71M (after cleaning) |
| `taxi_zones`  | 265                     |

**Date range in raw data:** 2002-12-31 22:59 → 2024-02-01 00:01 (spans far outside the expected Jan 2024 window — see section 2.1).

---

### 1.2 Null & Invalid Analysis — trips_raw

Columns with non-zero invalid counts:

| Column                 | Issue            | Count   | % of Raw | Explanation                                                                                                                           |
| ---------------------- | ---------------- | ------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `passenger_count`      | Null             | 140,162 | ~4.7%    | Driver-entered field; not always recorded                                                                                             |
| `passenger_count`      | Zero             | 31,465  | ~1.1%    | Likely data entry default; no valid trip can have zero passengers                                                                     |
| `fare_amount`          | Negative         | 37,448  | ~1.3%    | Reversals, refunds, or data entry errors                                                                                              |
| `fare_amount`          | Zero             | 893     | <0.1%    | Complimentary or voided trips with no metered fare                                                                                    |
| `total_amount`         | Negative         | 35,504  | ~1.2%    | Corresponds largely to negative fare records                                                                                          |
| `tip_amount`           | Negative         | 102     | <0.01%   | Data entry errors; tips cannot be negative                                                                                            |
| `trip_distance`        | Zero             | 60,371  | ~2.0%    | GPS failure, cancelled meter engagements, or errors                                                                                   |
| `trip_distance`        | > 200 miles      | 31      | <0.01%   | 200-mile threshold is a conservative cap to exclude GPS errors (max raw value: 312,722 miles) while retaining all realistic NYC trips |
| `tpep_pickup_datetime` | Outside Jan 2024 | 18      | <0.01%   | Stale records — some dated as early as 2002-12-31                                                                                     |

> **Decision:** All of the above are treated as invalid and filtered out in `src/preprocess/clean.py`. No imputation is applied — records with structural issues are excluded rather than corrected.

---

### 1.3 Fare & Amount Distributions (trips_raw)

| Metric                       | fare_amount ($) | total_amount ($) | tip_amount ($) |
| ---------------------------- | --------------- | ---------------- | -------------- |
| Average                      | 18.18           | —                | —              |
| Min (raw)                    | negative        | negative         | negative       |
| Valid range (after cleaning) | > 0             | > 0              | ≥ 0            |

Both fare and total amount distributions are right-skewed, with the bulk of trips being short urban rides and a tail of longer or airport trips.

---

### 1.4 Distance Distribution (trips_raw)

| Metric                | Value               |
| --------------------- | ------------------- |
| Average (raw)         | 3.65 miles          |
| 99th percentile       | 20.0 miles          |
| Maximum (raw)         | 312,722.3 miles     |
| Valid (> 0, ≤ 200 mi) | All but 60,402 rows |

The maximum raw value of 312,722 miles is a GPS odometer rollover error and is extreme evidence of sensor malfunction rather than a real trip. The 99th percentile of 20 miles reflects realistic NYC taxi behavior; the 200-mile cap retains virtually all genuine trips while excluding the outlier tail.

---

### 1.5 Passenger Count Distribution (trips_raw)

| Issue                | Count   |
| -------------------- | ------- |
| Null passenger_count | 140,162 |
| Zero passenger_count | 31,465  |
| passenger_count > 9  | 0       |

The high null count (~4.7%) reflects that `passenger_count` is a driver-entered field in the TPEP system and is frequently skipped. Zero counts (1.1%) likely represent a default value when the field is not actively entered. Both are treated as invalid under the rule `passenger_count IS NULL OR passenger_count <= 0`. There are no implausibly high values (> 9) in the dataset, confirming this is a completeness rather than a range problem.

---

### 1.6 Date Range Issues (trips_raw)

| Metric                   | Value               |
| ------------------------ | ------------------- |
| Earliest pickup datetime | 2002-12-31 22:59:39 |
| Latest pickup datetime   | 2024-02-01 00:01:15 |
| Trips outside Jan 2024   | 18 rows             |

Only 18 rows fall outside the expected January 2024 window. These are likely stale records or transmission errors from vendor TPEP systems. They are filtered in preprocessing.

---

### 1.7 Duplicate Check

Key: `(tpep_pickup_datetime, PULocationID, DOLocationID, fare_amount)`

| Result                                  | Count |
| --------------------------------------- | ----- |
| Fully duplicate rows (on composite key) | 413   |

413 rows share an identical combination of pickup time, pickup zone, dropoff zone, and fare amount. This is likely caused by duplicate ingestion from TLC vendor feeds or reprocessing of identical event records. No unique trip identifier exists in the TLC dataset, so duplicates are detected using composite matching. Given ~3M total rows this represents 0.014% of the dataset. Downstream marts aggregate at hour/zone grain, so individual row-level duplicates have no material impact on analytical results.

---

### 1.8 Referential Integrity — Zone IDs

After preprocessing patch of LocationIDs 264 and 265, all foreign key relationships are fully intact.

| Relationship                           | Coverage |
| -------------------------------------- | -------- |
| `PULocationID → taxi_zones.LocationID` | 100%     |
| `DOLocationID → taxi_zones.LocationID` | 100%     |

---

### 1.9 Taxi Zones Table Quality

| Check                | Result          |
| -------------------- | --------------- |
| Total zones          | 265             |
| Null LocationID      | 0               |
| Null Borough         | 0               |
| Null Zone            | 0               |
| Null service_zone    | 0 (after patch) |
| Duplicate LocationID | 0               |

LocationIDs 264 and 265 are TLC placeholder zones with no official name. These are patched to `'Unknown'` for Zone, Borough, and service_zone during preprocessing.

---

## 2. Assumptions & Business Rules

All analysis assumes the cleaned dataset represents valid completed trips only; cancelled or system-error trips are intentionally excluded.

### 2.1 Cleaning Rules (trips_raw → trips_clean)

All transforms are applied inside `src/preprocess/clean.py` via a single `CREATE TABLE AS SELECT` — all filtering runs inside PostgreSQL with zero Python memory overhead.

| Rule                                              | Raw Count    | Staging Result         | Rationale                                                                                                      |
| ------------------------------------------------- | ------------ | ---------------------- | -------------------------------------------------------------------------------------------------------------- |
| `tpep_pickup_datetime` outside Jan 2024           | 18 rows      | Filtered               | Records from 2002 or February 2024 are not part of this analysis window                                        |
| `fare_amount <= 0`                                | 38,341 rows  | Filtered               | Non-positive fare is not a valid metered charge                                                                |
| `total_amount <= 0`                               | 35,504 rows  | Filtered               | Total charge cannot be zero or negative for a real trip                                                        |
| `tip_amount < 0`                                  | 102 rows     | Filtered               | Tips are non-negative by definition                                                                            |
| `passenger_count IS NULL OR passenger_count <= 0` | 171,627 rows | Filtered               | Null and zero/negative counts are unusable; no valid trip can have zero or unknown occupancy                   |
| `trip_distance = 0`                               | 60,371 rows  | Filtered               | Zero distance indicates a meter error or cancelled engagement                                                  |
| `trip_distance > 200 miles`                       | 31 rows      | Filtered               | 200-mile threshold is a conservative cap to exclude extreme GPS errors while retaining all realistic NYC trips |
| `trip_duration_min < 1 or > 300`                  | variable     | Filtered               | Instant trips and trips over 5 hours are sensor or data errors                                                 |
| `speed_mph > 100`                                 | variable     | Filtered               | Speeds above 100 mph are physically implausible in NYC urban traffic                                           |
| LocationIDs 264/265 Zone/Borough null             | 2 rows       | Patched to `'Unknown'` | Placeholder zones; no official TLC name assigned                                                               |
| `service_zone IS NULL`                            | variable     | Patched to `'Unknown'` | Maintains referential consistency for zone joins                                                               |

### Data Retention Summary

| Stage                           | Rows      |
| ------------------------------- | --------- |
| trips_raw                       | 2,964,624 |
| trips_clean (after all filters) | 2,713,563 |
| Rows removed                    | 251,061   |
| Retention rate                  | ~91.5%    |

---

### 2.2 Derived Columns

| Column                   | Logic                                               | Location      |
| ------------------------ | --------------------------------------------------- | ------------- |
| `trip_duration_min`      | `EXTRACT(EPOCH FROM (dropoff - pickup)) / 60`       | `trips_clean` |
| `hour_of_day`            | `EXTRACT(HOUR FROM tpep_pickup_datetime)`           | `trips_clean` |
| `day_of_week`            | `TO_CHAR(tpep_pickup_datetime, 'Day')`              | `trips_clean` |
| `day_num`                | `EXTRACT(DOW FROM tpep_pickup_datetime)` (0=Sunday) | `trips_clean` |
| `trip_date`              | `tpep_pickup_datetime::date`                        | `trips_clean` |
| `speed_mph`              | `trip_distance / (trip_duration_min / 60)`          | `trips_clean` |
| `is_airport_trip`        | `COALESCE(Airport_fee, 0) > 0`                      | `trips_clean` |
| `tip_pct`                | `tip_amount / NULLIF(fare_amount, 0) * 100`         | `trips_clean` |
| `pu_borough` / `pu_zone` | Left join to `taxi_zones` on `PULocationID`         | `trips_clean` |
| `do_borough` / `do_zone` | Left join to `taxi_zones` on `DOLocationID`         | `trips_clean` |

---

### 2.3 payment_type Encoding

Payment type is validated in both assumption tests and dbt staging. All values in the raw data fall within the expected range.

| Value     | Meaning     | Status              |
| --------- | ----------- | ------------------- |
| `0`       | Unknown     | Valid               |
| `1`       | Credit card | Valid               |
| `2`       | Cash        | Valid               |
| `3`       | No charge   | Valid               |
| `4`       | Dispute     | Valid               |
| `5`       | Unknown     | Valid               |
| `6`       | Voided trip | Valid               |
| Any other | Invalid     | 0 rows found — PASS |

> **Note:** Values 0 and 5 are both coded as "Unknown" in the TLC data dictionary. They are treated identically in analysis.

---

## 3. Known Issues & Warnings

### ❌ Stale timestamps in raw data

- **What:** 18 trip records have pickup datetimes outside January 2024, including records dated as early as 2002-12-31.
- **Why:** Vendor TPEP system clock errors or delayed transmission from stored vehicle records.
- **Impact:** Minimal — 18 rows out of ~3M.
- **Decision:** Filtered in `trips_clean`. Not corrected.

---

### ❌ Negative fare and total amounts

- **What:** 37,448 negative `fare_amount` and 35,504 negative `total_amount` rows.
- **Why:** Likely fare reversals, disputes, or voided trip records where the reversal entry was included in the monthly extract.
- **Impact:** Would skew all revenue calculations if retained.
- **Decision:** Filtered in `trips_clean`. Only `fare_amount > 0` and `total_amount > 0` rows are kept.

---

### ❌ Missing passenger counts

- **What:** 140,162 rows have a null `passenger_count`; 31,465 have `passenger_count = 0`.
- **Why:** `passenger_count` is driver-entered via the TPEP terminal and is frequently skipped or defaulted to zero.
- **Impact:** Cannot perform passenger-level analysis on these records.
- **Decision:** Rows where `passenger_count IS NULL OR passenger_count <= 0` are filtered in `trips_clean`. No imputation — injecting assumed passenger counts would introduce bias.

---

### ❌ Zero and extreme trip distances

- **What:** 60,371 trips with `trip_distance = 0`; 31 trips with `trip_distance > 200 miles` (max: 312,722 miles).
- **Why:** Zero distance indicates a meter engagement with no movement (cancelled, GPS error). The extreme maximum is a GPS odometer rollover — a known sensor failure mode.
- **Impact:** Zero distances would inflate short-trip counts; extreme values would corrupt average distance and speed calculations.
- **Decision:** Both ends filtered in `trips_clean` (`trip_distance > 0 AND trip_distance <= 200`).

---

### ⚠️ Duplicate rows in trips_raw

- **What:** 413 rows share an identical composite key of `(tpep_pickup_datetime, PULocationID, DOLocationID, fare_amount)`.
- **Why:** Likely caused by duplicate ingestion from TLC vendor feeds or reprocessing of identical event records. The dataset does not include a unique trip identifier (e.g., trip_id), making exact deduplication ambiguous.
- **Impact:** Low — marts aggregate at hour/zone grain, so row-level duplicates do not affect analytical outputs.
- **Decision:** Monitored as WARN. Not dropped. Downstream aggregations absorb any duplication without distortion.

---

### ℹ️ tip_pct primarily reflects credit card transactions

- **What:** `tip_amount` is auto-populated by the TPEP system for credit card payments. Cash tips are not recorded.
- **Impact:** `tip_pct` and `avg_tip_pct` in marts primarily reflect credit card tipping behavior, as cash tips are not captured in the TLC system. Payment types 3 (No charge) and 4 (Dispute) may also carry non-standard tip values.
- **Decision:** By design — a known TLC data limitation. Tip analysis in `mart_tip_analysis` should be interpreted with this in mind, and filtered to `payment_type = 1` when strict credit-card-only analysis is required.

---

### ℹ️ LocationIDs 264 and 265 are placeholder zones

- **What:** TLC uses LocationIDs 264 and 265 as catch-all zones with no official name or borough assignment.
- **Why:** These are standard TLC placeholders for trips where the zone could not be resolved.
- **Decision:** Patched to `'Unknown'` in Zone, Borough, and service_zone during preprocessing. All zone joins succeed; these zones appear in mart output labeled as Unknown.

---

## 4. Data Trust Level Summary

| Layer         | Trust Level | Notes                                                                                                              |
| ------------- | ----------- | ------------------------------------------------------------------------------------------------------------------ |
| `trips_raw`   | Low         | Contains errors, outliers, invalid timestamps, negative amounts, and missing fields. Not suitable for analysis.    |
| `trips_clean` | High        | Validated and filtered via deterministic SQL rules. Analysis-ready. ~91.5% of raw rows retained.                   |
| `stg_trips`   | High        | Standardized column names and types. Built as a view over `trips_clean` — always reflects the latest cleaned data. |
| `mart_*`      | Very High   | Pre-aggregated business metrics. Tested via dbt. Optimized for BI consumption.                                     |

---

## 5. Reproducibility Note:

All cleaning rules are deterministic and implemented in SQL, ensuring full reproducibility across pipeline runs.

_Last updated: 2026-06-17. Generated from assumption test run logs and preprocessing pipeline review._
