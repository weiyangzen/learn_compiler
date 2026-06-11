# Research: sources/mold/third-party/mimalloc/test/main-override.c

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/mimalloc/test/main-override.c`
Purpose: minimal C override test proving that including `mimalloc-override.h` redirects libc-style allocation APIs and interoperates with realloc-family variants.

Important symbols/configuration: `main` uses `malloc/free/realloc/reallocarray/reallocarr` and finally calls `mi_stats_print(NULL)`; `mi_version()` is used to force linkage.

Dependencies/integration: depends on platform support for `reallocarray`/`reallocarr` via the override header and underlying mimalloc exports.

Risks/study notes: this is a smoke test, not a correctness oracle; portability may vary because `reallocarr` is not universal outside BSD-like environments.
