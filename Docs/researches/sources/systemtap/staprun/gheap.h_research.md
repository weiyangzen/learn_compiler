# Research: sources/systemtap/staprun/gheap.h

Source group: `group-007664-ddebdb9d6299`
Grouped report: `Docs/researches/groups/group-007664-ddebdb9d6299_research.md`

## `sources/systemtap/staprun/gheap.h`
Purpose: header-only generic max-heap implementation for C99, parameterized by comparison and move callbacks.

Important symbols/configuration:
- `struct gheap_ctx` carries `fanout`, `page_chunks`, `item_size`, `less_comparer`, `item_mover`.
- Core APIs: `gheap_make_heap`, `gheap_push_heap`, `gheap_pop_heap`, `gheap_sort_heap`, `gheap_swap_max_item`, restore/remove helpers.
- Supports paged heap layouts (`page_chunks > 1`) and arbitrary fanout.

Dependencies:
- Pure header implementation; only depends on libc headers and caller-supplied comparison/move functions.
- Heavy use of `assert`; optimized builds are expected to use `-DNDEBUG`.

Integration role:
- Used by `relay.c` as the serializer priority queue for sequencing per-CPU messages by `sequence`.
- Because everything is `static inline`, callers get specialization/constant-folding based on fixed heap parameters.

Risks:
- Uses VLA temporaries (`char tmp[item_size]`), so stack usage scales with item size.
- Correctness depends entirely on caller-provided comparer/mover semantics.
- Heap is a max-heap by default; callers wanting min-order must invert comparison logic, as `relay.c` does.

Study notes:
- The “paged heap” math is the unusual part; for `relay.c` the effective configuration is simpler (`fanout=2`, `page_chunks=16`).
