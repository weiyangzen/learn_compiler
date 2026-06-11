# Research: sources/mold/third-party/xxhash/tests/collisions/pool.h

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/collisions/pool.h`
Purpose: public API for the collision tester’s thread pool. Important symbols: opaque `POOL_ctx`, `POOL_function`, create/free/resize/sizeof/add/tryAdd APIs. Integration role: abstraction boundary keeping collision logic independent of threading backend. Risks/study notes: `POOL_add()` requires `opaque` to remain live until job completion.
