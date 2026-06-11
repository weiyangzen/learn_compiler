# Research: sources/mold/third-party/mimalloc/src/heap.c

Source group: `group-007391-2a13c1db9923`
Grouped report: `Docs/researches/groups/group-007391-2a13c1db9923_research.md`

## `sources/mold/third-party/mimalloc/src/heap.c`
- Manages heap objects as first-class allocators: creation, deletion/destruction, collection, ownership checks, block/page visiting, and page transfer between heaps.
- Important symbols are `mi_heap_collect`, `_mi_heap_collect_abandon`, `_mi_heap_init`, `mi_heap_new*`, `mi_heap_destroy`, `mi_heap_delete`, `mi_heap_set_default`, `mi_heap_visit_blocks`, and helpers like `mi_heap_absorb`.
- Dependencies include thread/default-heap primitives, page queues, segment collection/reclaim, delayed frees, stats, and visiting APIs.
- Integration role is the per-thread/per-tag organization layer above pages. Multiple heaps can share thread-local segments but maintain separate page queues and tags.
- Risks/study notes: destroy vs delete semantics matter. `mi_heap_destroy` force-frees live allocations only for heaps created with `allow_destroy`; `mi_heap_delete` preserves live blocks by transferring/abandoning pages. Cross-thread safety is intentionally limited for many analysis helpers.
