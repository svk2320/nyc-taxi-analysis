# Data Dictionary
**Project:** NYC Yellow Taxi Analytics  
**Period:** January 2024  
**Warehouse:** PostgreSQL  
**Pipeline:** Python (ingest → clean) + dbt (staging → marts)

**Refresh Frequency:** Batch load (historical snapshot for Jan 2024). Pipeline is re-runnable via Python + dbt.

---

## Data Quality Summary

- 2,964,624 raw rows → 2,713,563 cleaned rows (~8.5% filtered out)
- Major data quality issues addressed:
  - Invalid timestamps (some records dated as far back as 2002)
  - Unrealistic speeds and trip durations
  - Missing or zero passenger counts
  - Non-positive fares and total amounts
- No critical schema violations in the cleaned layer

---

## Source Systems

| System | Description |
|---|---|
| NYC Taxi & Limousine Commission (TLC) | Monthly yellow taxi trip records (`trips_raw`) |
| NYC TLC Zone Lookup | Taxi zone reference table (`taxi_zones`) |

---

## Data Flow

```
Raw Sources (TLC Parquet, TLC Zone CSV)
          ↓
  src/ingest/load_raw.py   →   Raw Tables (PostgreSQL)
          ↓
  src/preprocess/clean.py  →   trips_clean (PostgreSQL)
          ↓
  dbt Staging Models       →   stg_trips (view)
          ↓
  dbt Mart Models          →   mart_* Tables
          ↓
  Power BI Dashboard
```

---

## 1. Raw Sources

These tables are loaded as-is by `src/ingest/load_raw.py`. No transformations applied.

| Table | Source File | Rows (approx) | Description |
|---|---|---|---|
| `trips_raw` | `data/yellow_tripdata_2024-01.parquet` | ~3M | TLC yellow taxi trip records for January 2024 |
| `taxi_zones` | `data/taxi_zone_lookup.csv` | 265 | NYC taxi zone lookup — LocationID, Borough, Zone, service_zone |

### trips_raw — Columns

| Column | Type | Description |
|---|---|---|
| `VendorID` | int | TPEP provider: `1`=Creative Mobile Technologies, `2`=VeriFone Inc. |
| `tpep_pickup_datetime` | timestamp | Date and time when the meter was engaged |
| `tpep_dropoff_datetime` | timestamp | Date and time when the meter was disengaged |
| `passenger_count` | int | Number of passengers in the vehicle (driver-entered); nullable |
| `trip_distance` | float | Trip distance in miles as reported by the taximeter |
| `RatecodeID` | int (nullable) | Final rate code at end of trip — see accepted values below; nullable |
| `store_and_fwd_flag` | varchar | `Y`=trip record held in vehicle memory before send; `N`=not stored |
| `PULocationID` | int | TLC taxi zone where the meter was engaged |
| `DOLocationID` | int | TLC taxi zone where the meter was disengaged |
| `payment_type` | int | How the passenger paid — see accepted values below |
| `fare_amount` | float | Meter-calculated fare based on time and distance |
| `extra` | float | Miscellaneous extras and surcharges (`$0.50` rush hour / `$1` overnight) |
| `mta_tax` | float | `$0.50` MTA tax triggered based on metered rate in use |
| `tip_amount` | float | Tip amount — auto-populated for credit card trips; cash tips not recorded |
| `tolls_amount` | float | Total tolls paid during the trip |
| `improvement_surcharge` | float | `$0.30` improvement surcharge assessed on hailed trips at flag drop |
| `total_amount` | float | Total amount charged to passengers (excluding cash tips) |
| `congestion_surcharge` | float | NYC congestion surcharge for trips in the Congestion Relief Zone; nullable |
| `Airport_fee` | float | `$1.25` pickup fee at JFK and LaGuardia airports; nullable |

**RatecodeID accepted values:**

| Value | Meaning |
|---|---|
| `1` | Standard rate |
| `2` | JFK |
| `3` | Newark |
| `4` | Nassau or Westchester |
| `5` | Negotiated fare |
| `6` | Group ride |
| `99` | Invalid / unknown (present in raw data) |

**payment_type accepted values:**

| Value | Meaning |
|---|---|
| `0` | Unknown |
| `1` | Credit card |
| `2` | Cash |
| `3` | No charge |
| `4` | Dispute |
| `5` | Unknown |
| `6` | Voided trip |

### taxi_zones — Columns

| Column | Type | Description |
|---|---|---|
| `LocationID` | int | Unique zone identifier (1–265); primary key |
| `Borough` | varchar | NYC borough: `Manhattan`, `Brooklyn`, `Queens`, `Bronx`, `Staten Island`, `EWR`, `Unknown` |
| `Zone` | varchar | Zone name (e.g. `JFK Airport`, `Upper East Side North`); `Unknown` for LocationIDs 264–265 |
| `service_zone` | varchar | Service category: `Yellow Zone`, `Boro Zone`, `Airports`, `Unknown` |

> **Note:** LocationIDs 264 and 265 are placeholder zones with no official name. These are patched to `'Unknown'` during preprocessing.

---

## 2. Cleaned Table

Built by `src/preprocess/clean.py` using a single `CREATE TABLE AS SELECT` — all filtering happens inside PostgreSQL with zero Python RAM overhead.

### trips_clean

**Grain:** One row per valid taxi trip in January 2024.

**Rows retained:** 2,713,563 (out of 2,964,624 raw rows — see cleaning rules below).

**Source tables:** `trips_raw` LEFT JOIN `taxi_zones` (pickup) LEFT JOIN `taxi_zones` (dropoff)

#### Cleaning Rules Applied

| Rule | Condition | Decision |
|---|---|---|
| Pickup outside Jan 2024 | `tpep_pickup_datetime < 2024-01-01` or `>= 2024-02-01` | Filter — stale timestamps (some records dated 2002) |
| Non-positive fare | `fare_amount <= 0` | Filter |
| Non-positive total | `total_amount <= 0` | Filter |
| Negative tip | `tip_amount < 0` | Filter |
| Invalid passenger count | `passenger_count IS NULL` or `passenger_count <= 0` | Filter — negative counts are invalid; zero counts excluded for data quality consistency |
| Invalid distance | `trip_distance <= 0` or `> 200 mi` | Filter |
| Invalid duration | `trip_duration_min NOT BETWEEN 1 AND 300` | Filter — removes instant or multi-day trips |
| Unrealistic speed | `speed_mph > 100` | Filter — removes GPS errors and implausible high-speed outliers given urban NYC traffic conditions |
| Zone 264/265 names | `NULL` Zone and Borough | Patched to `'Unknown'` in `taxi_zones` |
| Null service_zone | `service_zone IS NULL` | Patched to `'Unknown'` in `taxi_zones` |

#### All Columns

**Passthrough from trips_raw (unchanged):**

| Column | Type | Description |
|---|---|---|
| `VendorID` | int | TPEP provider ID |
| `tpep_pickup_datetime` | timestamp | Meter engaged time |
| `tpep_dropoff_datetime` | timestamp | Meter disengaged time |
| `passenger_count` | int (nullable) | Number of passengers; null and negative values removed |
| `trip_distance` | float | Distance in miles; zero and >200 mi removed |
| `RatecodeID` | int (nullable) | Rate code applied to the trip |
| `store_and_fwd_flag` | varchar | Whether trip record was stored in vehicle memory before transmission |
| `PULocationID` | int | TLC taxi zone ID of pickup location |
| `DOLocationID` | int | TLC taxi zone ID of dropoff location |
| `payment_type` | int | Payment method code |
| `fare_amount` | float | Metered fare; non-positive values removed |
| `extra` | float | Extras and surcharges |
| `mta_tax` | float | MTA tax |
| `tip_amount` | float | Tip amount; negative values removed |
| `tolls_amount` | float | Total tolls paid |
| `improvement_surcharge` | float | Improvement surcharge |
| `total_amount` | float | Total charged to passenger; non-positive values removed |
| `congestion_surcharge` | float | NYC congestion surcharge |
| `Airport_fee` | float | Airport pickup fee |

**Derived columns (computed in SQL):**

| Column | Type | Description |
|---|---|---|
| `trip_duration_min` | float | `(tpep_dropoff_datetime - tpep_pickup_datetime)` in minutes; range 1–300 |
| `hour_of_day` | int | Hour of pickup (0–23), extracted from `tpep_pickup_datetime` |
| `day_of_week` | varchar | Full weekday name, e.g. `Monday` (via `TO_CHAR`) |
| `day_num` | int | Day-of-week as integer (0=Sunday, 6=Saturday, via `EXTRACT(DOW)`) |
| `trip_date` | date | Date portion of `tpep_pickup_datetime` |
| `speed_mph` | float | `trip_distance / (trip_duration_min / 60)`; null if duration is zero; capped at 100 mph |
| `is_airport_trip` | boolean | `true` if `COALESCE(Airport_fee, 0) > 0` |
| `tip_pct` | float | `(tip_amount / fare_amount) * 100`; null when `fare_amount = 0` |

**Zone name columns (joined from taxi_zones):**

| Column | Type | Description |
|---|---|---|
| `pu_borough` | varchar | Borough of pickup zone; `'Unknown'` if unmatched |
| `pu_zone` | varchar | Zone name of pickup location; `'Unknown'` if unmatched |
| `do_borough` | varchar | Borough of dropoff zone; `'Unknown'` if unmatched |
| `do_zone` | varchar | Zone name of dropoff location; `'Unknown'` if unmatched |

---

## 3. Staging Layer

Staging model standardizes column names and exposes `trips_clean` to dbt. Built by dbt in `models/staging/`.

### stg_trips

**Purpose:** Rename columns to snake_case and present a clean interface for mart models.

**Materialization:** View — no storage cost, always reflects current `trips_clean`.

**Source:** `{{ source('nyc_taxi', 'trips_clean') }}`

**Key Transformations:**
- `VendorID` → `vendor_id`
- `PULocationID` → `pu_location_id`
- `DOLocationID` → `do_location_id`
- `RatecodeID` → `rate_code_id`
- `Airport_fee` → `airport_fee`
- All other columns passed through as-is

**dbt Tests:**

| Column | Tests |
|---|---|
| `pickup_datetime` | `not_null` |
| `fare_amount` | `not_null` |
| `payment_type` | `not_null`, `accepted_values: [0,1,2,3,4,5,6]` |
| `pu_location_id` | `not_null` |
| `do_location_id` | `not_null` |

#### All Columns

| Column | Type | Source Column | Description |
|---|---|---|---|
| `vendor_id` | int | `VendorID` | TPEP provider ID |
| `pu_location_id` | int | `PULocationID` | Pickup zone ID |
| `do_location_id` | int | `DOLocationID` | Dropoff zone ID |
| `rate_code_id` | int (nullable) | `RatecodeID` | Rate code applied to the trip |
| `pickup_datetime` | timestamp | `tpep_pickup_datetime` | Meter engaged time |
| `dropoff_datetime` | timestamp | `tpep_dropoff_datetime` | Meter disengaged time |
| `trip_date` | date | `trip_date` | Date of pickup |
| `hour_of_day` | int | `hour_of_day` | Pickup hour (0–23) |
| `day_of_week` | varchar | `day_of_week` | Pickup weekday name |
| `day_num` | int | `day_num` | Pickup weekday number (0=Sunday) |
| `passenger_count` | int (nullable) | `passenger_count` | Number of passengers |
| `trip_distance` | float | `trip_distance` | Distance in miles |
| `trip_duration_min` | float | `trip_duration_min` | Duration in minutes |
| `speed_mph` | float | `speed_mph` | Computed average speed |
| `store_and_fwd_flag` | varchar | `store_and_fwd_flag` | Store-and-forward flag |
| `is_airport_trip` | boolean | `is_airport_trip` | Airport fee > 0 |
| `fare_amount` | float | `fare_amount` | Metered fare |
| `extra` | float | `extra` | Extras and surcharges |
| `mta_tax` | float | `mta_tax` | MTA tax |
| `tip_amount` | float | `tip_amount` | Tip amount |
| `tip_pct` | float | `tip_pct` | Tip as % of fare |
| `tolls_amount` | float | `tolls_amount` | Total tolls |
| `improvement_surcharge` | float | `improvement_surcharge` | Improvement surcharge |
| `congestion_surcharge` | float | `congestion_surcharge` | Congestion surcharge |
| `airport_fee` | float | `Airport_fee` | Airport pickup fee |
| `total_amount` | float | `total_amount` | Total charged |
| `payment_type` | int | `payment_type` | Payment method code |
| `pu_borough` | varchar | `pu_borough` | Pickup borough name |
| `pu_zone` | varchar | `pu_zone` | Pickup zone name |
| `do_borough` | varchar | `do_borough` | Dropoff borough name |
| `do_zone` | varchar | `do_zone` | Dropoff zone name |

---

## 4. Mart Tables

Pre-aggregated analytical tables. Built by dbt in `models/marts/`. All materialized as **tables** for fast Power BI queries.

Note: All mart tables are built from stg_trips and follow a consistent grain-first modeling approach. Aggregations are pre-computed for BI performance optimization.

---

### mart_hourly_trips

**Grain:** One row per hour of day (24 rows total).

**Primary Key:** `hour_of_day`

**Purpose:** Time trend analysis, peak hour detection, and cumulative revenue tracking.

**Source:** `{{ ref('stg_trips') }}`

| Column | Type | Description |
|---|---|---|
| `hour_of_day` | int | Hour 0–23; primary key |
| `total_trips` | int | Total trip count for that hour |
| `total_revenue` | float | Sum of `total_amount` |
| `avg_fare` | float | Average `total_amount` per trip |
| `avg_tip` | float | Average tip amount |
| `avg_tip_pct` | float | Average tip as % of fare |
| `avg_distance` | float | Average trip distance (miles) |
| `avg_duration_min` | float | Average trip duration (minutes) |
| `avg_speed_mph` | float | Average speed (mph) |
| `airport_trips` | int | Count of trips where `is_airport_trip = true` |
| `running_revenue` | float | SUM(total_revenue) OVER (ORDER BY hour_of_day) — cumulative revenue across all trips in January 2024 aggregated by hour-of-day (not time-series cumulative; represents distributional accumulation across the dataset) |

**dbt Tests:** `hour_of_day` — `not_null`, `unique`

---

### mart_zone_performance

**Grain:** One row per pickup zone (up to 265 rows — only zones with trips appear).

**Primary Key:** `pu_location_id`

**Purpose:** Top zone identification, zone revenue ranking, and fare comparisons across NYC geography.

**Source:** `{{ ref('stg_trips') }}`

| Column | Type | Description |
|---|---|---|
| `pu_location_id` | int | TLC pickup zone ID; primary key |
| `pu_borough` | varchar | Borough of the pickup zone |
| `pu_zone` | varchar | Name of the pickup zone |
| `total_pickups` | int | Total trip count originating from this zone |
| `total_revenue` | float | Sum of `total_amount` for all pickups in this zone |
| `avg_fare` | float | Average `fare_amount` |
| `avg_tip` | float | Average tip amount |
| `avg_tip_pct` | float | Average tip as % of fare |
| `avg_distance` | float | Average trip distance (miles) |
| `avg_duration_min` | float | Average trip duration (minutes) |
| `airport_trips` | int | Count of airport trips originating from this zone |
| `revenue_rank` | int | Zone rank by total revenue descending (window function: `RANK() OVER (ORDER BY SUM(total_amount) DESC)`) |
| `pickup_rank` | int | Zone rank by total pickup count descending (window function: `RANK() OVER (ORDER BY COUNT(*) DESC)`) |

**dbt Tests:** `pu_location_id` — `not_null`, `unique`

---

### mart_tip_analysis

**Grain:** One row per combination of hour × day-of-week × payment_type × pickup zone (~46,700 rows).

**Primary Key:** (`hour_of_day`, `day_of_week`, `payment_type`, `pu_location_id`)

**Purpose:** Tip behaviour analysis by time, payment method, and geography; identifies which zones and hours over- or under-tip relative to their zone average.

**Source:** `{{ ref('stg_trips') }}` joined with a zone-average CTE

Aggregations are computed using SUM, AVG, MIN, MAX over trips_clean.

| Column | Type | Description |
|---|---|---|
| `hour_of_day` | int | Pickup hour (0–23) |
| `day_of_week` | varchar | Pickup weekday name |
| `payment_type` | int | Payment method code |
| `pu_borough` | varchar | Borough of pickup zone |
| `pu_zone` | varchar | Name of pickup zone |
| `pu_location_id` | int | TLC pickup zone ID |
| `total_trips` | int | Trip count for this combination |
| `avg_tip_amount` | float | Average tip in dollars |
| `avg_tip_pct` | float | Average tip as % of fare |
| `min_tip` | float | Minimum tip amount in this group |
| `max_tip` | float | Maximum tip amount in this group |
| `zone_avg_tip_pct` | float | Overall average tip % for the pickup zone (across all hours/days/payment types) |
| `tip_pct_vs_zone_avg` | float | Difference between `avg_tip_pct` and `zone_avg_tip_pct`; positive = above zone average |
| `avg_fare` | float | Average `fare_amount` for context |
| `avg_distance` | float | Average trip distance for context |

**dbt Tests:** `hour_of_day` — `not_null`

---

## 5. Field Glossary

| Term | Definition |
|---|---|
| `tpep` | Taxicab Passenger Enhancement Program — the technology platform (Creative Mobile or VeriFone) that records trip data. |
| `fare_amount` | Metered fare calculated by the taximeter based on time and distance. Does not include surcharges, tolls, or tip. |
| `total_amount` | All charges billed to the passenger: fare + extras + MTA tax + surcharges + tolls + tip. Does not include cash tips. |
| `tip_pct` | Tip amount expressed as a percentage of `fare_amount`. Null when `fare_amount = 0`. Only meaningful for credit card trips — cash tips are not recorded. |
| `trip_duration_min` | Elapsed time from meter engage to disengage in minutes. Cleaned range: 1–300 minutes. |
| `speed_mph` | `trip_distance / (trip_duration_min / 60)`. Includes stopped time (traffic, idle). Cleaned range: ≤ 100 mph. |
| `is_airport_trip` | `true` if `COALESCE(Airport_fee, 0) > 0`. Identifies JFK and LaGuardia pickups. |
| `tip_pct_vs_zone_avg` | Deviation of a group's average tip % from the overall zone average. Positive = tips more than zone average. |
| `revenue_rank` | `RANK()` window function ordering zones by descending total revenue. Ties receive the same rank. |
| `pickup_rank` | `RANK()` window function ordering zones by descending total pickup count. |
| `running_revenue` | `SUM(total_revenue) OVER (ORDER BY hour_of_day)` — cumulative revenue aggregated across the full Jan 2024 dataset by hour of day. Not partitioned by date. |
| `LocationID 264/265` | TLC placeholder zones with no official name. Patched to `'Unknown'` in `taxi_zones` during preprocessing. |
| `payment_type 0/5` | Both coded as Unknown in the TLC data dictionary. Treated identically in analysis. |
| `Congestion Relief Zone` | Lower Manhattan area south of 96th Street. Trips originating or terminating here attract the congestion surcharge. |
| `store_and_fwd_flag` | `Y` means the trip record was temporarily held in vehicle memory (no cellular connection) before being transmitted to the vendor. |

---

## 6. Design Decisions

- Chose a star-schema-inspired structure (staging → marts) for BI optimization
- Pre-aggregated marts to reduce Power BI compute overhead
- Used deterministic filtering rules to ensure reproducibility of cleaned dataset
- Maintained raw data immutability for auditability and debugging
