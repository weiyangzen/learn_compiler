# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_node_set_impl.h

Source group: `group-007401-a8505ebcf2e6`
Grouped report: `Docs/researches/groups/group-007401-a8505ebcf2e6_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_node_set_impl.h`
- Purpose: preview API for grouping nodes and building edges in bulk, with some compile-time validation and port selection logic.
- Important symbols: `node_set<Order, Nodes...>` stores a tuple of node references; order tags are `undefined`, `following`, `preceding`; helpers `follows`, `precedes`, and `make_node_set` construct typed sets; `successor_selector` and `predecessor_selector` choose either the node itself or a tuple port via `input_port<I>` / `output_port<I>`; `make_edges_helper` connects sets to nodes.
- Configuration/hooks: compiled only under `__TBB_PREVIEW_FLOW_GRAPH_NODE_SET`. There is an MSVC-specific workaround macro `__TBB_MSVC_DISABLE_TRAILING_DECLTYPE`.
- Dependencies: relies on traits like `supports`, `conjunction`, `is_base_of`, node type aliases (`input_type`, `output_type`, `input_ports_type`, `output_ports_type`), and flow-graph APIs `make_edge`, `graph_reference`, `async_node`.
- Integration role: syntactic sugar for graph construction. It lets user-facing node constructors and deduction guides accept node sets instead of only raw graph objects or individual ports.
- Risks: preview-only surface means API churn is likely. Many checks are structural rather than semantic; matching port counts/order is encoded by template indexing, so mismatches fail at compile time but diagnostics may be rough. `get_graph_helper` reaches into protected/private graph ownership internals.
