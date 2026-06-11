# Research: sources/perfetto/src/trace_processor/perfetto_sql/pfsql/main.cc

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/pfsql/main.cc`
Purpose: implements `pfsql`, currently only `lineage`, which resolves cross-module PerfettoSQL dependencies and emits stable JSON. Important symbols: `LoadConfig`, `SortedUses`, `SortedStrings`, `EmitLineageJson`, `RunLineage`, `Main`, help text constants. Deps: file I/O, getopt, `lineage_resolver::Resolver`, JSON parse/serialize utilities; integration role is offline analysis/inspection entrypoint over stdlib or arbitrary SQL trees. Risks/study notes: path resolution is simple string logic, config schema is minimal, first-tree-wins collision behavior is documented in help rather than enforced here, and JSON stability depends on explicit sorting only for some collections.
