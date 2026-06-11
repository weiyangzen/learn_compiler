# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/tpu/freq_idle.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/tpu/freq_idle.sql`
Purpose: reconstructs TPU operational state from trace slices rather than counters. Important symbols: `_tpu_freq` parses `DVFS` track slice names into integer frequencies and cluster IDs, adding leading and trailing zero-frequency padding; `_tpu_requests_count` counts concurrent “TPU Requests” slices with delta accumulation and clamps counts into `[0,16]`. Dependencies/integration: reads raw `slices`/`track` tables and feeds TPU estimation. Risks/study notes: cluster detection is substring-based and defaults unknown names to cluster `2`; if `nominal_freqs` is empty, the current unions around `min(ts)`/`max(ts)` would need scrutiny because this file does not explicitly guard the no-data case.
