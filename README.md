# Global Fireball & Bolide Peak-Brightness Impact Events Dataset (1988–2026)

> Atmospheric fireball and bolide peak-brightness events with coordinates, velocity, and energy (1988–2026) — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-888-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`888` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/nasa-global-fireball-bolide-impacts/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `nasa_global_fireball_bolide_impacts.parquet` | 888 | 0.02 MB | [Download Parquet](https://github.com/open-data-benchmarks/nasa-global-fireball-bolide-imp |

## Dataset Files & Schema Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `nasa_global_fireball_bolide_impacts.parquet` | 888 | 0.02 MB | 时间, 纬度, 经度, 高度, 速度 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/nasa-global-fireball-bolide-impacts/releases/download/v2026.12/nasa_global_fireball_bolide_impacts.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("nasa_global_fireball_bolide_impacts.parquet")
```

## Schema Preview (`nasa_global_fireball_bolide_impacts.parquet`)

| Column | Parquet Type |
| --- | --- |
| `时间` | `VARCHAR` |
| `纬度` | `VARCHAR` |
| `经度` | `VARCHAR` |
| `高度` | `VARCHAR` |
| `速度` | `VARCHAR` |
| `辐射能量` | `VARCHAR` |
| `撞击能量` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-firebl-d&utm_source=github&utm_medium=dataset&utm_campaign=nasa-global-fireball-bolide-impacts) for structured `googlemaps` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/fireballs and original public open records) and enriched with reproducible refresh tooling._
