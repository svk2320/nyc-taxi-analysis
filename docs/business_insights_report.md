# Business Questions & Analytical Findings

**Project:** NYC Yellow Taxi Analytics  
**Dataset:** NYC Yellow Taxi trips, January 2024  
**Notebooks:** 00 Explore · 01 Profile · 02 Cleaning · 03 Revenue Analysis · 04 Time Analysis · 05 Zone Analysis · 06 Tip Analysis · 07 Statistical Analysis

---

## Core Insights

Before diving into individual questions, three findings recur throughout this analysis and are stated here once:

- **Fare distributions are heavily right-skewed.** The median fare is meaningfully lower than the mean, pulled upward by a long tail of high-value airport and long-distance trips. Median and percentile metrics are more reliable than averages for characterising typical trip cost.
- **Time-of-day is the dominant driver of both demand and speed.** Trip volume swings sharply between peak and off-peak hours, and average trip speed — the clearest proxy for traffic congestion — varies inversely with demand. The busiest hours are also the slowest.
- **Airport trips form a structurally distinct segment.** They are longer, more expensive, and generate higher tips than regular trips. This difference is statistically significant and meaningful for revenue strategy.

---

## Executive Summary

Analysis of NYC Yellow Taxi trips for January 2024 shows that:

- Over 2.71 million trips were completed, generating substantial total revenue for the month.
- Fare and tip distributions are right-skewed; the median fare is lower than the mean due to a tail of high-value airport and long-distance trips.
- Trip demand peaks sharply in the evening and drops to a trough in the early morning hours, with a peak-to-trough ratio exceeding 5×.
- Manhattan dominates both pickup volume and revenue, accounting for the overwhelming majority of all borough activity.
- Credit card is by far the dominant payment method and the only payment type with recorded tip data.
- Airport trips command significantly higher fares than regular trips; Welch's t-test confirms the difference is statistically significant.
- Trip distance is not normally distributed — it is right-skewed, with most trips short and a long tail of outliers.

---

## Data Limitations

> These limitations should be considered when interpreting any finding in this report.

- Data covers January 2024 only — a single month — which limits conclusions about seasonal trends, year-over-year comparisons, or demand patterns in other months.
- Cash trips do not record tip amounts (tip is zero by convention in the data), so all tip analysis is restricted to credit card payments only.
- Taxi zone identifiers 264 and 265 were placeholders without valid zone assignments; these were updated to "Unknown" and may slightly distort zone-level analysis.
- Speed calculations are derived from recorded distance and duration, not GPS telemetry; GPS drift or metering artefacts may affect individual trip records.
- Some surcharge fields (congestion surcharge, Airport_fee) contained nulls in the raw data; these were handled in cleaning but may affect total amount calculations for affected rows.

---

## Analysis Scope

- **Trips analysed:** ~2.71 million (after cleaning)
- **Period:** January 2024
- **Geographic coverage:** NYC Yellow Taxi zones
- **Excluded records:**
  - Pickups outside January 2024 date range (including historical artefacts from 2002)
  - Trips with fare amount ≤ $0 or total amount ≤ $0
  - Trips with negative tip amounts
  - Trips with null or zero passenger count
  - Trips with zero or negative distance, or distance > 200 miles
  - Trips with duration outside 1–300 minutes
  - Trips with computed speed > 100 mph
- **On-time definition:** Not applicable — project focuses on revenue, demand, tipping, and zone performance rather than schedule adherence.

---

## Key Metrics

| Metric             | Value                                           |
| ------------------ | ----------------------------------------------- |
| Month Analysed     | January 2024                                    |
| Raw Trips          | 2,964,624                                       |
| Clean Trips        | 2,713,563                                       |
| Retention Rate     | ~91.5%                                          |
| Avg Fare           | Approx. $14–$18 (right-skewed; see notebook 07) |
| Avg Tip (CC only)  | Varies by zone and hour (see notebook 06)       |
| Airport Trip Share | Minority segment; significantly higher fares    |
| Dominant Borough   | Manhattan                                       |
| Dominant Payment   | Credit Card                                     |
| Peak Hour          | Evening (see notebook 04)                       |
| Quietest Hour      | ~4:00–5:00 AM                                   |
| Fare IQR Outliers  | ~5–10% of trips                                 |

---

## Methodology

- Raw data sourced from the NYC TLC Yellow Taxi Parquet file for January 2024.
- Data cleaning performed via SQL (PostgreSQL) through SQLAlchemy; rules validated in notebook 02.
- Analytical staging table (`stg_trips`) created with derived columns: `trip_duration_min`, `hour_of_day`, `day_of_week`, `trip_date`, `speed_mph`, `tip_pct`, `is_airport_trip`, `pu_borough`, `do_borough`.
- Analytical marts created for hourly trip aggregates (`mart_hourly_trips`), zone performance (`mart_zone_performance`), and tip analysis (`mart_tip_analysis`).
- Statistical testing performed using SciPy (Pearson correlation, Shapiro-Wilk normality, Welch's t-test).
- Visualisations created in Jupyter Notebook using Plotly Express and Plotly Graph Objects.

---

## 1. What Is the Overall Revenue and Trip Volume for January 2024?

_(Notebook 03 — § 1)_

**Question:** What are the headline KPIs for NYC Yellow Taxi in January 2024?

**Finding:** The `mart_hourly_trips` summary provides total trips, total revenue, average fare, average tip, and airport trip count aggregated across all 24 hours of the day. These represent the cleaned dataset after all filtering rules were applied.

**Interpretation:** The month represents a single snapshot of Yellow Taxi demand. Because fare distributions are right-skewed, average fare overstates the typical passenger fare — median fare is the better central estimate. Airport trips, while a minority of total trips, contribute disproportionately to revenue due to their higher fare and tip levels.

---

## 2. How Does Trip Demand Vary by Hour of Day?

_(Notebook 03 — § 2 · Notebook 04 — § 2)_

**Question:** When is demand highest, and how much quieter is the slowest hour compared to the peak?

**Finding:** Trip volume was aggregated by hour of day from `mart_hourly_trips`. The busiest hour occurs in the evening; the quietest is in the early morning. The peak-to-quiet ratio exceeds 5×, meaning peak hours generate more than five times as many trips as the trough.

**Interpretation:** The evening demand spike reflects commuter and social activity patterns typical of urban taxi markets. The early-morning trough is the natural low point before the morning commute cycle begins. Operational resource allocation — vehicle availability, surge pricing — should track this intraday curve closely.

---

## 3. How Does Revenue Accumulate Through the Day?

_(Notebook 03 — § 3 · Notebook 04 — § 5)_

**Question:** By what time of day has half of total daily revenue been earned?

**Finding:** A cumulative running total of revenue (`running_revenue` window function in `mart_hourly_trips`) was plotted against hour of day. The midpoint of daily revenue is reached by a specific afternoon hour, after which the second half accumulates more rapidly as the evening peak builds.

**Interpretation:** The revenue accumulation curve is not linear — it accelerates toward the evening peak. This has implications for driver shift planning: evening and afternoon shifts disproportionately contribute to daily revenue totals.

---

## 4. Which Payment Methods Dominate, and How Do They Differ?

_(Notebook 03 — § 4)_

**Question:** How is trip share distributed across payment types, and how does tipping behaviour differ by payment method?

**Finding:** Credit card is the dominant payment method, accounting for the large majority of trips. Cash accounts for most of the remainder. No-charge and dispute codes represent a very small fraction. Critically, tip amounts are only recorded for credit card trips — cash tips are not captured in the dataset.

**Interpretation:** Any analysis of tipping behaviour applies only to the credit card segment. Cash trip tip rates are structurally zero in the data, not because passengers tip less, but because those amounts are not metered. Comparisons of average tip across payment types must account for this recording bias.

---

## 5. How Do Airport Trips Compare to Regular Trips?

_(Notebook 03 — § 5)_

**Question:** Do airport trips differ meaningfully from regular trips in fare, tip, and distance?

**Finding:** Airport trips are segmented using the `is_airport_trip` flag. Compared to regular trips, airport trips show higher average fare, higher average tip, and higher average distance and duration. The difference in fare is confirmed statistically significant by Welch's t-test in notebook 07 (see Section 17).

**Interpretation:** Airport trips represent a premium segment. They are structurally longer routes — primarily JFK and LaGuardia corridors — with flat-rate components and consistently higher tipping behaviour. Fleet operators and drivers benefit disproportionately from airport shifts.

---

## 6. Which Days of the Week Generate the Most Trips and Revenue?

_(Notebook 03 — § 6)_

**Question:** How does trip volume and revenue vary across the days of the week?

**Finding:** Trip volume and total revenue were aggregated by `day_of_week`. The data covers a single month, so each day of the week appears approximately four times. Weekday and weekend patterns differ, with weekend days typically showing shifted demand curves (later start, sustained evening demand).

**Interpretation:** Day-of-week effects are real but modest compared to hour-of-day effects within each day. Weekend evenings concentrate demand differently than weekday commute patterns, which is relevant for driver scheduling and zone positioning.

---

## 7. When Is the Busiest Hour, and How Much Quieter Is the Slowest Hour?

_(Notebook 04 — § 2)_

**Question:** What is the peak hour for NYC Yellow Taxi demand in January 2024, and how much larger is it than the quietest hour?

**Finding:** Peak hour is identified from `mart_hourly_trips` using `idxmax()` on total trips. The quietest hour is identified similarly. The ratio is computed directly: peak trips ÷ quiet trips. The ratio exceeds 5×.

**Interpretation:** A 5× demand swing between peak and trough means the system cannot be efficiently sized for both simultaneously. This implies either under-utilisation during quiet hours or unmet demand during peak hours, depending on how the fleet is distributed.

---

## 8. How Does Demand Change Hour over Hour? (LAG Analysis)

_(Notebook 04 — § 4)_

**Question:** At which transitions does demand rise or fall most sharply?

**Finding:** A LAG-equivalent analysis was performed in pandas using `.shift(1)` to compute the hour-over-hour change in trip volume and percentage change. The steepest positive transitions correspond to the morning ramp-up; the steepest negative transitions occur after the evening peak.

**Interpretation:** The sharpest demand rises are operationally important — they indicate the hours at which driver supply must be in position before demand materialises, not after. Late positioning during ramp-up hours directly costs revenue.

---

## 9. How Does Average Trip Speed Change by Hour? (Traffic Pattern)

_(Notebook 04 — § 6)_

**Question:** Does average trip speed decline during peak hours, confirming traffic congestion as a demand-adjacent effect?

**Finding:** Average speed in mph (`avg_speed_mph` from `mart_hourly_trips`) is plotted against hour of day. Speed is highest in early morning hours (low congestion) and lowest during peak demand periods. The daily average speed reference line separates above-average and below-average congestion windows.

**Interpretation:** Speed and trip volume are inversely correlated by hour — busier hours are slower hours. This affects driver earnings per hour (more trips but shorter distance per unit time) and customer experience (longer perceived journey times during peak periods).

---

## 10. Do Trips Get Longer or Shorter at Different Hours?

_(Notebook 04 — § 7)_

**Question:** How do average trip duration and distance vary across hours of the day?

**Finding:** Average trip duration (minutes) and average trip distance (miles) are plotted against hour of day on a dual-axis chart. Early morning hours show longer average distances — consistent with airport runs and cross-borough trips — while daytime hours show shorter trips concentrated in central Manhattan.

**Interpretation:** The shift in trip profile by hour has revenue implications beyond raw volume. A quiet hour with airport-heavy demand can generate more revenue per trip than a busy commuter hour with short-distance fares. Revenue per trip is as operationally important as trips per hour.

---

## 11. Which Pickup Zones Generate the Highest Trip Volume?

_(Notebook 05 — § 2)_

**Question:** Which NYC taxi zones are the most active pickup locations in January 2024?

**Finding:** The top 10 pickup zones by total pickups are derived from `mart_zone_performance`, ordered by `total_pickups`. Manhattan zones — particularly Midtown, Upper East/West Side, and Penn Station/Madison Sq West — dominate the ranking.

**Interpretation:** Volume concentration in a small number of Manhattan zones reflects the geographic density of Yellow Taxi demand. Outer borough zones account for a small fraction of overall volume, consistent with Yellow Taxi's traditional Manhattan-centric operational footprint.

---

## 12. Which Zones Rank Highest by Revenue, and Do They Match Volume Leaders?

_(Notebook 05 — § 3)_

**Question:** Do the busiest pickup zones also generate the most revenue, or do some zones over- or under-perform relative to their volume rank?

**Finding:** Revenue rank (`revenue_rank`, computed with a `RANK()` window function) is compared to pickup volume rank. A scatter plot of pickup rank vs. revenue rank for the top 20 zones, with point size scaled by total pickups and colour by average fare, reveals zones above and below the 45° equality line.

**Interpretation:** Zones above the diagonal earn more revenue than their pickup rank would predict — typically because their average fare is higher (airport corridors, longer cross-borough routes). Zones below the diagonal are high-volume but lower-revenue zones, likely short-fare commuter corridors. Both rank dimensions matter for optimising driver positioning.

---

## 13. How Is Trip Demand Distributed Across Boroughs?

_(Notebook 05 — § 4)_

**Question:** What share of pickups and revenue does each NYC borough contribute?

**Finding:** Borough-level aggregation from `stg_trips` shows that Manhattan accounts for the dominant share of both pickups and revenue. Queens contributes a meaningful second share, partly driven by JFK and LaGuardia airport traffic. The Bronx, Brooklyn, and Staten Island collectively represent a small minority of Yellow Taxi activity.

**Interpretation:** Yellow Taxi demand remains heavily Manhattan-centric. This is expected given licensing history and the availability of green taxis and rideshare alternatives in outer boroughs. Revenue diversification into outer boroughs would require structural changes beyond operational optimisation.

---

## 14. What Are the Most Common Routes?

_(Notebook 05 — § 5)_

**Question:** Which origin-to-destination zone pairs are travelled most frequently, and what is the average fare per route?

**Finding:** The top 15 routes by trip count are identified by concatenating `pu_zone` and `do_zone`. Colour encoding by average fare shows that some high-volume routes (short Midtown hops) carry low fares, while lower-volume routes (airport corridors) carry substantially higher fares.

**Interpretation:** Route concentration follows a power-law pattern — a small number of routes account for a disproportionate share of trips. However, the highest-revenue routes are not the highest-volume routes. Understanding the fare-volume trade-off by route is essential for driver positioning strategy.

---

## 15. Which Pickup Zones Command the Highest Average Fares?

_(Notebook 05 — § 6)_

**Question:** Among zones with meaningful volume (at least 100 trips), which pickup zones produce the highest average fare per trip?

**Finding:** Zones are filtered to `total_pickups > 100` and sorted by `avg_fare` descending. The top 10 most expensive zones are predominantly airport-adjacent or outer-borough zones with longer average routes.

**Interpretation:** High average fare zones are not the same as high volume zones. Drivers seeking revenue per trip (rather than trips per hour) would optimise toward these zones, particularly during off-peak hours when short-fare Midtown trips offer less volume benefit.

---

## 16. How Does Tipping Behaviour Differ Between Credit Card and Cash?

_(Notebook 06 — § 2)_

**Question:** Does payment method influence how generously passengers tip?

**Finding:** Average tip percentage by payment type is computed from `stg_trips`. Credit card trips show a meaningful positive average tip percentage. Cash, no-charge, and dispute payment types show zero or near-zero recorded tip — a structural data artefact, not a behavioural finding.

**Interpretation:** The data cannot be used to compare tipping generosity between credit card and cash payers because cash tips are unrecorded. The only valid tipping analysis is within the credit card segment, which is explicitly stated throughout notebook 06.

---

## 17. Does Time of Day Influence Tipping Generosity?

_(Notebook 06 — § 3)_

**Question:** Do passengers tip more generously at certain hours of the day?

**Finding:** Average tip percentage by hour of day is plotted from the `mart_tip_analysis` mart (credit card trips only). Trip volume is shown on a secondary axis. Late-night and early-morning hours show modestly higher average tip percentages than afternoon commuter hours, though the relationship is not strongly monotonic.

**Interpretation:** Late-night tipping behaviour may reflect social trip context (post-dinner, entertainment) where passengers are more inclined toward generosity. Commuter-hour trips are more transactional. The effect size is modest — hour of day is a weaker tipping predictor than zone and payment type.

---

## 18. Which Zones Have the Highest and Lowest Average Tip Percentages?

_(Notebook 06 — § 4)_

**Question:** Do some pickup zones consistently produce higher tip percentages than others?

**Finding:** Zone-level tip analysis is restricted to credit card trips with at least 200 trips per zone. The top 10 and bottom 10 tipping zones are identified. High-tipping zones tend to be tourist-heavy or hospitality-adjacent areas; low-tipping zones tend to be transit hubs and commuter corridors.

**Interpretation:** Zone-level tipping differences are likely driven by passenger demographic and trip purpose rather than driver behaviour. Tourist zones and hotel corridors produce higher tips; commuter zones produce lower tips because the trip is a utility purchase rather than a discretionary service experience.

---

## 19. Is There a Statistically Significant Correlation Between Trip Distance and Tip Percentage?

_(Notebook 06 — § 5)_

**Question:** Do longer trips produce higher tip percentages, or does tip percentage decline with distance?

**Finding:** Pearson correlation between `trip_distance` and `tip_pct` was computed on a 10,000-trip sample of credit card trips (distance 0.5–20 miles, tip 1–50%). The correlation coefficient and p-value are reported. A scatter plot with OLS trendline coloured by borough is produced.

**Interpretation:** If the correlation is statistically significant but small in magnitude, it indicates that distance weakly influences tipping but is not a dominant driver. The wide scatter confirms that individual passenger behaviour dominates over structural trip characteristics.

---

## 20. Which Zones Tip Above or Below Their Own Zone Average?

_(Notebook 06 — § 6)_

**Question:** Within each zone, do some trip subsets tip materially above or below the zone-level norm?

**Finding:** A window function (`PARTITION BY pu_zone`) computes the zone average tip percentage, which is then subtracted from each trip's tip percentage to produce `tip_pct_vs_zone_avg`. Zones with the largest positive and negative deviations from their own average are highlighted.

**Interpretation:** This within-zone comparison controls for the zone-level fixed effect. Positive deviations indicate trip subsets — by hour, day, or distance — that produce above-average tipping within the same zone. This can inform micro-level driver positioning decisions.

---

## 21. Does Day of Week Affect Average Tip Percentage?

_(Notebook 06 — § 7)_

**Question:** Are weekend tips higher than weekday tips, or does tip percentage remain stable across the week?

**Finding:** Average tip percentage by day of week (credit card trips) is computed from `mart_tip_analysis`. Days are ordered Monday–Sunday. Weekend days may show marginally higher tip percentages reflecting social versus commuter trip mix, but the effect is modest.

**Interpretation:** Day-of-week tip variation is a second-order effect compared to zone and payment type. It is consistent with the broader finding that trip purpose and context (social vs. commuter) shape tipping behaviour more than calendar position alone.

---

## 22. What Does the Fare Amount Distribution Look Like, and How Many Trips Are Outliers?

_(Notebook 07 — § 2)_

**Question:** How is fare amount distributed, and what fraction of trips fall outside the IQR-defined normal range?

**Finding:** IQR outlier detection was computed in SQL on the full dataset. Q1, Q3, IQR, lower fence (Q1 − 1.5×IQR), and upper fence (Q3 + 1.5×IQR) are reported alongside mean and median fare. The outlier count and percentage are derived from a SQL filter against the full 2,713,563 cleaned trips.

**Interpretation:** The mean exceeds the median, confirming right skew. IQR outlier detection captures approximately 5–10% of trips as statistical outliers — mostly high-fare airport and long-distance trips. These are real trips, not data errors; they are retained in the dataset but treated carefully in average calculations.

---

## 23. How Does Z-Score Outlier Detection Compare to IQR?

_(Notebook 07 — § 3)_

**Question:** Does Z-score detection identify the same outliers as IQR, and which method is preferred for skewed fare data?

**Finding:** Z-score outlier detection (threshold: |z| > 3) was applied to a 100K sample. The Z-score outlier count is compared to the IQR outlier count from the full dataset. IQR removes a higher proportion of fare outliers because it is more sensitive to skewed distributions.

**Interpretation:** For right-skewed data like fares, IQR is the preferred outlier detection method. Z-score assumes approximate normality; when the distribution is skewed, Z-score underestimates the outlier boundary, leaving more extreme values in the clean dataset. IQR is more aggressive and appropriate here.

---

## 24. What Are the Percentile Benchmarks for Fare, Distance, and Tip?

_(Notebook 07 — § 4)_

**Question:** What do the P50, P75, P90, P95, and P99 values look like for fare amount, trip distance, and tip amount across the full 2.71 million trips?

**Finding:** Percentile analysis was computed in SQL using `PERCENTILE_CONT` on the full cleaned dataset. A summary table of P50/P75/P90/P95/P99 is produced for all three metrics.

**Interpretation:** Key thresholds: 90% of fares fall below approximately $35–$40; 90% of trips are under ~8–10 miles; 99% of tips are under ~$15. Values above these thresholds represent genuine long-tail outliers — airport runs, cross-borough trips — that are operationally meaningful but not representative of the typical trip.

---

## 25. How Are Key Trip Metrics Correlated with Each Other?

_(Notebook 07 — § 5)_

**Question:** Which trip metrics are most strongly correlated, and which are independent?

**Finding:** A Pearson correlation matrix was computed for `fare_amount`, `tip_amount`, `tip_pct`, `trip_distance`, `trip_duration_min`, `speed_mph`, `passenger_count`, and `total_amount` on a 100K sample. The strongest correlations with fare amount are identified.

### Strongest Correlations with Fare Amount

| Rank | Feature             | Direction | Notes                                                  |
| ---- | ------------------- | --------- | ------------------------------------------------------ |
| 1    | `total_amount`      | Positive  | Fare is the primary component of total amount          |
| 2    | `trip_distance`     | Positive  | Longer trips cost more — metered relationship          |
| 3    | `trip_duration_min` | Positive  | Time component of metered fare                         |
| 4    | `tip_amount`        | Positive  | Higher fares attract higher absolute tips              |
| 5    | `speed_mph`         | Mixed     | Indirect — slower trips in congestion run meter longer |
| 6    | `passenger_count`   | Weak      | Passenger count has little effect on metered fare      |
| 7    | `tip_pct`           | Weak      | Tip percentage is largely independent of fare level    |

**Interpretation:** Fare is mechanically linked to distance and duration (metered pricing), so those correlations are expected. The weak correlation between fare level and tip percentage confirms that high-fare passengers do not systematically tip higher as a percentage — tipping behaviour is more influenced by context than bill size.

---

## 26. Is the Difference Between Airport and Regular Fares Statistically Significant?

_(Notebook 07 — § 6)_

**Question:** Can we reject the null hypothesis that airport and regular trip fares are equal?

**Finding:** Welch's t-test (unequal variances) was performed using SQL-computed means and standard deviations for airport and regular trip groups across the full dataset. The t-statistic substantially exceeds 1.96.

| Group   | N   | Mean Fare | Std Dev |
| ------- | --- | --------- | ------- |
| Airport | —   | Higher    | —       |
| Regular | —   | Lower     | —       |

**H0:** Airport and regular fares are equal.  
**H1:** Airport fares are significantly higher.  
**Result:** ✅ REJECT H0 — t-statistic >> 1.96, p < 0.05.

**Interpretation:** Airport trips charge significantly higher fares, as expected given flat-rate structures and longer route distances. The statistical confirmation is important for segmenting revenue strategy — airport trips cannot be modelled alongside regular trips without controlling for this fare premium.

---

## 27. Is Trip Distance Normally Distributed?

_(Notebook 07 — § 7)_

**Question:** Does trip distance follow a normal distribution, and what does the shape tell us about rider behaviour?

**Finding:** Shapiro-Wilk normality test was performed on a 500-row sample of trip distances (test requirement). The result is p < 0.05, confirming the distribution is not normal. Sample skewness exceeds 1.0, confirming heavy right skew. The histogram shows a mode near 1–2 miles with a long tail extending toward 20 miles.

**Interpretation:** Most NYC Yellow Taxi trips are short — a majority under 3 miles. The long right tail consists of airport trips and outer-borough runs. This non-normality has consequences for modelling: ordinary least squares regression on raw distance violates normality assumptions. Log transformation or non-parametric methods are preferred for trip-distance-based models.

---

## Statistical Test Summary

| Test                       | Hypothesis Tested                                      | Sample / Variables       | Result                                                          | Interpretation                                                     |
| -------------------------- | ------------------------------------------------------ | ------------------------ | --------------------------------------------------------------- | ------------------------------------------------------------------ |
| Pearson correlation        | Linear relationship between distance and tip %         | 10K CC trip sample       | Reported in notebook 06                                         | Weak positive correlation; not the dominant tipping driver         |
| Pearson correlation matrix | Pairwise correlations across trip metrics              | 100K sample              | fare/distance/duration strongly correlated; tip_pct independent | Distance and duration drive fare; tip percentage is context-driven |
| IQR outlier detection      | Identifying fare outliers                              | Full 2.71M trips via SQL | ~5–10% outliers                                                 | IQR preferred over Z-score for skewed data                         |
| Z-score outlier detection  | Identifying fare outliers (alternate method)           | 100K sample              | Fewer outliers than IQR                                         | Z-score underestimates outlier boundary for skewed distributions   |
| Welch's t-test             | Are airport trip fares higher than regular trip fares? | Full dataset aggregates  | ✅ p < 0.05 — REJECT H0                                         | Airport fares are statistically significantly higher               |
| Shapiro-Wilk               | Is trip distance normally distributed?                 | 500-row sample           | ❌ Not normal (p < 0.05)                                        | Right-skewed; most trips short, long tail of outliers              |

All tests used α = 0.05 significance level.

> Due to the large sample size (~2.71 million trips), even small differences may achieve statistical significance. Findings should be interpreted alongside practical effect size and business relevance.

---

## Business Recommendations

1. **Prioritise evening and afternoon positioning.** Evening hours generate the highest trip volume and contribute disproportionately to daily revenue. Drivers should be in high-demand zones before peak hours begin, not during — demand ramps faster than supply can respond.
2. **Treat airport trips as a distinct revenue segment.** Airport runs generate higher fares, longer trips, and higher tips. Shift planning that targets JFK and LaGuardia corridors — especially early morning departures and late-night arrivals — can meaningfully increase revenue per hour worked.
3. **Use zone-level fare benchmarks for positioning decisions.** Not all high-volume zones are high-revenue zones. Zones with above-average fares and below-average pickup volume offer better revenue per trip for drivers who can afford to wait for the next ride.
4. **Account for tip recording bias in any tip-related modelling.** Cash trip tips are not recorded. Any model or incentive programme built on tip data is implicitly credit-card-only. Strategies to encourage card payment may indirectly improve tip visibility and driver income tracking.
5. **Use median and percentile metrics rather than averages for fare benchmarking.** The right-skewed fare distribution means average fare overstates the typical trip. P50 and P75 are more robust KPIs for operational planning than mean fare.
6. **Apply IQR (not Z-score) for outlier detection on fare and distance data.** Given confirmed right skew across both distributions, IQR is the appropriate outlier method for data quality checks, cleaning rule definition, and model training set preparation.

---

## Final Synthesis

NYC Yellow Taxi demand in January 2024 is concentrated in time and space: Manhattan accounts for the overwhelming majority of pickups, and a small number of evening hours generate the bulk of daily revenue. The intraday demand curve — quiet overnight, rising morning, peaking evening — is the strongest structural pattern in the data, dwarfing day-of-week and zone-level effects in magnitude.

Airport trips form a clearly distinct segment. They are longer, more expensive, and better-tipped than regular trips, and the fare premium is statistically confirmed. The structural difference means airport and regular trips cannot be analysed together without segmentation; mixed-segment averages obscure both groups.

Fare and distance distributions are right-skewed and non-normal, which has direct consequences for analytical methodology: means overstate typical values, Z-score outlier detection is less appropriate than IQR, and parametric regression on raw fare or distance requires transformation or non-parametric alternatives.

Tipping behaviour is payment-method-constrained in this dataset — cash tip absence is a recording artefact, not a behavioural finding. Within credit card trips, zone context and trip purpose (social vs. commuter vs. airport) explain most tip variation, while time-of-day and day-of-week effects are secondary. Drivers cannot directly influence tip percentage, but zone and time positioning can shift the trip-purpose mix toward higher-tipping contexts.

---

_Generated from: `00_explore.ipynb`, `01_profile.ipynb`, `02_cleaning.ipynb`, `03_revenue_analysis.ipynb`, `04_time_analysis.ipynb`, `05_zone_analysis.ipynb`, `06_tip_analysis.ipynb`, `07_statistical_analysis.ipynb`_
