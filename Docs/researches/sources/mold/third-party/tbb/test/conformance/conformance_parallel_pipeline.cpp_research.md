# Research: sources/mold/third-party/tbb/test/conformance/conformance_parallel_pipeline.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_parallel_pipeline.cpp`
Purpose: conformance suite for `parallel_pipeline`, filter creation APIs, concatenation, filter modes, token limits, deduction guides, and `std::invoke` filter bodies. Important symbols are `input_filter`, `middle_filter`, `output_filter`, `RunPipeline`, `RootSequence`, and `test_pipeline_invoke_basic`.
Dependencies/integration: built on `common/test.h`, `spin_barrier`, `test_invoke`, and TBB pipeline APIs; it exercises `make_filter`, copy/assignment of `filter<I,O>`, `task_group_context`, and `global_control`. Risks/study notes: global `input_counter` is reused/reset inside filter bodies, so the tests assume isolated execution order; token-limit checks only assert active work never exceeds `n_tokens`, not throughput fairness.
