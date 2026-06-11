# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_concurrent_unordered_base.h

Source group: `group-007400-501654c55fd9`
Grouped report: `Docs/researches/groups/group-007400-501654c55fd9_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_concurrent_unordered_base.h`
- Purpose: split-ordered-list-based concurrent hash container core for unordered set/map variants.
- Important symbols: `list_node` and `value_node` form a single linked ordered list keyed by split-order hash keys. `solist_iterator` skips dummy bucket nodes. `concurrent_unordered_base<Traits>` exposes standard unordered-container APIs plus unsafe bucket iteration and node-handle support. Nested `unordered_segment_table` manages bucket-to-dummy-node pointers.
- Data structure: buckets are initialized lazily. Real elements use `split_order_key_regular(reverse_bits(hash) | 1)`; bucket dummies use the same reversed hash with low bit cleared. The global list is ordered by split-order key, which lets bucket expansion happen without relocating existing nodes.
- Concurrency mechanics: inserts prepare/init bucket ancestors, search from the bucket dummy, and CAS-link a new node. `my_bucket_count` and `my_size` are atomic; rehash/reserve only grow the bucket count and do not relocate nodes. `my_segments` is a segment table of atomic node pointers.
- Traits-driven behavior: `Traits` supplies `value_type`, `key_type`, allocator, `hash_compare_type`, `get_key`, and `allow_multimapping`.
- Unsafe operations: `unsafe_erase`, `unsafe_extract`, and merge logic assume no conflicting concurrent modifications to source/target structural relationships.
- Dependencies: `_range_common.h`, `_containers_helpers.h`, `_segment_table.h`, `_hash_compare.h`, `_allocator_traits.h`, `_node_handle.h`, `_assert.h`, `_utils.h`, `_exception.h`, plus standard `<atomic>`, `<algorithm>`, etc.
- Integration role: foundational engine for `concurrent_unordered_set` and likely map variants; public wrappers mostly expose this implementation.
- Risks: structural complexity is high. Erase/extract are explicitly unsafe under concurrent mutation. `rehash` changes logical bucket count only; readers expecting classic rehash relocation semantics may misunderstand behavior. Split-order bookkeeping and dummy-node initialization are key correctness hotspots.
- Study notes: prioritize `internal_insert`, `init_bucket`, `search_after`, `internal_find`, `internal_equal_range`, and `internal_merge`. They explain the split-ordered design.
