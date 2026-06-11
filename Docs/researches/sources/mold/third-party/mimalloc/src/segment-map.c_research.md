# Research: sources/mold/third-party/mimalloc/src/segment-map.c

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/mimalloc/src/segment-map.c`
Purpose: maintains a sparse global bitmap that marks which aligned address regions currently contain mimalloc segment metadata, so arbitrary pointers can be checked for heap membership quickly.

Important symbols/configuration: `MI_SEGMENT_MAP_MAX_ADDRESS` bounds tracked VA space differently for 32-bit vs 64-bit and ASAN builds; `mi_segmap_part_t` stores one on-demand bitmap chunk plus its `memid`; `mi_segment_map_index_of` computes `(part, word index, bit index)` and lazily allocates bitmap parts.

Dependencies/integration: uses `_mi_ptr_segment`, `_mi_ptr_cookie`, `_mi_arena_contains`, `_mi_os_alloc/_free`, and atomic CAS/load helpers; `_mi_segment_map_allocated_at` and `_mi_segment_map_freed_at` are called from segment lifecycle code in `segment.c`; `mi_is_in_heap_region` is the exported pointer-membership API.

Risks/study notes: correctness depends on segment alignment invariants and cookie validation; arena-backed segments are intentionally skipped because arena lookup is the primary path; destruction is explicitly “unsafe” and assumes no concurrent users.
