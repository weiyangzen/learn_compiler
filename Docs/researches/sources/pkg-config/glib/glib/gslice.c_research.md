# Research: sources/pkg-config/glib/glib/gslice.c

Source group: `group-007621-48a89cf4373d`
Grouped report: `Docs/researches/groups/group-007621-48a89cf4373d_research.md`

## `sources/pkg-config/glib/glib/gslice.c`
- Purpose: implements GLib’s slice allocator, optimized for frequent allocation/free of small fixed-size blocks with thread-local magazines, global magazine cache, slab allocator, and system allocator fallback.
- Configuration/state: global `slice_config`, singleton `allocator`, thread-local `private_thread_memory`, and `sys_page_size`. Runtime knobs include `G_SLICE` env parsing and deprecated config APIs like `g_slice_set_config()`.
- Layered allocator design: `allocator_categorize()` selects among magazine cache, direct slab allocator, or plain `malloc`. Small aligned sizes usually use per-thread magazines; larger eligible sizes use slabs; oversized or forced cases use `g_malloc/g_free`.
- Important internals: `ThreadMemory` holds two magazines per chunk-size class; `Allocator` owns contention counters, cache rings, slab rings, and page-size bounds; `SlabInfo` tracks per-slab free list and allocation count.
- Concurrency/scalability: fast path is thread-local with `GPrivate`; magazine cache and slab structures are protected by separate mutexes. `g_mutex_lock_a()` adapts contention counters to resize magazine thresholds dynamically.
- Memory debugging: `debug_blocks` mode tracks allocations in a custom hash/tree-like structure (`smc_tree_*`) and validates size on free; `RUNNING_ON_VALGRIND` disables slice optimization unless overridden by `G_SLICE`.
- Platform allocation backend: prefers `posix_memalign`, then `memalign`, then `valloc`, else a fallback page allocator using `GTrashStack`. Alignment and page-size math are central to slab layout.
- Integration role: this allocator underpins other GLib containers here, notably `GSequenceNode` and `GSList` nodes, via `g_slice_new*`/`g_slice_free*`.
- Risks: highly stateful and concurrency-sensitive code; correctness depends on aligned size calculations (`P2ALIGN`, `SLAB_INDEX`), ring maintenance, and correct size-matched frees from callers. The config setter has a visible missing `break` after `G_SLICE_CONFIG_COLOR_INCREMENT`, causing fallthrough to `default`, though with no extra side effect beyond style/signal.
- Study notes: start with `g_slice_alloc`/`g_slice_free1`, then trace into magazine reload/unload and finally slab allocation/free. The large block comment accurately maps the implementation layers.
