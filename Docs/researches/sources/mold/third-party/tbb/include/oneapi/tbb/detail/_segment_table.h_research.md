# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_segment_table.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_segment_table.h`
- Purpose: generic segmented-storage backbone for TBB containers, with embedded-table fast path, dynamic table extension, segment allocation coordination, and allocator-aware copy/move/swap.
- Important symbols: `segment_table<T, Allocator, DerivedType, PointersPerEmbeddedTable>`, `segment_index_of`, `segment_base`, `segment_size`, `internal_subscript`, `enable_segment`, `extend_table_if_necessary`, `clear`, `reserve`.
- Dependencies/integration: depends on allocator helpers, `_template_helpers.h::try_call/disjunction`, `_utils.h::atomic_backoff/log2`, `_exception.h`, and CRTP hooks in `DerivedType` such as `create_segment`, `destroy_segment`, `copy_segment`, `move_segment`, `allocate_long_table`, `nullify_segment`, `destroy_elements`.
- ABI/implementation notes: segment pointers stored in the table are offset-adjusted (`new_segment - segment_base`) so element indexing can use `segment[index]`. There is a special failure sentinel `reinterpret_cast<segment_type>(1)`.
- Concurrency/configuration: uses atomics for active table pointer, per-segment pointers, size, first-block metadata, and allocation-failure flag. Embedded vs long-table capacity is compile-time controlled by `PointersPerEmbeddedTable`.
- Risks: this is one of the more intricate headers. Pointer-offset encoding, failure-tag sentinels, concurrent table extension, and allocator propagation rules are all easy places for subtle bugs. The code assumes derived hooks obey very specific invariants.
