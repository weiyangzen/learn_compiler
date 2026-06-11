# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.tbb1d.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.tbb1d.cpp`
- Purpose: oneTBB backend using 1D row partitioning rather than 2D tiles.
- Key symbols: `parallel_task` over `blocked_range<int>`, env-configured `TBB_NUM_THREADS`, `TBB_GRAINSIZE`, `TBB_PARTITIONER`.
- Dependencies/integration: Same trace kernel as the 2D TBB backend, but work decomposition is row-based and each task draws full scanlines.
- Risks/study notes: Easier to reason about than the 2D variant, but likely less cache/load-balance flexible on irregular scenes; same serialized RNG hotspot and unused `MyMutex2`.
