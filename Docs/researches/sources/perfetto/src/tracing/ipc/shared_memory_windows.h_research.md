# Research: sources/perfetto/src/tracing/ipc/shared_memory_windows.h

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/ipc/shared_memory_windows.h`
- Purpose: declaration of the Windows `SharedMemory` subclass and factory.
- Important symbols: `Flags::kInheritableHandles`, `key()`, `handle()`, and static attach/create helpers; `start()` and `size()` implement the `SharedMemory` interface.
- Dependencies/integration: only compiled on Windows builds; intended for standalone Perfetto, not Chromium’s Mojo-backed transport.
- Risks/study notes: ABI surface includes named-key access, which matters for producer/service setup on Windows IPC.
