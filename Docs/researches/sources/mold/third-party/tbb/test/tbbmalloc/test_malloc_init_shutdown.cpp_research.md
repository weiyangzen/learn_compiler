# Research: sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_init_shutdown.cpp

Source group: `group-007422-53c47d236e5c`
Grouped report: `Docs/researches/groups/group-007422-53c47d236e5c_research.md`

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_init_shutdown.cpp`
- Purpose: regressions around allocator initialization/shutdown races, cross-thread deallocation at thread exit, and pthread-key destructor reinitialization behavior.
- Important symbols/config: `Test1` races first-time `scalable_malloc` against synchronized thread completion; `Test2` checks cross-thread free plus thread shutdown ordering using `gPtr`; non-Windows `TestKeyDtor` uses `pthread_key_create` destructor `threadDtor` to free and then reallocate thread-local allocator state.
- Dependencies: scalable allocator API, harness barriers and `NativeParallelFor`, `pthread` on non-Windows.
- Integration role: validates low-level allocator lifecycle safety under thread teardown, which matters for real applications embedding allocator use inside worker threads and TLS destructors.
- Risks: race-oriented by design, with spin waiting and thread orchestration; non-Windows destructor test uses global pointers and assumes allocator reuse patterns for leak detection, so it is implementation-aware.
- Study notes: `threadDtor` is the critical path for understanding allocator reinitialization after TLS teardown.
