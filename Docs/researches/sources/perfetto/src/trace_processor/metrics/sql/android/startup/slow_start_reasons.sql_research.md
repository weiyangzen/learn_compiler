# Research: sources/perfetto/src/trace_processor/metrics/sql/android/startup/slow_start_reasons.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/startup/slow_start_reasons.sql`
- Purpose: assembles a rich per-startup proto listing candidate slow-start causes, thresholds, evidence slices/threads, and metadata.
- Important symbols: helper formatters (`get_percent`, `get_ns_to_s`, `get_ns_to_ms`), trace-section builders (`get_*` functions), and the large `get_slow_start_reason_with_details(startup_id)` union of cause detectors.
- Dependencies/integration: runs `thread_state_breakdown.sql`, `system_state.sql`, `mcycles_per_launch.sql`, `slow_start_thresholds.sql`; consumes many functions from those files plus startup stdlib tables.
- Risks/study notes: this is rule-engine SQL, not a scoring model; many causes can fire independently; per-cause evidence often uses top-N or single-slice truncation, so it is explanatory, not exhaustive.
