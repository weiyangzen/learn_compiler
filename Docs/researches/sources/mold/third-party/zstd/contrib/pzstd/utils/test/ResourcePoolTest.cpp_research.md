# Research: sources/mold/third-party/zstd/contrib/pzstd/utils/test/ResourcePoolTest.cpp

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/utils/test/ResourcePoolTest.cpp`
- Purpose: tests resource reuse and thread safety of `ResourcePool`.
- Important symbols/deps: `FullTest` checks resource recycling and mutation persistence; `ThreadSafe` uses two threads to contend on the pool.
- Risks/study notes: expectations allow pool creation count to vary under concurrency, reflecting nondeterministic resource reuse timing.
