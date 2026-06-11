# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_join_impl.h

Source group: `group-007401-a8505ebcf2e6`
Grouped report: `Docs/researches/groups/group-007401-a8505ebcf2e6_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_join_impl.h`
- Purpose: implementation of `join_node` for three policies: `reserving`, `queueing`, and `key_matching`. It defines per-port behavior, tuple assembly helpers, and the forwarding backend.
- Important symbols: `join_helper<N>` recursively operates on tuples of ports; `reserving_port` pulls via `reservable_predecessor_cache`; `queueing_port` buffers via `item_buffer`; `key_matching_port` stores keyed items in `hash_buffer`/`metainfo_hash_buffer`; `join_node_FE` policy specializations manage front-end state; `join_node_base` owns successors and the forwarding aggregator.
- Configuration/hooks: heavy use of `__TBB_PREVIEW_FLOW_GRAPH_TRY_PUT_AND_WAIT` for metainfo merge/reserve/release. `__TBB_PREVIEW_MESSAGE_BASED_KEY_MATCHING` enables default key extractors from message types. Variadic support is bounded by `__TBB_VARIADIC_MAX`, with explicit constructor specializations up to 10 visible here.
- Dependencies: `_flow_graph_tagged_buffer_impl.h`, item buffers, caches, policy types from `graph_policy_namespace`, tuple metaprogramming helpers, and runtime task helpers like `forward_task_bypass`, `spawn_in_graph_arena`, `combine_tasks`.
- Integration role: `join_node_base` is the composite synchronizer for multi-input flow-graph patterns. Front-ends decide when a tuple is buildable; the backend exposes sender semantics and forwards completed tuples to successors.
- Risks: this file is state-machine-heavy. Correctness depends on aggregator serialization, port counters (`ports_with_no_inputs/items`), and paired `tuple_accepted/tuple_rejected` transitions. Key-matching uses heap-allocated key functors and a `dynamic_cast`ed join pointer. Manual specialization count makes ABI/behavior changes easy to miss across arities.
