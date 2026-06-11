# Research: sources/mold/third-party/mimalloc/src/init.c

Source group: `group-007391-2a13c1db9923`
Grouped report: `Docs/researches/groups/group-007391-2a13c1db9923_research.md`

## `sources/mold/third-party/mimalloc/src/init.c`
- Initializes global and thread-local allocator state, defines static empty/main heap objects, sub-process support, thread metadata caching, and process/thread lifecycle hooks.
- Important symbols are `_mi_heap_empty`, `_mi_heap_main`, `_mi_page_empty`, `mi_thread_init`, `_mi_thread_done`, `mi_process_init`, `_mi_process_done`, `_mi_heap_set_default_direct`, and thread metadata cache helpers.
- Dependencies are on OS init, primitive TLS/thread hooks, options, stats, tracking, arena metadata allocation, and random initialization.
- Integration role is bootstrapping and teardown. It ensures allocation can work before normal runtime facilities are fully available and arranges automatic per-thread cleanup where the platform supports it.
- Risks/study notes: startup/shutdown ordering is delicate, especially with allocator overriding, DLL/shared-library unload, and preloading. The main heap is statically provisioned specifically to avoid recursive allocation during TLS/runtime setup.
