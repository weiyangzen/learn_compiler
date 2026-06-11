# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_intrusive_list_node.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_intrusive_list_node.h`
- Purpose: minimal node base for intrusive linked lists used elsewhere in TBB internals.
- Important symbols: `d1::intrusive_list_node` with `my_prev_node` and `my_next_node`.
- Dependencies/integration: intended to be inherited by types consumed by `member_intrusive_list<T>`; this header only provides the node hooks.
- Configuration: under `TBB_USE_ASSERT`, default construction self-links the node, helping detect misuse in debug builds.
- Risks/study notes: intrusive structures push ownership/lifetime correctness to the embedding type. Release builds lose the self-linking guard behavior.
