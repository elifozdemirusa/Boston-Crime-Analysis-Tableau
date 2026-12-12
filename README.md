# Boston crime incident analysis | 2023–2025

**Elif Özdemir** · Tableau · Excel

Which types of calls account for the most police activity in Boston, and where are they recorded? I built a Tableau dashboard to explore those questions by district, month and offense group.

![Tableau overview with summary counts, monthly trend, offense groups and a map of Boston police districts](overview.png)

## What stood out

The overview shows **238,060 records**. Motor Vehicle Accident Response accounts for **32,908** of them (13.8%). That distinction matters when interpreting the map. A district with many recorded incidents may be handling a high volume of traffic calls.

| Overview measure | Records | Share of total |
| --- | ---: | ---: |
| Largest district grouping · South End | 34,462 | 14.5% |
| Largest offense group · Motor Vehicle Accident Response | 32,908 | 13.8% |

These are two ways to slice the same records. A response can appear in both rows. To investigate the South End figure, I would compare its mix of traffic responses and other calls with the citywide mix before drawing conclusions about safety.

## From 57 groups to 14

I used a Pareto analysis to identify the categories driving most of the volume. The dashboard focuses on 14 of the 57 offense groups, covering approximately 80% of records. The detail view pairs the selected category with its monthly trend and geographic distribution.

![Detail view showing the Investigate Person selection, trend, district map and methodology](details.png)

The images are static exports from different Tableau selections. The KPI cards show overview totals. The chart labels reflect their individual selections.

### Tableau calculation

I sorted offense groups by descending record count and used a running share to highlight the groups within the threshold.

~~~tableau
IF RUNNING_SUM(COUNT([INCIDENT_NUMBER]))
   / TOTAL(COUNT([INCIDENT_NUMBER])) <= 0.8
THEN "Top 80%"
ELSE "Remaining"
END
~~~

The group that pushes the running share above 80% falls into “Remaining.” The highlighted share can therefore be slightly below 80%. The calculation counts non-null incident numbers, so repeated IDs can contribute multiple records.

## Safe City Metric | Where and when incidents are recorded

I linked a Boston density map, a weekday-by-hour heatmap and an offense treemap in Tableau. Selecting an offense group updates the map and heatmap. Selecting a time slot shows where those records cluster and which categories contribute to the total.

![Safe City Metric dashboard with Investigate Person selected, a Boston density map and a weekday heatmap showing hours 00–13](safety-metric.png)

**Why does midnight stand out?** With *Investigate Person* selected, the Wednesday column shows **353 records at 00:00** and **77 at 01:00**. The same drop appears on all seven days. I would check how missing or approximate times were recorded before treating that pattern as evidence of higher activity at midnight.

This static export shows hours 00–13. The metric is recorded volume under the selected filters. It cannot establish how safe a neighborhood is or how likely someone is to experience an incident.

## Employee Performance | District Captains

I built this Tableau view to explore how workload varies across Boston police districts. Selecting a captain in the bubble chart filters the linked views by district. The screenshot shows the selection for **Captain Adam Mammone**.

![Captain Performance Dashboard showing the district selector, weekday and hourly volumes, and hourly shares of shootings and incident records](employee-performance.png)

**When does demand peak?** The selected view shows a sharp spike in records at midnight. The red line also shows a larger share of shootings late in the evening, while the overall incident share declines. Each line uses its own daily total, so the chart compares timing rather than the probability of a shooting.

**How I would use this view.** I would check whether the midnight spike reflects actual event times or a default timestamp, then compare the hourly pattern with shift coverage. The names identify district groupings in the workbook. Assessing individual performance would require verified assignment dates, staffing levels and outcome measures such as response times.

## Data preparation and checks

- I standardized the timestamp in Excel, recalculated year and month, and checked weekday and hour against the date field.
- I restricted annual comparisons to 2023–2025 because the 2026 extract ended in February.
- I mapped offense codes using a 2016 reference file. Changes in classifications over time are a potential source of error.
- I excluded External, Outside and missing districts from the geographic analysis.

## Interpretation

The map shows recorded activity. Comparing personal risk across districts would require an exposure measure such as population or visitor traffic. I would also check whether unknown times were entered as midnight before using the hourly peak to guide staffing.

**Source** — Boston Police Department, [Crime Incident Reports · 2023 to Present](https://data.boston.gov/dataset/6220d948-eae2-4e4b-8723-2dc8e67722a3). The live dataset may have changed since the dashboard was exported.
