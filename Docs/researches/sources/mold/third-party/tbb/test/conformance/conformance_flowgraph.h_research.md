# Research: sources/mold/third-party/tbb/test/conformance/conformance_flowgraph.h

Source group: `group-007415-132c0bac2a82`
Grouped report: `Docs/researches/groups/group-007415-132c0bac2a82_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_flowgraph.h`
- Purpose: shared test harness for multiple flow-graph node conformance files, providing reusable message types, body functors, output collectors, buffering/forwarding/copy/concurrency/prioritization checks, and macro-controlled behavioral adapters.
- Important symbols/config: `conformance::message`, `get_values`, `produce_messages`, `counting_functor`, `dummy_functor`, `wait_flag_body`, `copy_counting_object`, and generic validators like `test_body_exec`, `test_buffering`, `test_forwarding`, `test_priority`, `test_concurrency`, `test_output_input_class`; preprocessor flags like `CONFORMANCE_CONTINUE_NODE`, `CONFORMANCE_INPUT_NODE`, and `CONFORMANCE_MULTIFUNCTION_NODE` alter helper behavior.
- Dependencies/integration: includes `oneapi/tbb/flow_graph.h`, `task_arena`, `global_control`, plus graph/common utility headers; every flow-graph conformance source in this subset depends on it as the central abstraction layer.
- Risks/study notes: static state in helpers (`execute_count`, `wait_flag_body::flag`, `track_first_id_functor::first_id`) means tests assume per-case isolation; macro-conditioned branches make behavior easy to misread unless you track which node file defined which symbol before inclusion.
