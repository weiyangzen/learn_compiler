# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/startup/startups.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/startup/startups.sql`
Purpose: selects SDK-specific startup detectors, maps startups to processes/threads, and exposes common startup query helpers. Key symbols: `_android_startups_raw`, `_startup_indicator_slices`, `_startup_indicator_slice_count`, `android_startup_processes`, `android_startups`, `android_startup_threads`, `android_thread_slices_for_all_startups`, and helper functions for slice lookup and duration sums; dependencies are `android.process_metadata`, three SDK-specific startup modules, and `android.version`. Integration role: this is the central Android startup API layer for the stdlib. Risks/study: process matching falls back to package-prefix heuristics when `package_list` is absent, and startup type may be inferred from indicator slices rather than platform-provided type.
