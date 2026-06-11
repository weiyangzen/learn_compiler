# Research: sources/mold/third-party/tbb/test/conformance/conformance_multifunction_node.cpp

Source group: `group-007415-132c0bac2a82`
Grouped report: `Docs/researches/groups/group-007415-132c0bac2a82_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_multifunction_node.cpp`
- Purpose: conformance tests for `multifunction_node`, covering rejecting policy, priorities, concurrency limits, constructors, copy construction/body copying, broadcast via output ports, inheritance, input/output type requirements, and `std::invoke` execution.
- Important symbols/config: `CONFORMANCE_MULTIFUNCTION_NODE` changes helper behavior; `output_msg` is deliberately non-copy-assignable to tighten API assumptions; `output_ports()` typing and member-function-body invoke semantics are explicitly tested.
- Dependencies/integration: built on `conformance_flowgraph.h` and `common/test_invoke.h`; integrates with `buffer_node` and output-port utilities to validate tuple-of-ports semantics specific to multifunction nodes.
- Risks/study notes: unlike `function_node`, sender inheritance is not asserted directly here because the sender surface is port-based; output-copyability checks are routed through tuple ports, so debugging usually requires reading both this file and the shared helper logic.
