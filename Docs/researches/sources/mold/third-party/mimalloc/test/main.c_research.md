# Research: sources/mold/third-party/mimalloc/test/main.c

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/mimalloc/test/main.c`
Purpose: simple end-to-end C sample that allocates small, large, aligned, and heap-owned objects, then forces collection and stats output.

Important symbols/configuration: `test_heap` demonstrates `mi_heap_new` + `mi_heap_destroy`; `test_large` repeatedly touches large allocations but is disabled by default.

Dependencies/integration: uses only public API functions, making it a basic embedding/sample-style test.

Risks/study notes: light coverage only; useful as a sanity check for build/link/runtime wiring rather than deep allocator validation.
