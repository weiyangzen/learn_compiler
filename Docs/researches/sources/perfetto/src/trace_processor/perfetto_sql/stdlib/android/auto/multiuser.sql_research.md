# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/auto/multiuser.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/auto/multiuser.sql`
Purpose: models Android Auto multi-user switch timing and prior-user resource usage. Important symbols: `android_auto_multiuser_timing`, helper views `_android_auto_user_10_total_cpu_time`, `_android_auto_user_10_total_memory`, final enriched view `android_auto_multiuser_timing_with_previous_user_resource_usage`. Deps: `android.startup.startups`, sched/process/counter tables, `cast_int!`; integration role is a specialized workflow analysis module for user-switch and startup completion. Risks/study notes: hard-codes prior user `10`, extracts started user via fixed-width `substr(..., 2)`, and assumes event names/formats specific to Auto traces.
