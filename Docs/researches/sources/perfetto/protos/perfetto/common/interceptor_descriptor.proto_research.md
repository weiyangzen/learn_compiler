# Research: sources/perfetto/protos/perfetto/common/interceptor_descriptor.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/interceptor_descriptor.proto`
- Purpose: configuration/descriptor schema for data source interceptors.
- Important symbols: `InterceptorDescriptor.name`.
- Integration role: lightweight identification of interceptor implementations such as `"console"` or `"etw"`.
- Risks: minimal schema leaves behavior entirely to external code/config.
