# Research: sources/perfetto/src/trace_processor/perfetto_sql/engine/BUILD.gn

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/BUILD.gn`
- Purpose/config: defines the Perfetto SQL engine source set plus unit tests and optional benchmarks.
- Important symbols: target `source_set("engine")`; public export of `../../sqlite`; test target `unittests`; optional `benchmarks` under `enable_perfetto_benchmarks`.
- Dependencies/integration: central GN wiring for SQL engine, parser/tokenizer, dataframe, plugin, sqlite, and utility libraries.
- Risks/study notes: only a subset of listed engine sources is shown in the prompt; this file is the dependency map for the runtime pieces below.
