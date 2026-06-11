# Research: sources/mold/third-party/tbb/test/conformance/conformance_async_node.cpp

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_async_node.cpp`
Comprehensive conformance tests for `flow::async_node`. It verifies constructors (including lightweight and priority forms), buffering, priority ordering, copy construction, body execution, inheritance, broadcast behavior, concurrency limits, body copying, rejecting policy, input/output type requirements, external-activity submission via gateway reserve/release, and C++17 `std::invoke` support using `test_invoke::SmartID`. Integration role is direct public-API validation; notable risk/study point is the explicit thread launched inside one test, which exercises external asynchronous completion rather than purely internal graph execution.
