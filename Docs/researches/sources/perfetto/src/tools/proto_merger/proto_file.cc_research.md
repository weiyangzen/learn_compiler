# Research: sources/perfetto/src/tools/proto_merger/proto_file.cc

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/tools/proto_merger/proto_file.cc`
- Builds Perfetto’s simplified AST-like `ProtoFile` model from protobuf descriptors, carrying comments, field types, options, nested types, and deletion bookkeeping inputs.
- Important symbols: `MinimizeType`, `SimpleFieldTypeFromDescriptor`, `FieldTypeFromDescriptor`, `OptionsFromMessage`, `FieldFromDescriptor`, `MessageFromDescriptor`, `ProtoFileFromDescriptor`.
- Dependencies: protobuf descriptor/reflection/text-format APIs, dynamic messages for option normalization, Perfetto string helpers.
- Integration role: descriptor-to-merge-model adapter; upstream and downstream protos both pass through here before merge logic.
- Risks/study notes: type minimization is name-based and intentionally lossy; field options are normalized via pool lookup and serialized text, so unsupported/custom option shapes may round-trip imperfectly; packed repeated fields are rewritten as an edition-style feature option.
