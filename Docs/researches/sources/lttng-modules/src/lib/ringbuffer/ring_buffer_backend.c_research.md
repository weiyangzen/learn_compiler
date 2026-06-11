# Research: sources/lttng-modules/src/lib/ringbuffer/ring_buffer_backend.c

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/src/lib/ringbuffer/ring_buffer_backend.c`
Purpose: page-backed storage layer for ring buffers: allocation, reset/free, CPU-hotplug prepare for old/new kernels, and raw read/write/copy helpers across page/subbuffer boundaries. Important symbols: `lib_ring_buffer_backend_allocate/create/free/reset`, `channel_backend_init/free/reset`, `_lib_ring_buffer_*` copy/string/user-copy primitives, and CPU hotplug callbacks such as `lttng_cpuhp_rb_backend_prepare`. Dependencies/integration: depends on frontend/backend config contracts, wrapper VM helpers, page allocation APIs, and `wrapper_vmalloc_sync_mappings()` to keep vmalloc-derived metadata safe on x86/tracing paths. Risks/study notes: allocation path is complex and OOM-sensitive, uses manual unwind across multiple structures/pages, and assumes callers never request reads/writes spanning subbuffer boundaries.
