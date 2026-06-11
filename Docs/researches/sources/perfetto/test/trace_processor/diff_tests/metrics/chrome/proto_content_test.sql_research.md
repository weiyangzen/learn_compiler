# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/proto_content_test.sql

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/proto_content_test.sql`
- Purpose: SQL test for experimental proto-content introspection tables.
- Important configuration: joins `experimental_proto_content` with `experimental_proto_path`, groups by `path`, sorts by summed `total_size`, and returns top 10.
- Dependencies/integration: consumed by a Chrome diff test against a real trace.
- Risks/study notes: schema names are experimental; changes to introspection table semantics would affect this directly.
