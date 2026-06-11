# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/BUILD.gn

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/BUILD.gn`
Purpose: declares the Chrome stdlib SQL source set using a shared file list. Important configuration: imports `perfetto_sql_files.gni` and builds `perfetto_sql_source_set("chrome_sql") { sources = chrome_stdlib_sql_files }`. Dependencies: the GN list file is the actual manifest; `perfetto_sql.gni` import path is noted as repository-roll specific. Integration role: single build target for the Chrome SQL stdlib. Risks/study notes: any mismatch between `perfetto_sql_files.gni` and real files directly affects build contents.
