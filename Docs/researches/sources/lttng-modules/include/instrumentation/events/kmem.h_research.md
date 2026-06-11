# Research: sources/lttng-modules/include/instrumentation/events/kmem.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/kmem.h`
- Purpose: Instruments slab/kmalloc allocations, frees, page alloc/free events, PCP drain, and external fragmentation events.
- Important symbols/configuration: Split across `kmem_alloc`, `kmem_alloc_node`, `kmem_free`, and `kmem_mm_page*` classes; newer kernels add `node`, slab cache metadata, and an `accounted` boolean based on `CONFIG_MEMCG_KMEM`, `__GFP_ACCOUNT`, and `SLAB_ACCOUNT`.
- Dependencies/integration: Uses MM and slab internals including `struct kmem_cache`, `struct page`, `page_to_pfn`, and optionally `../../mm/slab.h` for newer kernels.
- Risks/study notes: Semantics shift notably across versions, especially for `kfree`, `kmem_cache_free`, and memcg accounting; this is a good file to study how LTTng preserves event names while adapting field payloads.
