# Research: sources/mold/third-party/mimalloc/src/page-queue.c

Source group: `group-007392-f8abcc114f5f`
Grouped report: `Docs/researches/groups/group-007392-f8abcc114f5f_research.md`

## `sources/mold/third-party/mimalloc/src/page-queue.c`
Purpose: intrusive queue management for per-size-class page lists, included directly into `page.c` to support page selection and movement between normal/full/huge queues.

- The file is gated by `MI_IN_PAGE_C`; it is not compiled standalone and assumes `page.c` context plus internal page/heap types.
- `mi_bin(size)` is the key size-class mapping function. It converts byte size to word size, respects minimum alignment macros (`MI_ALIGN2W`/`MI_ALIGN4W`), and uses top-bit bucketing for medium objects.
- Queue identity helpers distinguish huge/full/special queues by sentinel `block_size` values rather than separate types.
- `mi_heap_queue_first_update` maintains `heap->pages_free_direct`, a direct lookup array for small sizes; this is an important fast path and requires updating size ranges when queue heads change.
- Core list operations are `mi_page_queue_remove`, `mi_page_queue_push`, `mi_page_queue_move_to_front`, and the `enqueue_from*` variants for moving pages between queues without changing ownership.
- `_mi_page_queue_append` is used during heap absorption: it rewrites each page’s heap pointer atomically and forces delayed-free mode coordination before splicing the list.
- Debug-only validators (`mi_page_queue_contains`, `mi_heap_contains_queue`) enforce list integrity and queue membership assumptions.
- Integration role: `page.c` uses these helpers to keep per-heap page queues ordered for allocation reuse, retirement, and full-page isolation.
- Dependencies include page metadata helpers (`mi_page_block_size`, `mi_page_is_huge`, delayed-free APIs), heap queue arrays, and atomic heap pointer storage.
- Risk: correctness relies on encoded queue invariants such as special sentinel `block_size` values and queue membership matching `mi_page_is_in_full`; subtle corruption here will misroute pages across bins.
- Study note: `mi_bin` and `mi_heap_queue_first_update` explain much of mimalloc’s small-allocation fast path behavior.
