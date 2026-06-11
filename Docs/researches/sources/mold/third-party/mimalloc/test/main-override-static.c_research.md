# Research: sources/mold/third-party/mimalloc/test/main-override-static.c

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/mimalloc/test/main-override-static.c`
Purpose: manual/static override exerciser that mixes standard allocation calls with direct mimalloc APIs and contains many opt-in diagnostic subtests.

Important symbols/configuration: includes both `<mimalloc.h>` and `<mimalloc-override.h>` so `malloc/free/...` are macro-redefined; `main` currently runs a small mixed-allocation sequence and switches the default heap via `mi_heap_set_default`; many helpers test invalid frees, canary leaks, huge allocs, arena APIs, and OS-memory management.

Dependencies/integration: exercises public APIs such as `mi_heap_new`, `mi_reserve_os_memory_ex`, `mi_manage_os_memory_ex`, `mi_heap_visit_blocks`, and Windows `VirtualAlloc` for managed-memory tests.

Risks/study notes: many helper paths intentionally trigger UB or allocator assertions and are commented out by default; this file is best read as a sandbox for reproducing issues, not as an always-pass regression suite.
