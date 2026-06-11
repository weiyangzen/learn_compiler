# Research: sources/perfetto/ui/src/plugins/dev.perfetto.HeapProfile/common.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.HeapProfile/common.ts`
- Purpose: heap-profile type classification helpers shared by the heap-profile plugin and details panels.
- Important symbols: `ProfileType`, `ProfileDescriptor`, `isProfileDescriptor`, `profileDescriptor`.
- Dependencies: none.
- Integration role: translates track/event `type` strings like `java_heap_graph` or `heap_profile:libc.malloc` into stable enum/category metadata.
- Risks:
  `profileDescriptor` throws on unknown types, so callers must gate with `isProfileDescriptor` or trust upstream data.
  string splitting for generic heap profiles only keeps the first suffix after `:`.
- Study notes: Java heap graphs have no `heapName`; native/java sampled profiles get special labels while other `heap_profile:*` types fall into a generic renderer.
