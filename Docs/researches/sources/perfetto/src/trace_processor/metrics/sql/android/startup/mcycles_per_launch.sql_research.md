# Research: sources/perfetto/src/trace_processor/metrics/sql/android/startup/mcycles_per_launch.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/startup/mcycles_per_launch.sql`
- Purpose: computes CPU-cycle-like work (`mcycles`) per launch and identifies other active processes during startup.
- Important symbols: `RUN_METRIC('android/android_cpu_agg.sql')`, `RUN_METRIC('android/cpu_info.sql')`; `cpu_freq_sched_per_thread_per_launch`; `mcycles_per_core_type_per_launch`; helper functions `mcycles_for_launch_and_core_type`, `n_most_active_process_names_for_launch`, `most_active_process_for_launch`.
- Dependencies/integration: imports `android.startup.startups`; span-joins launch windows with per-thread CPU-frequency scheduling, then joins core-type metadata and startup-process tables.
- Risks/study notes: startup-process exclusion is coarse (`upid NOT IN (...)` across all startup processes); metric name `top_mcyles_process_excluding_started_per_launch` is misspelled but functionally consistent.
