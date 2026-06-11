# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_indexer_impl.h

Source group: `group-007401-a8505ebcf2e6`
Grouped report: `Docs/researches/groups/group-007401-a8505ebcf2e6_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_indexer_impl.h`
- Purpose: implements `indexer_node` internals. The node accepts multiple typed inputs and emits a `tagged_msg` carrying both source index and payload.
- Important symbols: `do_try_put` wraps incoming values into `IndexerNodeBaseType::output_type`; `indexer_helper` recursively wires input ports to the parent node; `indexer_input_port<T>` is a tiny forwarding receiver storing `void*`, a function pointer, and `graph*`; `indexer_node_base` owns a `broadcast_cache` of successors and serializes operations with a TBB aggregator.
- Configuration/type generation: `input_types<N, InputTuple>` expands `tagged_msg<size_t,...>` specializations for arities 1 through 10. `indexer_types` derives the output message type, tuple of input port types, and concrete base type.
- Dependencies: `_flow_graph_types_impl.h` for `tagged_msg` and tuple helpers; `_flow_graph_cache_impl.h`/`_flow_graph_impl.h` types such as `graph_task`, `graph_node`, `sender`, `receiver`, `broadcast_cache`, and aggregator machinery.
- Integration role: this is an adapter node. Upstream ports are independent receivers; downstream sees a single tagged stream suitable for merges, switches, or inspection of origin.
- Risks: arity support is manually specialized only up to 10 visible here. The `indexer_input_port` relies on `void*` plus function-pointer setup, so lifetime/setup order must be exact. Successor operations are serialized, but input forwarding itself assumes setup happens before concurrent traffic starts.
