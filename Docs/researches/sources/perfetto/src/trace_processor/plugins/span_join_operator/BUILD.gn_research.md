# Research: sources/perfetto/src/trace_processor/plugins/span_join_operator/BUILD.gn

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/span_join_operator/BUILD.gn`
Build definition for span join virtual table operators and unit tests. The main target links metatrace, SQLite, base/plugin infrastructure, Perfetto SQL engine, and protozero metatrace categories; tests link gtest, containers, and SQLite. Integration role: packages `span_join`, `span_left_join`, and `span_outer_join` virtual tables plus direct unit coverage. Study note: metatrace dependency indicates query execution is instrumented.
