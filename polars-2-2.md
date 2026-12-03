---
layout: default
title: "Polars 2.2: Beyond the In-Memory DataFrame"
---

# Polars 2.2: Beyond the In-Memory DataFrame

![Polars 2.2 engineering field guide](./images/Polars_Main.png)

## Collab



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

**Why it matters:** the feasible local workload envelope expands. A job that previously failed from build-side state may now complete using temporary storage. This is a capacity improvement, not a promise of faster execution. Skew, duplicate-key amplification, temporary disk capacity, join variants and other operators remain important constraints. The implementation details are described in [PR #30679](https://github.com/pola-rs/polars/pull/30679).

### 4.2 Dynamic memory grants

Consider a pipeline containing two joins and an aggregation. Independent fixed allocations can leave resources underused or create competing demands. A shared memory-grant system lets participating hash-table operators coordinate allocations within the query.

![Animated memory grant coordination](./images/Polars_MemoryGrants.gif)

This is conceptually similar to coordinating resource reservations in a database engine. It is not an operating-system hard limit on the entire Python process. Measure peak resident memory and temporary disk use. See [PR #30524](https://github.com/pola-rs/polars/pull/30524).

### 4.3 Lazy database ingestion

When a database holds millions of records, pulling the entire table into Python and filtering locally is often wasteful. Hand-written selective SQL already solves this problem; the new `scan_database` interface allows supported lazy expressions to be pushed into source SQL automatically. See [PR #30331](https://github.com/pola-rs/polars/pull/30331) and the [database guide](https://docs.pola.rs/user-guide/io/database/).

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
| Estimated build-side row counts | Avoid unnecessarily large hash structures | [30681](https://github.com/pola-rs/polars/pull/30681) |
| Integer membership bitsets | Reject impossible matches cheaply for suitable key ranges | [30662](https://github.com/pola-rs/polars/pull/30662) |
| Consecutive-group reduction | Reduce repeated updates when adjacent rows share a group | [30813](https://github.com/pola-rs/polars/pull/30813) |
| Struct-field pruning | Avoid unnecessary nested field processing | [30598](https://github.com/pola-rs/polars/pull/30598) |
| Preserved Parquet string dictionaries | Avoid unnecessary expansion of repeated strings | [30522](https://github.com/pola-rs/polars/pull/30522) |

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

Expected IDs: `101`, `202`. This makes rule-driven cleansing possible without a per-row Python callback. The release also expands cross-column access in nested evaluation contexts, which can reduce the need to explode and regroup list data. See [PR #30950](https://github.com/pola-rs/polars/pull/30950) and [PR #30875](https://github.com/pola-rs/polars/pull/30875).

### 4.6 SQL and lakehouse integration

The SQL frontend can now modify registered relations with DML. For instance:

```python
ctx = pl.SQLContext(claims=pl.DataFrame({"id": [1, 2], "status": ["OPEN", "OPEN"]}))
ctx.execute("UPDATE claims SET status = 'SETTLED' WHERE id = 1", eager=True)
print(ctx.execute("SELECT * FROM claims ORDER BY id", eager=True))
```

The update changes the registered relation; it should not be interpreted as updating an original Parquet file or providing a general-purpose OLTP server. SQL also expands its analytical functions and view capabilities. [PR #30958](https://github.com/pola-rs/polars/pull/30958) covers registered-table insert and update support.

Iceberg integration brings more table maintenance and write operations to attached catalogs. Compaction is particularly useful when frequent incremental loads create many small files: rewriting them into fewer larger files can reduce file-open and metadata costs. Verify catalog support and commit semantics before production deployment. [PR #30856](https://github.com/pola-rs/polars/pull/30856) covers compaction; [PR #30721](https://github.com/pola-rs/polars/pull/30721) covers native parallel Parquet writing for Delta tables.

### 4.7 Upgrade safely

| Change | Migration action |
|---|---|
| String search offsets count Unicode characters | Test multilingual inputs; use binary search methods if byte offsets are required |
| Scalar arguments must be provable during planning | Replace a one-row expression such as `pl.col("n").head(1)` with `pl.col("n").first()` when a scalar is intended |
| SQL DELETE changes registered relations | Test subsequent queries for intentional mutation |
| Unseen dictionary fields can raise | Define complete input schemas and monitor drift |
| Aggregation and SQL type changes | Revalidate output types and invalid-type behavior |

See the [official upgrade notes](https://pola.rs/posts/polars-2-2/#before-you-upgrade) for the complete details. The version-specific examples above are illustrative and require a 2.2 environment to verify.

## 5. From Spark to Polars: a production decision

![Migration evaluation workflow](./images/Polars_Migration.png)

A migration is not a syntax translation exercise. It is an engineering decision supported by correctness, resource measurements and operational requirements.

### Qualify the workload

| Factor | Favor a local Polars evaluation | Favor retaining Spark |
|---|---|---|
| Intermediate state | Fits comfortably or supported spilling is feasible | Large/skewed state with tight latency constraints |
| Dependencies | Portable DataFrame operations and supported connectors | Required Spark-only integrations |
| Scheduling | Short, frequent independent jobs | Existing shared cluster with low incremental overhead |
| Recovery | Whole-job retry meets SLA | Distributed task recovery is required |
| Streaming | Bounded batch transformations | Continuous event-time processing with checkpoints |

A Spark shuffle is a signal to investigate, not an automatic rejection: a local join or group-by can repartition in memory without network exchange. Likewise, compressed Parquet bytes are not a reliable universal predictor of RAM usage. Profile representative data rather than relying on a fixed multiplier.

### Validate before and after translation

1. Capture an immutable input snapshot and Spark baseline: elapsed time, shuffle bytes, executor usage, output schema and key statistics.
2. Confirm compatibility of joins, nulls, timestamps, numeric precision, ordering, connector behavior and downstream consumers.
3. Implement native lazy expressions; avoid premature `collect()` and unnecessary Python callbacks.
4. Compare both outputs against the same fixtures and representative data. Validate keys, values, schema and business invariants, not only row counts.
5. Test constrained-memory execution, disk exhaustion, failure handling, retry behavior and rollback before switching production consumers.

### Operational metrics

| Metric | What to track |
|---|---|
| Runtime | End-to-end latency including startup, plus p50/p95 over repeated runs |
| Memory | Peak RSS and headroom under concurrent workloads |
| Disk | Temporary spill volume and free capacity |
| Throughput | Input rows processed per elapsed second |
| Cost | Actual billed compute, storage and orchestration per successful run |
| Correctness | Schema and key reconciliation, monetary totals, golden-output comparison |
| Reliability | Failure rate, retry duration and recovery behavior |

Use workload-specific thresholds based on SLAs and infrastructure budgets. These are general engineering criteria, not an organization-specific scoring policy.

## 6. A reproducible experiment

A benchmark should establish equivalent results before comparing performance. Install the dependencies in a local environment:

```bash
python -m pip install polars==2.2.0 numpy pandas pyarrow
```

### Pandas, Polars and optional local Spark benchmark

Copy this example into a local `benchmark.py` file. Optional Spark execution requires PySpark and a compatible Java runtime. No separate scripts need to be stored in this repository.

```python
import argparse, tempfile, platform, random
from pathlib import Path
from statistics import median
from time import perf_counter
import numpy as np
import pandas as pd
import polars as pl

def main():
    ap=argparse.ArgumentParser(); ap.add_argument('--rows',type=int,default=1000000); ap.add_argument('--runs',type=int,default=5); ap.add_argument('--spark',action='store_true'); a=ap.parse_args()
    if min(a.rows,a.runs)<1: ap.error('positive rows and runs required')
    rng=np.random.default_rng(42)
    with tempfile.TemporaryDirectory() as tmp:
        path=str(Path(tmp)/'input.parquet')
        pl.DataFrame({'region':rng.choice(['APAC','EMEA','AMER'],a.rows),'amount_cents':rng.integers(100,100000,a.rows),'settled':rng.choice([True,False],a.rows)}).write_parquet(path)
        def pandas_job():
            df=pd.read_parquet(path); return df[df.settled].groupby('region')['amount_cents'].sum().to_dict()
        def polars_job():
            return dict(pl.scan_parquet(path).filter(pl.col('settled')).group_by('region').agg(pl.col('amount_cents').sum()).collect().iter_rows())
        jobs={'pandas':pandas_job,'polars':polars_job}; spark=None
        try:
            if a.spark:
                from pyspark.sql import SparkSession, functions as F
                t=perf_counter(); spark=SparkSession.builder.master('local[*]').appName('PolarsComparison').getOrCreate(); print('Spark startup seconds:',perf_counter()-t,'version:',spark.version)
                def spark_job(): return {r['region']:r['amount_cents'] for r in spark.read.parquet(path).filter(F.col('settled')).groupBy('region').agg(F.sum('amount_cents').alias('amount_cents')).collect()}
                jobs['spark-local']=spark_job
            expected=pandas_job()
            for fn in jobs.values(): assert fn()==expected
            times={k:[] for k in jobs}; order=list(jobs); shuffle=random.Random(42)
            for _ in range(a.runs):
                shuffle.shuffle(order)
                for name in order:
                    t=perf_counter(); result=jobs[name](); times[name].append(perf_counter()-t); assert result==expected
            print(platform.platform(), 'rows',a.rows,'Polars',pl.__version__,'Pandas',pd.__version__,'threads',pl.thread_pool_size())
            for name,v in times.items(): print(name,'median seconds',round(median(v),6),'runs',v)
        finally:
            if spark: spark.stop()
if __name__=='__main__': main()
```

```bash
python benchmark.py --rows 1000000 --runs 5
# Optional: python benchmark.py --rows 1000000 --runs 5 --spark
```

### Out-of-core join experiment

Save the following as `join_trial.py` locally. Compare separate 2.1 and 2.2 environments under equivalent OS-level memory limits. Start with a small smoke test; only increase input sizes after checking RAM and available temporary disk capacity. The default input size is not proof of spilling.

```python
import argparse
from pathlib import Path
from time import perf_counter
import polars as pl

def main():
    p=argparse.ArgumentParser();p.add_argument('directory',type=Path);p.add_argument('--rows',type=int,default=1000000);p.add_argument('--batch',type=int,default=250000);p.add_argument('--generate',action='store_true');a=p.parse_args()
    if min(a.rows,a.batch)<1: p.error('positive sizes required')
    root=a.directory
    if a.generate:
        root.mkdir(parents=True,exist_ok=False)
        for side in ['left','right']:
            (root/side).mkdir()
            for start in range(0,a.rows,a.batch):
                ids=pl.int_range(start,min(start+a.batch,a.rows),eager=True,dtype=pl.Int64)
                pl.DataFrame({'id':ids,side+'_value':ids % 100}).write_parquet(root/side/f'{start}.parquet')
        print('Generated',a.rows,'rows per side');return
    output=root/f'joined-{pl.__version__}.parquet'
    if output.exists(): raise FileExistsError(output)
    q=pl.scan_parquet(root/'left'/'*.parquet').join(pl.scan_parquet(root/'right'/'*.parquet'),on='id',how='inner')
    print(q.explain());t=perf_counter();q.sink_parquet(output);print('join seconds',perf_counter()-t)
    n,s1,s2=pl.scan_parquet(output).select(pl.len(),pl.col('left_value').sum(),pl.col('right_value').sum()).collect().row(0)
    cycles,rem=divmod(a.rows,100); expected=cycles*4950+rem*(rem-1)//2
    assert (n,s1,s2)==(a.rows,expected,expected);print('Verified',n,'rows, version',pl.__version__)
if __name__=='__main__':main()
```

```bash
python join_trial.py join_data --rows 1000000 --generate
python join_trial.py join_data --rows 1000000
```

Use the same generated files and row count for both versions.

Run each engine under the same hardware limits, report versions and cold/warm cache conditions, and measure peak RSS and temporary disk activity externally. Spark startup is reported separately by the benchmark. The experiments are supplied for reproduction; no engine timings have been measured for this article.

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
