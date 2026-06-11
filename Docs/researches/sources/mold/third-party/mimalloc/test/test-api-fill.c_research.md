# Research: sources/mold/third-party/mimalloc/test/test-api-fill.c

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/mimalloc/test/test-api-fill.c`
Purpose: API regression suite for zero-initialization guarantees and, in debug builds, allocator fill patterns for uninitialized/freed memory.

Important symbols/configuration: `CHECK_BODY` from `testhelper.h` structures each case; tests span `mi_zalloc*`, `mi_calloc*`, `mi_rezalloc*`, `mi_recalloc*`, aligned variants, and debug-fill checks behind `MI_DEBUG >= 2` and sanitizer guards.

Dependencies/integration: relies on public APIs plus compile-time constants like `MI_SMALL_SIZE_MAX`, `MI_MAX_ALIGN_SIZE`, `MI_DEBUG_UNINIT`, and `MI_DEBUG_FREED`.

Risks/study notes: debug-fill expectations are explicitly disabled under Valgrind/ASAN/guarded modes, so results are build-configuration-sensitive; helper loops are exhaustive byte checks and assume returned buffers are directly readable after free in relevant debug modes.
