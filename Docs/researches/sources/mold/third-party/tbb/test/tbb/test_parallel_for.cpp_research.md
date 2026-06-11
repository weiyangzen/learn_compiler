# Research: sources/mold/third-party/tbb/test/tbb/test_parallel_for.cpp

Source group: `group-007420-3c4cd612cfbb`
Grouped report: `Docs/researches/groups/group-007420-3c4cd612cfbb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_parallel_for.cpp`
- Purpose/coverage: broad `tbb::parallel_for` test suite covering vector/SIMD-friendly value types, `simple_partitioner` reproducibility, unusual range implementations, cancellation across overloads/partitioners, worker sleep behavior, and C++20 concept constraints for ranges, bodies, functions, and indices.
- Key symbols/integration/risk notes: `TestVectorTypes`, `TestSimplePartitionerStability`, `various_range_implementations::test`, and `test_cancellation::ParallelForRunner`; depends on `test_partitioner.h`, exception/cancellation harnesses, `SpinBarrier`, and `global_control`. Risks targeted are unstable splitting, hangs with misbehaving custom ranges, overload-specific cancellation bugs, and signature/constraint regressions in newer APIs.
