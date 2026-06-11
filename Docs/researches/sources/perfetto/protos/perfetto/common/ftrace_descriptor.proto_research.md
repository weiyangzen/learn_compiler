# Research: sources/perfetto/protos/perfetto/common/ftrace_descriptor.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/ftrace_descriptor.proto`
- Purpose: advertise available atrace categories.
- Important symbols: `FtraceDescriptor.AtraceCategory` and repeated `atrace_categories`.
- Integration role: capability/query surface for tools like Traceur via `perfetto --query`.
- Risks: simple schema, but names/descriptions become user-facing configuration vocabulary.
