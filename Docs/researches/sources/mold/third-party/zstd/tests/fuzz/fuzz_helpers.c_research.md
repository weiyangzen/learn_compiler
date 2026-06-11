# Research: sources/mold/third-party/zstd/tests/fuzz/fuzz_helpers.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/fuzz_helpers.c`
- Purpose: small shared utilities for allocation and safe comparison in fuzz targets.
- Key symbols/config: `FUZZ_malloc()`, `FUZZ_malloc_rand()`, `FUZZ_memcmp()`.
- Dependencies/integration: depends on `fuzz_helpers.h` and therefore on the assert macros / data producer types used across the fuzz suite.
- Risks/study notes: `FUZZ_malloc_rand()` claims to return a random pointer for zero-sized allocations, but the random value is discarded and `ptr` remains `0`, so it effectively returns `NULL` on the zero-size path.
