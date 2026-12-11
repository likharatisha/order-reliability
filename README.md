# OrderReliability | Fulfillment ETL & Data Quality

A company-style data engineering assignment using real, anonymized Brazilian marketplace order data. The operations team needs a daily order mart it can trust, and a dashboard that shows where promised delivery dates were missed.

## Open first
- Download and extract the [full project ZIP](OrderReliability.zip) for the Python pipeline, SQL, tests, sample report and instructions.
- Open [Fulfillment_Dashboard.html](Fulfillment_Dashboard.html) locally after downloading it for the completed historical report.
- Download [Instant_Data_Profiler.html](Instant_Data_Profiler.html) and open it in a desktop browser, then choose or drop a UTF-8 CSV, TSV, or JSON file (up to 200 MB (200,000,000 bytes)). The file is read in chunks and profiled locally with a progress indicator; nothing is sent to a server. The tool profiles tabular data; it cannot infer a company's KPIs from an arbitrary file. Export Excel as CSV first. The sample button lets you try it without a file.
  For very wide datasets, the browser shows the first 200 columns; the downloadable report includes all columns. After the duplicate tracker reaches its memory budget, the tool reports a verified minimum instead of claiming an exact duplicate count.

## Engineer's assignment
1. Land the original ZIP (keep the archive immutable). Ingest four feeds: orders, buyers, order items and payments.
2. Enforce data contracts: required headers and valid types, primary-grain uniqueness, reject log, a 1% bad-row gate and no orphan payment/item rows. If any input fails, staging rolls back. Unknown buyer state is exposed, not invented.
3. Build one fact row per order. Aggregate payments and items independently before joining. A separate distinct order-to-seller bridge keeps seller attribution out of the order total.
4. Publish by purchase-date partition. Record run status. The same source hash skips unchanged dates; a forced retry replaces one date inside a transaction. Row counts and payment cents must reconcile or the write rolls back.
5. Report which buyer states had most late deliveries, then check seller-order associations. Use both volume and rates, never infer that a seller caused a delay.

## Reproduce the run

Python 3.10+ and its standard library are sufficient. Get the original ZIP from [Olist on Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and save it as **olist.zip** in the extracted project folder. On Windows use **py** in place of **python3**.

    python3 pipeline.py ingest olist.zip
    python3 pipeline.py backfill --start 2016-09-04 --end 2018-06-30
    python3 pipeline.py backfill --start 2018-07-01 --end 2018-08-31
    python3 pipeline.py backfill --start 2018-09-01 --end 2018-10-17
    python3 pipeline.py backfill --start 2018-07-01 --end 2018-07-31
    python3 pipeline.py drill 2018-07-15
    python3 pipeline.py audit
    python3 pipeline.py report
    python3 -m unittest discover -s tests -v

Optional profiler logic tests: **node tests/profiler.test.cjs**. The report command writes an interactive HTML report, summary JSON and CSV aggregates. Use the CSVs in Power BI if you want a separate BI report. The archive and local database are intentionally not included.

## Verified results
- **99,441** distinct real orders from 774 calendar-date partitions (empty dates are logged too); **96,470** eligible for delivery SLA and **6,534 late (6.77%)**.
- **July–August 2018 validation window:** 12,804 orders, 12,507 eligible, 601 late (4.81%). Same rules as the earlier period. This is pipeline validation on a separate time window, not an ML accuracy metric or proof the business improved.
- July replay skipped **31** unchanged partitions. A simulated error on 15 July rolled back and preserved **152** orders; the forced retry published the same 152 orders.
- Full payment totals matched exactly between source and final fact: **R$16,008,872.12** in recorded payments, not recognized revenue.
- Buyer state SP had **1,820** late orders (4.49%); RJ had **1,495** (12.11%). Start with SP for volume and inspect RJ for rate. This suggests where to investigate, not why deliveries arrived late.
- The original upload profiler was verified on the original **103,886-row** Olist payments CSV, plus automated parsing checks.

## Plain-English interview note
A daily source export often has several lines for a single order. Joining two item rows directly to two payment rows yields four rows and can overstate totals. I aggregate each feed first, then join it to the order. Before publishing I compare counts and total payment cents against the source. I can explain exactly why rerunning a date does not add duplicates and show a failure/recovery in the run log.

Try it yourself: run **drill 2018-07-15**, use **audit** to find the failed and recovered attempts, and compare the dashboard order count before and after. Add your own test for a new rule and document the result.

Résumé bullet after you run and understand it: **AI-assisted portfolio project:** Built and tested a Python/SQL fulfillment pipeline on 99,441 Olist orders, with partition backfills, transactional rollback and source-to-target payment reconciliation; queried delivery SLA metrics in an interactive dashboard.

## What this is not
The data is an anonymized historical snapshot with final delivery outcomes. Purchase-date batches replay cohorts, not the sequence in which information originally arrived. A real deployment would ingest time-stamped change events, handle late updates with a watermark/reprocessing window, orchestrate runs, alert on failure, and enforce per-user access to raw datasets. SQLite is used for a single-writer local demo; do not run concurrent writers. No actual Airflow, cloud warehouse, payment gateway, or live production system is claimed.
