# Research: sources/mold/third-party/mimalloc/src/page.c

Source group: `group-007392-f8abcc114f5f`
Grouped report: `Docs/researches/groups/group-007392-f8abcc114f5f_research.md`

## `sources/mold/third-party/mimalloc/src/page.c`
Purpose: allocator core for page lifecycle and generic allocation fallback, built around page initialization, free-list extension, queue management, delayed frees, and large/huge allocation routing.

- It textually includes `page-queue.c`, so queue logic and page logic form one compilation unit.
- Validation/debug helpers (`mi_page_list_count`, `mi_page_list_is_valid`, `_mi_page_is_valid`) assert page metadata, block-list structure, queue membership, and zeroed-free invariants.
- Delayed-free coordination is centered on `_mi_page_use_delayed_free`, `_mi_page_try_use_delayed_free`, `_mi_page_thread_free_collect`, and `_mi_page_free_collect`; this merges remote-thread frees back into page-local lists safely.
- Page lifecycle operations include `_mi_page_reclaim`, `mi_page_fresh_alloc`, `mi_page_fresh`, `_mi_page_unfull`, `_mi_page_abandon`, `_mi_page_force_abandon`, `_mi_page_free`, `_mi_page_retire`, and `_mi_heap_collect_retired`.
- Free-list provisioning is incremental: `mi_page_extend_free` grows capacity in bounded chunks, using sequential linking or randomized slice interleaving (`mi_page_free_list_extend_secure`) depending on `MI_SECURE`.
- `mi_find_free_page` and `mi_page_queue_find_free_ex` implement page selection. They collect frees, move exhausted pages to the full queue, prefer fuller reusable pages, and allocate fresh pages as fallback.
- Large and huge allocations bypass normal bins through `mi_large_huge_page_alloc`; `mi_find_page` chooses between normal bins and huge-page/huge-segment allocation based on size and requested alignment.
- `_mi_malloc_generic` is the generic slow path behind fast allocation macros: it performs periodic maintenance, deferred-free callbacks, heap collection, page acquisition, and final block allocation/zeroing.
- Integration role: this is the bridge between segment management, heap-local queues, and the external allocation API. Most allocator behavior emerges from this file.
- Dependencies include segment APIs (`_mi_segment_page_alloc/free/abandon`), page/block encoding helpers, option querying, stats, OS-good-size rounding, and the deferred-free callback registration API.
- Risk: concurrency around delayed frees is subtle. `xthread_free`, `thread_delayed_free`, and delayed flags must remain consistent or pages can appear full/empty incorrectly or retain cross-thread references during abandonment.
- Risk: retirement heuristics (`MI_RETIRE_CYCLES`) deliberately trade RSS against reuse latency; changing them can shift benchmark behavior materially.
- Study note: follow `_mi_malloc_generic` plus `mi_find_free_page` for the main allocation story; follow `_mi_page_free_collect` plus `_mi_page_unfull` for cross-thread free recovery.
