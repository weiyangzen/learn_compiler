# Research: sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_regression.cpp

Source group: `group-007423-1e7f1ffed35a`
Grouped report: `Docs/researches/groups/group-007423-1e7f1ffed35a_research.md`

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_regression.cpp`
- Purpose: focused regression tests for historical allocator bugs: thread bootstrap memory leaks, `realloc`/`msize` consistency, and aligned allocation preservation.
- Important symbols/config: `TestBootstrapLeak`, `TestReallocMsize`, `TestAlignedMsize`; uses `utils::GetMemoryUsage()` as an external leak detector and `tbb::detail::is_aligned()` for alignment assertions.
- Dependencies/integration: mixes C++ allocator wrapper `tbb::scalable_allocator<char>` with C-style scalable API (`scalable_malloc`, `scalable_realloc`, `scalable_msize`). This makes it a bridge between the STL-facing layer and the raw malloc ABI.
- Risks: `TestBootstrapLeak` relies on OS/process memory accounting stabilizing and is skipped under ASAN. Leak detection is intentionally heuristic and can be flaky on systems where memory usage reporting is noisy.
- Study notes: this file is a compact map of allocator guarantees that survived regressions: no per-thread bootstrap leakage, preserved payload on grow-realloc, and correct alignment/data retention for aligned realloc.
