# Research: sources/pkg-config/glib/glib/glist.c

Source group: `group-007616-85fd725b4fe1`
Grouped report: `Docs/researches/groups/group-007616-85fd725b4fe1_research.md`

## `sources/pkg-config/glib/glib/glist.c`
- **Purpose:** Implementation of GLib’s doubly-linked list container.
- **Important symbols:** Allocation helpers `_g_list_alloc/_alloc0/_free1`; core mutators `g_list_append/prepend/insert/insert_before/concat/remove/remove_all/remove_link/delete_link/reverse`; queries `g_list_nth/find/index/last/first/length`; traversal `g_list_foreach`; copying `g_list_copy`, `g_list_copy_deep`; sorting via `g_list_insert_sorted_real`, `g_list_sort_real`, `g_list_sort_merge`.
- **Dependencies/integration:** Uses slice allocator APIs from `gslice.h`, diagnostics from `gmessages.h`, and GLib callback typedefs from `glist.h`. Public ABI is defined in `glist.h`.
- **Risks:** Many operations are linear (`append`, `last`, `length`, `find`); callers must retain returned head pointers. `_g_list_remove_link()` warns on corrupted bidirectional links rather than repairing them fully.
- **Study notes:** Nodes are container-only; payload ownership is external except in helpers like `g_list_free_full()`. Sorting is a stable merge sort over linked lists, implemented without array conversion.
