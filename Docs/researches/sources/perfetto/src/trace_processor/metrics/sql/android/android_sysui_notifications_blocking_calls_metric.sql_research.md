# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_sysui_notifications_blocking_calls_metric.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_sysui_notifications_blocking_calls_metric.sql`
Aggregates a fixed set of SystemUI notification-related main-thread slice names into count/min/max/total duration stats and serializes them to `AndroidSysUINotificationsBlockingCallsMetric`. The main table is `android_sysui_notifications_blocking_calls`, built from `slice`, `thread_track`, and `thread` with `thread.is_main_thread` and a handful of `GLOB` patterns; output is `android_sysui_notifications_blocking_calls_metric_output`. Integration role is targeted UI-jank triage; study note: coverage is intentionally narrow and name-based, so renamed trace sections disappear from the metric.
