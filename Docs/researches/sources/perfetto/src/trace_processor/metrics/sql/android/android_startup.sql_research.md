# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_startup.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_startup.sql`
This is the main Android startup metric orchestrator: it pulls in CPU info, startup base tables, TTID/TTFD, process metadata, multiple startup helper metrics, overlap helpers, and then constructs a very large `AndroidStartupMetric_Startup` proto per launch. Important local functions are `_is_spans_overlapping`, `zygote_fork_for_launch`, `report_fully_drawn_for_launch`, `get_long_slices_for_launch`, and `get_number_of_cpus`; `startup_view` and `android_startup_output` are the integration points. Risks/study notes: it is heavily dependent on included modules and naming conventions (`GLOB` patterns for slices), uses many scalar subqueries and hard-coded thresholds for slow-start heuristics, and mixes raw durations with derived heuristics, so missing source slices usually degrade fields to `NULL`/0 rather than failing loudly.
