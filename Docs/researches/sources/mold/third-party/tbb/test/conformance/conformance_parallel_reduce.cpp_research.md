# Research: sources/mold/third-party/tbb/test/conformance/conformance_parallel_reduce.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_parallel_reduce.cpp`
Purpose: validates `parallel_reduce` and `parallel_deterministic_reduce` for determinism, partitioner interaction, `std::invoke` dispatch, and rvalue-friendly reduction paths. Key symbols are `RotOp`, `ReduceBody`, move-only wrappers `MoveOnlyWrapper`/`EmptyCopyList`, and the `ReduceRunner`/`DeterministicReduceRunner` adapters.
Dependencies/integration: depends on `parallel_reduce_common.h`, `concurrency_tracker`, `test_invoke`, and partitioner tests from `../tbb/test_partitioner.h`; it targets both classic body/join API and newer identity/body/reduction overloads. Risks/study notes: the rvalue optimization test is specifically guarding against accidental copying of non-identity containers, so it is useful for ABI/API evolution review; deterministic tests only cover allowed partitioners (`simple`, `static`, default-like), not `auto` or affinity for deterministic mode.
