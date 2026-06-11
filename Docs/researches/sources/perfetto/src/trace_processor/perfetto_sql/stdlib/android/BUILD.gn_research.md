# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/BUILD.gn

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/BUILD.gn`
Purpose: Android-focused SQL source-set manifest. Important config: `perfetto_sql_source_set("android")` with submodule deps (`auto`, `battery`, `cpu`, `cujs`, etc.) plus many direct `.sql` sources. Integration role: bundles Android analysis schema/functions/views under one module namespace. Risks/study notes: direct file list is large and manually curated, so omissions or ordering issues are plausible maintenance hazards.
