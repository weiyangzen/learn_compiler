# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_tagged_buffer_impl.h

Source group: `group-007401-a8505ebcf2e6`
Grouped report: `Docs/researches/groups/group-007401-a8505ebcf2e6_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_tagged_buffer_impl.h`
- Purpose: internal hash-table buffer with manual storage management, used for keyed flow-graph operations such as key-matching joins and tagged buffers.
- Important symbols: `hash_buffer_element` and `metainfo_hash_buffer_element` store a value plus next-pointer, optionally also `message_metainfo`; `hash_buffer_impl` manages bucket array, element slab, free list, multiplicative hashing via inherited `HashCompare`, and a heap-owned value-to-key functor `my_key`; aliases `hash_buffer` and `metainfo_hash_buffer` bind common element types.
- Configuration/hooks: initial bucket count is `INITIAL_SIZE = 8`; table doubles when `nelements*2 > my_size`. Preview metainfo mode adds waiter reserve/release on element construction/destruction and a metainfo-aware `find_with_key`.
- Dependencies: aligned storage helpers (`aligned_pair`, `aligned_triple`), `cache_aligned_allocator`, value-to-key functor abstractions, and `message_metainfo`.
- Integration role: provides keyed storage for join-node key matching and any internal component needing replace-on-duplicate insertion, keyed lookup, and deletion with stable manual ownership semantics.
- Risks: no synchronization. `insert_with_key` replaces existing values in place and returns `false` on duplicate, which is semantically important for callers. Memory management is manual and exception-sensitive. `my_key` is raw owning pointer; callers must set it correctly before use.
