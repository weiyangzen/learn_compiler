# Research: sources/perfetto/src/tracing/core/in_process_shared_memory.h

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/tracing/core/in_process_shared_memory.h`
- Purpose: declares a `SharedMemory` implementation backed by process-local paged memory.
- Important symbols: constants `kDefaultSize`, `kShmemEmulationSize`; ctor allocating `base::PagedMemory`; static `Create`; nested `Factory`.
- Dependencies: `PagedMemory`, public `SharedMemory` interface.
- Integration role: supplies memory transport for producer/service communication when both live in one process.
- Risks: despite name, it is not OS-shared memory; callers needing cross-process sharing must use another implementation.
