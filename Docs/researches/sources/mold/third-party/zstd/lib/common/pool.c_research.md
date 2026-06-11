# Research: sources/mold/third-party/zstd/lib/common/pool.c

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/pool.c`
- Purpose/role: internal job thread pool used when `ZSTD_MULTITHREAD` is enabled, with fallback synchronous stubs otherwise. In MT builds, `POOL_ctx` tracks worker threads, a circular job queue, busy counts, mutex/condvars, and shutdown state; public entry points include `POOL_create[_advanced]()`, `POOL_add()`, `POOL_tryAdd()`, `POOL_resize()`, `POOL_joinJobs()`, and `POOL_free()`.
- Risks/study notes: concurrency semantics are subtle, especially `threadLimit` versus `threadCapacity`, queue-full behavior when `queueSize == 0`, and shutdown while jobs remain. In non-MT builds the API becomes synchronous no-op scaffolding, so callers must not assume background execution.
