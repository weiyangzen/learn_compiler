# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/critical_blocking_calls.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/critical_blocking_calls.sql`
Purpose: defines heuristics for “critical” UI/blocking calls and builds a unioned dataset including Binder RPCs. Important symbols: `_is_relevant_blocking_call`, `_android_critical_blocking_calls`, `_is_relevant_notifications_blocking_call`. Deps: `android.slices`, `android.binder`, `slices.with_context`, `android_standardize_slice_name`. Integration role: feedstock for frame/CUJ blocking-call metrics. Risks/study notes: relevance is entirely heuristic and string-pattern driven, the `depth` parameter is unused in `_is_relevant_blocking_call`, and Binder inclusion pulls only sync transactions with non-null `aidl_name`.
