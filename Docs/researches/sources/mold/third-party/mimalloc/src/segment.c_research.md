# Research: sources/mold/third-party/mimalloc/src/segment.c

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/mimalloc/src/segment.c`
Purpose: core segment/page manager for mimalloc, covering commit-mask bookkeeping, slice-span allocation, segment OS allocation/free, delayed purge/decommit, abandonment/reclaim, and huge-page handling.

Important symbols/configuration: `mi_commit_mask_*` helpers model committed/purgeable ranges; slices are the internal allocation unit and are bucketed by `mi_slice_bin`; `mi_segment_alloc`, `mi_segments_page_alloc`, `_mi_segment_page_alloc`, and reclaim/abandon paths are the main entry points. Behavior is gated by options/macros such as `MI_SECURE`, `MI_HUGE_PAGE_ABANDON`, `mi_option_purge_delay`, `mi_option_target_segments_per_thread`, and arena suitability checks.

Dependencies/integration: heavily coupled to `internal.h` types (`mi_segment_t`, `mi_page_t`, `mi_slice_t`, `mi_segments_tld_t`), OS/arena primitives (`_mi_arena_alloc_aligned`, `_mi_arena_free`, `_mi_os_commit`, `_mi_os_purge`, `_mi_os_protect`), stats (`_mi_stat_*`), the segment map, and page/heap helpers like `_mi_page_reclaim`, `_mi_page_free_collect`, and `_mi_heap_by_tag`.

Risks/study notes: this file encodes many allocator invariants, especially around `slice_count`, `slice_offset`, `block_size`, and `segment->used/abandoned`; reclaim and purge paths mix lock-free state changes with thread ownership transitions, so races and accounting bugs would be subtle; huge segments bypass several normal invariants, so study huge-page branches separately from normal segments.
