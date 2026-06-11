# Research: sources/mold/third-party/tbb/test/conformance/conformance_broadcast_node.cpp

Source group: `group-007414-72e1ba9548ad`
Grouped report: `Docs/researches/groups/group-007414-72e1ba9548ad_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_broadcast_node.cpp`
- Purpose: validates `flow::broadcast_node` forwarding, buffering, inheritance, and copy-constructor semantics.
- Important symbols/config: `input_msg` is a constrained message type from `conformance::message`; tests call reusable helpers `test_forwarding`, `test_buffering`, and `test_inheritance`.
- Dependencies: entirely driven by `conformance_flowgraph.h` plus TBB flow graph classes such as `graph`, `broadcast_node`, and custom `test_push_receiver`.
- Integration role: checks that copied nodes stay attached to the same `graph` but do not clone predecessor/successor edges, which matters for graph composition and node duplication semantics.
- Risks/study notes: copy-constructor test is the most behaviorally important part; it distinguishes copied node state from copied graph topology, a common source of subtle flow-graph misunderstandings.
