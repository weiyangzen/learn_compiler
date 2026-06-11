# Research: sources/mold/third-party/tbb/test/conformance/conformance_parallel_scan.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_parallel_scan.cpp`
Purpose: covers `parallel_scan` tag semantics, body-based and lambda-based prefix scans, partitioner overloads, and `std::invoke` support. Important symbols are the templated `Body<T,Op>`, `parallel_scan_wrapper`, and `test_pscan_invoke`.
Dependencies/integration: uses only `common/test.h`, `common/test_invoke.h`, and `oneapi/tbb/parallel_scan.h`, making it a focused spec test. Risks/study notes: both main test templates use the identical doctest name `"Test parallel scan with body"`, which can make failure reporting less specific; otherwise the file is straightforward and good for studying scan body protocol (`reverse_join`, `assign`, `Tag::is_final_scan`).
