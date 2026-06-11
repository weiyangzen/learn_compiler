# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/winscope/BUILD.gn

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/winscope/BUILD.gn`
Purpose: declares the Android Winscope SQL stdlib source set. Important configuration: `perfetto_sql_source_set("winscope")` with six SQL sources (`inputmethod.sql`, `rect.sql`, `surfaceflinger.sql`, `transitions.sql`, `viewcapture.sql`, `windowmanager.sql`). Dependencies: imports `perfetto_sql.gni`; no explicit `deps`, so composition is file-list driven. Integration role: packages Winscope-facing SQL modules into the stdlib build. Risks/study notes: build exposure is entirely manifest-based, so missing a file here silently prevents it from shipping.
