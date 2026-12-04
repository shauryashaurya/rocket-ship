---
layout: default
title: "Polars 2.2: Beyond the In-Memory DataFrame"
---

# Polars 2.2: Beyond the In-Memory DataFrame

![Polars 2.2 engineering field guide](./images/Polars_Main.png)

## Collab

1. [Pavan Kumar Busettu](https://github.com/pavankumarbusetty), [LinkedIn](https://www.linkedin.com/in/pavankumar-busetty/)
2. [Pavithra Ananthakrishnan](https://github.com/Pavi-245), [LinkedIn](https://www.linkedin.com/in/pavithra-ananthakrishnan-552416244/)          
3. [Sree Bhavya Kanduri](https://github.com/sreebhavya10), [LinkedIn](https://www.linkedin.com/in/kanduri-sree-bhavya-4001a6246)

## TL;DR

Choosing a data processing engine is no longer simply a question of how large the input dataset is. It is a question of how much work the engine must perform, how much intermediate state it must retain, and how much infrastructure is required to deliver a correct result.

Polars 2.2, released on November 24, 2026, adds disk-backed equality joins, coordinated memory allocation for hash-table operators, lazy database reads, and a broader SQL and lakehouse interface. This article explores those changes through a synthetic insurance analytics pipeline and a practical approach to evaluating Spark migrations.

**Contents:** [Engine selection](#1-pandas-vs-polars-vs-spark) · [Execution internals](#2-why-polars-is-efficient) · [Real-world pipeline](#3-a-real-world-claims-pipeline) · [New in 2.2](#4-whats-new-in-polars-22) · [Migration](#5-from-spark-to-polars-a-production-decision) · [Benchmark](#6-a-reproducible-experiment) · [Conclusion](#7-conclusion)

## 1. Pandas vs Polars vs Spark

Imagine a financial services team running hundreds of scheduled transformations: cleansing source extracts, enriching claims, aggregating exposure and publishing reports. Some jobs process small files; others join large historical tables. Should every job use a distributed cluster?

![Execution architectures](./images/Polars_Engines.png)

| Dimension | Pandas | Local Polars | Distributed Spark |
|---|---|---|---|
| Execution | Primarily eager | Eager and lazy | Lazy DataFrame transformations |
| Parallelism | Operation-dependent native libraries | Native multicore engine | Across executors and machines |
| Optimization | Limited whole-query planning | Logical and physical planning | Catalyst and physical planning |
| Memory | Typically materialized input | Incremental and disk-backed execution for supported queries | Partitioned execution and spilling |
| Deployment | Python process | Python process / native engine | Driver and executors |
| Best starting point | Interactive analysis and ecosystem integration | Batch ETL and analytical workloads on a node | Distributed workloads and cluster recovery |

Polars is independent of PySpark. Spark can run locally, and Polars has distributed offerings; the comparison here deliberately focuses on conventional local Polars and distributed Spark. There is no universal size threshold at which one becomes faster.

## 2. Why Polars is efficient

Polars combines a native Rust execution engine with Arrow-compatible columnar representations, vectorized kernels, parallel execution and query planning. The practical result is that Python describes transformations instead of invoking Python code for every value. Columnar memory improves locality for analytical workloads; SIMD can operate on several values per instruction, while multiple threads execute independent work. These are complementary mechanisms, not guarantees of speed.

The lazy API makes the entire query available to the optimizer:

```python
import polars as pl

query = (
    pl.scan_parquet("claims.parquet")
    .filter(pl.col("status") == "SETTLED")
    .select("claim_id", "amount_cents")
)
print(query.explain())
```

![Animated projection and predicate pushdown](./images/Polars_Pushdown.gif)

The scan needs three source columns, including `status`, although only two are returned. Projection pushdown reduces column reads; predicate pushdown moves filtering closer to the source. Physical row-group pruning is possible when Parquet statistics prove that a group cannot match. A selective filter alone does not guarantee selective disk I/O.

`read_parquet(...).lazy()` is not equivalent to `scan_parquet(...)`: the former has already materialized the input before lazy planning begins. Spark also implements pushdown and query optimization; Polars' advantage is not that Spark lacks these techniques, but that a local execution architecture may avoid distributed coordination overhead.

## 3. A real-world claims pipeline

Consider a hypothetical insurer that needs settled-claim exposure by region every 15 minutes. Claims arrive as Parquet extracts; customer dimensions provide the regional mapping. Monetary values are represented as integer cents so that the example avoids binary floating-point rounding.

| claim_id | customer_id | amount_cents | status |
|---|---:|---:|---|
| C101 | 1 | 50000 | SETTLED |
| C102 | 2 | 80000 | OPEN |
| C103 | 1 | 30000 | SETTLED |

| customer_id | region |
|---:|---|
| 1 | APAC |
| 2 | EMEA |

### PySpark implementation

```python
from pyspark.sql import functions as F

result = (
    spark.read.parquet("claims.parquet")
    .filter(F.col("status") == "SETTLED")
    .join(spark.read.parquet("customers.parquet"), "customer_id", "left")
    .groupBy("region")
    .agg(F.sum("amount_cents").alias("total_cents"))
)
```

### Polars implementation

```python
claims = pl.scan_parquet("claims.parquet")
customers = pl.scan_parquet("customers.parquet")

result = (
    claims.filter(pl.col("status") == "SETTLED")
    .join(customers, on="customer_id", how="left")
    .group_by("region")
    .agg(pl.col("amount_cents").sum().alias("total_cents"))
)
result.sink_parquet("regional_exposure.parquet")
```

Expected output: APAC, 80000 cents. In production, validate that customer keys are unique before joining and define how unmatched customers should be handled. A successful join can still be incorrect if duplicated dimension keys inflate the totals. The following standalone example creates fixtures, checks key integrity and verifies expected output.

```python
import polars as pl
from pathlib import Path
from tempfile import TemporaryDirectory

def main():
    with TemporaryDirectory() as directory:
        p = Path(directory)
        pl.DataFrame({'claim_id':['C101','C102','C103'], 'customer_id':[1,2,1], 'amount_cents':[50000,80000,30000], 'status':['SETTLED','OPEN','SETTLED']}).write_parquet(p/'claims.parquet')
        customers = pl.DataFrame({'customer_id':[1,2], 'region':['APAC','EMEA']})
        assert customers['customer_id'].null_count() == 0
        assert customers['customer_id'].n_unique() == customers.height
        customers.write_parquet(p/'customers.parquet')
        q = (pl.scan_parquet(p/'claims.parquet').filter(pl.col('status')=='SETTLED').join(pl.scan_parquet(p/'customers.parquet'),on='customer_id',how='left').group_by('region').agg(pl.col('amount_cents').sum().alias('total_cents')))
        print(q.explain())
        q.sink_parquet(p/'result.parquet')
        actual=pl.read_parquet(p/'result.parquet')
        assert actual.rows()==[('APAC',80000)]
        print(actual)
if __name__=='__main__': main()
```

For a small scheduled transform, local execution might reduce startup and operational overhead. But suppose the enrichment dimension grows beyond available memory. This is where the 2.2 release becomes particularly relevant.

## 4. What's new in Polars 2.2

### 4.1 Out-of-core joins: the headline change

A hash join builds a lookup structure from one input and probes it with rows from the other. Streaming the source does not remove the need for that lookup structure. A large build side can therefore create memory pressure even if the input is processed incrementally.

The new implementation handles this by assigning rows to corresponding hash partitions. It processes resident partitions directly and stores others for later processing. Matching keys remain together, so each deferred partition can be handled independently as memory becomes available.

![Animated partitioned join](./images/Polars_OutOfCore.gif)

No new join syntax is required for eligible queries:

```python
query = pl.scan_parquet("large_claims.parquet").join(
    pl.scan_parquet("large_customers.parquet"),
    on="customer_id", how="inner"
)
query.sink_parquet("enriched.parquet")
```

**Why it matters:** the feasible local workload envelope expands. A job that previously failed from build-side state may now complete using temporary storage. This is a capacity improvement, not a promise of faster execution. Skew, duplicate-key amplification, temporary disk capacity, join variants and other operators remain important constraints. The implementation details are described in [Out-of-core joins](https://github.com/pola-rs/polars/pull/30679).

### 4.2 Dynamic memory grants

Consider a pipeline containing two joins and an aggregation. Independent fixed allocations can leave resources underused or create competing demands. A shared memory-grant system lets participating hash-table operators coordinate allocations within the query.

![Animated memory grant coordination](./images/Polars_MemoryGrants.gif)

This is conceptually similar to coordinating resource reservations in a database engine. It is not an operating-system hard limit on the entire Python process. Measure peak resident memory and temporary disk use.

### 4.3 Lazy database ingestion

When a database holds millions of records, pulling the entire table into Python and filtering locally is often wasteful. Hand-written selective SQL already solves this problem; the new `scan_database` interface allows supported lazy expressions to be pushed into source SQL automatically. Refer [database guide](https://docs.pola.rs/user-guide/io/database/).

Conceptually:

```text
Database table -> source SQL filter + projection -> reduced transfer -> Polars
```

For a settled-claims report, the SQL might be equivalent to:

```sql
SELECT claim_id, amount_cents
FROM claims
WHERE status = 'SETTLED';
```

Inspect the actual generated query in your deployed connector; do not assume every aggregation or join is pushed down. This is a new source API, not a replacement for a database's indexing, transaction or security mechanisms.

### 4.4 Faster joins, aggregations and scans

The release announcement reports 111 performance-related pull requests. These selected changes target different bottlenecks:

| Improvement | Engineering significance | PR |
|---|---|---|
| Estimated build-side row counts | Avoid unnecessarily large hash structures |
| Integer membership bitsets | Reject impossible matches cheaply for suitable key ranges |
| Consecutive-group reduction | Reduce repeated updates when adjacent rows share a group |
| Struct-field pruning | Avoid unnecessary nested field processing |
| Preserved Parquet string dictionaries | Avoid unnecessary expansion of repeated strings |

For example, if build keys are 2, 5, 7 and 9, a compact membership bitmap can represent the set as `0010010101` (positions 0–9). A probe for 4 is known not to match without a full lookup. Outer-join semantics still require preserving the appropriate unmatched records.

These optimizations are workload-dependent; do not sort or re-encode data solely to trigger one without measuring the overall cost.

### 4.5 More expressive transformations

A rules table can supply different regexes for different source identifiers:

```python
df = pl.DataFrame({
    "raw_id": ["SYS-101", "API-202"],
    "pattern": ["^SYS-", "^API-"]
})
print(df.with_columns(
    pl.col("raw_id").str.replace_all(pl.col("pattern"), "").alias("id")
))
```

Expected IDs: `101`, `202`. This makes rule-driven cleansing possible without a per-row Python callback. The release also expands cross-column access in nested evaluation contexts, which can reduce the need to explode and regroup list data.

### 4.6 SQL and lakehouse integration

The SQL frontend can now modify registered relations with DML. For instance:

```python
ctx = pl.SQLContext(claims=pl.DataFrame({"id": [1, 2], "status": ["OPEN", "OPEN"]}))
ctx.execute("UPDATE claims SET status = 'SETTLED' WHERE id = 1", eager=True)
print(ctx.execute("SELECT * FROM claims ORDER BY id", eager=True))
```

The update changes the registered relation; it should not be interpreted as updating an original Parquet file or providing a general-purpose OLTP server. SQL also expands its analytical functions and view capabilities. [INSERT and UPDATE](https://github.com/pola-rs/polars/pull/30958) covers registered-table insert and update support.

Iceberg integration brings more table maintenance and write operations to attached catalogs. Compaction is particularly useful when frequent incremental loads create many small files: rewriting them into fewer larger files can reduce file-open and metadata costs. Verify catalog support and commit semantics before production deployment. Refer [compaction](https://github.com/pola-rs/polars/pull/30856) for catalog tables and [native Parquet sink](https://github.com/pola-rs/polars/pull/30721) for Delta tables.

### 4.7 Upgrade safely

| Change | Migration action |
|---|---|
| String search offsets count Unicode characters | Test multilingual inputs; use binary search methods if byte offsets are required |
| Scalar arguments must be provable during planning | Replace a one-row expression such as `pl.col("n").head(1)` with `pl.col("n").first()` when a scalar is intended |
| SQL DELETE changes registered relations | Test subsequent queries for intentional mutation |
| Unseen dictionary fields can raise | Define complete input schemas and monitor drift |
| Aggregation and SQL type changes | Revalidate output types and invalid-type behavior |

Refer to [upgrade notes](https://pola.rs/posts/polars-2-2/#before-you-upgrade) for the complete details.

## 5. Evaluating Spark-to-Polars Migration in Production

![Migration evaluation workflow](./images/Polars_Migration.png)

Migrating an existing Spark pipeline to Polars requires more than translating DataFrame operations. It involves understanding the workload, evaluating resource requirements and validating whether local execution can satisfy the same business and operational requirements.

### Qualify the workload

| Factor | Favor a local Polars evaluation | Favor retaining Spark |
|---|---|---|
| Intermediate state | Fits comfortably or supported spilling is feasible | Large or skewed state with tight latency constraints |
| Dependencies | Portable DataFrame operations and supported connectors | Required Spark-specific integrations |
| Scheduling | Short, frequent and independent batch jobs | Existing shared cluster with low incremental overhead |
| Recovery | Whole-job retry meets SLA requirements | Distributed task recovery is essential |
| Processing pattern | Bounded batch transformations | Continuous event-time processing |
| Infrastructure | Available local memory and temporary disk capacity | Multiple machines required for workload execution |

A Spark shuffle is a signal to investigate, not an automatic reason to reject a workload. Similarly, compressed Parquet file size is not a reliable predictor of memory requirements. Profile representative data before making an engine selection.

### Establish a performance baseline

Before migrating a pipeline, capture its existing execution characteristics. This provides a reference for evaluating the new implementation.

Important measurements include:

1. End-to-end execution time, including startup overhead.
2. Input and output record counts.
3. Shuffle read/write volume and spill activity.
4. Executor memory consumption and peak utilization.
5. Join cardinality, null distribution and duplicate-key frequency.
6. Output schema and downstream dependencies.

For recurring workloads, collect measurements across multiple executions rather than relying on a single run.

### Translate transformations using lazy execution

When rewriting a Spark pipeline, prefer native Polars expressions and lazy scans. This allows the optimizer to evaluate the complete query before execution.

```python
import polars as pl

claims = pl.scan_parquet("claims.parquet")

query = (
    claims
    .filter(pl.col("status") == "SETTLED")
    .select([
        "claim_id",
        "customer_id",
        "amount_cents"
    ])
)

print(query.explain(optimized=True))
```

This approach gives Polars the opportunity to apply predicate and projection pushdown while planning the query.

Avoid unnecessary intermediate materialization using `collect()`. Keep filters, joins and aggregations within the lazy query wherever possible.

### Validate functional equivalence

Performance improvements are irrelevant if the migrated pipeline produces different business results.

For insurance and financial workloads, validation should cover:

- **Schema compatibility:** Column names, data types, nullability and timestamp representations.
- **Join correctness:** Duplicate keys, unmatched records and join cardinality.
- **Financial accuracy:** Monetary totals, decimal precision and rounding behavior.
- **Null handling:** Differences in filtering and aggregation semantics.
- **Output reconciliation:** Record-level comparisons and business-level aggregates.

Use identical input snapshots for both implementations to ensure that differences are caused by transformation logic rather than changing source data.

### Test operational failure scenarios

A migration should also be evaluated under constrained conditions.

| Scenario | What to validate |
|---|---|
| Memory pressure | Whether the query completes within available memory |
| Temporary disk exhaustion | Whether failures are detected and outputs remain consistent |
| Interrupted execution | Whether incomplete output files are handled safely |
| Schema changes | Whether unexpected columns and data types are detected |
| Concurrent workloads | Whether multiple jobs compete for memory and disk resources |
| Retry execution | Whether rerunning a failed pipeline produces consistent results |

For production deployment, write outputs to temporary locations and publish completed results only after successful execution and validation.

### Make the final decision using measured results

| Metric | What to track |
|---|---|
| Runtime | End-to-end latency, including startup, plus p50/p95 |
| Memory | Peak RSS and available headroom |
| Disk | Temporary spill volume and free capacity |
| Throughput | Input records processed per second |
| Cost | Compute, storage and orchestration cost per successful run |
| Correctness | Schema, key reconciliation and business-level totals |
| Reliability | Failure rate, retry duration and recovery behavior |

Use workload-specific thresholds based on SLAs and infrastructure budgets. Spark and Polars can also coexist within the same data platform, allowing teams to migrate individual pipelines instead of replacing an entire processing platform.

## 6. Building a Reproducible Performance Experiment

A useful benchmark should reproduce a representative workload and compare equivalent operations rather than measuring isolated transformations.

In this experiment, we generate a synthetic claims dataset and compare Pandas and Polars using the same Parquet input. Both implementations filter settled claims, aggregate monetary values by region and validate their results before measuring execution time.

### Prepare the environment

Install the required dependencies:

```bash
python -m pip install polars==2.2.0 numpy pandas pyarrow
```

Record the Python version, library versions, operating system and hardware specifications. These details are important when reproducing results across environments.

### Generate a representative dataset

The following script creates a configurable Parquet dataset containing region, settlement status and monetary amounts.

```python
import polars as pl
import numpy as np

def generate_data(rows=1_000_000, output="claims.parquet"):

    rng = np.random.default_rng(42)

    df = pl.DataFrame({
        "claim_id": np.arange(rows),
        "region": rng.choice(
            ["APAC", "EMEA", "AMER"],
            size=rows
        ),
        "amount_cents": rng.integers(
            100, 100000, size=rows
        ),
        "status": rng.choice(
            ["SETTLED", "OPEN", "PENDING"],
            size=rows
        )
    })

    df.write_parquet(output)

    print(f"Generated {rows:,} records")
    print(f"Saved dataset to {output}")

if __name__ == "__main__":
    generate_data()
```

A fixed random seed ensures that repeated experiments generate the same dataset, making comparisons more consistent.

### Implement equivalent transformations

Both implementations perform the same operations: read the dataset, filter settled claims, group records by region and calculate total claim amounts.

**Pandas implementation**

```python
import pandas as pd

def pandas_pipeline(path):

    df = pd.read_parquet(path)

    result = (
        df[df["status"] == "SETTLED"]
        .groupby("region")["amount_cents"]
        .sum()
    )

    return result.to_dict()
```

**Polars implementation**

```python
import polars as pl

def polars_pipeline(path):

    result = (
        pl.scan_parquet(path)
        .filter(pl.col("status") == "SETTLED")
        .group_by("region")
        .agg(
            pl.col("amount_cents")
            .sum()
            .alias("total_cents")
        )
        .collect()
    )

    return dict(
        result.select(
            "region", "total_cents"
        ).iter_rows()
    )
```

The Polars implementation uses `scan_parquet()` so that filtering and aggregation can be optimized together before execution.

### Benchmark execution time

The following script includes warm-up execution, repeated measurements and correctness checks.

```python
from time import perf_counter
from statistics import median

PATH = "claims.parquet"
RUNS = 5

def benchmark(name, function, expected):

    # Warm-up execution
    actual = function()
    assert actual == expected

    timings = []

    for _ in range(RUNS):

        start = perf_counter()
        result = function()
        elapsed = perf_counter() - start

        assert result == expected
        timings.append(elapsed)

    print(f"\n{name}")
    print("Individual runs:", timings)
    print("Median:", round(median(timings), 4), "seconds")
    print("Minimum:", round(min(timings), 4), "seconds")


def main():

    expected = pandas_pipeline(PATH)

    benchmark(
        "Pandas",
        lambda: pandas_pipeline(PATH),
        expected
    )

    benchmark(
        "Polars",
        lambda: polars_pipeline(PATH),
        expected
    )

    print("\nBoth implementations passed validation.")


if __name__ == "__main__":
    main()
```

Execute the experiment:

```bash
python generate_data.py
python benchmark.py
```

The benchmark compares repeated executions using the same source dataset. Cache conditions should also be considered when interpreting the results.

### Investigate memory usage and execution plans

Execution time alone does not explain why one implementation performs better.

For Polars, inspect the optimized query plan:

```python
query = (
    pl.scan_parquet("claims.parquet")
    .filter(pl.col("status") == "SETTLED")
    .group_by("region")
    .agg(
        pl.col("amount_cents").sum()
    )
)

print(query.explain(optimized=True))
```

For a more complete experiment, monitor:

- Peak resident memory (RSS).
- CPU utilization.
- Temporary disk consumption.
- Input and output file sizes.
- Number of execution threads.
- Cold-cache versus warm-cache behavior.

External monitoring tools such as `psutil`, operating-system process monitors or container resource statistics can help capture these measurements.

### Out-of-core join experiment

Aggregation benchmarks do not demonstrate the benefits of disk-backed joins. A separate experiment can investigate how Polars handles larger join workloads.

Generate two datasets with matching integer keys:

```python
import polars as pl
from pathlib import Path
from time import perf_counter

ROOT = Path("join_data")

def generate_tables(rows=1_000_000):

    left = pl.DataFrame({
        "customer_id": range(rows),
        "claim_amount": [
            i % 100 for i in range(rows)
        ]
    })

    right = pl.DataFrame({
        "customer_id": range(rows),
        "region_code": [
            i % 5 for i in range(rows)
        ]
    })

    ROOT.mkdir(parents=True, exist_ok=True)

    left.write_parquet(ROOT / "left.parquet")
    right.write_parquet(ROOT / "right.parquet")

    print(f"Generated {rows:,} records per table")


def execute_join():

    left = pl.scan_parquet(
        ROOT / "left.parquet"
    )

    right = pl.scan_parquet(
        ROOT / "right.parquet"
    )

    result = left.join(
        right,
        on="customer_id",
        how="inner"
    )

    print(result.explain())

    start = perf_counter()

    result.sink_parquet(
        ROOT / "joined_output.parquet"
    )

    print(
        "Join execution time:",
        round(perf_counter() - start, 4),
        "seconds"
    )

    output = pl.scan_parquet(
        ROOT / "joined_output.parquet"
    )

    count = output.select(
        pl.len()
    ).collect().item()

    assert count == 1_000_000

    print("Join validation passed:", count)


if __name__ == "__main__":
    generate_tables()
    execute_join()
```

To investigate out-of-core behavior, run the experiment in separate Polars 2.1 and 2.2 environments with identical input files and hardware limits.

Start with smaller datasets and gradually increase the row count while monitoring memory consumption and temporary disk usage.

A successful join does not by itself prove that disk-backed execution occurred. Resource measurements should establish whether spilling took place and how it affected execution time.

### Interpret the results

The benchmark results can be summarized using the following table:

| Measurement | Pandas | Polars |
|---|---|---|
| Median execution time | Measured value | Measured value |
| Peak memory | Measured value | Measured value |
| CPU utilization | Measured value | Measured value |
| Temporary disk usage | Measured value | Measured value |
| Output validation | Pass/Fail | Pass/Fail |

For a fair comparison, both implementations should use equivalent inputs, produce identical outputs and perform the same transformations.

The same methodology can subsequently be extended to Spark, allowing teams to compare local execution with distributed execution using a consistent dataset and validation strategy.

The objective is not to establish a universal performance ranking. It is to understand which execution model delivers the best balance of runtime, resource consumption and operational cost for a particular workload.
## 7. Conclusion

Polars is not a replacement for every Spark workload. Spark remains a natural choice when distributed scaling, continuous stream processing or cluster-level recovery are essential. Pandas remains useful for exploratory analysis and its ecosystem.

What makes Polars 2.2 noteworthy is the expanded range of analytical work that can be attempted on a single node: efficient source reads, coordinated memory usage and disk-backed join execution reduce different sources of friction in the same pipeline.

The architectural question is therefore not simply *how big is the dataset?* It is *what resources does the complete query need, and which engine delivers the correct result within the operational budget?*

## References

- [Polars 2.2 official announcement](https://pola.rs/posts/polars-2-2/)
- [Python Polars 2.2.0 release notes](https://github.com/pola-rs/polars/releases/tag/py-2.2.0)
- [Polars user guide](https://docs.pola.rs/user-guide/)
- [Polars lazy optimizations](https://docs.pola.rs/user-guide/lazy/optimizations/)
- [Apache Spark SQL performance tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html)
- [Apache Arrow columnar format](https://arrow.apache.org/docs/format/Columnar.html)

*All data, diagrams and animations are original synthetic educational examples. Animations are conceptual, not captured engine traces. No client data, internal slides or internal benchmark results are reproduced.*


---

# [Back to Rocket Ship front page](https://shauryashaurya.github.io/rocket-ship/)
