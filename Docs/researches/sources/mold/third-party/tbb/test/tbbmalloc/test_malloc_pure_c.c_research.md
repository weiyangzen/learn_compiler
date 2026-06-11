# Research: sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_pure_c.c

Source group: `group-007423-1e7f1ffed35a`
Grouped report: `Docs/researches/groups/group-007423-1e7f1ffed35a_research.md`

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_pure_c.c`
- Purpose: verifies that `tbb/scalable_allocator.h` is consumable from strict C, not C++, while also covering a few allocator API regressions.
- Important symbols/config: compile-time guard `#ifdef __cplusplus`; platform-dependent `ExpectedResultHugePages`; runtime use of `scalable_malloc`, `scalable_free`, `scalable_realloc`, `scalable_calloc`, `scalable_allocation_mode`, and `scalable_allocation_command`.
- Dependencies/integration: depends only on the C-facing scalable allocator API and standard C library. `atexit(MyExit)` specifically checks allocator usability during late process shutdown.
- Risks: the calloc zero-check loop appears suspicious for the `size_t*` case (`*((size_t*)p2+j)` indexes in units of `size_t` while `j` also increments by `sizeof(size_t)`), so the test is conceptually correct but easy to misread and potentially over-steps if maintained carelessly.
- Study notes: useful as the minimum public C ABI contract for the allocator, including command return codes like `TBBMALLOC_OK`, `TBBMALLOC_NO_EFFECT`, and `TBBMALLOC_INVALID_PARAM`.
