# Research: sources/pkg-config/glib/glib/gslist.c

Source group: `group-007621-48a89cf4373d`
Grouped report: `Docs/researches/groups/group-007621-48a89cf4373d_research.md`

## `sources/pkg-config/glib/glib/gslist.c`
- Purpose: implements the classic singly linked list container `GSList`.
- Allocation strategy: node allocation/free is routed through the slice allocator via `_g_slist_alloc[_0]` and `_g_slist_free1`, making `GSList` a direct consumer of `gslice`.
- Main operations: append/prepend/insert/insert_before/concat, remove/remove_all/remove_link/delete_link, shallow and deep copy, reverse, nth/index/find helpers, foreach, and sorted insert/sort.
- Algorithm choices: append/last/length/position/index/nth are linear scans; sorting is a stable merge sort (`g_slist_sort_real` + `g_slist_sort_merge`), appropriate for linked lists.
- Ownership behavior: `g_slist_free()` only frees nodes; `g_slist_free_full()` first applies a destroy callback to each `data`. Copy is shallow unless `g_slist_copy_deep()` is used.
- Integration role: generic list utility reused elsewhere in this subset, notably by `gshell.c` for token lists and `gspawn-win32-helper.c` for fd-closure tracking.
- Risks: removal/search compare raw pointer equality unless using `find_custom` or sorted APIs. Frequent arbitrary deletions are O(n), which the docs explicitly warn about.
- Study notes: `g_slist_insert_sorted_real()` and merge-sort helpers show the expected GLib pattern of taking `GFunc` and casting to `GCompareDataFunc` for shared internal implementations.
