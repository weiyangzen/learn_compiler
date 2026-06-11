# Research: sources/mold/third-party/mimalloc/src/arena-abandon.c

Source group: `group-007391-2a13c1db9923`
Grouped report: `Docs/researches/groups/group-007391-2a13c1db9923_research.md`

## `sources/mold/third-party/mimalloc/src/arena-abandon.c`
- Implements abandonment and reclamation of segments, split between arena-backed segments and OS-backed segments outside arenas.
- Important symbols are `_mi_arena_segment_clear_abandoned`, `_mi_arena_segment_mark_abandoned`, cursor traversal helpers (`_mi_arena_field_cursor_init`, `_mi_arena_segment_clear_abandoned_next`), and `mi_abandoned_visit_blocks`.
- Dependencies are on `mi_arena_t` internals, arena bitmaps, `mi_subproc_t` abandoned OS lists, locks, and segment/block visiting APIs. It is included from `arena.c` so it can see private arena layout.
- Integration role is cross-thread lifetime recovery: abandoned segments are marked when owning threads die, then later reclaimed by freeing threads or by explicit visiting/reclaim passes.
- Risks/study notes: concurrency is the main complexity. Arena-backed abandonment is lock-free bitmap state; OS-backed abandonment uses explicit doubly linked lists plus locks. Correct sub-process ownership checks are essential to avoid reclaiming segments into the wrong subproc.
