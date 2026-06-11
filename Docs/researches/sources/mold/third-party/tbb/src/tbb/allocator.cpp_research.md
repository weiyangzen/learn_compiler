# Research: sources/mold/third-party/tbb/src/tbb/allocator.cpp

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/src/tbb/allocator.cpp`
- Purpose: runtime allocator shim that prefers dynamically linked `tbbmalloc` but falls back to CRT/system allocation and also provides cache-line-aligned allocation.
- Important symbols/configuration: handler indirection via `allocate_handler`/`cache_aligned_allocate_handler`, `MallocLinkTable`, `MALLOCLIB_NAME`, `cache_line_size()`, `cache_aligned_allocate()`, `allocate_memory()`, `is_tbbmalloc_used()`.
- Dependencies/integration role: depends on `dynamic_link`, platform allocation APIs (`memalign`, `posix_memalign`, `_aligned_malloc`), and exported TBB exception/assert helpers; used by other internals for aligned storage.
- Risks/study notes: ABI depends on platform-specific `tbbmalloc` sonames; overflow and zero-size cases are handled explicitly; `is_tbbmalloc_used()` returns the result of comparing against `std::malloc`, which is surprising and worth verifying against callers.
