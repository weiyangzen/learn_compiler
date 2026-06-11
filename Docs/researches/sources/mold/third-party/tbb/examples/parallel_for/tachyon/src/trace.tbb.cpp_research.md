# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.tbb.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.tbb.cpp`
- Purpose: oneTBB 2D blocked-range backend, with optional visualization of task/thread ownership.
- Key symbols: `parallel_task`, `oneapi::tbb::blocked_range2d`, env vars `TBB_NUM_THREADS`, `TBB_GRAINSIZE`, `TBB_PARTITIONER`, optional `MARK_RENDERING_AREA`.
- Dependencies/integration: Uses `global_control`, `parallel_for`, `spin_mutex`, `affinity_partitioner/simple_partitioner/auto_partitioner`, and `common/utility/get_default_num_threads.hpp`.
- Risks/study notes: Anti-alias jitter is protected by a `spin_mutex`, which can limit scaling; several file-static globals make the backend non-reentrant; `MyMutex2` is unused.
