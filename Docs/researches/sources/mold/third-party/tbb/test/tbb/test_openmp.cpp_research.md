# Research: sources/mold/third-party/tbb/test/tbb/test_openmp.cpp

Source group: `group-007420-3c4cd612cfbb`
Grouped report: `Docs/researches/groups/group-007420-3c4cd612cfbb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_openmp.cpp`
- Purpose/coverage: interoperability test for nesting OpenMP around TBB and TBB around OpenMP using convolution workloads, plus Intel-compiler-only initialization/thread-count sanity checking.
- Key symbols/integration/risk notes: `SerialConvolve` is the oracle; `OpenMP_TBB_Convolve` uses OpenMP outer loops with TBB `parallel_reduce`, while `TBB_OpenMP_Convolve` flips the nesting with `parallel_for` and OpenMP reduction. Dependencies are OpenMP runtime, `tbb/global_control`, `blocked_range`, and concurrency helpers. Risks are runtime oversubscription, OpenMP/TBB initialization interference, and sanitizer false positives noted by the TSAN guard.
