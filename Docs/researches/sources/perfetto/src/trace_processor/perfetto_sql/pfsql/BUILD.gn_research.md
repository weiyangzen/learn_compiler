# Research: sources/perfetto/src/trace_processor/perfetto_sql/pfsql/BUILD.gn

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/pfsql/BUILD.gn`
Purpose: GN target definition for standalone `pfsql` host CLI. Important config: `perfetto_host_executable("pfsql")`, single source `main.cc`, hard `assert(enable_perfetto_trace_processor_sqlite)`, deps on base/json/lineage resolver. Integration role: packages offline PerfettoSQL tooling separately from `trace_processor_shell`. Risks/study notes: only `lineage_resolver` functionality is wired here; any added subcommand must update this target and may need extra deps.
