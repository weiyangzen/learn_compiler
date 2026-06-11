# Research: sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_new_handler.cpp

Source group: `group-007422-53c47d236e5c`
Grouped report: `Docs/researches/groups/group-007422-53c47d236e5c_research.md`

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_new_handler.cpp`
- Purpose: verifies overloaded global `new` path still honors user-installed `std::new_handler` and throws `std::bad_alloc`.
- Important symbols/config: thread-local `new_handler_called`, `customNewHandler`, recursive `allocateWithException` that increases requested allocation size until failure, and `AllocLoopBody` run in parallel. Guarded by `HARNESS_SKIP_TEST`, `TBB_USE_EXCEPTIONS`, and ASAN exclusion.
- Dependencies: allocator overload harness, standard `new_handler` APIs, harness parallel helper.
- Integration role: checks interoperability between allocator replacement and C++ allocation-failure semantics rather than raw malloc APIs.
- Risks: depends on eventually hitting OOM, so it recursively grows allocations and assumes failure rather than kernel overcommit success; excluded under ASAN because forcing OOM breaks the sanitizer too.
- Study notes: the essential assertion is not just “exception thrown” but “user handler invoked before throw” on every thread.
