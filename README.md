# AI Developer Community Discussions Dataset (StackExchange + GitHub + Live Reddit)

> Real-world developer questions, debates, and troubleshooting threads on AI coding agents, LLMs, and automation — standardized to ZSTD Parquet with a RAG-ready question slice and weekly Reddit refresh.

[![Rows](https://img.shields.io/badge/rows-40,178-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`40,178` total rows, `29.9 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/ai-community-discussions-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `ai_coding_stackexchange_discussions.parquet` | 27,998 | 29.06 MB | [Download Parquet](https://github.com/everyinfra/ai-community-discussions-dataset/releases |
| `ai_coding_questions_rag_slice.parquet` | 12,120 | 0.85 MB | [Download Parquet](https://github.com/everyinfra/ai-community-discussions-dataset/releases |
| `reddit_ai_developers_live_2026_12.parquet` | 60 | 0.02 MB | [Download Parquet](https://github.com/everyinfra/ai-community-discussions-dataset/releases |

## Corpus Breakdown by Developer Community

| Community | Post Kind | Records | Earliest | Latest |
| --- | --- | --- | --- | --- |
| stackoverflow | answer | 15,482 | 2008-08-04 | 2026-11-16 |
| stackoverflow | question | 12,019 | 2008-08-04 | 2026-11-10 |
| softwareengineering | answer | 388 | 2010-09-17 | 2026-08-31 |
| softwareengineering | question | 109 | 2010-09-17 | 2026-08-10 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/ai-community-discussions-dataset/releases/download/v2026.12/ai_coding_stackexchange_discussions.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("ai_coding_stackexchange_discussions.parquet")
```

## Schema Preview (`ai_coding_stackexchange_discussions.parquet`)

| Column | Parquet Type |
| --- | --- |
| `id` | `VARCHAR` |
| `source` | `VARCHAR` |
| `kind` | `VARCHAR` |
| `author` | `VARCHAR` |
| `created_at` | `TIMESTAMP WITH TIME ZONE` |
| `title` | `VARCHAR` |
| `story_id` | `VARCHAR` |
| `parent_id` | `VARCHAR` |
| `url` | `VARCHAR` |
| `query` | `VARCHAR` |
| `text` | `VARCHAR` |
| `raw_html` | `VARCHAR` |
| `score` | `DOUBLE` |

## Query Live Updates Directly from AI Agents & API

Use these Parquet files for historical baselines, and query today's live incremental records straight via [EveryInfra Unified Data API & MCP](https://everyinfra.com/?ref=g3-gh-aicomm-b&utm_source=github&utm_medium=dataset&utm_campaign=ai-community-discussions-dataset) — Stream fresh developer threads, comments, and pain-point signals across Reddit, X, Hacker News, YouTube, and 120+ platforms.

```bash
export EVERYINFRA_API_KEY="your_key"
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/ai-code-discussions, xiaoyangyyy/github-robot-issues, and live public Reddit developer threads) and enriched with reproducible refresh tooling._
