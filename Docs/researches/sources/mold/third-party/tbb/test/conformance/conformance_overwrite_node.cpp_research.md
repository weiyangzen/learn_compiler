# Research: sources/mold/third-party/tbb/test/conformance/conformance_overwrite_node.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_overwrite_node.cpp`
Purpose: conformance coverage for `oneapi::tbb::flow::overwrite_node`, verifying overwrite semantics, buffering, copy construction, inheritance, validity state, and compatibility with reserving successors. Key tests are message replacement via repeated `try_put`, `is_valid()`/`clear()`, and generic helpers from `conformance_flowgraph.h`.
Dependencies/integration: uses flow graph test infrastructure through `CONFORMANCE_BUFFERING_NODES`/`CONFORMANCE_OVERWRITE_NODE` and shared `conformance::test_*` helpers, so it is a thin spec-wrapper rather than bespoke logic. Risks/study notes: correctness depends heavily on external helper coverage; direct local assertions mostly validate buffer replacement and invalid-on-construction behavior, not complex graph races.
