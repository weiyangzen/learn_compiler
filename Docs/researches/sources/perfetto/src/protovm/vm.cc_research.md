# Research: sources/perfetto/src/protovm/vm.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/vm.cc`
- Purpose: top-level ProtoVM runtime object that owns program bytes and either mutable or read-only state.
- Key symbols: public ctor builds `ReadWriteState`; copy ctor materializes a `ReadOnlyState` snapshot; `ApplyPatch`, `SerializeIncrementalState`, `CloneReadOnly`, `GetMemoryUsageBytes`.
- Dependencies/integration: composes `Parser`, `Executor`, `Allocator`, `RwProto`, and `RoCursor`.
- Risks/study notes: read-only mode is implemented by serializing incremental state, not by sharing structures; `ApplyPatch` on read-only VM returns bare abort without stacktrace context.
