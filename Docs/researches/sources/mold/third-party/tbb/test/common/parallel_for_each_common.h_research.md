# Research: sources/mold/third-party/tbb/test/common/parallel_for_each_common.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/parallel_for_each_common.h`
Shared stress/conformance logic for `tbb::parallel_for_each`. It defines tracked payload type `value_t`, recursive task-count model `FindNumOfTasks`, many body variants covering by-value/reference/volatile/rvalue and feeder/non-feeder signatures, iterator/container-based test helpers, and explicit move-semantics tests using `utils::Movable`. Dependencies include TBB `parallel_for_each`, global control, custom iterators, and several common utilities; risk areas are many globals (`g_tasks_expected`, `g_tasks_observed`, `g_values_counter`) and the fact that expected counts are derived recursively, so overflow or setup mistakes would silently invalidate many tests.
