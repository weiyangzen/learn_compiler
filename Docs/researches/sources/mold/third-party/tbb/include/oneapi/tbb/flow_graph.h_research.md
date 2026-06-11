# Research: sources/mold/third-party/tbb/include/oneapi/tbb/flow_graph.h

Source group: `group-007403-78fc811e4af0`
Grouped report: `Docs/researches/groups/group-007403-78fc811e4af0_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/flow_graph.h`

Purpose: primary public header for oneTBB flow-graph programming. It exposes the graph object model, node APIs, edge helpers, naming/profiling hooks, and most inline behavior for message-passing task graphs.

Important symbols/configuration:
- Core types: `graph`, `graph_node`, `sender<T>`, `receiver<T>`, `continue_msg`, `null_type`, `concurrency { unlimited, serial }`.
- C++20 concepts gate body signatures when `__TBB_CPP20_CONCEPTS_PRESENT` is enabled: `function_node_body`, `continue_node_body`, `input_node_body`, `multifunction_node_body`, `async_node_body`, `sequencer`, `join_node_functions`.
- Feature/test macros materially alter ABI/behavior surfaces: `__TBB_PREVIEW_FLOW_GRAPH_TRY_PUT_AND_WAIT`, `__TBB_PREVIEW_FLOW_GRAPH_NODE_SET`, `__TBB_PREVIEW_MESSAGE_BASED_KEY_MATCHING`, `TBB_USE_PROFILING_TOOLS`.
- `message_metainfo` exists only under `TRY_PUT_AND_WAIT`; it carries waiter references through graph edges so blocking `try_put_and_wait` can reserve/release completion state.
- `combine_tasks`/`order_tasks` merge spawned `graph_task*` results while respecting priority ordering.

Key node implementations visible here:
- Source/executable: `input_node`, `function_node`, `multifunction_node`, `continue_node`, `async_node`.
- Routing/buffering: `broadcast_node`, `buffer_node`, `queue_node`, `sequencer_node`, `priority_queue_node`, `overwrite_node`, `write_once_node`, `limiter_node`, `split_node`.
- Join/index/composition: `join_node` specializations (`reserving`, `queueing`, `key_matching`), `indexer_node` arity specializations, `composite_node`.
- Edge utilities: overloaded `make_edge`/`remove_edge`, `copy_body`, `set_name`.

Dependencies/integration:
- Pulls in many internal detail headers: `_flow_graph_impl.h`, `_flow_graph_*_impl.h`, `_task.h`, `_aggregator.h`, `_small_object_pool.h`, `_pipeline_filters.h`, profiling, arena/task context support.
- Depends heavily on internal caches (`broadcast_cache`, `round_robin_cache`, predecessor caches) and `graph_task` task scheduling via `spawn_in_graph_arena` / `enqueue_in_graph_arena`.
- `async_node` bridges to `receiver_gateway` from `flow_graph_abstractions.h`.
- Public API is re-exported into `tbb::flow::v1`.

Concurrency/state risks visible in code:
- Several nodes use internal reservation protocols (`try_reserve` / `try_consume` / `try_release`); misuse or edge mutation while active can produce unexpected behavior. `continue_receiver::remove_predecessor` explicitly warns active-graph removal can break trigger counts.
- `buffer_node` family serializes state through an aggregator and a `forwarder_busy` flag; correctness depends on the op queue and deferred forwarding task.
- `overwrite_node::register_successor` contains a special task to break a push/pull registration loop, indicating a subtle race around successor registration and reservation.
- `limiter_node` tracks `my_count`, `my_tries`, `my_future_decrement`; correctness is sensitive to interleaving of decrements and failed forwards.
- `try_put_and_wait` mode adds waiter lifetime bookkeeping; leaks/releases would be correctness-critical.
- Many nodes reset edges only under `rf_clear_edges`; bodies only reset under `rf_reset_bodies`.

Study notes:
- The file is a thin public layer around substantial hidden machinery in included `detail/_flow_graph_*` headers; this header is still important because many semantics are inline here.
- Node API pattern is consistent: `try_put_task` returns `nullptr` for reject, `SUCCESSFULLY_ENQUEUED` for accepted/no new task, or a concrete `graph_task*` to schedule.
- The public namespace is almost entirely aliases from `detail::d2`; source readers should track `d1` vs `d2` carefully because both appear in this file.
