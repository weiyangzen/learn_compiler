# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_concurrent_skip_list.h

Source group: `group-007400-501654c55fd9`
Grouped report: `Docs/researches/groups/group-007400-501654c55fd9_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_concurrent_skip_list.h`
- Purpose: internal concurrent ordered container core used by TBB concurrent map/set-style APIs.
- Important symbols: `skip_list_node<Value, Allocator>` stores an in-node value plus variable-height atomic forward-pointer tower. `skip_list_iterator` is forward-only over level 0. `concurrent_skip_list<Traits>` implements insert/emplace/find/bounds/equal_range/unsafe_erase/extract/merge/swap/range. `concurrent_geometric_level_generator<32>` produces random node heights using thread-local RNG.
- Data structure: head node has `max_level`; value nodes get random heights. `my_head_ptr`, `my_size`, and `my_max_height` are atomic. Insertion first links level 0 by CAS, then stitches upper levels, updating `my_max_height` as needed.
- Traits-driven behavior: `Traits` provides allocator, comparator, value/key extraction, `allow_multimapping`, and max level. Transparent lookup is enabled through `comp_is_transparent` machinery.
- Unsafe operations: `unsafe_erase` and `unsafe_extract` mutate by rewiring predecessor arrays without synchronization guarantees for concurrent erasure; the name is literal.
- Dependencies: `_range_common.h`, `_allocator_traits.h`, `_node_handle.h`, `_containers_helpers.h`, `_assert.h`, `_exception.h`, `enumerable_thread_specific.h`, standard atomics/algorithms/random.
- Integration role: shared ordered-concurrent base, analogous to `_concurrent_unordered_base.h` for hash containers.
- Risks: insert is carefully concurrent, but erase/clear are explicitly not thread-safe. Multi-key ordering uses `index_number` to stabilize equivalent keys; that logic is subtle. `concurrent_geometric_level_generator` hardcodes `max_level == 32`.
- Study notes: read `internal_insert_node`, `fill_prev_curr_arrays`, `internal_get_bound`, and `internal_extract` to understand correctness and concurrency limits.
