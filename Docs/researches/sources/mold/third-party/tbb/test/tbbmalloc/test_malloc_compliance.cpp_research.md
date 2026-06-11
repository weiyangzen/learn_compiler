# Research: sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_compliance.cpp

Source group: `group-007422-53c47d236e5c`
Grouped report: `Docs/researches/groups/group-007422-53c47d236e5c_research.md`

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_compliance.cpp`
- Purpose: broad compliance/stress suite for the scalable allocator C interface, including alignment, zeroing, uniqueness, overflow handling, OOM/`errno`, realloc data preservation, leak stabilization, and multi-threaded behavior under memory limits.
- Important symbols/config: function-pointer indirection (`Rmalloc`, `Rcalloc`, `Rrealloc`, etc.) lets the suite target scalable allocator entry points; `CMemTest` groups scenario tests (`NULLReturn`, `UniquePointer`, `AddrArifm`, `Zerofilling`, `TestAlignedParameters`); `limitMem()` abstracts RLIMIT/job-object memory caps. Numerous OS and sanitizer gates.
- Dependencies: `tbb/scalable_allocator.h`, memory-usage helper, barriers, environment/config helpers, platform APIs for process memory limiting, standard aligned-allocation APIs.
- Integration role: this is the core behavioral contract test for tbbmalloc’s C API, especially compatibility expectations around alignment, `errno`, `realloc(ptr,0)`, and allocation failure paths under pressure.
- Risks: extremely environment-sensitive; memory-limit tests can be flaky across kernels/libcs and are partly skipped on macOS/sanitizers/OpenBSD/UWP. Some checks accept known issues on certain libc implementations. Large allocations and stabilization loops make it heavy.
- Study notes: `CheckArgumentsOverflow`, `InvariantDataRealloc`, and `NULLReturn` are the highest-signal functions for allocator semantics; much of the file is about edge-condition correctness rather than raw performance.
