# Research: sources/mold/third-party/tbb/test/tbb/test_write_once_node.cpp

Source group: `group-007422-53c47d236e5c`
Grouped report: `Docs/researches/groups/group-007422-53c47d236e5c_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_write_once_node.cpp`
- Purpose: tests `tbb::flow::write_once_node` semantics for single-assignment, repeated reads, receiver propagation, copy construction, concurrent `try_put`, and optional preview APIs.
- Important symbols/config: `simple_read_write_tests`, `parallel_read_write_tests`, `native_body`; preview-gated `test_follows_and_precedes_api`, deduction-guide checks, and `test_try_put_and_wait`. Macros: `N`, `T`, `M`, `__TBB_PREVIEW_FLOW_GRAPH_NODE_SET`, `__TBB_CPP17_DEDUCTION_GUIDES_PRESENT`, `__TBB_PREVIEW_FLOW_GRAPH_TRY_PUT_AND_WAIT`.
- Dependencies: flow graph, harness counting receivers and graph utilities, reserving-node test helper, follows/precedes API test helper, task arenas for constrained execution.
- Integration role: validates flow-graph buffer-node behavior for a single-write cache-like node, including interaction with push, pull, and reserve paths under `try_put_and_wait`.
- Risks: concurrent tests assert specific winner behavior after priming with `-1`; semantics are stable, but preview sections depend on evolving APIs. Graph execution ordering in `try_put_and_wait` cases is carefully constrained with arena serialism and rejecting/limiter nodes.
- Study notes: `clear()` is central to many cases; the `try_put_and_wait` section is the best place to study the node’s interaction with downstream backpressure modes.
