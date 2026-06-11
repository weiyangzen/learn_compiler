# Research: sources/perfetto/protos/perfetto/common/trace_attributes.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/trace_attributes.proto`
- Purpose: attach arbitrary key/value metadata to a trace.
- Important symbols: `TraceAttributes.Attribute` with `key` and oneof `long_value`/`string_value`; repeated `attribute`.
- Integration role: user-visible in Perfetto UI Overview and queryable through `metadata` rows prefixed with `trace_attribute.`.
- Risks: duplicate keys are last-write-wins; free-form keys create naming-discipline requirements outside the schema.
- Study notes: comments show this is intended as a lightweight extensibility point rather than a rigid typed descriptor.
