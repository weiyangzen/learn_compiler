# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_binder.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_binder.sql`
Purpose: emits an `AndroidBinderMetric` with per-process counts and detailed unaggregated transaction breakdowns.

Important symbols/configuration: includes `android.binder_breakdown`; creates `logical_binder_breakdown`; output nests thread states, blocked functions, and logical reasons under each transaction row from `android_binder_txns`.

Dependencies/integration: depends on several module tables: `android_binder_metrics_by_process`, `android_sync_binder_thread_state_by_txn`, `android_sync_binder_blocked_functions_by_txn`, and breakdown tables.

Risks: large nested repeated subqueries can be expensive; ordering is by `client_dur DESC`, so consumers see a prioritized rather than natural order.

Study notes: canonical example of a rich proto metric assembled from many normalized helper tables.
