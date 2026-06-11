# Research: sources/sysprof/src/preload/sysprof-memory-collector.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/preload/sysprof-memory-collector.c`
- `LD_PRELOAD` malloc-family interposer that records allocations/frees into Sysprof’s collector with libunwind backtraces.
- Important mechanisms: constructor-based init (`collector_init_ctor()`), early scratch allocator to survive `dlsym()`/startup reentrancy, `hook_memtable()` resolving real libc allocators, and wrappers for `malloc/calloc/realloc/free/aligned_alloc/posix_memalign/memalign`.
- Integration role: backend for memory profiling instruments by turning live allocator calls into capture allocation events through `sysprof_collector_allocate()`.
- Risks/study notes: `calloc()` tracking records only `size`, not `nmemb * size`, which looks inconsistent with actual allocated bytes; `free()` deliberately ignores scratch-buffer pointers; `unsetenv("LD_PRELOAD")` prevents recursive injection into children but is also a behavior-changing side effect.
