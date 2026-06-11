# Research: sources/mold/third-party/mimalloc/test/test-wrong.c

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/mimalloc/test/test-wrong.c`
Purpose: intentionally-invalid program used to verify Valgrind/ASAN integration and error reporting.

Important symbols/configuration: optionally aliases mimalloc calls back to stdlib via `USE_STD_MALLOC`; performs invalid reads, uninitialized reads, overflow/underflow, double-free, use-after-free, and a leak.

Dependencies/integration: comments document how to build against mimalloc’s Valgrind/ASAN variants.

Risks/study notes: expected to trigger sanitizer findings; not a pass/fail functional test and should not be used in normal CI without harness expectations.
