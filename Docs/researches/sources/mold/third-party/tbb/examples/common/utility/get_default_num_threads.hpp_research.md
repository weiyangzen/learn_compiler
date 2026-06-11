# Research: sources/mold/third-party/tbb/examples/common/utility/get_default_num_threads.hpp

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/common/utility/get_default_num_threads.hpp`
Single-function helper returning `oneapi::tbb::this_task_arena::max_concurrency()`. Examples use it as the source of the `"auto"` thread count. Its behavior therefore reflects TBB runtime policy, not a raw hardware query.
