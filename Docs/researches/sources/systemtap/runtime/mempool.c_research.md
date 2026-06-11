# Research: sources/systemtap/runtime/mempool.c

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/mempool.c`
- Simple preallocated memory-pool implementation for fixed-size buffers.
- Pool object `_stp_mempool_t` tracks free list, object count, object size, and spinlock; each allocation is wrapped in `_stp_mem_buffer`, which stores back-pointer metadata.
- Operations: `_stp_mempool_init`, `_stp_mempool_destroy`, `_stp_mempool_alloc`, `_stp_mempool_free`.
- Integration role: provides bounded, non-sleeping buffer allocation for runtime paths that cannot rely on general allocators.
- Risks/study notes: allocations are backed by `_stp_vzalloc`, so initialization may sleep; only subsequent alloc/free are cheap. `_stp_mempool_alloc` explicitly tolerates `NULL` pool for early-call scenarios.
