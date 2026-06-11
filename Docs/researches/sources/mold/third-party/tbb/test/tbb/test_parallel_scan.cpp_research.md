# Research: sources/mold/third-party/tbb/test/tbb/test_parallel_scan.cpp

Source group: `group-007420-3c4cd612cfbb`
Grouped report: `Docs/researches/groups/group-007420-3c4cd612cfbb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_parallel_scan.cpp`
- Purpose/coverage: comprehensive `parallel_scan` validation for imperative and functional APIs, simple/auto partitioners, final vs prescan sequencing, storage lifetime, correctness of prefix sums, and C++20 constraints for range/body/function/combine concepts.
- Key symbols/integration/risk notes: `Storage`, `JoinStorages`, `Accumulator`, `ScanBody`, `ParallelScanFunctionalInvoker`, and multiple wrapper functors/lambdas; depends on `blocked_range`, `global_control`, CPU-idle checks, and a detailed `AddendHistory` oracle. Risks include incorrect final-scan ordering, premature destruction/bitwise copying of body state (`self` sentinel), leaked temporary storage, and partitioner-specific behavioral drift.
