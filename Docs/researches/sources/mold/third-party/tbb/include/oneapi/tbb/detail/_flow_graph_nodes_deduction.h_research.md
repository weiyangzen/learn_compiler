# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_nodes_deduction.h

Source group: `group-007401-a8505ebcf2e6`
Grouped report: `Docs/researches/groups/group-007401-a8505ebcf2e6_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_nodes_deduction.h`
- Purpose: C++17 class template argument deduction guides for flow-graph nodes, plus callable-signature introspection helpers.
- Important symbols: `body_types` extracts `input_type`/`output_type` from member-function pointers, function pointers, and `flow_control`-based input-node callables; `decide_on_callable_type` resolves `operator()` or raw function pointer forms; guides are provided for `input_node`, `sequencer_node`, `join_node`, `indexer_node`, `function_node`, `continue_node`, and several node-set-aware containers.
- Configuration/hooks: active only when `__TBB_CPP17_DEDUCTION_GUIDES_PRESENT` is set. Several guides are additionally gated by `__TBB_PREVIEW_FLOW_GRAPH_NODE_SET`.
- Dependencies: depends on node class templates declared elsewhere, `node_set` order tags, `continue_msg`, `Policy<void>`, `key_matching`, `node_priority_t`, and type traits like `std::invoke_result_t` and `std::decay_t`.
- Integration role: purely compile-time ergonomics. It makes public flow-graph node construction less verbose by inferring input/output types and, for node sets, the type flowing between grouped nodes.
- Risks: overload resolution here is signature-based and fairly brittle around overloaded or generic callables. `join_node` key-matching deduction assumes key type derived from the first body’s output. The file contributes no runtime behavior, but template diagnostics from failures will point here.
