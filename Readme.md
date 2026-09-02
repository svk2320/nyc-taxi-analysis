# 🚕 NYC Yellow Taxi Analytics

### Turning 2.71 million trips into a driver positioning strategy

---

## The Business Problem

A NYC Yellow Taxi fleet had a simple but costly problem: **drivers didn't know when or where to be.**

Positioning decisions were largely based on habit and gut feeling. Some drivers swore by airport runs, while others avoided them. But nobody could say with confidence whether those instincts were supported by data — or simply taxi folklore passed from driver to driver.

The fleet operations lead needed an answer:

> _"We're leaving money on the table because drivers don't know where to be at what time. We also don't know if airport runs are actually worth prioritizing. Can you look at the data and tell us where to focus?"_

This project was built to answer that question.

---

## Project at a Glance

| Area              | Details                                                         |
| ----------------- | --------------------------------------------------------------- |
| Role              | Business / Data Analyst                                         |
| Dataset           | NYC Yellow Taxi — January 2024                                  |
| Raw Data          | ~2.96 million trips                                             |
| Validated Data    | ~2.71 million trips                                             |
| Business Question | Where and when should drivers position themselves?              |
| Analysis Focus    | Demand, zone performance, airport trips, fares, and tipping     |
| Tools             | SQL, Python, dbt, Power BI                                      |
| Output            | Data-backed operational recommendations + interactive dashboard |

---

## The Objective

Analyze one month of NYC Yellow Taxi trip data to determine:

- When demand is highest
- Where high-value trips originate
- Whether airport trips are genuinely worth prioritizing
- Whether high-volume zones also generate higher-value trips
- How fleet operations can use these patterns to improve driver positioning

Explicitly out of scope: pricing strategy, individual driver coaching, and demand forecasting.

_(Full scoping document: [`docs/requirements.md`](docs/requirements.md))_

---

## The Approach

The stakeholder request was translated into a focused analytical problem with clear business questions and success criteria.

Before generating insights, the raw data was cleaned and validated. The dataset contained duplicate records, impossible fares, missing values, and unrealistic trip records. Approximately 8.5% of raw records were removed, leaving ~2.71 million trustworthy trips for analysis.

The cleaned data was then organized into purpose-built analytical tables covering:

- Hourly demand patterns
- Zone performance
- Airport trips
- Revenue and fare behavior
- Tipping patterns

This allowed business questions to be answered consistently without repeatedly processing millions of raw records.

Key comparisons were validated using statistical tests to distinguish meaningful patterns from random variation.

_(Full technical detail: [`docs/technical_overview.md`](docs/technical_overview.md))_

---

## What the Data Actually Said

**1. Demand isn't steady — it swings hard.**
The busiest hour of the day sees over 5× more trips than the quietest hour. A fleet positioned for the evening rush would be heavily oversized during early-morning hours, while insufficient positioning before peak demand could result in missed trip opportunities.

**2. Airport trips aren't folklore — they're real money.**
Airport runs are longer, generate higher fares, and produce stronger recorded tips than regular trips. The fare premium was also validated statistically, suggesting airport demand represents a meaningful operational opportunity rather than simply driver perception.

**3. Busy zones aren't always the most valuable zones.**
Some high-traffic pickup areas generate large volumes of short, lower-value trips. Meanwhile, certain lower-volume zones — particularly airport corridors and longer cross-borough routes — generate higher revenue per trip. Volume and value are different games.

**4. Manhattan drives most of the business.**
The majority of pickups and revenue originate from Manhattan. Queens ranks second, with airport traffic playing a significant role in its higher-value trips.

**5. Tipping data has an important blind spot.**
Only credit card tips are captured in the dataset. Cash tips are not recorded. This means tipping insights reflect only part of total driver earnings and should not be treated as a complete representation of tipping behavior.

**6. The "average" trip can be misleading.**
A relatively small number of expensive trips pull the average fare upward. The median — representing the more typical trip — is lower than the average, which matters when setting operational benchmarks and driver expectations.

---

## So What Should the Fleet Actually Do?

1. **Position drivers before the evening rush — not after it starts.** Demand ramps up faster than drivers can react. Proactive positioning can reduce missed opportunities during peak periods.
2. **Treat airport corridors as a separate operational strategy.** Early mornings and late nights near JFK and LaGuardia represent a distinct high-value demand pattern worth prioritizing.
3. **Don't chase volume blindly.** High trip volume does not necessarily mean higher revenue per trip. Zone positioning should consider both demand volume and trip value.
4. **Be transparent about the tipping data gap.** Any tip-based incentive analysis based on this dataset reflects credit card tips only and should not be interpreted as total tipping behavior.
5. **Use the "typical" trip when setting expectations.** Median values provide a more realistic operational benchmark than averages when expensive outliers distort the overall picture.

---

## See It for Yourself

📊 **[Interactive Power BI Dashboard](dashboard/nyc-taxi-analysis.pbix)**

![Revenue Overview](dashboard/images/01_revenue_overview.png)

The dashboard is organized into five pages:

- **Revenue Overview** — overall trip, revenue, and fare performance
- **Time Patterns** — hourly and daily demand trends
- **Zone Analysis** — pickup locations, trip volume, and value
- **Tipping Analysis** — recorded credit-card tipping behavior
- **Statistical Validation** — tests supporting key findings

---

## Project Documentation

This README tells the business story. The complete analytical process and supporting evidence are documented below.

| Document                                                     | What's Inside                                                  |
| ------------------------------------------------------------ | -------------------------------------------------------------- |
| [Requirements & Scope](docs/requirements.md)                 | Stakeholder problem, business questions, and project scope     |
| [Technical Overview](docs/technical_overview.md)             | Architecture, pipeline, dbt models, and tech stack             |
| [Business Insights Report](docs/business_insights_report.md) | 27 findings with supporting statistical analysis               |
| [Data Quality Report](docs/data_quality_report.md)           | Data issues identified and cleaning decisions                  |
| [Data Dictionary](docs/data_dictionary_report.md)            | Column definitions, tables, and field descriptions             |
| [Architecture Report](docs/architecture_report.md)           | Detailed data flow, layered table design, and design decisions |

---

## Business Value

This project demonstrates an end-to-end analytics workflow:

**Business Problem → Requirements → Data Validation → Analysis → Statistical Validation → Business Insights → Operational Recommendations**

Rather than treating the project as a dashboard exercise, the analysis focuses on answering a practical operational question:

> _How can a taxi fleet use historical trip data to make better driver positioning decisions?_

---

_Built as a portfolio project simulating a real NYC Yellow Taxi operations analytics engagement — from stakeholder problem definition through data validation, analysis, and data-backed recommendations._
