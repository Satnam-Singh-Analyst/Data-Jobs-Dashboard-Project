# Data Jobs Dashboard (Power BI) - course project

A two-page Power BI report on 2024 data-job postings, **built following Luke
Barousse's Power BI course** with the dataset supplied by that course. The
data was not collected for this project, and the layout follows the course;
what it demonstrates is drill-through, slicers, gauges, donuts, a map,
sparklines and one VAR-based DAX measure.

> **How this was built:** with AI assistance (Gemini), then audited line by line against the code and data. Claims below describe what the current code actually does, including its limitations.

## Data and its limits

- Embedded model: **478,895 postings x 17 columns**, one flat table
  (`job_postings_flat`), posted dates in 2024, 10 job titles. **No data file
  is in this repo** and the Power Query source path points at the course
  dataset location, so the project is not reproducible from GitHub alone.
- **Salary disclosure caveat (the headline limit): only 20,335 postings
  (4.2%) disclose a yearly salary and 10,076 (2.1%) an hourly salary;
  93.6% disclose neither.** Every salary number describes that small,
  self-selected, US-heavy subset - not the whole market. Median yearly salary
  among disclosers is $113,250 (card: $113K); median hourly $47.62. Salaries
  are as posted (predominantly USD); no currency conversion is done.
- Monthly posting counts fall sharply from September to November 2024
  (about 50.8k in July to 13.7k in November, back to 30.8k in December).
  That is almost certainly a data-collection artefact, not a collapse in
  demand; do not narrate it as a market trend.
- Power Query does only two things: promote headers and set column types.
  There is no blank handling, deduplication (179 exact duplicate rows remain),
  platform-name cleaning ("via LinkedIn" and "LinkedIn" are separate bars) or
  skills parsing (`job_skills` is stored but never visualised).

## Report

- **Page 1:** job-title slicer, drill-through button, KPI cards (job count
  479K, median yearly/hourly salary, star rating), jobs-over-time line,
  salary scatter by title, job counts by title, and a title-by-quarter matrix
  with monthly-count sparklines.
- **Page 2 (drill-through on job title):** yearly/hourly salary gauges,
  work-from-home / no-degree-mention / health-insurance donuts, world map,
  hiring-platform bars, schedule-type treemap.
- Almost everything is an **implicit measure** (aggregation chosen in the
  visual well). The one explicit DAX measure is the star rating: it
  min-max-normalises the median yearly salary between $88,000 (0 stars) and
  $155,000 (5 stars), clamps to 0-1, rounds to whole stars and builds a
  star string with `REPT`/`UNICHAR`. The anchors are illustrative, it rates
  median pay (not job quality), and the card label "Avg. Job Rating" is a
  misnomer. Four bookmarks exist but no button uses them.

## Known flaws

Gauge scales are set by outlier min/max disclosed salaries (yearly $15k-$920k
range), so needles barely move; the scatter mixes yearly and hourly medians
from disjoint posting subsets (no posting has both); "no degree mention"
does not mean no degree required; the schedule treemap silently filters to 5
of 56 schedule values, so its percentages are of that subset; the PBIX is
20 MB because it embeds the full high-cardinality table.

## Fixing it

The PBIX binary has not been edited. `docs/corrected-measures.dax` contains
explicit replacement measures (job count, medians, salary-disclosure rate and
discloser count to display beside every salary visual, percentile gauge
bounds, renamed pay-rating measure) plus the Desktop fix list: clean
platform names, label denominators, remove or wire up the dead bookmarks,
and add a data dictionary / sample so the project is reproducible.

## Dashboard file

[`Data_Jobs_Dashboard.pbix`](Data_Jobs_Dashboard.pbix)

![Data Jobs Dashboard Page 1](images/Dashboard_Page_1.png)

![Data Jobs Dashboard Page 2](images/Dashboard_Page_2.png)
