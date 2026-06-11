# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/package_lookup.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/package_lookup.sql`
Purpose: provides a SQL-facing wrapper for package lookup by UID. Key symbol: `android_package_lookup`, declared `DELEGATES TO package_lookup`. Integration role: this is a thin adapter that exposes lower-level implementation through the Android stdlib namespace. Risks/study: behavior is almost entirely in the delegated intrinsic/function, not visible here.
