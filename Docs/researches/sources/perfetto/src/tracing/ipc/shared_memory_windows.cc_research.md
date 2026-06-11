# Research: sources/perfetto/src/tracing/ipc/shared_memory_windows.cc

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/ipc/shared_memory_windows.cc`
- Purpose: Windows shared-memory implementation for Perfetto standalone IPC transport.
- Important symbols: `Create()` generates a random named file mapping, optionally inheritable; `Attach()` opens mapping by key; `AttachToHandleWithKey()` maps an already-owned handle; destructor unmaps with `UnmapViewOfFile`; `Factory::CreateSharedMemory()` delegates to `Create`.
- Dependencies/integration: uses Win32 APIs (`CreateFileMappingA`, `MapViewOfFile`, `OpenFileMappingA`, `VirtualQuery`) and `ScopedPlatformHandle`.
- Risks/study notes: size is inferred from `VirtualQuery().RegionSize`, so correctness depends on mapping behavior; failure paths log with `PERFETTO_PLOG` and return null rather than throwing.
