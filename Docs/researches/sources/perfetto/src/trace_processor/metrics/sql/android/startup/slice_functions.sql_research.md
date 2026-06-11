# Research: sources/perfetto/src/trace_processor/metrics/sql/android/startup/slice_functions.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/startup/slice_functions.sql`
- Purpose: defines reusable startup slice helper functions returning either scalar durations/bools or proto snippets.
- Important symbols: `startup_slice_proto`, `thread_slices_for_all_launches`, `dur_sum_*`, `launch_to_main_thread_slice_proto`, `total_gc_time_by_launch`, `missing_baseline_profile_for_launch`, `run_from_apk_for_launch`, `summary_for_optimization_status`, `binder_transaction_reply_slices_for_launch`, `is_unlock_running_during_launch`.
- Dependencies/integration: imports `android.startup.startups`; wraps standard-library startup slice helpers and raw trace tables for later startup metrics.
- Risks/study notes: many checks rely on slice-name encoding (`location=* status=* filter=* reason=*`); string parsing via `STR_SPLIT` is fragile if trace text formats change.
