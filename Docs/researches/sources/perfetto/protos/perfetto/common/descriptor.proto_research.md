# Research: sources/perfetto/protos/perfetto/common/descriptor.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/descriptor.proto`
- Purpose: Perfetto-local subset of protobuf descriptor schema.
- Important symbols: `FileDescriptorSet`, `FileDescriptorProto`, `DescriptorProto`, `FieldDescriptorProto`, `EnumDescriptorProto`, `UninterpretedOption`, options messages, reserved ranges/names.
- Integration role: internal proto introspection/description without depending on the full upstream `google/protobuf/descriptor.proto`.
- Risks: comments explicitly say this is a subset; consumers cannot assume the full upstream descriptor surface exists.
- Study notes: extension and reserved-field support are preserved where needed for schema-aware tooling.
