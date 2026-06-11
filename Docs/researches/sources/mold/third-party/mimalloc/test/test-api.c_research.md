# Research: sources/mold/third-party/mimalloc/test/test-api.c

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/mimalloc/test/test-api.c`
Purpose: broad API surface test for allocation edge cases, alignment semantics, heap APIs, STL allocators, and selected regressions.

Important symbols/configuration: exercises zero-size allocation, overflow failures, `posix_memalign`, many aligned-allocation permutations including very large alignments, `realloc`/`reallocarray`, `mi_heap_destroy` vs `mi_heap_delete`, `mi_realpath`, and STL allocator wrappers.

Dependencies/integration: uses `testhelper.h`, public mimalloc headers, and C++ STL types when compiled as C++; several assertions tie directly to exposed constants like `MI_BLOCK_ALIGNMENT_MAX`.

Risks/study notes: some tests are intentionally brute-force and may be expensive; comments show past regressions (`#544`, `#574`, `#602`) and make this file a good map of API contracts users rely on.
