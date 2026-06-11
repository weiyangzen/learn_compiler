# Research: sources/mold/third-party/zstd/tests/poolTests.c

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/poolTests.c`
- Purpose: concurrency test suite for the internal thread-pool implementation.
- Important symbols/configuration: assertion macros, `testOrder()`, `testWait()`, `testThreadReduction()`, `testAbruptEnding()`; exercises `POOL_create`, `POOL_add`, `POOL_resize`, `POOL_free`; uses pthread mutex/cond wrappers from zstd threading abstractions.
- Dependencies/integration: depends on `pool.h`, `threading.h`, `util.h`, `timefn.h`; validates internal job scheduling semantics rather than compression behavior.
- Risks/study notes: `testOrder()` assumes jobs complete in index order because `fn()` increments shared state under a mutex, so it is checking eventual serial consistency more than arbitrary execution order. Resize/shutdown behavior is the interesting part.
