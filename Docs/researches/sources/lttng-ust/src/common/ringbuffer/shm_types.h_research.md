# Research: sources/lttng-ust/src/common/ringbuffer/shm_types.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/ringbuffer/shm_types.h`
- Purpose: declares core shared-memory object, object-table, and handle types.
- Important symbols: `enum shm_object_type`, `struct shm_object`, `struct shm_object_table`, and `struct lttng_ust_shm_handle`.
- Dependencies/configuration: includes `shm_internal.h` for typed channel references.
- Integration role: these structures are the in-process bookkeeping around mmapped channel/stream regions and associated fds.
- Risks: `allocated_len` doubles as allocator cursor and append size; misuse can corrupt reference calculations.
- Study notes: `handle->chan` is hardcoded as object 0, offset 0 in multiple frontend paths, so this layout assumption is important.
