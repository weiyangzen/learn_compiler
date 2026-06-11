# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_node_impl.h

Source group: `group-007401-a8505ebcf2e6`
Grouped report: `Docs/researches/groups/group-007401-a8505ebcf2e6_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_node_impl.h`
- Purpose: shared machinery for executable/function-like nodes: input queuing, concurrency control, body invocation, multifunction output fan-out, continue-node execution, and composite-node aliasing helpers.
- Important symbols: `function_input_queue` wraps `item_buffer`; `function_input_base` is the main receiver-side scheduler with predecessor cache, optional queue, concurrency accounting, forwarder task creation, and aggregator-serialized state changes; `function_input` adds a single-output body; `multifunction_input` adds tupled output ports; `continue_input` adapts `continue_receiver`; `function_output`/`multifunction_output` wrap `broadcast_cache`.
- Configuration/hooks: policy traits drive behavior. `queueing` vs `rejecting` determines whether `my_queue` exists; `lightweight` and `my_is_no_throw` choose inline body execution vs task allocation; `my_max_concurrency == 0` means serial/immediate handling path. Preview metainfo support is threaded through queues and tasks.
- Dependencies: `_flow_graph_item_buffer_impl.h`, caches, `continue_receiver`, task helpers like `apply_body_task_bypass` and `forward_task_bypass`, body type erasure wrappers (`function_body_leaf`, `multifunction_body_leaf`), and profiling hooks such as `fgt_begin_body`.
- Integration role: concrete nodes like `function_node`, `multifunction_node`, `split_node`, and `continue_node` are built on these templates. This is the bridge between incoming messages, body execution, and successor delivery.
- Risks: concurrency/path selection is subtle. The inline `lightweight` fast path bypasses task allocation and depends on noexcept gating. `my_queue` is a raw pointer with manual lifetime. `forwarder_busy` and `my_concurrency` must stay consistent under aggregator control or postponed work can stall or oversubscribe.
