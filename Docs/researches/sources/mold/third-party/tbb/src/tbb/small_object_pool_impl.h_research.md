# Research: sources/mold/third-party/tbb/src/tbb/small_object_pool_impl.h

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/small_object_pool_impl.h`
- Purpose: declaration/layout for the small-object pool implementation.
- Important symbols/config: fixed `small_object_size = 256`, internal singly linked `small_object`, per-thread `m_private_list`, shared atomic `m_public_list`, `m_private_counter`, `m_public_counter`, and private destructor.
- Dependencies/integration/risk: included by `thread_data.h` and implemented in `small_object_pool.cpp`. Layout uses `alignas(max_nfs_size)` to separate hot/shared lists. Risk/study note: the class is self-destroying via `destroy()`; callers must not stack-allocate or directly delete it.
