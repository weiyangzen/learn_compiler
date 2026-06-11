# Research: sources/perfetto/src/trace_processor/core/common/storage_types.h

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/core/common/storage_types.h`
- Defines storage-type tags for column physical representation and maps C++ types back to those tags.
- Important symbols: `Id`, `Uint32`, `Int32`, `Int64`, `Double`, `String`, `StorageType`, `TypeTagFor<>`.
- Dependencies: `StringPool::Id`, `TypeSet`.
- Integration role: core typing vocabulary for dataframe storage variants and builder logic.
- Risks/study notes: `Id` uses `cpp_type = void`, signaling it is implicit/index-derived rather than stored explicitly.
