# Research: sources/mold/third-party/tbb/test/conformance/conformance_buffer_node.cpp

Source group: `group-007414-72e1ba9548ad`
Grouped report: `Docs/researches/groups/group-007414-72e1ba9548ad_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_buffer_node.cpp`
- Purpose: conformance tests for `flow::buffer_node`, especially single-push forwarding, buffering, copy construction, inheritance, and observable `try_put`/`try_get` behavior.
- Important symbols/config: `#define CONFORMANCE_BUFFERING_NODES` likely enables buffering-node-specific helpers in `conformance_flowgraph.h`; `"buffer_node methods"` explicitly checks empty `try_get` and arbitrary retrieval order.
- Dependencies: TBB flow graph `buffer_node`, `graph`; shared helper suite in `conformance_flowgraph.h`.
- Integration role: exercises the node as a buffering primitive in flow graphs, including copy-ctor semantics for “same graph, empty state, no copied links”.
- Risks/study notes: ordering is intentionally unspecified and tested as arbitrary; this file is a good reference for what the conformance suite considers stable API versus implementation freedom.
