# Research: sources/mold/third-party/mimalloc/src/free.c

Source group: `group-007391-2a13c1db9923`
Grouped report: `Docs/researches/groups/group-007391-2a13c1db9923_research.md`

## `sources/mold/third-party/mimalloc/src/free.c`
- Core free-path implementation, included from `alloc.c`. It covers local frees, cross-thread frees, aligned/guarded pointer normalization, usable-size calculation, padding overflow checks, delayed free queues, and secure/debug double-free detection.
- Important symbols are `mi_free`, `_mi_free_generic`, `_mi_page_ptr_unalign`, `mi_free_block_local`, `mi_free_block_mt`, `_mi_free_delayed_block`, `mi_usable_size`, `_mi_padding_shrink`, and the padding/double-free helpers.
- Dependencies are dense: segment/page lookup, thread ownership, page state flags, tracking, stats, OS unprotect for guarded pages, and heap delayed-free lists.
- Integration role is to safely reverse all allocation variants. The fast path is minimal for same-thread, non-full, non-aligned frees; everything else funnels through slower generic handling.
- Risks/study notes: multi-threaded free is a key correctness hotspot. It mixes page-local atomic queues with heap-level delayed queues and abandoned-segment reclaim. `mi_page_has_aligned` cannot always be trusted in MT paths, so some code deliberately always unaligns to avoid races.
