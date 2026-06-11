# Research: sources/mold/third-party/tbb/test/conformance/conformance_input_node.cpp

Source group: `group-007415-132c0bac2a82`
Grouped report: `Docs/researches/groups/group-007415-132c0bac2a82_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_input_node.cpp`
- Purpose: conformance tests for `input_node`, validating inheritance, body copying, copy construction, forwarding/buffering, repeated body execution until `flow_control::stop`, CTAD, serial concurrency, output copyability, and internal buffering discipline.
- Important symbols/config: `CONFORMANCE_INPUT_NODE` changes shared helper behavior; `output_msg` uses fully copyable `conformance::message`; `input_node_counter` and `function_node_counter` encode the “call body only when internal buffer is empty” requirement.
- Dependencies/integration: built on `conformance_flowgraph.h`; integrates `function_node` and `global_control` in the final buffering-discipline test to force serial scheduling and make body-call counts observable.
- Risks/study notes: forwarding test expects exactly `5` outputs because `counting_functor` with `flow_control` stops after `N` successful emissions but runs `N+1` times; the last test is a subtle producer/consumer protocol check rather than simple throughput validation.
