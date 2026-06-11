# Research: sources/perfetto/src/trace_processor/tables/perf_tables.py

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tables/perf_tables.py`
Purpose: schema for ARM SPE samples and perf mmap ingestion records. Important symbols: `SPE_RECORD_TABLE` with sampled operation metadata, addresses, latencies, frame reference, and data source; `MMAP_RECORD` ties a timestamped process mapping to profiler mapping metadata and an optional file backing. Dependencies: references `THREAD_TABLE`, profiler frame/mapping tables, and `FILE_TABLE` from `etm_tables.py`. Integration role: connects perf-specific importers to both callstack symbol data and file-backed binary metadata. Risks/study notes: `SPE_RECORD_TABLE.ts` is created with `ColumnFlag.SORTED` passed positionally rather than via `flags=`, so correctness depends on generator API accepting that shorthand; docs have small typos but the schema shape is clear.
