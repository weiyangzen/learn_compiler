# Research: sources/perfetto/src/protovm/owned_ptr.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/owned_ptr.h`
- Purpose: ownership marker for allocator-managed objects that should not self-delete.
- Key symbols: move-only `OwnedPtr<T>` with `release`, `reset`, dereference, and pointer accessors; destructor calls `reset()`.
- Dependencies/integration: heavily used by `RwProto` node graphs and allocator APIs instead of `std::unique_ptr`.
- Risks/study notes: `reset()` asserts current pointer is null, so this type cannot replace an existing pointee; deletion must always be performed by the external allocator, otherwise memory leaks are expected by design.
