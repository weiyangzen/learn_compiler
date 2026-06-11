# Research: sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_whitebox.cpp

Source group: `group-007423-1e7f1ffed35a`
Grouped report: `Docs/researches/groups/group-007423-1e7f1ffed35a_research.md`

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_whitebox.cpp`
- Purpose: deep white-box test suite for tbbmalloc internals, compiled by directly including allocator implementation `.cpp` files and exposing private/protected members.
- Important symbols/config: `__TBB_SOURCE_DIRECTLY_INCLUDED`, `__TBB_MALLOC_WHITEBOX_TEST`, `HARNESS_TBBMALLOC_THREAD_SHUTDOWN`, and macro redefinition of `protected`/`private`; exercises `Backend`, `LargeObjectCache`, `BackRefIdx`, `StartupBlock`, TLS bins, huge-page mode, huge-object thresholds, LOC cleanup/collapse, and Windows proxy replacement logging.
- Dependencies/integration: directly includes `frontend.cpp`, `backend.cpp`, `backref.cpp`, `large_objects.cpp`, and `tbbmalloc.cpp`, so it is tightly ABI/source-layout coupled to allocator internals. Harness utilities and environment helpers are used to manipulate cache state and env vars.
- Risks: extremely brittle by design. Refactors of internal names, layout, thresholds, or timing can break tests without changing public behavior. Some tests are architecture-, sanitizer-, OS-, or memory-model-sensitive.
- Study notes: best file for learning allocator internals. High-value anchors are `TestBackRef`, `TestPools`, `TestBackend`, `TestHeapLimit`, `TestLOC`, `TestHugeSizeThreshold`, and `TestReallocDecreasing`; together they expose the allocator’s internal object classification, cache policies, and backend accounting model.
