# Research: sources/perfetto/src/tools/idle_alloc.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/tools/idle_alloc.cc`
Purpose: standalone allocator/memory-touch pattern generator for testing idle-page accounting or profiling behavior. Important symbols are `AllocIdle/AllocNoIdle`, `MemoryToucher` and its subclasses (`ReadDevZeroChunks*`, `SumUp`, `AssignValues`), the `SIGUSR1` handler, and the large `kIdleSize/kNoIdleSize` buffers; integration role is workload synthesis for memory tooling; risks/study notes: it loops forever, uses abort-on-error semantics, and user-provided chunk sizes are not range-limited.
