# Research: sources/mold/third-party/mimalloc/src/alloc-aligned.c

Source group: `group-007391-2a13c1db9923`
Grouped report: `Docs/researches/groups/group-007391-2a13c1db9923_research.md`

## `sources/mold/third-party/mimalloc/src/alloc-aligned.c`
- Implements aligned allocation and aligned reallocation entry points (`mi_malloc_aligned*`, `mi_zalloc_aligned*`, `mi_calloc_aligned*`, `mi_realloc_aligned*`, heap-scoped variants included).
- Key logic lives in `mi_malloc_is_naturally_aligned`, `mi_heap_malloc_zero_aligned_at_overalloc`, and `mi_heap_malloc_zero_aligned_at_generic`. Fast path reuses ordinary allocation when size-class/page alignment already guarantees the requested alignment; fallback over-allocates and shifts within the block.
- Dependencies are on internal allocation primitives and metadata helpers: `_mi_heap_malloc_zero`, `_mi_heap_malloc_zero_ex`, `_mi_heap_get_free_small_page`, `_mi_ptr_page`, `_mi_page_ptr_unalign`, `_mi_padding_shrink`, guard-page helpers, and tracking macros.
- Integration role is to bridge public aligned APIs onto the page/segment allocator without requiring a dedicated aligned-object page format. It also cooperates with padding, tracking, huge segments, and guarded allocations.
- Risks/study notes: alignment `> MI_BLOCK_ALIGNMENT_MAX` takes a special huge-page path and rejects nonzero `offset`; correctness depends on `has_aligned` bookkeeping and `_mi_page_ptr_unalign`. Zeroing semantics for huge aligned allocations are intentionally delayed until after alignment because not all overallocated memory may be committed.
