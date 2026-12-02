# Data Lakehouse & Pipelines: 40-Question MCQ

**4 sections × 10 questions** · The correct answer is marked with ✅ in each question, with a short explanation under it.

---

## Section 1: Data Lakehouse Concepts & Open Table Formats

**1.** A 20-minute analytical query starts at 10:00. At 10:05 another job commits new data to the same Iceberg table. What does the long-running query see?

- A. An error, because the table changed
- B. A mix of both snapshots, depending on which files it opens next
- **C. Only the snapshot that was current when it started** ✅
- D. The new data too, as soon as the 10:05 job commits it

> **Answer: C.** Readers work against one immutable snapshot (snapshot isolation), so a query sees a consistent table state from start to finish.

**2.** Which statement correctly contrasts **schema-on-read** and **schema-on-write**?

- A. Both validate structure at write time but use different file formats
- **B. Schema-on-read applies structure when data is queried, while schema-on-write validates it when data is stored** ✅
- C. Schema-on-read requires every file to be rewritten whenever a column is added
- D. Schema-on-write applies structure only at query time, which is how raw lakes work

> **Answer: B.** A raw data lake is typically schema-on-read. Warehouses and table formats such as Iceberg add schema-on-write enforcement.

**3.** What is the main advantage of an **open table format** over a proprietary warehouse's storage format?

- **A. Many engines can share one copy of the data** ✅
- B. It guarantees the same feature support in every engine, with no version differences
- C. It removes the need for a catalog because the files describe themselves completely
- D. Queries always run faster, because open formats skip all metadata reads

> **Answer: A.** An open specification lets several compatible engines (Athena, Spark, Trino and others) work on the same table, avoiding lock-in and copies. Feature support still varies by engine and version.

**4.** A DELETE runs on a merge-on-read Iceberg table. What happens to the original Parquet file that contained the deleted row?

- **A. It stays; a delete file records the removal until compaction rewrites it** ✅
- B. It is moved to an archive folder and kept as a backup copy
- C. It is rewritten immediately without the row, and the old file is deleted from S3 at once
- D. It is deleted, and the table's metadata is rebuilt from scratch

> **Answer: A.** Merge-on-read writes a small delete file and leaves the data file untouched. Readers apply the deletes, and compaction later rewrites the data file without the row.

**5.** What is the difference between an Iceberg **tag** and a **branch**?

- A. They're the same thing, but tags are used only in Spark and branches in Athena
- **B. A tag is fixed on one snapshot; a branch can keep moving** ✅
- C. A tag is a named column label, while a branch is a copy of the data files
- D. A branch is read-only history, while a tag accepts new commits over time

> **Answer: B.** A tag permanently names one snapshot (for example a month-end state). A branch is a named line of snapshots that accepts new commits, which is what Write-Audit-Publish uses.

**6.** A compaction job just rewrote thousands of small files into fewer large ones. Can users still **time travel** to a snapshot from before the compaction?

- A. Yes, but only for the data of the single largest file
- B. No, because compaction deletes all earlier snapshots immediately
- C. No, because rewritten files can no longer be matched to old snapshots
- **D. Yes, as long as that snapshot hasn't been expired, because the old files remain until expiration cleans them up** ✅

> **Answer: D.** Compaction creates a new snapshot and leaves earlier ones intact. The old files are only removed once snapshots that reference them are expired.

**7.** Query planning on an Iceberg table is slow even after compaction, and the table has thousands of tiny **manifest** files. Which maintenance action targets this?

- A. Rewrite data files again, because manifests are compacted together with the data automatically
- B. Change the partition spec
- C. Increase snapshot retention
- **D. Rewrite manifests, to consolidate the small manifest files** ✅

> **Answer: D.** Many small manifests add planning overhead. Rewriting manifests merges and reorganises that metadata. Compaction only rewrites data files.

**8.** A company needs BI dashboards on governed SQL tables and also data scientists training ML models on the same raw files and images. Why is a lakehouse a good fit?

- **A. One storage layer serves both SQL analytics and ML on open files** ✅
- B. It forces ML and BI teams to keep separate copies synced nightly by design
- C. It replaces all SQL engines with a single built-in query language for ML
- D. It avoids storage costs entirely

> **Answer: A.** A lakehouse keeps data in open formats on cheap object storage and adds table management on top, so SQL, BI and ML tools can all use it without duplicate copies.

**9.** An Iceberg events table is partitioned by `user_id`, and there are 5 million users. What problem should you expect?

- A. Iceberg refuses to commit more than a thousand partitions
- **B. Millions of tiny files, which slow planning** ✅
- C. Time travel stops working because partitions are too numerous to snapshot
- D. Queries can no longer filter on user_id because it is a partition column

> **Answer: B.** Partitioning on a very high-cardinality column creates the small-files problem. Partition on something like a date, and use sorting or bucketing for the user column.

**10.** Which workload is a **poor fit** for an Iceberg table on S3?

- A. Nightly batch updates to a customer table analysed by several query engines
- B. Sharing one governed table between Athena and Spark
- **C. Thousands of single-row, millisecond-latency OLTP transactions per second** ✅
- D. Large analytical scans over years of events, with occasional corrections and deletes

> **Answer: C.** Iceberg is built for large analytical tables. High-rate, single-row transactional workloads belong in an OLTP database.

---

## Section 2: Lakehouse on AWS

**11.** A finance team's Athena queries occasionally scan tens of terabytes by mistake and run up the bill. Which feature caps this?

- **A. An Athena workgroup with a per-query data-scanned limit** ✅
- B. A smaller Parquet row group size
- C. An S3 lifecycle rule that deletes large result files after a day, to limit scans
- D. Lake Formation column masking

> **Answer: A.** Workgroups can enforce a per-query data scan limit and track costs per team, and a query that exceeds the limit is cancelled.

**12.** Analysts already use Amazon Redshift and want to query Iceberg tables in S3 without loading the data. Which feature enables this?

- A. Redshift COPY from the table's metadata folder, run nightly
- B. A Glue crawler that converts the table to a Redshift table
- **C. Redshift Spectrum** ✅
- D. Amazon Athena federated queries running inside the cluster

> **Answer: C.** Spectrum queries data in S3 through an external schema backed by the Glue Data Catalog. Feature and version limits apply for Iceberg.

**13.** A Glue job processes new CSV files that land in S3 every hour. Which Glue feature helps it process only files it hasn't handled yet?

- A. Spark broadcast joins
- B. Crawlers, which delete processed files
- C. Job timeouts, which end the run once old files are seen
- **D. Job bookmarks, which remember what earlier runs already processed** ✅

> **Answer: D.** Job bookmarks keep state between runs so a job can pick up only new data instead of reprocessing everything.

**14.** Some cold files of a live Iceberg table are queried only a few times a year and sit in S3 Standard. Which cost-saving change is safe?

- **A. Move them to S3 Intelligent-Tiering, which keeps instant access** ✅
- B. Move them to S3 Glacier Deep Archive, since queries are rare anyway
- C. Compress them with gzip in place
- D. Delete the metadata files that refer to them, keeping only the data files

> **Answer: A.** Files in a live table must stay readable. Intelligent-Tiering moves objects between access tiers automatically while keeping millisecond access. Deep Archive requires a restore, and deleting metadata breaks the table.

**15.** Each regional manager must see only the rows for their own region in the same Athena table. Which Lake Formation capability fits?

- A. Separate S3 buckets with a copy of the data for each region
- B. An IAM policy that blocks queries containing the word region
- C. Column-level grants hiding the region column from managers
- **D. Row-level data filters granted to each manager's role, using a region condition** ✅

> **Answer: D.** Lake Formation data filters apply row-level (and column-level) restrictions, so one table can safely serve different audiences.

**16.** A Kinesis Data Firehose delivery stream writes to S3. How does its **buffer size and interval** affect the lake?

- A. Buffers only affect encryption, never the number or size of files
- **B. Longer buffers give fewer, larger files but higher latency** ✅
- C. Longer buffers lose data, so they must always be kept under a minute
- D. Shorter buffers always produce larger files because data arrives faster

> **Answer: B.** Firehose flushes when the buffer fills or the interval ends. Short buffers mean fresher data but many small files, and long buffers do the opposite.

**17.** You need AWS DMS to copy a database once and then keep the target in sync. Which task type fits?

- A. Validation only
- B. Full load only, rerun every night with a bigger instance to catch up on changes
- **C. Full load plus ongoing replication (CDC)** ✅
- D. CDC only

> **Answer: C.** Full load plus CDC copies the existing data first and then streams ongoing inserts, updates and deletes.

**18.** A team wants automated rules such as 'order_id must be unique' and 'amount must not be null' evaluated inside Glue ETL jobs. Which feature fits?

- A. Athena workgroup limits
- B. S3 object lock rules that block files with null values from landing
- C. Lake Formation tag-based rules that reject bad rows during writes
- **D. AWS Glue Data Quality rules, evaluated inside the job** ✅

> **Answer: D.** Glue Data Quality lets you define rules for completeness, uniqueness and more, evaluate them in Glue jobs, and act on the results.

**19.** Lake Formation permissions are granted on a table, yet a user's Athena query fails with an access error on the S3 path. What was likely missed?

- A. The user must be added to the Glue crawler's IAM role
- B. Athena needs the table converted to Hive format first
- **C. The S3 data location wasn't registered with Lake Formation, so it can't grant access to the files for the query** ✅
- D. The query must use the Spectrum external schema

> **Answer: C.** Lake Formation can only vend access to S3 data locations that have been registered with it.

**20.** A 500 GB CSV dataset is queried often in Athena and costs a lot. What's a quick conversion that cuts the cost?

- A. Copy the CSV files into the Glue Data Catalog so that columns are indexed automatically
- **B. Run a CTAS query that writes the data as partitioned Parquet** ✅
- C. Increase the Athena workgroup's concurrency limit
- D. Rename the files with a .parquet extension

> **Answer: B.** CTAS rewrites the data in a columnar, compressed format, and partitioning lets queries skip data. Athena then scans far fewer bytes.

---

## Section 3: SQL

**21.** `SELECT COALESCE(phone, mobile, 'n/a')` – what is returned when `phone` is NULL and `mobile` is '555'?

- A. NULL, because one of the inputs is NULL
- B. An error, because the types don't match
- C. 'n/a', because the first column is NULL
- **D. '555', the first non-NULL value** ✅

> **Answer: D.** COALESCE returns its first non-NULL argument, evaluated left to right.

**22.** How do you count **only paid** orders alongside all orders in a single query?

- A. `GROUP BY status` with `LIMIT 1`
- B. `COUNT(status = 'PAID')`, which counts only the rows where the test is true
- C. `HAVING status = 'PAID'`
- **D. `SUM(CASE WHEN status = 'PAID' THEN 1 ELSE 0 END)` next to `COUNT(*)`** ✅

> **Answer: D.** Conditional aggregation uses CASE inside an aggregate. `COUNT(expr)` counts non-NULL values, and a false result is still non-NULL.

**23.** Which function returns the **previous** row's value within an ordered partition?

- **A. `LAG(amount) OVER (PARTITION BY customer ORDER BY order_date)`** ✅
- B. `FIRST_VALUE(amount) OVER (ORDER BY order_date DESC)` per customer, which also does it
- C. `NTILE(2) OVER (ORDER BY order_date)`
- D. `LEAD(amount) OVER (PARTITION BY customer ORDER BY order_date)`, which looks backward

> **Answer: A.** LAG looks at earlier rows and LEAD looks at later rows. NTILE splits rows into buckets.

**24.** `orders(id, total)` is joined to `order_items` (several rows per order): `SELECT SUM(o.total) FROM orders o JOIN order_items i ON i.order_id = o.id`. What's wrong?

- A. SUM can't be used on joined tables
- B. The join drops orders that have several items
- **C. Each order's total is counted once per item row, so the sum is inflated; aggregate before joining or use DISTINCT orders** ✅
- D. Nothing; SUM automatically ignores repeated order rows

> **Answer: C.** A one-to-many join repeats each order row once per item. Aggregating the child table first (or summing the distinct orders) avoids double counting.

**25.** A column has the values 5, 5, NULL, 7. What does `COUNT(DISTINCT col)` return?

- A. 1, because only the repeated value counts
- **B. 2, since NULL is skipped and 5 counts once** ✅
- C. 3, because NULL counts as its own distinct value in the result
- D. 4, because DISTINCT is ignored for COUNT

> **Answer: B.** COUNT(DISTINCT col) ignores NULLs and counts each distinct non-NULL value once, so 5 and 7 give 2.

**26.** Why does `SELECT dept, name, COUNT(*) FROM emp GROUP BY dept` fail?

- **A. `name` is neither grouped nor aggregated, so its value is ambiguous** ✅
- B. `dept` can't be both selected and grouped
- C. COUNT(*) can't be combined with a GROUP BY on a text column in the same query
- D. GROUP BY must list every column in the table, even those that aren't selected

> **Answer: A.** Every selected column must either be in GROUP BY or inside an aggregate function, because a group contains many names.

**27.** Which function gives tied rows the same rank and then **skips** the following numbers?

- A. `NTILE()`, which skips numbers after ties
- B. `ROW_NUMBER()`, which assigns equal numbers to ties
- **C. `RANK()`** ✅
- D. `DENSE_RANK()`, which also skips numbers after ties

> **Answer: C.** RANK gives 1, 2, 2, 4. DENSE_RANK gives 1, 2, 2, 3, and ROW_NUMBER never repeats a number.

**28.** Which query lists employees who earn more than their **manager**?

- A. `SELECT * FROM employees WHERE salary > MAX(salary)`
- **B. Self-join `employees e` to `employees m` on `e.manager_id = m.id`, then filter `e.salary > m.salary`** ✅
- C. `SELECT * FROM employees GROUP BY manager_id HAVING salary > 0`
- D. Join employees to departments on name and compare totals

> **Answer: B.** The manager is another row in the same table, so the table is joined to itself with two aliases.

**29.** Which query finds duplicate emails in a `users` table?

- **A. `GROUP BY email HAVING COUNT(*) > 1`** ✅
- B. `SELECT email FROM users ORDER BY email LIMIT 1`
- C. `SELECT DISTINCT email FROM users`, which lists only the duplicated ones
- D. `SELECT email FROM users WHERE COUNT(email) > 1`

> **Answer: A.** Group by the column and keep the groups with more than one row. Aggregates can't be used in WHERE, and DISTINCT removes duplicates instead of finding them.

**30.** A query uses `LIMIT 10` with no `ORDER BY`. What is guaranteed?

- A. An error without ORDER BY
- B. The 10 most recently modified rows, returned in a stable order every time
- **C. Up to 10 rows, but which ones is not guaranteed** ✅
- D. The first 10 rows in the order they were inserted, on every engine

> **Answer: C.** Without ORDER BY, row order is undefined, so repeated runs can return different rows. Add ORDER BY for deterministic results.

---

## Section 4: ETL / ELT Pipelines

**31.** Which statement about **CDC and streaming** is correct?

- A. Streaming is a database feature that captures changes
- B. CDC copies the full table on each run
- **C. CDC captures row changes, which can be delivered as a stream or in batches** ✅
- D. CDC always means a Kafka stream

> **Answer: C.** CDC is a technique for capturing changes. Streaming is a delivery or processing model, and CDC output can be streamed or loaded in batches.

**32.** A daily Airflow job uses `now()` to decide which day to process. After a failure, it is rerun two days later and loads the wrong day. What's the fix?

- **A. Use the run's logical date as a parameter, so reruns process the same window** ✅
- B. Schedule an extra manual run each morning to catch whatever the failed run missed
- C. Delete the failed run's output
- D. Switch from now() to current_date(), which fixes the problem as long as the clock is right

> **Answer: A.** Pipelines should take their time window from the scheduled (logical) date, not the wall clock, so backfills and reruns are reproducible.

**33.** Some incoming records fail validation (wrong types), but the pipeline should keep running. What's the common pattern?

- A. Convert every bad value to NULL
- **B. Route bad records to a dead-letter location with the error reason, and continue** ✅
- C. Stop the whole pipeline and wait until the source team fixes every bad record by hand
- D. Silently drop the bad records

> **Answer: B.** A dead-letter (quarantine) location keeps the bad records and the reason, so good data flows and failures can be investigated and replayed.

**34.** The source system adds a new column. How should the Bronze layer handle it?

- **A. Land raw data as-is; evolve Silver deliberately** ✅
- B. Reject the whole batch until Bronze's schema is changed by hand
- C. Automatically add the column to Gold and every dashboard immediately
- D. Drop unknown columns silently so nothing downstream ever changes

> **Answer: A.** Bronze should preserve what the source sent. Downstream layers then adopt the new column through a deliberate schema change, with alerting for unexpected drift.

**35.** A job guarantees **at-least-once** delivery. What can the target see?

- A. Some records missing, because failures are never retried at all
- B. Records in guaranteed order
- C. Every record exactly once, because retries are always deduplicated automatically
- **D. Every record at least once, so duplicates are possible** ✅

> **Answer: D.** At-least-once means no loss but possible duplicates. At-most-once may lose records, and exactly-once effects need idempotent or deduplicating sinks.

**36.** What is **data lineage** mainly used for?

- A. Speeding up joins
- B. Encrypting columns at rest
- C. Compressing old partitions to save storage
- **D. Tracing where data came from and which downstream tables or reports depend on it** ✅

> **Answer: D.** Lineage shows the upstream sources and downstream consumers of a dataset, which helps with impact analysis, debugging and audits.

**37.** Why do dimension tables often use a **surrogate key** instead of the natural key?

- A. It avoids the need for joins
- **B. It stays stable and unique even if the source key changes or repeats** ✅
- C. It makes the table smaller than any natural key could ever be, because surrogate keys never need indexes
- D. It encrypts the business identifier

> **Answer: B.** Source keys can change, be reused or collide across systems. A generated surrogate key keeps joins stable, and it's also what lets SCD2 hold several versions of one entity.

**38.** Which monitoring signal best catches a pipeline that silently stopped loading?

- A. CPU utilisation of the Spark driver node over the previous hour
- **B. Freshness: time since the last load** ✅
- C. The average size of Parquet row groups
- D. The number of columns in the Gold tables

> **Answer: B.** A freshness check (and row-count anomaly checks) flags stalled or empty loads even when nothing throws an error.

**39.** A watermark table stores the last processed timestamp. When should it be updated?

- A. Once a week
- B. After every row
- C. At the start of the run, so a crash can never reprocess the same rows twice
- **D. Only after the data commit succeeds** ✅

> **Answer: D.** Advancing the watermark before the commit risks skipping data if the job fails. Updating it only after a successful commit means a failed run is simply retried.

**40.** A dimension table of 5,000 rows changes slightly each day. What's a sensible load strategy?

- A. A streaming job that runs continuously
- B. Log-based CDC with ordering and tombstones, always
- **C. A simple full refresh each run is fine, since it is cheap and avoids CDC complexity** ✅
- D. Watermark loads that miss deletes

> **Answer: C.** Pick the simplest approach that meets the need. For a tiny table, reloading everything is cheap and also captures deletes, while CDC adds complexity that isn't justified.

---

## Answer Key

| Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|---|---|
| 1 | C | 11 | A | 21 | D | 31 | C |
| 2 | B | 12 | C | 22 | D | 32 | A |
| 3 | A | 13 | D | 23 | A | 33 | B |
| 4 | A | 14 | A | 24 | C | 34 | A |
| 5 | B | 15 | D | 25 | B | 35 | D |
| 6 | D | 16 | B | 26 | A | 36 | D |
| 7 | D | 17 | C | 27 | C | 37 | B |
| 8 | A | 18 | D | 28 | B | 38 | B |
| 9 | B | 19 | C | 29 | A | 39 | D |
| 10 | C | 20 | B | 30 | C | 40 | C |
