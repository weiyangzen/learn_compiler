# Research: sources/lttng-ust/src/common/ringbuffer/shm.c

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/ringbuffer/shm.c`
- Purpose: implements shared-memory object tables, per-object fd/wakeup setup, mmap/allocation, NUMA-aware placement, and teardown for channels and streams.
- Important symbols: `shm_object_table_create`, `shm_object_table_alloc`, `_shm_object_table_alloc_shm`, `_shm_object_table_alloc_mem`, `shm_object_table_append_shm`, `shm_object_table_append_mem`, `shm_object_table_destroy`, `zalloc_shm`, `align_shm`, and `zero_file`.
- Dependencies/configuration: uses POSIX shm/file APIs, `pipe2` wakeup pipes, optional `libnuma`, `lttng_ust_map_populate*` behavior, and fd-tracker hooks from `lttng/ust-fd.h`.
- Integration role: provides the storage substrate underlying ring-buffer channel and stream mappings, plus the wait/wakeup fds the frontend exposes to readers/consumers.
- Risks: allocation/teardown is fd-heavy and error-path-sensitive; ownership differs between app and consumer flows; `zalloc_shm` is explicitly not thread-safe; preallocation can be expensive but avoids SIGBUS.
- Study notes: the distinction between `SHM_OBJECT_MEM` and `SHM_OBJECT_SHM`, and between append-vs-alloc APIs, mirrors producer-side creation versus consumer-side attach paths.
