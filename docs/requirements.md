# Requirements Document — NYC Yellow Taxi Analytics

**Project:** NYC Yellow Taxi Analytics
**Prepared for:** Fleet Operations Lead, NYC Yellow Taxi operator
**Prepared by:** [Your Name] — Business/Data Analyst
**Date:** [scoping date, before analysis began]
**Status:** Finalized — used to scope the analysis in this repository

---

## 1. Background

The operator manages a fleet of Yellow Taxis operating across NYC's five boroughs. Drivers currently position themselves based on habit and informal experience rather than data — leading to inconsistent earnings across shifts and inefficient vehicle distribution during demand swings.

Operations leadership requested an analysis of trip data to answer a recurring question raised internally: **"We don't know when or where to send drivers to maximize earnings — can the data tell us?"**

## 2. Stakeholder & Original Ask

**Stakeholder:** Fleet Operations Lead

**Ask (paraphrased from intake conversation):**

> "We're leaving money on the table because drivers don't know where to be at what time. We also don't know if airport runs are actually worth prioritizing, or if it's just something drivers assume. Can you look at last month's trip data and tell us where to focus?"

**Clarifying questions asked during scoping:**

- _Which month's data is available and representative enough to work with?_ → January 2024 TLC data was the most complete recent dataset available.
- _Is this about driver-level coaching or fleet-level strategy?_ → Fleet-level. Individual driver performance is out of scope.
- _Should pricing strategy be included?_ → No — pricing is owned by a separate team; this analysis informs positioning and shift planning only.
- _Is a forecasting model expected, or is descriptive/diagnostic analysis sufficient?_ → Descriptive and diagnostic analysis is sufficient for this phase; a predictive model is a possible future extension, not a requirement now.

## 3. Scope

### In scope

- Trip demand patterns by hour of day and day of week
- Revenue and fare patterns by pickup zone and borough
- Airport trips as a distinct segment (fare, tip, distance comparison vs. regular trips)
- Tipping behavior by time, zone, and payment type
- Statistical validation of any claimed pattern (not just visual trends)
- Data quality assessment of the source data before any conclusions are drawn

### Out of scope

- Individual driver performance or coaching
- Pricing/fare-structure recommendations (owned by a separate team)
- Predictive/forecasting modeling (noted as a future extension)
- Multi-month or seasonal trend analysis (only January 2024 data was available at time of scoping)
- Rideshare/competitor comparison

## 4. Success Criteria

This analysis is considered complete when it can answer, with data-backed evidence:

1. When does rider demand peak, and by how much does it exceed the quietest period?
2. Which zones and boroughs are worth prioritizing, by both volume and revenue?
3. Is the assumption that airport trips are more profitable actually true, or is it driver folklore?
4. Does tipping behavior vary meaningfully enough to inform anything operationally?
5. Are the above patterns statistically real, or could they be explained by chance/small sample noise?

Each answer must be traceable to a specific, reproducible query or test — not a one-off chart — so operations can trust and re-derive the numbers.

## 5. Deliverables Agreed With Stakeholder

- A written findings report answering the questions above ([`business_insights_report.md`](business_insights_report.md))
- A set of concrete, actionable recommendations operations can act on immediately ([README — So What Should the Fleet Actually Do?](../README.md#so-what-should-the-fleet-actually-do))
- A dashboard operations can refer back to without needing to re-run the analysis (Power BI, 5 pages)
- A documented data quality assessment, so operations understands the limitations of any number they're given ([`data_quality_report.md`](data_quality_report.md))

## 6. Constraints & Assumptions

- Single month of data (January 2024) — findings may not hold for other seasons; explicitly flagged as a limitation in the findings report
- Only credit card tips are recorded in the source data — any tip-related conclusion is implicitly credit-card-only
- No real-time or live operational system integration — this is a one-time analytical deliverable, not a live dashboard feed

---

_This document defines the scope agreed before analysis began. See [`business_insights_report.md`](business_insights_report.md) for the findings delivered against this scope, and [`technical_overview.md`](technical_overview.md) for technical implementation detail._
