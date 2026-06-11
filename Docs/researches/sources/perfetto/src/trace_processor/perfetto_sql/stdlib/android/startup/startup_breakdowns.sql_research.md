# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/startup/startup_breakdowns.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/startup/startup_breakdowns.sql`
Purpose: creates an opinionated startup-latency breakdown by intersecting normalized main-thread slices and thread states. Key symbols: `_normalize_android_string`, `_startup_breakdown_reason`, `_startup_root_slices`, `_startup_normalized_slices`, `_startup_slices_breakdown`, `_startup_thread_states_breakdown`, `android_startup_opinionated_breakdown`; dependencies include `android.startup.startups`, `intervals.overlap`, `slices.hierarchy`, `slices.with_context`, `intervals.intersect`. Integration role: transforms raw startup intervals into a blame table with categories like binder, GC, lock contention, launch delay, or scheduling states. Risks/study: concurrent startups on one UTID are explicitly a bug workaround, normalization is intentionally lossy, and blame is heuristic rather than exhaustive causality.
