# Research: sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_atexit.cpp

Source group: `group-007422-53c47d236e5c`
Grouped report: `Docs/researches/groups/group-007422-53c47d236e5c_research.md`

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_atexit.cpp`
- Purpose: regression test for allocator deadlock/hang when a shared library registers many `atexit` handlers or static destructors before allocator initialization is complete.
- Important symbols/config: exported `dll_isMallocOverloaded` / `exe_isMallocOverloaded` check allocator ownership using `__TBB_malloc_safer_msize`; DLL side creates a static `Foo` whose constructor registers many `atexit` callbacks and optionally tests replaced allocator function safety via `dlsym(RTLD_NEXT, "malloc")`.
- Dependencies: allocator overload harness, platform export macros, optional proxy header on Windows, POSIX `dlfcn`, `malloc_usable_size`, `sigaction` on Unix-like systems.
- Integration role: validates tbbmalloc/tbbmalloc_proxy initialization ordering and compatibility with loader/CRT exit-handler machinery in both executable and shared-library contexts.
- Risks: dual-mode source (`_USRDLL` vs executable) is build-system-sensitive; some paths are skipped for PGO/ASAN/Android; Unix override shims for `free`/`realloc` are invasive and intended only for this targeted regression.
- Study notes: the test is less about allocation correctness than about avoiding recursive-lock/deinit deadlocks during loader teardown.
