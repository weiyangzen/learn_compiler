# Research: sources/perfetto/src/trace_processor/tables/counter_tables.py

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tables/counter_tables.py`
Purpose: defines the core intrinsic counter storage table. Important symbols: `COUNTER_TABLE` with sorted `ts`, `track_id` to `TRACK_TABLE`, numeric `value`, and optional `arg_set_id`; nearly all columns are only guaranteed post-finalization. Dependencies: `TRACK_TABLE` is the only schema dependency. Integration role: acts as the canonical backing table for sampled counters and is reused by higher-level profiling tables such as perf counter sets. Risks/study notes: module docstring is placeholder-quality, and `track_id`/`value` are writable in low-perf mode, implying ingestion-time mutation before the finalized read path.
