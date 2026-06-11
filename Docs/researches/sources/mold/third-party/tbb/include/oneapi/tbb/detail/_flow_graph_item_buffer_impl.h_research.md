# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_item_buffer_impl.h

Source group: `group-007401-a8505ebcf2e6`
Grouped report: `Docs/researches/groups/group-007401-a8505ebcf2e6_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_item_buffer_impl.h`
- Purpose: unsynchronized expandable ring-buffer storage for node-local message queues, with optional reservation semantics and optional message metainfo tracking.
- Important symbols: `item_buffer<T,A>` stores `aligned_space_item { item, state, metainfo }`; states are `no_item`, `has_item`, `reserved_item`; head/tail indices use a power-of-two circular array; `reservable_item_buffer` adds `reserve_front`, `consume_front`, and `release_front`.
- Configuration/hooks: default allocator is `cache_aligned_allocator<T>`. `__TBB_PREVIEW_FLOW_GRAPH_TRY_PUT_AND_WAIT` adds per-item `message_metainfo` and reference-count transfers on insert/remove/move/destroy. `TBB_DEPRECATED_SEQUENCER_DUPLICATES` affects duplicate placement checks.
- Dependencies: `_aligned_space.h`, allocator traits, alignment helpers, and `message_metainfo` definitions from surrounding flow-graph code.
- Integration role: queueing nodes and join/key-matching internals reuse this as their storage substrate instead of standard containers, mainly to control manual object lifetime, alignment, reservation state, and message waiter ownership.
- Risks: no internal locking; callers must serialize access. Growth copies/moves elements manually, so exception behavior depends on `T` and metainfo operations. Reservation correctness is protocol-driven: calling `pop_front()` after `reserve_front()` is explicitly forbidden in favor of `consume_front()`.
