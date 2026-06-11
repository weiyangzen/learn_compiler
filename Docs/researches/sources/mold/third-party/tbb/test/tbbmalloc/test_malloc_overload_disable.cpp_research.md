# Research: sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_overload_disable.cpp

Source group: `group-007422-53c47d236e5c`
Grouped report: `Docs/researches/groups/group-007422-53c47d236e5c_research.md`

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_overload_disable.cpp`
- Purpose: Windows-only test that environment variable `TBB_MALLOC_DISABLE_REPLACEMENT` disables malloc proxy interception.
- Important symbols/config: uses `__TBB_malloc_safer_msize(ptr,nullptr)==0` as the ownership signal after plain `malloc`; relaunches `test_malloc_overload_disable.exe` with the env var set if not already running in disabled mode.
- Dependencies: allocator overload harness, `tbbmalloc_proxy`, environment helper, internal `src/tbb/environment.h` for boolean env parsing.
- Integration role: validates deployment control for opting out of malloc replacement without relinking.
- Risks: only meaningful on Windows proxy builds; it uses `system()` to relaunch itself, so path/working-directory assumptions matter. The check proves deactivation, not broader allocator correctness.
- Study notes: the three sizes (`16`, `16 KiB`, `2 MiB`) are chosen to sample small/large/huge allocation classes under the disable path.
