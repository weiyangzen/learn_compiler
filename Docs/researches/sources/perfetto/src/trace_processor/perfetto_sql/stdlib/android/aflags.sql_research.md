# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/aflags.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/aflags.sql`
Purpose: exposes snapshots from the `android.aflags` data source as a typed view. Important symbols: `android_aflags` view and its explicit schema, backed directly by `__intrinsic_android_aflags`. Deps: no includes; integration role is thin schema/documentation layer over an intrinsic table/function. Risks/study notes: correctness and availability are entirely intrinsic-driven; this file mostly codifies column meaning and keeps public names stable.
