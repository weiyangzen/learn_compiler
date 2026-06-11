# Research: sources/mold/third-party/tbb/test/tbb/test_composite_node.cpp

Source group: `group-007417-3e712e0dd5ae`
Grouped report: `Docs/researches/groups/group-007417-3e712e0dd5ae_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_composite_node.cpp`
Purpose: verifies `tbb::flow::composite_node` port binding, visibility registration, nesting, edge rewiring, and input-only/output-only forms. Important symbols: composite wrappers `tiny_node`, `adder_node`, `prefix_node<T>`, helpers `test_tiny`, `test_adder`, `test_nested_adder`, `test_prefix`, and `input_only_output_only_composite`; `set_external_ports`, `add_nodes`, and `add_visible_nodes` are the core APIs under test. Dependencies: `tbb/flow_graph.h` and graph test helpers from `common/graph_utils.h`; bodies like `passthru_body`, `square_body`, `cube_body`, `my_input_body` model simple dataflow. Integration role: confirms composite nodes expose inner ports correctly and remain usable in larger graphs after edge removal/replacement and nesting. Risks/study notes: this is largely API wiring coverage rather than heavy concurrency coverage; correctness depends on tuple port ordering and graph sequencing helpers such as `sequencer_node`.
