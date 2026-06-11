# Research: sources/lttng-ust/src/common/ringbuffer/shm.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/ringbuffer/shm.h`
- Purpose: public internal interface for shared-memory handle/object-table operations plus safe typed dereferencing of shared-memory references.
- Important symbols: `shmp`, `shmp_index`, `set_shmp`, `_shmp_offset`, fd getters/closers, and declarations for table allocation/append/destroy helpers.
- Dependencies/configuration: relies on `DECLARE_SHMP` unions from `shm_internal.h` and object table layout from `shm_types.h`.
- Integration role: all ringbuffer code uses these helpers to traverse shared-memory-resident structures without trusting raw offsets from potentially untrusted peers.
- Risks: safety depends on bounds checks in `_shmp_offset`; callers still need to handle `NULL` everywhere; close helpers mutate stored fds in-place.
- Study notes: `shmp`/`shmp_index` are central idioms throughout the ringbuffer codebase and encode the security boundary around shared memory references.
