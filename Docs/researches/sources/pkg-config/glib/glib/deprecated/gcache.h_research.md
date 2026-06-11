# Research: sources/pkg-config/glib/glib/deprecated/gcache.h

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/glib/glib/deprecated/gcache.h`
Purpose: deprecated public interface for `GCache`; important symbols are opaque `GCache`, callback typedefs `GCacheNewFunc`/`GCacheDupFunc`/`GCacheDestroyFunc`, and the deprecated function declarations. Dependencies: `glist.h` for hash/equality callback types via broader GLib headers; integration role is source/API surface for the compatibility implementation in `gcache.c`. Risks/study notes: callback signatures are historically awkward (`GCacheDupFunc` takes `value` but actually duplicates a key), which is explicitly documented in the implementation comments.
