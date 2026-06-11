# Research: sources/perfetto/src/trace_processor/metrics/sql/android/startup/system_state.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/startup/system_state.sql`
- Purpose: exposes lightweight helpers about concurrent system activity during a startup.
- Important symbols: `dur_of_process_running_concurrent_to_launch(startup_id, process_glob)` and `count_slices_concurrent_to_launch(startup_id, slice_glob)`.
- Dependencies/integration: imports `android.startup.startups`; these helpers are used by slow-start reasoning to flag `dex2oat`, `installd`, broadcasts, etc.
- Risks/study notes: both helpers only consider events whose `ts` falls within launch bounds; they do not account for spans that start before launch and overlap into it.
