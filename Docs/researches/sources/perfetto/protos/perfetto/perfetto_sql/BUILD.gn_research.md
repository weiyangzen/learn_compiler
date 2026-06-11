# Research: sources/perfetto/protos/perfetto/perfetto_sql/BUILD.gn

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/perfetto_sql/BUILD.gn`
Purpose: build definition for the structured PerfettoSQL proto and its descriptor. Key symbols/config: `perfetto_proto_library("@TYPE@")`, source `structured_query.proto`, generated descriptor `perfettosql.descriptor`, and visibility to `src/trace_processor/perfetto_sql/generator:gen_cc_perfetto_sql_descriptor`. Dependencies/integration: imports shared Perfetto GN files and wires the schema into trace-processor code generation. Risks/study notes: single-source target, so schema changes here directly affect descriptor consumers.
