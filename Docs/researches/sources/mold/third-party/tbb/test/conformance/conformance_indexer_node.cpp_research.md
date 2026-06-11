# Research: sources/mold/third-party/tbb/test/conformance/conformance_indexer_node.cpp

Source group: `group-007415-132c0bac2a82`
Grouped report: `Docs/researches/groups/group-007415-132c0bac2a82_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_indexer_node.cpp`
- Purpose: conformance tests for `indexer_node`, covering broadcast, buffering under rejection, runtime tagging behavior, copy construction, inheritance, and output type shape.
- Important symbols/config: `my_indexer_type = indexer_node<int, float, input_msg>` and `my_output_type`; tests use `tagged_msg` APIs like `tag()`, `is_a<T>()`, and `cast_to<T>()`/`oneapi::tbb::flow::cast_to<T>()`.
- Dependencies/integration: depends on `conformance_flowgraph.h` for message helpers and receiver extraction; it exercises multi-input flow-graph dispatch semantics and variant-like output typing.
- Risks/study notes: copy-constructor checks explicitly assert that queued messages in input ports are not cloned; buffering test uses a downstream `limiter_node` with zero capacity, so dropped-message behavior is intentional and observable only through `try_get`.
