# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_cache_impl.h

Source group: `group-007401-a8505ebcf2e6`
Grouped report: `Docs/researches/groups/group-007401-a8505ebcf2e6_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_cache_impl.h`
- Purpose: internal cache primitives for flow-graph edges. It defines predecessor caches, successor caches, and concrete broadcast/round-robin delivery policies used by node implementations.
- Important symbols: `node_cache<T,M>` stores `T*` in `std::queue` under a lock; `predecessor_cache` repeatedly calls `sender<T>::try_get`; `reservable_predecessor_cache` adds `try_reserve/try_release/try_consume` with `reserved_src`; `successor_cache` stores `receiver<T>*` in `std::list`; `broadcast_cache` fan-outs to all successors; `round_robin_cache` tries successors sequentially until one accepts.
- Configuration hooks: mutex defaults matter. Predecessor caches use `spin_mutex`; successor caches use `spin_rw_mutex`; some callers override with `null_mutex`/`null_rw_mutex` to rely on higher-level serialization. Preview path `__TBB_PREVIEW_FLOW_GRAPH_TRY_PUT_AND_WAIT` threads `message_metainfo` through delivery calls.
- Dependencies: relies on flow-graph abstractions visible elsewhere such as `sender`, `receiver`, `graph_task`, `register_successor`, `combine_tasks`, `continue_msg`, and priority APIs like `receiver::priority()`.
- Integration role: this is the low-level edge ownership layer. Nodes use predecessor caches to pull from upstream senders and successor caches to retain/remove downstream receivers as backpressure or protocol changes occur.
- Risks: `node_cache::clear()` and `predecessor_cache::reset()` manipulate storage without taking the cache mutex, so callers must already guarantee exclusivity. `remove()` is linear and rotates the queue. `reservable_predecessor_cache::try_release/try_consume` dereference `reserved_src` without a null check, so correct protocol sequencing is required.
