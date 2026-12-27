# Data Jobs Dashboard (Course Project)

Power BI dashboard of 2024 data-job postings: posting volume, skills in
demand, and disclosed salaries by role.

> **Provenance:** built following **Luke Barousse's Power BI course**; the
> dataset came with the course. It is a learning project, not original
> data collection. Built with AI assistance (Gemini) for fixes, then
> audited and corrected. The fixed dashboard is the Power BI Project in
> `powerbi/Data Jobs Fixed/`; the root `.pbix` and screenshots are pre-fix
> until regenerated in Power BI Desktop.

## Dashboard

![Dashboard Preview](/images/Dashboard_Page_1.png)

![Dashboard Preview Page 2](/images/Dashboard_Page_2.png)

## Question 

What do data-job postings actually pay — and how much can you trust the
salary figures in job-posting data?

## Answer

Among the minority that disclose, yearly salaries centre on a median of
$113,250 USD and hourly rates on $47.62. Data Engineer is the
largest role (128,994 of 478,895 postings) with a disclosed median of
$126,268. But only 4.2% of postings disclose a yearly salary and
2.1% an hourly rate — 93.6% disclose neither — so every salary figure
describes a self-selected subset, not the market. The apparent Sep–Nov
2024 collapse in postings is a data-collection artefact, not a hiring
crash.
So what: the honest headline is the disclosure rate, not the median.
Anyone quoting "$113k average data salary" from posting data without the
4.2% caveat is misleading their audience; salary benchmarking needs a
source that covers non-disclosers too.


## Data

- **478,895 job postings (2024)**, 10 job titles. Salaries in **USD**.
- **Only 4.2% of postings disclose a yearly salary** (20,335) and 2.1%
  an hourly rate (10,076); 93.6% disclose neither. Every salary figure
  describes that self-selected subset, not the whole market.
- Posting volume drops sharply Sep–Nov 2024 — a data-collection artefact,
  not a hiring collapse.

## Corrected figures

- Yearly salary (disclosers only): median **$113,250**
- Hourly rate (disclosers only): median **$47.62**
- Data Engineer: 128,994 postings; yearly median $126,268 (disclosers)
- "Pay Rating" is a median-based star rating (formerly mislabelled
  "Avg. Job Rating" — it was never an average, and it rates pay, not jobs)
- Gauges use 5th–95th percentile bounds so outliers don't set the scale;
  all measures are explicit DAX, not implicit aggregations.

## How to run

1. Open `powerbi/Data Jobs Fixed/Data Jobs Fixed.pbip` in Power BI Desktop.
2. **Transform data → Manage parameters → CsvPath**: set the full path to
   the included CSV, **without quote marks**. (The included file has all
   478,895 rows and the 10 columns the visuals use; CsvPath can also point
   at the original 17-column course file.)
3. **Home → Refresh** and check the figures above.
4. **File → Save as → Power BI file (.pbix)**.

## Limitations

- Salary conclusions are limited by 4.2% disclosure; disclosers differ
  systematically from non-disclosers.
- 2024 postings only; not a current-market or NZ-specific view.
- Skills columns exist in the source data but are not analysed here.
