# Research: sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_vector.h

Source group: `group-007400-501654c55fd9`
Grouped report: `Docs/researches/groups/group-007400-501654c55fd9_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_vector.h`
- Purpose: segmented growable vector supporting concurrent append/grow patterns, parallel iteration ranges, and random-access iteration over non-contiguous storage.
- Important symbols: `vector_iterator` caches a segment-local pointer plus global index and invalidates cache at segment boundaries via `is_first_element_in_segment`. `concurrent_vector` privately inherits `segment_table<...>` and exposes `grow_by`, `grow_to_at_least`, `push_back`, `emplace_back`, `range`, `reserve`, `resize`, and `shrink_to_fit`.
- Storage model: data is split into exponentially sized segments; the first block can coalesce early segments. `my_size` is atomic and used heavily for optimistic growth. `embedded_table_num_segments = 3` keeps a small inline segment table before long-table expansion.
- Concurrency mechanics: `internal_grow_by_delta` uses `fetch_add`; `internal_grow_to_at_least` uses CAS and then waits for segment allocation completion. Segment creation and table extension use atomics plus spin waiting. Reads use `internal_subscript` / `internal_subscript_with_exceptions`.
- Exception handling: many constructors and copy/move helpers use `try_call(...).on_exception(...)`; partially constructed slots are zeroed with `memset`, which is a notable implementation choice.
- Dependencies: `_segment_table.h`, `_allocator_traits.h`, `_containers_helpers.h`, `_utils.h`, `_assert.h`, `blocked_range.h`, and `cache_aligned_allocator.h`.
- Integration role: core concurrent sequence container for algorithms that need stable index-based growth without vector-style relocation. `range_type`/`const_range_type` connect it to TBB parallel algorithms.
- Risks: unsafe if users assume full STL `std::vector` mutation semantics; the design is append/grow-centric. `zero_unconstructed_elements` assumes byte-zeroing is acceptable for unconstructed storage bookkeeping. Segment compaction and first-block rewrites are intricate and worth close audit.
- Study notes: focus on `create_segment`, `internal_grow*`, `internal_resize`, and `internal_compact`; those define correctness, memory layout, and exception recovery.
