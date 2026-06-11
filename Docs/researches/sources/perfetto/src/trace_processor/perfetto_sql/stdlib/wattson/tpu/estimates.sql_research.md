# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/tpu/estimates.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/tpu/estimates.sql`
Purpose: computes TPU power by combining TPU frequency/cluster state with parallel request counts and matching TPU LUT entries. Important symbols: `_tpu_combined_state` interval-intersects `_tpu_freq` and `_tpu_requests_count`; `_tpu_estimates_mw` joins `_tpu_filtered_curves` and clamps `requests` with `min(t.requests, 8)` before lookup, defaulting to zero via `coalesce(c.active, 0)`. Dependencies/integration: depends on TPU state construction, curve utilities, interval intersection, and helper functions. Risks/study notes: request counts are tracked up to 16 but lookup clamps to 8, so high concurrency intentionally saturates the model.
