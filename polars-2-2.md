---
layout: default
title: "Polars 2.2: Beyond the In-Memory DataFrame"
---

# Polars 2.2: Beyond the In-Memory DataFrame

[← Rocket Ship front page](https://shauryashaurya.github.io/rocket-ship/)

![Polars 2.2 engineering field guide](./images/Polars_Main.png)

## Collab

1. [Pavan Kumar Busetty](https://github.com/pavankumarbusetty), [LinkedIn](https://www.linkedin.com/in/pavankumar-busetty/)
2. [Pavithra Ananthakrishnan](https://github.com/Pavi-245), [LinkedIn](https://www.linkedin.com/in/pavithra-ananthakrishnan-552416244/)
3. [Sree Bhavya Kanduri](https://github.com/sreebhavya10), [LinkedIn](https://www.linkedin.com/in/kanduri-sree-bhavya-4001a6246)

## TL;DR

Not every Spark job needs a cluster. A short batch transformation and a multi-terabyte join have very different resource requirements, even if both are written using the DataFrame API.

[Polars 2.2](https://pola.rs/posts/polars-2-2/), released on November 24, 2026, makes that distinction more interesting: streaming equi-joins can now use disk-backed execution, participating operators coordinate memory grants, and database scans can push supported transformations into SQL. This article looks at those changes from the perspective of a data engineer evaluating Spark workloads for local execution.

## Contents

1. [Pandas vs Polars vs Spark](#1-pandas-vs-polars-vs-spark)
2. [Why Polars is efficient](#2-why-polars-is-efficient)
3. [A real-world claims pipeline](#3-a-real-world-claims-pipeline)
4. [What's new in Polars 2.2](#4-whats-new-in-polars-22)
5. [Evaluating Spark-to-Polars migration](#5-evaluating-spark-to-polars-migration)
6. [Reproducible experiments](#6-reproducible-experiments)
7. [Conclusion](#7-conclusion)

## 1. Pandas vs Polars vs Spark

A claims reporting job that runs every 15 minutes may spend a meaningful portion of its runtime on distributed scheduling. A historical reconciliation job with large joins may genuinely need that distributed infrastructure. The same engine is not necessarily the best choice for both.

![Execution architectures](./images/Polars_Engines.png)

*Conceptual architectures, not measured CPU utilization. Pandas can benefit from multithreaded native libraries; Spark can also run locally.*

| Dimension | Pandas | Local Polars | Distributed Spark |
|---|---|---|---|
| Execution | Primarily eager | Eager and lazy | Lazy DataFrame transformations |
| Parallelism | Operation-dependent | Native multithreading | Within and across executors |
| Optimization | Limited whole-query optimization | Lazy query optimizer | Catalyst and physical planning |
| Memory | Primarily in-memory; manual chunking for suitable workloads | Streaming and out-of-core operators | Distributed partitions and disk spilling |
| Scaling | Primarily vertical | Vertical | Vertical and horizontal |
| Recovery | Application-managed | Application-managed | Distributed task recovery |
| Typical workload | Exploration and Python data science | Batch ETL and analytics | Distributed analytics and continuous streaming |

Polars and Spark both optimize queries and execute work in parallel. Local Polars avoids distributed network exchanges and cluster coordination; Spark offers horizontal scaling and distributed recovery. Polars also has distributed execution offerings, but this article focuses on its local engine.

## 2. Why Polars is efficient

Python is the interface; native Rust code executes built-in Polars expressions. For instance, multiplying a column does not require invoking a Python callback for each value:

```python
import polars as pl

df = pl.DataFrame({"amount_cents": [100, 200, 300]})
print(df.with_columns(
    (pl.col("amount_cents") * 2).alias("adjusted_amount")
))
```

Arrow-compatible columnar buffers improve memory locality. SIMD (Single Instruction, Multiple Data) can process several values with one instruction, while multithreading allows independent work to run across CPU cores. These mechanisms complement each other, but not every operation vectorizes or scales linearly. Memory bandwidth and dependencies still matter. Arrow describes in-memory data; Parquet is a persistent columnar file format.

The more interesting advantage for ETL is the lazy query optimizer. Compare these two approaches:

```python
# Eager: the source is read before the filter is known.
result = (
    pl.read_parquet("claims.parquet")
    .filter(pl.col("status") == "SETTLED")
    .select("claim_id", "amount_cents")
)

# Lazy: the optimizer sees the source and transformations together.
query = (
    pl.scan_parquet("claims.parquet")
    .filter(pl.col("status") == "SETTLED")
    .select("claim_id", "amount_cents")
)
print(query.explain(optimized=False))
print(query.explain(optimized=True))
result = query.collect()
```

![Animated projection and predicate pushdown](./images/Polars_Pushdown.gif)

*Illustrative optimization; physical pruning depends on Parquet statistics and layout.*

Of the 12 source columns illustrated above, only three are needed: `claim_id`, `amount_cents` and `status`. The third is required for filtering even though it is absent from the output. This is **projection pushdown**.

**Predicate pushdown** moves the filter closer to the scan. If Parquet statistics establish that a row group cannot match, it may be skipped. A filter matching 2% of records does not necessarily save 98% of disk reads: matching records could occur in every row group.

Calling `read_parquet().lazy()` does not recover source-level optimization opportunities after the file has been read. And `explain()` shows planning decisions, not measured I/O or runtime.

References: [Lazy API](https://docs.pola.rs/user-guide/concepts/lazy-api/), [query optimizations](https://docs.pola.rs/user-guide/lazy/optimizations/), [Arrow columnar format](https://arrow.apache.org/docs/format/Columnar.html).

## 3. A real-world claims pipeline

Consider a synthetic insurance reporting workload: calculate total settled claim amounts by customer region. Amounts are integer cents in a single currency.

| claim_id | customer_id | amount_cents | status |
|---|---:|---:|---|
| C101 | 1 | 50000 | SETTLED |
| C102 | 2 | 80000 | OPEN |
| C103 | 1 | 30000 | SETTLED |

| customer_id | region |
|---:|---|
| 1 | APAC |
| 2 | EMEA |

Create the sample files once:

```python
import polars as pl

pl.DataFrame({
    "claim_id": ["C101", "C102", "C103"],
    "customer_id": [1, 2, 1],
    "amount_cents": [50000, 80000, 30000],
    "status": ["SETTLED", "OPEN", "SETTLED"],
}).write_parquet("claims.parquet")

pl.DataFrame({
    "customer_id": [1, 2],
    "region": ["APAC", "EMEA"],
}).write_parquet("customers.parquet")
```

**PySpark** (with an initialized SparkSession):

```python
from pyspark.sql import functions as F

result = (
    spark.read.parquet("claims.parquet")
    .filter(F.col("status") == "SETTLED")
    .join(spark.read.parquet("customers.parquet"), "customer_id", "left")
    .groupBy("region")
    .agg(F.sum("amount_cents").alias("total_cents"))
)
result.write.mode("overwrite").parquet("spark_output")
```

**Polars:**

```python
claims = pl.scan_parquet("claims.parquet")
customers = pl.scan_parquet("customers.parquet")
query = (
    claims.filter(pl.col("status") == "SETTLED")
    .join(customers, on="customer_id", how="left")
    .group_by("region")
    .agg(pl.col("amount_cents").sum().alias("total_cents"))
)
query.sink_parquet("polars_output.parquet")
assert pl.read_parquet("polars_output.parquet").rows() == [("APAC", 80000)]
```

Both implementations should produce APAC: 80,000 cents. Spark writes a directory of Parquet output files; this Polars sink writes one file.

| PySpark | Polars |
|---|---|
| `withColumn()` | `with_columns()` |
| `groupBy()` | `group_by()` |
| `orderBy()` | `sort()` |
| `dropDuplicates(["id"])` | `unique(subset=["id"])` |

The translation is straightforward. Correctness is the harder part. If customer 1 occurs twice in the dimension, both settled claims match twice and the total becomes 160,000 cents. Neither engine considers that an error by default.

For this small fixture, validate the dimension and settled claims before running the join:

```python
c = pl.read_parquet("customers.parquet")
f = pl.read_parquet("claims.parquet")
settled = f.filter(pl.col("status") == "SETTLED")

if c["customer_id"].null_count() or c["customer_id"].n_unique() != c.height:
    raise ValueError("Invalid customer keys")
if c["region"].null_count() or f["amount_cents"].null_count():
    raise ValueError("Missing region or amount")
if f["claim_id"].null_count() or f["claim_id"].n_unique() != f.height:
    raise ValueError("Invalid claim keys")
if not settled.join(c, on="customer_id", how="anti").is_empty():
    raise ValueError("Unmatched customer reference")
```

Polars also offers `validate="m:1"` on joins, subject to engine support. On large inputs, use appropriately resourced lazy validation rather than loading the full dataset just to check keys.

There are semantic differences worth testing: Spark's `SUM` of an all-null group returns null, whereas Polars' native sum returns zero. Neither default deduplication API defines a business-priority winner. Integer cents avoid binary floating-point rounding here but still require overflow and currency checks.

References: [Polars join](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.join.html), [sum](https://docs.pola.rs/api/python/stable/reference/expressions/api/polars.Expr.sum.html), [Spark null semantics](https://spark.apache.org/docs/latest/sql-ref-null-semantics.html).

## 4. What's new in Polars 2.2

The following examples illustrate individual features; short snippets assume the relevant imports, schemas and connections are available.

### 4.1 Out-of-core joins

Streaming an input does not make a hash join memory-free. The build side needs a lookup structure, and the probe side uses that structure to find matches. Even if the probe arrives in small batches, the build-side state can exceed RAM.

Polars 2.1 introduced disk spilling for streaming group-by. Version 2.2 extends disk-backed execution to eligible streaming equi-joins.

![Animated out-of-core join execution](./images/Polars_OutOfCore.gif)

*Conceptual illustration; partition sizes and scheduling are simplified.*

The mechanism described in [PR #30679](https://github.com/pola-rs/polars/pull/30679) is worth looking at:

1. Estimate the build-side hash-table memory requirement and request a grant.
2. Construct the partition hash tables that fit; retain the remaining build partitions in spillable frames.
3. Probe resident tables immediately and retain probe records for deferred partitions using the same key hash.
4. Once the probe input ends, finish the deferred partitions as memory becomes available and release completed tables.

Matching keys remain in corresponding partitions. The engine does not need to perform random disk lookups into one enormous on-disk hash table for every probe record.

No new join syntax is needed:

```python
query = pl.scan_parquet("large_claims.parquet").join(
    pl.scan_parquet("large_customers.parquet"),
    on="customer_id", how="inner",
)
query.sink_parquet("enriched_claims.parquet", engine="streaming")
```

This does not guarantee spilling; the join may fit in memory. Nor does spilling guarantee a faster join. Disk I/O is a cost paid to increase the range of feasible workloads.

The original implementation identifies semi/anti joins, order-preserving joins and skew as limitations of the complete partitioned strategy. A hot key can create an oversized partition, and many-to-many output can be enormous regardless of the amount of available RAM. Temporary disk capacity and output materialization matter too.

### 4.2 Cooperative memory grants

Two joins requesting 8 GB each and another operator needing 4 GB would collectively require 20 GB, even on a machine with a 16 GB budget. Independent reservations are therefore insufficient when several memory-intensive operators overlap.

[PR #30524](https://github.com/pola-rs/polars/pull/30524) introduces cooperative grants for participating operators requiring non-spillable hash-table state. They request and release reservations through a shared pool. An eligible join receiving a smaller grant can defer some partitions rather than construct all tables at once.

![Animated memory grant coordination](./images/Polars_MemoryGrants.gif)

*Hypothetical 16 GB grant pool, not machine RAM or an actual allocator trace. The illustrated operators and transitions do not imply universal participation or forced grant revocation.*

A grant is not a hard process memory limit. RSS (resident set size) includes buffers, allocator overhead and other allocations outside the mechanism. Monitor peak RSS and temporary disk usage instead of interpreting the grant pool as guaranteed maximum RAM consumption.

### 4.3 Lazy database ingestion

Database-side filtering is not new. Previously, `read_database()` could already execute selective SQL. The addition in 2.2 is a lazy scan that can translate supported subsequent expressions into source SQL.

```bash
pip install "polars[database]==2.2.0"
```

```python
# Requires a supported database connection.
query = (
    pl.scan_database("claims", connection)
    .filter((pl.col("country") == "India") & (pl.col("status") == "SETTLED"))
    .select("claim_id", "amount_cents")
)
print(query.explain())
result = query.collect()
```

Conceptually, complete pushdown could produce:

```sql
SELECT claim_id, amount_cents
FROM claims
WHERE country = 'India' AND status = 'SETTLED';
```

For a hypothetical 100-million-row, 50-column table with 2% matching rows, a broad read transfers five billion logical values; complete filter and projection pushdown would return four million. That is 99.92% fewer logical values, not a measured reduction in bytes or runtime. Database-side scans may still be expensive.

The API is unstable, supports compatible projections, predicates and limits, and does not yet support partitioned database reads. Arbitrary joins and aggregations should not be assumed to be pushed down.

References: [database guide](https://docs.pola.rs/user-guide/io/database/), [implementation #30331](https://github.com/pola-rs/polars/pull/30331).

### 4.4 Five performance optimizations worth understanding

The release announcement reports 111 performance-related PRs. These five are particularly relevant to ETL:

| Optimization | What changes |
|---|---|
| [Build-side selection #30681](https://github.com/pola-rs/polars/pull/30681) | Uses estimated row counts to choose the build input of streaming equi-joins. Fewer rows often mean less state, but row width matters too. |
| [Runtime bitsets #30662](https://github.com/pola-rs/polars/pull/30662) | Exact membership filters for suitable compact integer key ranges avoid work on keys that cannot match. |
| [Consecutive runs #30813](https://github.com/pola-rs/polars/pull/30813) | Reduces consecutive rows belonging to the same group as slices. |
| [Struct-field pruning #30598](https://github.com/pola-rs/polars/pull/30598) | Pushes projection into nested fields for supported scans. |
| [Dictionary preservation #30522](https://github.com/pola-rs/polars/pull/30522) | Retains suitable Parquet string dictionaries internally instead of unnecessarily expanding values. |

**Runtime filters.** Suppose the build keys are 2, 5, 7 and 9:

```text
Key: 0 1 2 3 4 5 6 7 8 9
Bit: 0 0 1 0 0 1 0 1 0 1
```

Probe key 4 cannot match; key 7 can proceed to normal join processing. Unlike a static query predicate, this filter is derived from runtime join-key information. Unmatched rows must still be preserved wherever the join semantics require it.

**Consecutive runs.** A sequence of APAC amounts `[100, 200, 300]`, EMEA `[400, 500]`, then APAC `[600]` can be reduced as consecutive slices and combined into totals of APAC 1,200 and EMEA 900. Global sorting is unnecessary for runs to exist; adding a sort just for this optimization may cost more than it saves.

**Nested projection.** If a Parquet struct `metadata` contains source, region, description and reviewer, only the requested leaf need be read for a supported scan:

```python
query = pl.scan_parquet("nested_claims.parquet").select(
    "claim_id", pl.col("metadata").struct.field("region")
)
print(query.explain())
```

**Dictionary preservation.** Repeated strings such as APAC, EMEA, APAC, AMER can be represented by codes `0, 1, 0, 2` and a dictionary. Codes are illustrative and dictionaries can vary across column chunks. Polars can retain suitable encoded strings using its internal `Column::Dictionary` representation, with optimized paths for grouping, distinct counts, joins and supported elementwise operations. Unsupported operations may materialize values. This is not an automatic conversion to the public `Categorical` dtype.

### 4.5 Expression enhancements

Three additions are useful when processing data from multiple APIs:

**Per-row regex patterns** ([#30950](https://github.com/pola-rs/polars/pull/30950)) allow cleaning rules to come from data rather than separate Python callbacks.

```python
df = pl.DataFrame({
    "raw_id": ["SYS-101", "API-202"],
    "pattern": ["^SYS-", "^API-"],
})
print(df.with_columns(
    pl.col("raw_id").str.replace_all(pl.col("pattern"), "").alias("claim_id")
))
# Expected claim_id: "101", "202"
```

**Cross-column nested expressions** ([#30875](https://github.com/pola-rs/polars/pull/30875)) allow `list.eval()`, `arr.eval()` and `cumulative_eval()` to reference other columns. A row-specific exchange rate can be applied without exploding and reconstructing the list:

```python
df = pl.DataFrame({"amounts": [[100, 200, 300], [50, 100]], "rate": [80, 85]})
print(df.with_columns(
    pl.col("amounts").list.eval(pl.element() * pl.col("rate")).alias("converted")
))
# Expected: [8000, 16000, 24000] and [4250, 8500]
```

**Format specifications** ([#30835](https://github.com/pola-rs/polars/pull/30835)) make `pl.format()` useful for presentation fields:

```python
pl.DataFrame({"amount": [123.4567, 89.1234]}).select(
    pl.format("{:.2f}", pl.col("amount")).alias("display_amount")
)
# Expected strings: "123.46", "89.12"
```

### 4.6 SQL and lakehouse integration

Polars expands SQL support to include mutations of registered relations, additional window frames, parameters, macros, views and reshaping operations. For example:

```python
ctx = pl.SQLContext(claims=pl.DataFrame({"id": [101, 102], "status": ["OPEN", "OPEN"]}))
ctx.execute("UPDATE claims SET status = 'SETTLED' WHERE id = 101", eager=True)
print(ctx.execute("SELECT * FROM claims ORDER BY id", eager=True))
```

The expected change is to the registered relation, not the original source file. This does not turn `SQLContext` into an OLTP database.

For attached Iceberg catalogs, the release expands table operations to include inserts, updates, deletes, [MERGE INTO](https://github.com/pola-rs/polars/pull/30633), [time travel](https://github.com/pola-rs/polars/pull/30751), partition evolution, tags, branches, metadata tables and [data-file compaction](https://github.com/pola-rs/polars/pull/30856). Compaction is particularly useful for pipelines producing many small files. Delta writes also gain the native parallel Parquet sink ([#30721](https://github.com/pola-rs/polars/pull/30721)). Catalog compatibility and commit semantics remain deployment considerations.

### 4.7 Upgrade considerations

| Change | What to check |
|---|---|
| [String search offsets #31026](https://github.com/pola-rs/polars/pull/31026) | `str.find()` and `str.find_many()` return character rather than byte offsets. Finding `l` in `héllo` changes from 3 to 2. |
| [Scalar arguments #30914](https://github.com/pola-rs/polars/pull/30914) | Arguments such as `head()` length must be identifiable as scalar during planning. |
| [Dictionary inference #30243](https://github.com/pola-rs/polars/pull/30243) | Unexpected keys outside the inferred schema can raise an error; define the intended schema explicitly. |
| [SQL DELETE #30869](https://github.com/pola-rs/polars/pull/30869) | Subsequent queries observe changes to the registered table. |
| [Aggregation #30942](https://github.com/pola-rs/polars/pull/30942) | Certain unsupported aggregation types now raise errors rather than return null. |
| [SQL return types #30493](https://github.com/pola-rs/polars/pull/30493) | Selected length, position and date-part functions return Int64. |

For the scalar change, `head(1)` produces a one-row expression but does not have the same scalar semantics as `first()`:

```python
df = pl.DataFrame({"a": [10, 20, 30, 40], "n": [2, 3, 1, 4]})
# Previous approach: pl.col("a").head(pl.col("n").head(1))
print(df.select(pl.col("a").head(pl.col("n").first())))
# Expected: 10, 20
```

See the [release announcement and upgrade notes](https://pola.rs/posts/polars-2-2/) for the complete changes.

## 5. Evaluating Spark-to-Polars migration

![Migration evaluation workflow](./images/Polars_Migration.png)

A Spark shuffle is a useful signal to investigate, not an automatic reason to reject migration. A compressed input size is equally insufficient: the memory needed for a join or aggregation depends on the intermediate state.

| Evaluate local Polars when… | Retain or evaluate Spark when… |
|---|---|
| Bounded batch workloads can meet the SLA on one node | Horizontal scaling or continuous event-time processing is required |
| Intermediate state fits or eligible disk-backed execution is feasible | Large or skewed state cannot meet local resource or latency constraints |
| Dependencies have portable equivalents | Spark-specific integrations are essential |
| Whole-job retry is acceptable | Distributed task recovery is required |

A practical migration sequence:

1. **Baseline:** Record Spark wall-clock time, startup, shuffle, spill, memory, key skew and output counts across representative runs.
2. **Translate:** Prefer native expressions and lazy scans. Avoid collecting large intermediate results unnecessarily; consider `sink_parquet()` for large outputs.
3. **Reconcile:** Compare identical input snapshots, schemas, key sets, duplicate selection, null behaviour and financial totals. Matching counts alone prove little.
4. **Test failures:** Check memory and disk exhaustion, interrupted writes, schema drift, concurrent workloads and retries. Stage and validate outputs before publishing using storage-appropriate commit semantics.
5. **Decide and monitor:** Compare runtime distributions, peak RSS, temporary disk usage, throughput, cost per successful run and recovery behaviour against the workload's SLA.

## 6. Reproducible experiments

Two different questions need two different experiments. A filter-and-aggregate benchmark does not establish whether a hash join spilled. The scripts below are proposed experiments, not measured results.

### 6.1 Pandas vs Polars

Install `polars==2.2.0`, `pandas`, `numpy` and `pyarrow`. This script generates a synthetic dataset once, applies equivalent source filters and projections, checks the output, and reports repeated warm-cache-oriented timings.

```python
import platform
import random

import numpy as np
import pandas as pd
import polars as pl
import pyarrow

from pathlib import Path
from statistics import median
from tempfile import TemporaryDirectory
from time import perf_counter

ROWS = 1_000_000
RUNS = 5

def generate_data(path, rows):

    rng = np.random.default_rng(42)

    df = pl.DataFrame({
        "claim_id": np.arange(rows),
        "region": rng.choice(
            ["APAC", "EMEA", "AMER"],
            size=rows
        ),
        "amount_cents": rng.integers(
            100,
            100000,
            size=rows
        ),
        "status": rng.choice(
            ["SETTLED", "OPEN", "PENDING"],
            size=rows
        )
    })

    df.write_parquet(path)

def pandas_pipeline(path):

    df = pd.read_parquet(
        path,
        engine="pyarrow",
        columns=[
            "region",
            "amount_cents"
        ],
        filters=[
            ("status", "==", "SETTLED")
        ]
    )

    return (
        df.groupby("region")["amount_cents"]
        .sum()
        .to_dict()
    )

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
            "region",
            "total_cents"
        ).iter_rows()
    )

def main():

    print("Python:", platform.python_version())
    print("Platform:", platform.platform())
    print("Processor:", platform.processor())
    print("Pandas:", pd.__version__)
    print("Polars:", pl.__version__)
    print("PyArrow:", pyarrow.__version__)
    print("NumPy:", np.__version__)
    print("Polars threads:", pl.thread_pool_size())

    with TemporaryDirectory() as directory:

        path = Path(directory) / "claims.parquet"

        generate_data(path, ROWS)
        plan = (pl.scan_parquet(path).filter(pl.col("status") == "SETTLED")
                .group_by("region").agg(pl.col("amount_cents").sum()))
        print(plan.explain(optimized=False))
        print(plan.explain(optimized=True))

        print(f"\nInput records: {ROWS:,}")

        print(
            "Parquet file size:",
            round(path.stat().st_size / 1_000_000, 2),
            "MB"
        )

        jobs = {
            "Pandas": pandas_pipeline,
            "Polars": polars_pipeline
        }

        # Warm-up and output validation
        expected = pandas_pipeline(path)

        for name, pipeline in jobs.items():

            actual = pipeline(path)

            if actual != expected:
                raise ValueError(
                    f"{name}: output validation failed"
                )

        timings = {
            name: [] for name in jobs
        }

        order = list(jobs)
        rng = random.Random(42)

        # Vary execution order across rounds
        for _ in range(RUNS):

            rng.shuffle(order)

            for name in order:

                start = perf_counter()

                actual = jobs[name](path)

                elapsed = perf_counter() - start

                if actual != expected:
                    raise ValueError(
                        f"{name}: output mismatch"
                    )

                timings[name].append(elapsed)

        print("\nValidated output:", expected)

        for name, values in timings.items():

            print(f"\n{name}")
            print("Individual runs:", values)
            print(
                "Median:",
                round(median(values), 4),
                "seconds"
            )

        relative_speed = (
            median(timings["Pandas"]) /
            median(timings["Polars"])
        )

        print(
            "\nPandas / Polars runtime ratio:",
            round(relative_speed, 2)
        )

        print("Output validation passed.")

if __name__ == "__main__":
    main()
```

Save as `benchmark.py` and run `python benchmark.py`. The comparison gives Pandas explicit PyArrow filters and column selection, rather than deliberately reading unnecessary data. The randomized execution order reduces systematic bias, and the median summarizes typical runtime. For a stronger study, isolate processes, control threads, record hardware and peak RSS, and distinguish cold from warm reads.

### 6.2 Investigating out-of-core joins

Generate identical inputs once and reuse them across versions 2.1 and 2.2. Shuffled unique keys avoid deliberately sorted inputs and give a predictable one-to-one output. The script checks counts, uniqueness, key range, nulls and payload values.

```python
import argparse
import numpy as np
import polars as pl

from pathlib import Path
from time import perf_counter

def generate_tables(root, rows):

    root.mkdir(parents=True, exist_ok=False)

    rng = np.random.default_rng(42)

    left_keys = rng.permutation(rows)
    right_keys = rng.permutation(rows)

    left = pl.DataFrame({
        "customer_id": left_keys,
        "claim_amount": left_keys % 100
    })

    right = pl.DataFrame({
        "customer_id": right_keys,
        "region_code": right_keys % 5
    })

    left.write_parquet(root / "left.parquet")
    right.write_parquet(root / "right.parquet")

    print(f"Generated {rows:,} records per table")

def execute_join(root):

    left = pl.scan_parquet(
        root / "left.parquet"
    )

    right = pl.scan_parquet(
        root / "right.parquet"
    )

    expected_count = (
        left.select(pl.len())
        .collect()
        .item()
    )

    query = left.join(
        right,
        on="customer_id",
        how="inner"
    )

    print("Polars version:", pl.__version__)
    print(query.explain(engine="streaming"))

    output_path = (
        root / f"joined-{pl.__version__}.parquet"
    )

    if output_path.exists():
        raise FileExistsError(output_path)

    start = perf_counter()

    query.sink_parquet(
        output_path,
        engine="streaming"
    )

    elapsed = perf_counter() - start

    output = pl.scan_parquet(output_path)

    validation = output.select(
        pl.len().alias("row_count"),

        (
            pl.col("claim_amount") !=
            (pl.col("customer_id") % 100)
        ).sum().alias("invalid_amounts"),

        (
            pl.col("region_code") !=
            (pl.col("customer_id") % 5)
        ).sum().alias("invalid_regions"),

        pl.col("customer_id")
        .n_unique()
        .alias("unique_keys"),

        pl.col("customer_id")
        .min()
        .alias("min_key"),

        pl.col("customer_id")
        .max()
        .alias("max_key"),

        pl.any_horizontal(
            pl.all().is_null()
        ).sum().alias("null_rows")

    ).collect().row(0)

    expected = (
        expected_count,
        0,
        0,
        expected_count,
        0,
        expected_count - 1,
        0
    )

    if validation != expected:
        raise ValueError(
            f"Unexpected join output: {validation}"
        )

    print("Join execution time:", round(elapsed, 4))
    print("Output validation passed.")
    print("Output records:", expected_count)

def main():

    parser = argparse.ArgumentParser()

    parser.add_argument(
        "mode",
        choices=["generate", "join"]
    )

    parser.add_argument(
        "--rows",
        type=int,
        default=1_000_000
    )

    parser.add_argument(
        "--directory",
        type=Path,
        default=Path("join_data")
    )

    args = parser.parse_args()

    if args.rows < 1:
        parser.error("--rows must be positive")

    if args.mode == "generate":
        generate_tables(
            args.directory,
            args.rows
        )
    else:
        execute_join(args.directory)

if __name__ == "__main__":
    main()
```

Save as `join_trial.py`:

```bash
python join_trial.py generate --rows 1000000
python join_trial.py join
```

Run the second command in separate version-specific environments using the same inputs and comparable resource limits. The default size is only a smoke test: it may fit entirely in RAM. For an actual spill experiment, increase the size cautiously, inspect the physical join strategy and monitor temporary disk activity and peak RSS during the join. Input generation and exact uniqueness validation can themselves require substantial memory, so measure and resource those phases separately. Successful completion alone is not evidence of spilling.

## 7. Conclusion

The most interesting change in Polars 2.2 is not a new DataFrame method. It is the expansion of what local execution can handle: disk-backed joins, coordinated reservations and optimizations that reduce unnecessary work before and during computation.

For teams using Spark, the useful question is which individual pipelines can meet correctness, reliability and cost requirements on one machine. Some will be better candidates than others. Spark's distributed recovery and event-processing capabilities still matter, and Pandas remains useful for exploration. There is no need to choose one engine for the entire platform.

## References

- [Polars 2.2 official announcement](https://pola.rs/posts/polars-2-2/)
- [Python 2.2.0 release notes](https://github.com/pola-rs/polars/releases/tag/py-2.2.0)
- [Polars sources and sinks](https://docs.pola.rs/user-guide/lazy/sources_sinks/)
- [Spark SQL performance tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html)
- [Pandas Parquet API](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_parquet.html)

*The data and diagrams are synthetic and illustrative. The code and proposed experiments are provided for reproduction; version-specific runtime results have not been independently verified here. No measured speedups or client-specific results are claimed.*

---

**[← Back to the Rocket Ship front page](https://shauryashaurya.github.io/rocket-ship/)**
