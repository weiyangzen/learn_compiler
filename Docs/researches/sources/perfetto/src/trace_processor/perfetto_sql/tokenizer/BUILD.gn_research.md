# Research: sources/perfetto/src/trace_processor/perfetto_sql/tokenizer/BUILD.gn

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/tokenizer/BUILD.gn`
Defines `tokenizer` source set and its unit tests, guarded by `assert(enable_perfetto_trace_processor_sqlite)`. Dependencies show this wrapper sits above Perfetto base/sqlite layers and directly depends on `../syntaqlite`. Study note: test target links both Perfetto sqlite and gtest, so tokenizer API is intended as a stable local abstraction with explicit coverage.
