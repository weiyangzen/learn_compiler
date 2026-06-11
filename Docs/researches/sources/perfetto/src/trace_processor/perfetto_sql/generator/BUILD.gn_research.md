# Research: sources/perfetto/src/trace_processor/perfetto_sql/generator/BUILD.gn

Source group: `group-007521-a0bbd1a3b053`
Grouped report: `Docs/researches/groups/group-007521-a0bbd1a3b053_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/generator/BUILD.gn`
Purpose: GN build definition for the structured-query generator library and its tests.

- Important configuration:
  - `source_set("generator")` builds `structured_query_generator.{cc,h}`.
  - Depends on Perfetto proto targets, SQLite trace-processor code, tokenizer, and base/protozero support.
  - `perfetto_cc_proto_descriptor("gen_cc_perfetto_sql_descriptor")` emits the SQL proto descriptor artifact.
  - `perfetto_unittest_source_set("unittests")` builds `structured_query_generator_unittest.cc` with gTest, text-to-proto, and descriptor dependencies.
- Integration role: isolates generator code as its own library with protobuf descriptor/test support.
- Risks: build graph shows protobuf and tokenizer coupling; any schema/tokenizer changes likely affect generator behavior directly.
- Study notes: no ABI/tooling tricks beyond descriptor generation are visible here.
