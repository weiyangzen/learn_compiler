# Research: sources/mold/third-party/tbb/test/conformance/conformance_continue_node.cpp

Source group: `group-007415-132c0bac2a82`
Grouped report: `Docs/researches/groups/group-007415-132c0bac2a82_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_continue_node.cpp`
- Purpose: conformance tests for flow-graph `continue_node`, especially constructor overloads, body execution/copying, predecessor threshold semantics, broadcast behavior, buffering rules, priority support, and CTAD.
- Important symbols/config: `CONFORMANCE_CONTINUE_NODE` changes generic helper behavior in `conformance_flowgraph.h`; `output_msg` is a constrained `conformance::message` type; `test_deduction_guides_common` enumerates the constructor matrix including `lightweight` and optional node-set forms.
- Dependencies/integration: built entirely on `conformance_flowgraph.h` abstractions and `oneapi::tbb::flow` types; this file specializes the shared graph-node harness to the unique `continue_msg`-triggered execution model.
- Risks/study notes: copy-constructor tests carefully assert that predecessor counts copy but predecessor/successor edges do not; `number_of_predecessors` behavior is sensitive to duplicate `make_edge`/`remove_edge`; tests only exercise visible flow-graph semantics, not scheduler internals.
