# Data Analytics Interview Preparation

## Technical Questions

### 1. Explain a `LEFT JOIN` and when you use it.
A `LEFT JOIN` returns **all rows from the left (primary) table** and the matching rows from the right (secondary) table. When there is no match in the right table, columns from the right table return `NULL`.
* **When to use it:** When you must preserve every record in your base population—such as listing all customers or branches even if they have zero orders or missing targets in a period—without silently dropping rows like an `INNER JOIN` would.

### 2. How do you handle missing data?
1. **Audit first:** Measure missingness counts and percentages per column and check whether missing values are random or tied to specific segments, sources, or time windows.
2. **Choose a treatment based on context:**
   * **Drop** rows/columns only when missingness is tiny and non-biasing, or when a target/key identifier is missing.
   * **Impute** using median (for skewed numeric data), mean (only for roughly symmetric data without strong outliers), mode/category label (e.g., `"Unknown"`), or domain/forward-fill logic for ordered time series.
   * **Flag missingness** with an indicator column when "missing" itself carries signal (e.g., skipped optional field or unrecorded sensor reading).
3. **Validate impact:** Compare summary metrics before and after cleaning so imputation does not distort distributions.

### 3. Mean versus median: when do you prefer each?
* **Mean** is the arithmetic average of all values; it uses every observation but is **sensitive to outliers and skew**. Best for roughly symmetric distributions where extreme values are valid and meaningful to total/average weight.
* **Median** is the middle value when data is ordered; it is **robust to outliers and heavy skew**. Best for skewed metrics like income, transaction amounts, delivery times, or error/latency distributions where a few extreme values pull the mean away from the typical case.

### 4. What does a p-value mean (and what does it *not* mean)?
Under the assumption that the **null hypothesis is true** (no real effect or difference), the p-value is the probability of observing data at least as extreme as what was measured due to random chance alone.
* A small p-value (commonly `< 0.05`) suggests the observed result is unlikely under the null hypothesis, giving evidence to reject the null—**not** proof that the null is true, **not** the probability that the alternative hypothesis is true, and **not** a measure of practical or business significance on its own.

### 5. How would you investigate a sudden drop in sales?
1. **Verify data integrity:** Check ingestion pipelines, ETL jobs, duplicate/missing records, timezone/date filters, and tracking or payment gateway outages before blaming business performance.
2. **Segment the drop:** Break sales down into `Orders/Transactions × Average Order Value (AOV)` (and conversion/traffic if available) across **region/branch, product category, customer segment, channel, and payment method** to isolate where the drop occurred.
3. **Check external & operational factors:** Look for promotions ending, price or stock changes, competitor moves, weather/seasonality, or policy/UX changes.
4. **Form hypotheses & act:** Rank the most likely root causes using evidence, share a clear root-cause summary with stakeholders, and recommend targeted fixes or experiments.

---

## Behavioural Questions (STAR Method)

### 1. Tell me about a time you had to clean messy data and ensure accuracy.
* **Situation:** While working on multi-branch sales data (`duka_sales.csv`), raw entries contained inconsistent formatting, potential duplicates, and mismatched category/branch labels that could skew branch comparisons.
* **Task:** My goal was to produce a clean, reconciled dataset in Python and Excel so branch totals and category summaries accurately reflected underlying records.
* **Action:** I profiled missing values, duplicates, and inconsistent text/numeric formats first, standardised branch and category labels, reconciled totals across Python (`pandas`) and spreadsheet checks, and verified edge cases before generating final summaries.
* **Result:** Delivered a clean, auditable sales dataset with consistent branch-level metrics, preventing misallocated attention caused by raw formatting or reconciliation errors.

### 2. Tell me about a time you turned raw data or technical findings into a clear recommendation.
* **Situation:** When analysing seasonal rainfall data (`rainfall_analysis.ipynb` and `rainfall_summary.csv`) for agricultural planting advisories, raw daily/period figures were too granular for non-technical decision-makers to scan quickly.
* **Task:** I needed to distil the dataset into clear, reliable summary indicators that supported practical planting guidance.
* **Action:** I aggregated and structured the rainfall metrics in Python, checked for anomalies and missing periods, and exported a concise `rainfall_summary.csv` alongside clear visual/tabular summaries highlighting key patterns.
* **Result:** Provided stakeholders with an easy-to-read summary table and analytical notebook that translated raw environmental data into actionable planting advisory inputs.
