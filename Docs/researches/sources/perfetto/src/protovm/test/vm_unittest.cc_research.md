# Research: sources/perfetto/src/protovm/test/vm_unittest.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/test/vm_unittest.cc`
- Purpose: end-to-end verification of `Vm` patch application, clone behavior, error handling, alias-delete safety, and memory accounting.
- Key symbols: uses `SamplePrograms::IncrementalTraceInstructions()` as the primary program and serialized state via `SerializeIncrementalState`.
- Dependencies/integration: exercises real parser, executor, `RwProto`, and `RoCursor` together.
- Risks/study notes: confirms read-only clones reject patches with abort; error handling preserves stacktrace strings; memory usage includes program bytes plus mutable-state allocator usage.
