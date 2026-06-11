# Research: sources/perfetto/protos/perfetto/common/BUILD.gn

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/BUILD.gn`
- Purpose: GN packaging for common/shared Perfetto protos.
- Important configuration: main target builds many descriptors with `lite`, `zero`, and `cpp` generators and depends on `../protovm:@TYPE@`; separate `semantic_type_@TYPE@` target isolates semantic string-filter typing.
- Integration role: foundational proto set consumed by tracing service, config protos, and other subsystems.
- Risks: numeric/schema stability in these protos is broadly ABI-relevant across IPC, trace format, and generated code.
