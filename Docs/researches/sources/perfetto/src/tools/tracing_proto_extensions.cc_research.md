# Research: sources/perfetto/src/tools/tracing_proto_extensions.cc

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/tools/tracing_proto_extensions.cc`
- Implements registry parsing, validation, proto compilation, extension-number auditing, and descriptor-set generation for delegated `TrackEvent` extension registries.
- Important symbols: range validation/merging helpers, protobuf-to-pbzero descriptor converters, `ValidateFieldNumbers`, `ParseRegistryObject`, `ParseRegistryFile`, `ValidateRegistry`, `GenerateExtensionDescriptors`.
- Dependencies: protobuf importer/descriptor APIs, local registry structs, Perfetto status/file helpers, protozero descriptor pbzero schema, `SimpleJsonParser`, `MultiFileErrorCollectorImpl`.
- Integration role: backend library behind extension-registry tooling; converts JSON registry ownership metadata into a compact binary descriptor set for extension loading.
- Risks/study notes: only `perfetto.protos.TrackEvent` is accepted today; generation includes imported file plus direct dependencies only, despite a comment about transitive dependencies; remote allocations are skipped entirely; field-number validation checks top-level and message-scoped extensions but only within the compiled file.
