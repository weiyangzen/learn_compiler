# Research: sources/mold/third-party/tbb/test/conformance/conformance_sequencer_node.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_sequencer_node.cpp`
Purpose: checks `sequencer_node` deduction guides, forwarding/buffering/copy semantics, duplicate-key rejection, ordered output, and `std::invoke` support for member function/member object bodies. Important symbols are `conformance::sequencer_functor<int>`, ordering tests with `message{id,data}`, and graph rebuild via `g.reset(rf_clear_edges)`.
Dependencies/integration: uses `conformance_flowgraph.h` plus `common/test_invoke.h`; it covers both spec-mandated sequencing and newer C++17 conveniences. Risks/study notes: one test is named `"queue_node methods"` even though it targets `sequencer_node`, which can confuse report output; duplicate rejection is tested only for identical sequencer numbers, not broader collision scenarios.
