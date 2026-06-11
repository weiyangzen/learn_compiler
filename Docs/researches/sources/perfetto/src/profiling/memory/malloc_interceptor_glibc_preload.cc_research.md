# Research: sources/perfetto/src/profiling/memory/malloc_interceptor_glibc_preload.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/malloc_interceptor_glibc_preload.cc`
- Purpose: provides `LD_PRELOAD`-style glibc malloc overrides that report heap activity without bionic hooks.
- Important symbols/config: exported overrides for `malloc/free/calloc/realloc/...`, thread-local `inside_wrapper`, `ScopedReentrancyPreventer`, global `g_heap_id`, custom declarations for C23 `free_sized` APIs and `__libc_*` entry points.
- Dependencies/integration: uses glibc’s internal exported `__libc_*` functions plus Perfetto `wrap_allocators`; integrates by reporting through `AHeapProfile_registerHeap` and guarding recursion caused by glibc internals allocating during wrapped calls.
- Risks/study notes: correctness depends on glibc symbol/export behavior; size-aware frees intentionally ignore size/alignment hints; reentrancy guard is essential to avoid infinite recursion or allocator deadlocks.
