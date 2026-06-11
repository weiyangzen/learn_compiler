# Research: sources/mold/third-party/tbb/test/conformance/conformance_parallel_for_each.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_parallel_for_each.cpp`
Purpose: validates `parallel_for_each` over input iterators, containers, blocked ranges, move-only items, work-producing feeder bodies, and `std::invoke` member dispatch. Key pieces are `WorkProducingTest`, `set_to<K>`, `ForEachInvokeItem`, and tests driven by iterator wrappers from `parallel_for_each_common.h`.
Dependencies/integration: mostly delegates correctness scaffolding to `common/parallel_for_each_common.h`, `range_based_for_support.h`, and utility iterator types; it also uses `global_control` to sweep concurrency levels. Risks/study notes: global counters like `g_tasks_expected` and `element_counter` make the file sensitive to helper behavior; the feeder-based invoke test is especially useful for understanding how `parallel_for_each` supports dynamically generated work.
