# Research: sources/mold/third-party/mimalloc/src/alloc.c

Source group: `group-007391-2a13c1db9923`
Grouped report: `Docs/researches/groups/group-007391-2a13c1db9923_research.md`

## `sources/mold/third-party/mimalloc/src/alloc.c`
- Core allocation implementation file. It houses the fast page-pop allocator, general malloc/calloc/realloc/new logic, `strdup`/`realpath` helpers, guarded allocation support, and includes `alloc-override.c` plus `free.c` so override aliases can see final symbols.
- Important symbols are `_mi_page_malloc_zero`, `mi_heap_malloc_small_zero`, `_mi_heap_malloc_zero_ex`, `_mi_heap_realloc_zero`, `mi_heap_try_new`, `mi_new*`, and guarded helpers like `_mi_heap_malloc_guarded`.
- Dependencies span nearly all allocator subsystems: page metadata, tracking, stats, padding, OS page size/protection, thread/default-heap primitives, and free logic through the textual include of `free.c`.
- Integration role is the public allocation front door. Small allocations stay on a tight fast path; larger, guarded, or aligned cases fall into generic/segment logic. C++ `new` behavior is also centralized here via `new_handler` loops.
- Risks/study notes: this file relies on inline/codegen-sensitive structure. The inclusion model (`#include "free.c"` and `alloc-override.c`) is nonstandard but deliberate. Guarded allocation manipulates block layout and OS protection, so it is tightly coupled to `free.c`’s unguarding and usable-size logic.
