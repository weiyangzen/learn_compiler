# Research: sources/mold/third-party/tbb/test/conformance/conformance_composite_node.cpp

Source group: `group-007414-72e1ba9548ad`
Grouped report: `Docs/researches/groups/group-007414-72e1ba9548ad_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_composite_node.cpp`
- Purpose: tests `flow::composite_node` inheritance, external port wiring, visible/internal node registration, and message propagation through a composed subgraph.
- Important symbols/config: `adder` is a concrete composite node wrapping `join_node`, `function_node`, and `queue_node`; `compare<N,...>` recursively checks that `input_ports()`/`output_ports()` return references to the originally bound ports.
- Dependencies: `conformance_flowgraph.h` and many TBB flow graph node types, including `split_node`, `input_node`, `multifunction_node`, `indexer_node`, `sequencer_node`, etc.
- Integration role: verifies composite-node plumbing for both trivial and high-arity tuples, and demonstrates how external ports expose an internal graph fragment as a reusable node.
- Risks/study notes: this is more about type/port wiring than scheduling; the large tuple tests are valuable for catching template-pack/port-index regressions and API breakage in graph composition support.
