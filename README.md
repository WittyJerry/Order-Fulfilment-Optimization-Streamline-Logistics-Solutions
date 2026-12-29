# Order Fulfilment Optimization: Logistics Operational Performance

An operational analytics engagement on 1,500 delivery orders over eight days, built to answer a simple question: where is fulfilment actually breaking down, and what should be fixed first? The analysis found that the measurement system itself needs validation before performance conclusions can be trusted, so the recommendation is to measure first, then pilot.

## Business problem

Leadership needed visibility into order backlogs, recorded delays, and customer feedback across routes, cities, and delivery types. The risk was acting on dashboard numbers whose underlying event definitions had never been validated.

## Data and grain

- **Period:** 1–8 September 2023
- **Grain:** one row per order
- **Volume:** 1,500 orders
- **Status snapshot:** 733 completed (48.87%) and 767 outstanding at the time of the extract

The outstanding count is a status snapshot, not a count of SLA breaches. No promised delivery timestamps were available to establish lateness against a commitment.

## Tools

- **Excel:** operational dashboard and scenario model
- **SQL:** audit queries, KPI definitions, and validation checks

## Method and definitions

- Reconciled order status, tracking events, and feedback fields before calculating KPIs.
- Defined recorded delay only for completed orders, since outstanding orders have no completion time.
- Checked tracking-event consistency and feedback semantics as data-quality gates before segment comparisons.
- Compared routes and delivery types descriptively; no causal model was fitted on eight days of data.
- Built an illustrative commercial scenario in Excel with explicit assumptions, kept separate from measured results.

## Key findings

| Measure | Result | Denominator / definition |
| --- | ---: | --- |
| Orders analysed | 1,500 | All orders, 1–8 Sep 2023 |
| Completed | 733 (48.87%) | Share of all orders |
| Outstanding | 767 | Status snapshot, not SLA breaches |
| Mean recorded delay | 14.09 minutes | Completed orders only; 172.1 hours in total |
| Tracking conflicts | 92.53% | Orders with conflicting tracking events |
| Negative feedback | 36.70% | Recorded feedback share; semantics unvalidated |
| Route 4 mean recorded delay | 14.88 minutes | Completed orders on Route 4 |
| Expedited mean recorded delay | 14.86 minutes | Completed expedited orders |

- The headline issue is measurement quality: with 92.53% of orders showing tracking conflicts, event definitions and timestamps must be validated before delay or backlog figures can drive operational decisions.
- Route 4 and expedited orders show the highest mean recorded delays, but the differences are descriptive. No statistically demonstrated causes were identified.
- Negative feedback at 36.70% cannot yet be read as a satisfaction rate until the feedback field's meaning and coverage are confirmed.

## Dashboard

![Logistics dashboard view 1, order status, recorded delay and segment performance](Logistics_View_1_Updated.png)

![Logistics dashboard view 2, outstanding orders, feedback and delay patterns](Logistics_View_2_Updated.png)

The Excel operational dashboard tracks order status, recorded delay, and segment performance for day-to-day monitoring, backed by the SQL audit package for KPI definitions and checks.

## Recommendations

1. **Days 1–30, validate measurement:** confirm tracking-event definitions, promised versus actual timestamps, and feedback-field semantics.
2. **Days 31–60, pilot separately:** run distinct standard/custom and expedited pilots with comparison groups and guardrail metrics.
3. **Days 61–90, review before scaling:** COO/CFO review of pilot evidence before any wider rollout.

## Illustrative scenario

A base-case scenario in the Excel model estimates a net cash benefit of CAD $5,647, 117.6% ROI, and 4.16-month payback under stated assumptions. This is an illustrative scenario, not a forecast. Eight days of data cannot support annual extrapolation.

## Limitations and what was not claimed

- Eight-day window only; no seasonality or trend claims.
- Outstanding orders are a snapshot, not SLA breaches; recorded delay is not SLA lateness.
- No causal claims about routes, drivers, cities, or delivery types.
- No realized savings or rollout outcomes are claimed; the commercial figures are scenario assumptions.
- Feedback and tracking fields require semantic validation before use as performance measures.

## Definitions used

| Term | Definition in this project |
| --- | --- |
| Completed order | Order with a completed status in the extract |
| Outstanding order | Order not completed at extract time; not an SLA breach |
| Recorded delay | Delay value recorded for completed orders only |
| Tracking conflict | Order whose tracking events are mutually inconsistent |
| Negative feedback | Feedback field recorded as negative; meaning unvalidated |

## Data-quality checks

- Row-count reconciliation from extract to dashboard and SQL outputs.
- Status distribution check: 733 completed and 767 outstanding sum to 1,500.
- Tracking-event consistency audit, which produced the 92.53% conflict rate.
- Feedback coverage and semantics review before any satisfaction reporting.
- Segment denominators stated for every rate, so small slices are visible.

## Deliverables

- Excel operational dashboard and scenario model.
- SQL audit package with KPI queries and validation checks.
- Executive decision brief with the measure-first, then-pilot recommendation.
- Analytics engagement report with methods, findings, and limitations.

## How to read these results

Read the delay and feedback figures as recorded values under unvalidated definitions, not as confirmed operational performance. The decision value of the project is the sequence it establishes: validate events and timestamps, pilot changes with comparison groups, then scale only on evidence that survives the guardrails.

## About the analyst

Jerry Olatoyan is a Calgary-based Data Analyst working in business intelligence, data quality, and CRM data operations.

- Portfolio: https://muse.ai/s/portfolio-site-draft-xyy6xsxt8xqsxwxdxe/JoCuYwDDkEH7FG0NFGWdayDLFXtpympDScpN1r6nqTI
- LinkedIn: https://www.linkedin.com/in/jerry-olatoyan/
