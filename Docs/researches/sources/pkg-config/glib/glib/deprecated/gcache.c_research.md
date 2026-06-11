# Research: sources/pkg-config/glib/glib/deprecated/gcache.c

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/glib/glib/deprecated/gcache.c`
Purpose: deprecated refcounted cache implementation built on `GHashTable`; important symbols are `_GCacheNode` with `value`/`ref_count`, `_GCache` with function pointers and `key_table`/`value_table`, and public functions `g_cache_new`, `g_cache_insert`, `g_cache_remove`, `g_cache_*_foreach`. Dependencies: `gslice`, `ghash`, and GLib test/runtime helpers for precondition checks; integration role is maintaining the old `GCache` API atop existing GLib primitives. Risks/study notes: ownership is manual and keyed by user callbacks, `g_cache_value_foreach` is deprecated because it exposes internal node associations, and there is no explicit locking despite the historical “MT safe” comment.
