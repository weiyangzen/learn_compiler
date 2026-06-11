# Research: sources/mold/third-party/tbb/examples/graph/logic_sim/D_latch.hpp

Source group: `group-007395-e48c99c5ec81`
Grouped report: `Docs/researches/groups/group-007395-e48c99c5ec81_research.md`

## `sources/mold/third-party/tbb/examples/graph/logic_sim/D_latch.hpp`
- Purpose: define a composite TBB flow-graph node modeling a D latch from primitive logic-gate nodes.
- Important symbols: `D_latch` derives from `oneapi::tbb::flow::composite_node<std::tuple<signal_t, signal_t>, std::tuple<signal_t, signal_t>>`; internal nodes are two broadcast input ports (`D_port`, `E_port`), `not_gate`, two `and_gate<2>`, and two cross-coupled `nor_gate<2>`.
- Dependencies/integration: depends on `basics.hpp` for `signal_t` and gate node types; uses `make_edge`, `input_port`, and `output_port` to expose the latch as a reusable subgraph.
- Integration role: packages the latch wiring into a composable graph component with two inputs (`D`, enable) and two outputs (the complementary NOR outputs), suitable for larger logic simulations.
- Risks/study notes: correctness relies on the semantics of the gate nodes in `basics.hpp`, which are not shown here; `my_graph` is stored but unused beyond initialization; as a header-only composite definition, graph topology is encoded entirely in constructor wiring.
