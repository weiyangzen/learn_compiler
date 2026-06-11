# Research: sources/perfetto/src/profiling/memory/shared_ring_buffer.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/shared_ring_buffer.cc`
- Purpose: implements the shared-memory multi-writer/single-reader packet ring buffer used between heapprofd clients and server-side unwinding/aggregation.
- Important symbols/config: memfd/tempfile creation, sealing on Android, double-mapped ring layout, `BeginWrite/EndWrite`, `BeginRead/EndRead`, corruption detection, metadata-page placement, `kGuardSize`.
- Dependencies/integration: depends on `ScopedSpinlock`, `base::ScopedFile`, `TempFile`, page-size helpers, `mmap`, and Android `memfd_create`; integrates as the core IPC data plane carrying wire-protocol records.
- Risks/study notes: buffer size must be page-aligned and power-of-two; memory ordering around header size and read/write pointers is critical; destructor contains explicit fd-close workaround for fork/closedir/free interaction, which signals known lifecycle fragility.
