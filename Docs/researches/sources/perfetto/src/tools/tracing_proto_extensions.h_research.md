# Research: sources/perfetto/src/tools/tracing_proto_extensions.h

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/tools/tracing_proto_extensions.h`
- Declares data structures and APIs for registry parsing/validation and descriptor generation.
- Important symbols: `Range`, `Allocation`, `Registry`, `ParseRegistryFile`, `ValidateRegistry`, `GenerateExtensionDescriptors`.
- Dependencies: Perfetto `Status`/`StatusOr`.
- Integration role: shared interface for CLI and tests.
- Risks/study notes: struct comments encode key invariants: inclusive ranges, exactly one of `proto`/`registry` for most allocations, and current single-scope limitation.
