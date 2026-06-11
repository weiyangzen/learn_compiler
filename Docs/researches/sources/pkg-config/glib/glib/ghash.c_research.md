# Research: sources/pkg-config/glib/glib/ghash.c

Source group: `group-007614-62afa9032eff`
Grouped report: `Docs/researches/groups/group-007614-62afa9032eff_research.md`

## `sources/pkg-config/glib/glib/ghash.c`
Implements `GHashTable` using open addressing with quadratic-style probing (`node_index += step` masked by power-of-two size) plus a prime modulo for initial bucket selection. Important internals: `_GHashTable` stores `keys`, `values`, `hashes`, occupancy counts, destroy notifiers, optional shared `keys==values` storage for set-like tables, and debug-only `version`; major helpers are `g_hash_table_lookup_node()`, `g_hash_table_resize()`, `g_hash_table_insert_node()`, iterator support, refcounting, and built-in hash/equality functions (`g_str_hash`, `g_direct_hash`, etc.). Dependencies include `gatomic`, `gslice`, `gmem`, `gstrfuncs`, `glist`; integration role is a core container used broadly across GLib with public semantics like `add`, `contains`, iterators, destroy notifiers, and thread-safe ref/unref only. Risks/study notes: table mutation is not generally thread-safe despite MT-safe refcount ops; iteration validity depends on `version` asserts; shared key/value optimization can split lazily on first unequal value; docs explicitly warn `g_str_hash()` is collision-prone for untrusted input.
