# Research: sources/perfetto/src/trace_processor/metrics/sql/android/startup/thread_state_breakdown.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/startup/thread_state_breakdown.sql`
- Purpose: materializes launch-thread state overlap and exposes aggregate main-thread/thread-state duration helpers.
- Important symbols: `thread_state_extended`, `launch_threads_by_thread_state` (`SPAN_JOIN`), `launch_thread_state_io_wait_dur_sum`, `launch_thread_state_dur_sum`, and functions `main_thread_time_for_launch_*`, `thread_time_for_launch_state_and_thread`, `time_to_running_state_for_launch`.
- Dependencies/integration: imports `android.startup.startups`; foundational for slow-start diagnostics and GC-state joins.
- Risks/study notes: only launching main threads and an allowlisted `Jit thread pool` are retained to control memory; that keeps costs down but intentionally drops broader thread-state context.
