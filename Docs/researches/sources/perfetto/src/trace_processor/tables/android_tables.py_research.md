# Research: sources/perfetto/src/trace_processor/tables/android_tables.py

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tables/android_tables.py`
Purpose: declarative schema module for Android-specific trace processor tables, built with the `python.generators.trace_processor_table.public` API and exported through a sorted `ALL_TABLES` list. Important symbols: `ANDROID_LOG_TABLE`, CPU-per-UID track table, game intervention/dumpstate views, motion/key/input dispatch tables, user list, and `ANDROID_AFLAGS_TABLE`; several columns use `CppAccessDuration.POST_FINALIZATION`, `ColumnDoc(joinable=...)`, optional proto IDs, or `WrappingSqlView` for public SQL exposure. Dependencies: foreign-key-style `CppTableId` links to `THREAD_TABLE` and `TRACK_TABLE`, plus joins into generic `args.arg_set_id`. Integration role: these definitions feed Perfetto’s table codegen and establish SQL-visible Android telemetry surfaces. Risks/study notes: multiple tables are explicitly unsorted despite timestamps, several bool-like fields are encoded as ints, input-event tables allow low-perf writes before finalization, and some docs contain typos or minimal semantics, so generator/runtime behavior matters more than prose.
