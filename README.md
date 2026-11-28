# NYC Taxi Spark Analysis

Laboratory project for the *Handling Large Data Sets* course (Project 2, Apache Spark). We use PySpark, the DataFrame API, Spark SQL and Spark MLlib to study about 20 million NYC yellow taxi trips from January to March 2024 and January to March 2025. We also measure how much three common Spark optimizations change the run time. All work ran on Spark 4.2.0 in local mode on our own laptops.

In short: taxi trips per day grew by 17.2% from the first quarter of 2024 to the first quarter of 2025, and 91.5% of the extra trips are flex fare trips. In the zones where almost every trip pays the new Manhattan congestion relief zone charge, pickups grew about as much as in the whole city.

## Contents
- [Reports](#reports)
- [Research question](#research-question)
- [Dataset](#dataset)
- [Data preparation](#data-preparation)
- [Main findings](#main-findings)
- [The four queries](#the-four-queries)
  - [Q1 Demand over time](#q1-demand-over-time)
  - [Q2 Prices, speed and tips](#q2-prices-speed-and-tips)
  - [Q3 Places and routes](#q3-places-and-routes)
  - [Q4 Zone charge](#q4-zone-charge)
- [Optimizations](#optimizations)
- [Spark MLlib extension](#spark-mllib-extension)
- [Dashboard](#dashboard)
- [Limitations](#limitations)
- [Running it](#running-it)
- [Tests](#tests)
- [Repository layout](#repository-layout)
- [Team and contributions](#team-and-contributions)
- [Data source](#data-source)

## Reports
All three reports are written.

| Report | Topic | PDF | Sources |
|---|---|---|---|
| Report 1 | Spark environment and data preparation | [reports/pdf/report1.pdf](reports/pdf/report1.pdf) | [reports/report1/](reports/report1/) |
| Report 2 | Queries and optimizations | [reports/pdf/report2.pdf](reports/pdf/report2.pdf) | [reports/report2/](reports/report2/) |
| Report 3 | Visualization, dashboard and summary | [reports/pdf/report3.pdf](reports/pdf/report3.pdf) | [reports/report3/](reports/report3/) |

Each of us wrote our own sections in Markdown (`alican-sections.md` and `berke-sections.md` in each report folder). The `build_report.py` script of each report joins the two files, and Microsoft Word saves the result as a Word file and a PDF. The public PDF copies in `reports/pdf/` leave out our student numbers.

This README sums up the reports. For the full reasoning behind a number, the report sections are the better place to read.

## Research question
**How do demand, prices and tipping of NYC yellow taxi trips change by time and place in the first quarter of 2025 compared with the first quarter of 2024, and how much of this traffic is affected by the new Manhattan congestion relief zone charge?**

The charge (`cbd_congestion_fee`) started on 5 January 2025, so the first quarter of 2025 is the first quarter with it in the data. The first quarter of 2024 is the same season one year earlier, without the charge. At first we planned to use December 2024 instead, but December has Christmas and New Year, which would mix with the effect of the charge. The same three months one year earlier gave us a fairer comparison.

We split the question into four objectives, one query for each (Q1 to Q4 below). Two winters are not an experiment, so we describe what changed together with the charge and do not claim that the charge caused it. The full problem, the objectives, the cleaning rules and every decision with its date are in [docs/analysis-plan.md](docs/analysis-plan.md).

## Dataset
- [NYC TLC Yellow Taxi Trip Records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page), January to March 2024 and 2025, one Parquet file per month, plus the Taxi Zone Lookup Table (265 zones).
- About 350 MB in total. `scripts/download_data.py` downloads the six files and the zone table into `data/raw/`, which is never committed.
- The 2024 files have 19 columns. The 2025 files have 20, because the `cbd_congestion_fee` column is new.

| Month | Raw trips |
|---|---|
| January 2024 | 2,964,624 |
| February 2024 | 3,007,526 |
| March 2024 | 3,582,628 |
| January 2025 | 3,475,226 |
| February 2025 | 3,577,543 |
| March 2025 | 4,145,257 |
| Total | 20,752,804 |

After cleaning, 19,926,016 trips (96.0%) are left: 9,227,496 in 2024 and 10,698,520 in 2025. Columns, types, missing values and the effect of each cleaning rule are in [docs/data-dictionary.md](docs/data-dictionary.md).

## Data preparation
All cleaning steps are in `src/hlds/cleaning.py`, and `clean_trips` runs them in a fixed order. Before we wrote a rule, we counted how many rows it touches in each year. A rule that removes much more in one year than in the other would change the comparison by itself.

1. **Missing values and types.** Five columns (`passenger_count`, `RatecodeID`, `store_and_fwd_flag`, `congestion_surcharge`, `Airport_fee`) are missing on exactly the same rows: 7.87% of 2024 and 20.22% of 2025. All of these rows are flex fare trips (`payment_type` 0). We keep them and mark them with `details_missing`, because dropping them would remove a fifth of the 2025 demand. A passenger count of 0 and the rate code 99 (unknown) become missing values. The missing `cbd_congestion_fee` of 2024 is never read as 0.
2. **Invalid rows.** We drop trips with a pickup outside January to March, a drop-off at or before the pickup, a duration over 5 hours, a distance of 0 miles or less, or over 100 miles, a negative `total_amount`, or a `total_amount` over 2,000 dollars. These rules remove 3.43% of 2024 and 4.46% of 2025.
3. **Duplicates.** Exact duplicate rows are dropped. We found only one in the six months.

Three decisions shaped the cleaning:
- **Negative totals only.** Our first draft dropped every row with a negative amount. It would have removed 3.64% of 2024 but 7.03% of 2025, mostly flex fare trips with a negative `fare_amount` and a positive total. So we drop only negative totals and mark the other rows with `has_negative_part`. They count as trips in Q1 and Q3 and are left out of the price queries Q2 and Q4.
- **The charge period by date.** `charge_in_force` is true for pickups from 5 January 2025, 00:00. We could not use "missing means before the charge", because the days 1 to 4 January 2025 already have the column, mostly as 0.
- **Daylight saving time in New York.** On 10 March 2024 and 9 March 2025, the clocks jumped from 02:00 to 03:00. The plain clock difference made the 2,360 trips across this hour exactly one hour too long. We read the times as New York time and convert them to UTC before we compute durations.

## Main findings
- **More trips, mostly outside working hours.** Trips per day grew from 101,401 in the first quarter of 2024 to 118,872 in the first quarter of 2025 (+17.2%). From Monday to Friday, 07:00 to 18:59, trips grew by 11.1%, and in all other hours by 22.7%.
- **Flex fare.** Flex fare trips (`payment_type` 0) make up 91.5% of the extra trips. They grew from 7,146 to 23,139 per day, while card trips grew by 4% and cash trips fell by 16%. Their share of all trips went from 7.0% to 19.5%. The data only tells us that these trips have `payment_type` 0, not how they were booked, so we describe this growth and do not explain it.
- **Places.** Brooklyn (+228.7%) and the Bronx (+213.5%) grew fastest, but they started from small numbers: in 2025 they had about 3,150 and 730 pickups per day. Most of the extra trips (about 13,600 of 17,500 per day) are still in Manhattan. The airports did not grow.
- **Prices and tips.** From 5 January to 31 March the median total price rose from 20.50 to 20.95 dollars. Card trips cost 0.35 to 0.65 dollars more per mile in every hour, which is about the size of the zone charge spread over a median trip. The median card tip is 20% in both years.
- **Zone charge.** 74% of the 2025 trips from 5 January pay the zone charge. From 5 January to 31 March, pickups grew by 13.5% in the 39 zones where at least 90% of the trips pay, about as much as in all zones (+14.5%). This shows no fall in demand in the charged zones in the first winter. Two winters cannot show what the charge caused.
- **Spark.** The most expensive step of the whole analysis is reading and cleaning the six raw files. The optimization that avoids it (caching) saved the most seconds.

![Change in trips per day from 2024 to 2025 by pickup hour and weekday](reports/report3/figures/q1_hour_weekday_change.png)

*Almost every cell is red, and the darkest ones are at night and at weekends. The two dotted boxes mark New Year's night, which fell on a Monday in 2024 and on a Wednesday in 2025. They hold the only cells that fell (Monday) and the largest rises (Wednesday).*

![Extra trips per day in the first quarter of 2025 against the first quarter of 2024, by payment group](reports/report3/figures/findings_growth_by_payment.png)

*Flex fare adds 15,993 trips per day; card trips add 3,167 and cash loses 2,203. One payment group carries almost all of the growth.*

![Change in pickups per day, zones grouped by the share of their trips that pay the zone charge](reports/report3/figures/findings_zone_groups.png)

*The zones where 90% or more of the trips pay grew by 13.5%, close to all zones (+14.5%). The long bar of +229.4% starts from a small base (834 to 2,746 pickups per day).*

## The four queries
| Query | What it answers | Code | Owner |
|---|---|---|---|
| Q1 | Demand by day, hour and weekday, daily average per year | `src/hlds/demand.py` | Alican |
| Q2 | Duration, speed, price per mile and tips by hour and payment type | `src/hlds/prices.py` | Alican |
| Q3 | Busiest pickup and drop-off zones, borough flows, top routes, airport trips | `src/hlds/places.py` | Berke |
| Q4 | Trips that pay the zone charge, by hour and zone, and their price | `src/hlds/congestion.py` | Berke |

Each query is written with the DataFrame API and, where it reads better, also in Spark SQL. Each one writes small aggregated CSV files to [results/](results/). The 15 query result files have between 2 and 1,031 rows, so the charts and the dashboard can be drawn without running Spark again. We compare the years by trips per day, because the first quarter has 91 days in 2024 (a leap year) and 90 in 2025. All times of day are New York clock times, as in the trip files.

### Q1 Demand over time
**Question.** When do people take taxis, by hour of day and day of week, and how does daily demand move from January to March?

**What Spark does.** `add_pickup_parts` adds the year, date, hour and weekday of the pickup. The daily counts and the average per year use the DataFrame API. The hour by weekday table is in Spark SQL: it counts the trips in each hour of each weekday and divides them by the number of days of that weekday in the quarter. We count those days from the dates, so an hour without any trip on one Monday still counts that Monday. Q1 counts all rows of the cleaned table.

**Key result.** The 7-day mean of 2025 is above the 2024 mean on 82 of the 83 days. The weekend grew most (Saturday +23.5%, Sunday +23.7%) and the middle of the week least (about +12%). The busiest hour of the week moved from Thursday 18:00 in 2024 (8,991 trips per day) to Saturday 19:00 in 2025 (9,925).

Script: `scripts/query_demand.py`. Results: `results/q1_daily_trips.csv`, `q1_daily_average.csv`, `q1_hour_weekday.csv`.

![Trips per day from January to March, 2025 against the 2024 day with the same weekday](reports/report3/figures/q1_daily_trips.png)

*We line up each 2025 day with the 2024 day of the same weekday, because the weekly wave is larger than the change between the years. The thick 7-day means are close in the first days of January and then the gap opens. The dotted line marks the start of the zone charge.*

### Q2 Prices, speed and tips
**Question.** How do duration, speed, price per mile and tip percentage change by hour and by payment type?

**What Spark does.** Q2 leaves out the rows with `has_negative_part`, so 9,206,634 trips remain in 2024 and 10,383,328 in 2025. Durations come from the New York times converted to UTC. Speed and price per mile use `try_divide`, because Spark 4 stops with an error on a division by zero. The tip percentage is computed only for card payments, because cash tips are not recorded. Flex fare is its own group next to credit card, cash and "other". Medians come from `percentile_approx`.

**Key result.** In Q2, flex fare grew from 6,917 to 19,637 trips per day (2.84 times as many) and grew in every hour. In 2025 it is 41% of the trips at 04:00. The median price per mile of card trips rose from 11.88 to 12.37 dollars, and the median card tip is exactly 20% in both years. We compare medians, because a few trips with a distance close to 0 pull the means far up (in 2025 the mean price per mile of flex fare is 48.26 dollars, and the median is 8.78).

Scripts: `scripts/query_prices.py` and `scripts/query_borough_payment.py`. Results: `results/q2_*.csv`.

![Trips per day by pickup hour in four panels, one per payment group](reports/report3/figures/q2_trips_by_hour_payment.png)

*2024 is dashed and 2025 solid, and each panel has its own scale. Credit card hardly moved and cash fell in every hour, while flex fare grew in every hour and its peak moved from 19:00 to 22:00.*

### Q3 Places and routes
**Question.** Which zones and boroughs have the most pickups and drop-offs, and which routes and airport trips are the busiest?

**What Spark does.** The trip table only has zone numbers, so `add_zone_names` joins the zone table twice, once for the pickup and once for the drop-off zone. Zones 264 (`Unknown`) and 265 (`Outside of NYC`) are placeholders, so they are left out of the rankings but kept in the borough flows. We group by zone number and not only by name, because some zone names belong to more than one zone number. The top routes are ranked in Spark SQL with `ROW_NUMBER` per year.

**Key result.** Manhattan to Manhattan is 84.6% of the trips in 2024 and 83.6% in 2025. Midtown Center is the busiest pickup zone in both years (4,863 and 5,492 trips per day). Trips inside Brooklyn grew from 487 to 1,887 per day, while trips from JFK went from 4,487 to 4,423.

Script: `scripts/query_places.py`. Results: `results/q3_*.csv`.

![Share of each payment group in the pickups of four boroughs, 2024 and 2025](reports/report3/figures/q3_borough_payment.png)

*The flex fare share went from 7.2% to 17.8% in Manhattan, but from 33% to 74% in Brooklyn and from 27% to 71% in the Bronx. The bars show shares, not size: most flex fare trips are still in Manhattan.*

### Q4 Zone charge
**Question.** What share of the trips pays the congestion relief zone charge, where and when do these trips happen, and how do demand and prices compare with the same days before the charge?

**What Spark does.** Q4 compares 5 January to 31 March in both years (87 days in 2024, 86 in 2025), so every 2025 trip in Q4 falls under the charge. A trip pays when `cbd_congestion_fee` is above 0. A missing value, as in all of 2024, means "does not pay" and is never read as 0 dollars. As in Q2, rows with `has_negative_part` are left out and prices are compared by medians.

**Key result.** On the same days, there are 14.4% more trips per day in 2025 (116,755). 74% of them pay the charge, from 61% at 05:00 to 88.1% at 02:00. The median total price is 21.54 dollars for the trips that pay and 18.45 dollars for the others, but the paying trips are also a little longer (median 1.80 miles against 1.64), so the gap is not the charge alone.

Script: `scripts/query_congestion.py`. Results: `results/q4_*.csv`.

![Share of trips that pay the zone charge in the 15 busiest pickup zones of 2025](reports/report3/figures/q4_charge_share_by_zone.png)

*Nine of the 15 zones have a share between 99.3% and 99.6%, so they look like zones inside the charge area. In the others only part of the trips pay, for example 41% at JFK and 32% in Upper East Side North.*

## Optimizations
| Optimization | Before | After | Median before | Median after | Change |
|---|---|---|---|---|---|
| O1 caching, Q1 and Q2 in a row | clean the raw files for every result | clean once and `cache()` | 281.5 s | 187.7 s | -33.3% |
| O2 broadcast join, zone joins of Q3 | sort merge join | `broadcast()` on the zone table | 24.5 s | 18.7 s | -23.6% |
| O3 storage, March 2025 daily summary | plain Parquet | Parquet partitioned by pickup date | 1.98 s | 1.15 s | -42.0% |

**How we measured.** We fixed the method before we wrote any optimization, so that we could not choose it after seeing the results. Every case runs through `scripts/run_benchmarks.py`, which uses `src/hlds/timing.py`:
- one warm-up run and five measured runs; the table shows the median, and we keep the minimum and maximum;
- Spark's cache is cleared before every run, so each run starts the same way;
- after the runs we save the final `explain()` plan of each case (`isFinalPlan=true`) in `results/plans/`, so we can show why the time changed;
- nothing else runs on the laptop during a measurement.

Each optimization was measured on the laptop of the team member who wrote it, with the same data and Spark settings before and after. O1 ran on an Intel Core i7-14650HX with 24 threads and 32 GB RAM, O2 and O3 on an Intel Core i7-13650HX with 20 threads and 16 GB RAM. Both used Spark 4.2.0 in local mode (`local[*]`) with 6g driver memory. The laptops are different, so the times should only be compared within a row. The times with the machine details are in `results/timings_alican.csv` and `results/timings_berke.csv`.

**Why the time changed.**
- **O1 caching** saves about 94 seconds per run. Without the cache, each of the five results of Q1 and Q2 reads and cleans the six raw files again, and that step alone takes about 30 seconds. The runs before caching spread from 230.1 to 349.9 seconds, so we only claim that the saving is large, about a third.
- **O2 broadcast join** saves about 6 seconds. The sort merge join shuffles and sorts the 19.9 million cleaned trips for each of the two zone joins. With `broadcast()`, the 265 zone rows are sent to every task once and reused for the second join. In the before case we turned off Spark's automatic broadcast, which would otherwise pick a broadcast join for a 12 KB table by itself. So the measurement shows what a shuffle join of 20 million rows costs, not how our query scripts normally run.
- **O3 partitioned storage** has the largest percentage but saves only 0.83 seconds. Spark finds the 31 folders of March 2025 from the folder names, reads only those and skips the other 150 days. The query is short, and much of what is left is fixed work for every query.

In every case the slowest run after the change is faster than the fastest run before it, so the change is larger than the noise. The three were measured on different queries and laptops, so their savings cannot be added up.

![Median and single runs before and after for O1, O2 and O3](reports/report3/figures/performance_before_after.png)

*Bars are medians and dots are single runs. Each panel has its own axis, because O1 takes more than a hundred times as long as O3. Note the wide spread of O1 before caching.*

## Spark MLlib extension
The queries compare places and hours one at a time. The MLlib extension asks which pickup zones are busy at the same hours of the week.

- **Profile of a zone.** For each pickup zone we count the 2025 trips in each of the 168 hours of the week and divide by the number of days of that weekday, as in Q1. Then we divide each of the 168 numbers by the total of the zone's week, so the profile says *when* a zone is busy and not *how* busy it is. Without this step KMeans would group the zones by size.
- **Which zones.** The 192 pickup zones with at least 10 trips per day in 2025. They hold 99.6% of the 2025 trips (118,390 of 118,872 per day).
- **Model.** `VectorAssembler` turns the 168 shares into one feature vector, and `KMeans` with a fixed seed groups them. The script reads the cleaned table partitioned by pickup date (O3), so the raw files are not cleaned again.

We fitted k = 2 to 8 and scored each result with the silhouette of `ClusteringEvaluator`:

| k | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|
| Silhouette | 0.362 | **0.396** | 0.345 | 0.250 | 0.357 | 0.296 | 0.258 |

We chose k = 3, the highest score. A silhouette of about 0.40 means that the groups are real but overlap, so we read them as typical rhythms and not as sharp classes.

| Group | Zones | Pickups per day 2024 | Pickups per day 2025 | Change |
|---|---|---|---|---|
| 1 All day: the Manhattan core and the airports | 73 | 88,225 | 99,440 | +12.7% |
| 2 Weekend nights | 16 | 9,763 | 12,926 | +32.4% |
| 3 Weekday mornings in residential zones | 103 | 2,991 | 6,025 | +101.5% |

Group 3 has 99 of its 103 zones outside Manhattan. The fastest growth is in zones with a weekday morning rhythm and in zones with a weekend night rhythm, both outside the hours when Manhattan's core is busiest. We expected JFK and LaGuardia to form a group of their own, but their trips are spread over the week like those of the busy Manhattan zones, so they fall into group 1.

The code is in `src/hlds/zone_groups.py` and `scripts/query_zone_groups.py`. The results are in `results/ml_zone_silhouette.csv`, `results/ml_zone_groups.csv` and `results/ml_group_profiles.csv`.

![Weekly demand profile of the three zone groups found by KMeans](reports/report3/figures/ml_zone_group_profiles.png)

*Each panel is the mean share of the week's trips in each hour of 2025. Group 1 is busy all day, group 2 peaks on Friday and Saturday nights, and group 3 has a sharp peak every weekday morning.*

## Dashboard
The dashboard is a Streamlit app with Plotly charts. It reads only the small CSV files in `results/` with pandas, so Spark does not run and it opens in a few seconds. From the repository root:

```
streamlit run dashboard/app.py
```

| Tab | Question |
|---|---|
| Key findings | What changed between the first quarter of 2024 and 2025, and what does it mean? |
| Q1 · Demand | When do people take a taxi? |
| Q2 · Prices and tips | How do prices, speed and tips differ by hour and payment group? |
| Q3 · Places | Where do the trips start and end? |
| Q4 · Zone charge | Which trips pay the zone charge, when and where? |
| Performance | Did the optimizations help? |

A few choices we made:
- **The same color for the same thing everywhere.** Each payment group and each year has one color, defined once in `dashboard/colors.py`. No chart relies on color alone: every chart has a legend or labels, hover text and a table.
- **Flex fare on its own.** Every chart that compares the years shows flex fare as its own bar, line or color, because a chart of all trips together would hide where the growth comes from.
- **The numbers behind every chart.** Each chart names its source file and has a *Show the numbers* table. The summary numbers of the key findings tab are computed from the same files (`dashboard/findings.py`).
- **Few controls.** The Q3 tab can switch between pickup and drop-off zones and show 5 to 20 zones, and the Q4 tab can show 5 to 25 zones. Each result file is already grouped for one question, so we left out date and borough filters.

`python scripts/export_charts.py` saves the same charts as PNG files for the report (`reports/report3/figures/`), so the report and the dashboard always show the same charts.

![The key findings tab of the dashboard](reports/report3/screenshots/dashboard-key-findings.png)

*The key findings tab: five summary numbers at the top, then one chart and a short explanation for each finding. The sidebar explains the data and the colors.*

![The Q3 tab of the dashboard](reports/report3/screenshots/dashboard-q3-places.png)

*The Q3 tab with its two controls: pickup or drop-off zones, and the number of zones to show.*

![The Q4 tab of the dashboard](reports/report3/screenshots/dashboard-q4-zone-charge.png)

*The Q4 tab: trips per day from 5 January, the share of trips that pay, and the median price of paying and other trips, followed by the share by hour.*

The screenshots of the other tabs are in [reports/report3/screenshots/](reports/report3/screenshots/).

## Limitations
The full list is in Section 6 of Report 3.
- **Two winters and no comparison group.** We see what changed together with the zone charge, not what the charge caused. Inside 2025 only 1 to 4 January come before the charge, and they are holidays.
- **No statistical tests.** We describe differences between two quarters without confidence intervals. Large percentages on small bases, such as Brooklyn and the Bronx, can change a lot with a few hundred trips.
- **Only yellow taxis.** We did not use green taxi or for-hire vehicle data, so we cannot tell whether the new flex fare trips came from other services.
- **Cleaning affects flex fare more.** Cleaning removes 13.52% of flex fare rows in 2024 and 8.01% in 2025, against 2.56% and 3.56% of the others, mostly because of distances of 0. This makes the flex fare growth look a little larger than in the raw files.
- **The zone charge is inside the prices.** In 2025 `total_amount` includes the charge, so price per mile and the tip percentage of the two years are not measured on the same base. We did not repeat them with `fare_amount`.
- **Reversed trips.** When a negative total is dropped, the trip it seems to reverse stays. About 1% to 1.4% of the trips we count may have been reversed afterwards.
- **Approximate medians.** We use `percentile_approx`, so very small differences between the years, such as 0.1 mph in speed, should not be read as real.
- **Timings.** Each optimization was measured on one laptop in local mode. On a cluster, reading, shuffling and memory would weigh differently, so the savings may not hold there.

## Running it
The setup of Python, Java 17 or newer and PySpark 4.2.0 on Windows is described step by step in [docs/environment.md](docs/environment.md). After that, from the repository root:

```
python scripts/download_data.py          # six monthly files and the zone table into data/raw/ (about 350 MB)
python scripts/query_demand.py           # Q1; query_prices.py, query_places.py and query_congestion.py work the same way
python scripts/query_borough_payment.py  # trips by year, pickup borough and payment group
python scripts/write_clean_tables.py     # cleaned copies for O3 in data/derived/
python scripts/query_zone_groups.py      # MLlib zone groups (reads the partitioned cleaned table)
python scripts/run_benchmarks.py --machine <label> [--case O1] [--repeats 5]
python scripts/export_charts.py          # charts as PNG for Report 3
streamlit run dashboard/app.py           # the dashboard
python reports/report3/build_report.py   # Report 3 as Word and PDF (needs Microsoft Word)
python -m unittest discover -s tests -t .
```

The dashboard and `export_charts.py` only need the CSV files that are already in `results/`, so they work without downloading the data.

## Tests
There are 174 tests in 22 files in `tests/`. Run them from the repository root:

```
python -m unittest discover -s tests -t .
```

Most of them run on a small local Spark session with a few hand-made rows. Some check things that are easy to get wrong without an error: the O2 tests check the join type in the saved plan, one test checks that a saved plan is the final plan, and one dashboard test runs the whole app on the real result files with Streamlit's test tool.

## Repository layout
```
dashboard/   Streamlit app and Plotly charts for Report 3
docs/        plan, analysis plan, data dictionary, environment guide, contributions
src/hlds/    Spark session, loading, cleaning, queries, optimizations, timing
scripts/     download, query, benchmark and profiling scripts
results/     aggregated query outputs, timings and saved query plans
reports/     report sources, build scripts and screenshots
reports/pdf/ the three finished reports as PDF
tests/       unit tests, most of them on a small local Spark session
data/        local data files (not tracked)
```

## Team and contributions
| Member | Branch | Main work |
|---|---|---|
| Alican Kaya | `alican` | Repository, plan and work rules; dataset and download script; shared helpers for the Spark session, paths and timing; cleaning of missing values and types; Q1, Q2 and the borough and payment grouping; the measuring script and O1; the Q1, Q2 and performance charts; the report build scripts; chart interpretation, limitations and conclusions |
| Berke Arda Türk | `berke` | Environment guide and pinned packages; loading the data and documenting the schema; invalid and duplicate rows; descriptive statistics; Q3 and Q4; O2 and O3; the choice of Streamlit and Plotly; the Q3 and Q4 charts and the final dashboard with the key findings tab; the MLlib extension |

Each of us worked on our own branch, and finished tasks went to `main` through pull requests. The work rules are in [CONTRIBUTING.md](CONTRIBUTING.md), the task list with owners is in [docs/PLAN.md](docs/PLAN.md), and who did what for each report, file by file, is in [docs/contributions.md](docs/contributions.md).

## Data source
Trip data and the zone lookup table: NYC Taxi and Limousine Commission (TLC), [TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page). The TLC notes that the trip data was collected by technology providers and makes no claims about its accuracy. The data files are not part of this repository.
