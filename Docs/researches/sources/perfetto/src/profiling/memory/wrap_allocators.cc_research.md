# Research: sources/perfetto/src/profiling/memory/wrap_allocators.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/wrap_allocators.cc`
- Purpose: provides reusable wrappers that call the real allocator function and report alloc/free activity to the Perfetto heap profiling API.
- Important symbols/config: `wrap_malloc`, `wrap_calloc`, `wrap_memalign`, `wrap_posix_memalign`, `wrap_free*`, `wrap_realloc`, `wrap_reallocarray`, `wrap_pvalloc`, helper `RoundUpToSysPageSize`.
- Dependencies/integration: depends on `AHeapProfile_reportAllocation` / `AHeapProfile_reportFree`; used by both bionic-hook and glibc-preload interceptors.
- Risks/study notes: free is reported before deallocation to avoid address-reuse races; `reallocarray` explicitly skips reporting on multiplication overflow and just delegates; `calloc` reports `nmemb * size` without explicit overflow handling.
