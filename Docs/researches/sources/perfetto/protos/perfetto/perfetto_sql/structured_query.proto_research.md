# Research: sources/perfetto/protos/perfetto/perfetto_sql/structured_query.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/perfetto_sql/structured_query.proto`
Purpose: defines a machine-readable, structured representation of a restricted subset of PerfettoSQL for tooling/interchange, explicitly not as a full SQL replacement. Key symbols: `PerfettoSqlStructuredQuery` with core `source` oneof (`Table`, `Sql`, `SimpleSlices`, nested queries, `IntervalIntersect`, and many `Experimental*` operations), plus `Filter`, `GroupBy`, `SelectColumn`, `OrderBy`, `limit`, `offset`, and experimental nested filter groups; comments document schema and evaluation order in depth. Dependencies/integration: standalone `proto2` schema used by trace-processor/perfetto_sql tooling; no imports beyond package-local usage. Risks/study notes: many requirements are comment-enforced rather than protobuf-enforced, there are numerous deprecated and “DON’T USE. EXPERIMENTAL.” branches, and freeform SQL expression escape hatches reduce static safety.
