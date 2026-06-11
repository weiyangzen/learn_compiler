# Research: sources/mold/third-party/xxhash/tests/collisions/pool.c

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/collisions/pool.c`
Purpose: lightweight thread-pool implementation used by the collision tester, with pthread/Windows-wrapper backend and synchronous fallback when `POOL_MT=0`. Important symbols: `POOL_ctx`, worker loop `POOL_thread()`, lifecycle (`POOL_create`, `POOL_free`, `POOL_resize`), and queue operations (`POOL_add`, `POOL_tryAdd`). Dependencies: `pool.h` and `threading.h`. Integration role: parallelizes collision search by partitioning hashes across worker jobs. Risks/study notes: circular queue wastes one slot to distinguish full/empty; shutdown is coordinated with condition-variable broadcasts; no task cancellation or error propagation from jobs.
