# Research: sources/pkg-config/glib/glib/gbsearcharray.h

Source group: `group-007611-f4169debe4d7`
Grouped report: `Docs/researches/groups/group-007611-f4169debe4d7_research.md`

## `sources/pkg-config/glib/glib/gbsearcharray.h`
- Self-contained inline implementation of a binary-searchable sorted array with configurable node size, comparator, and optional allocation flags.
- Important symbols: `GBSearchConfig`, `GBSearchArray`, `GBSearchCompareFunc`, flags `G_BSEARCH_ARRAY_ALIGN_POWER2` and `G_BSEARCH_ARRAY_AUTO_SHRINK`, plus helpers like `g_bsearch_array_lookup_fuzzy()`, `g_bsearch_array_insert()`, and `g_bsearch_array_replace()`.
- Dependencies/config: header-only; pulls in full `<glib.h>` and `string.h`; power-of-two growth uses `g_bit_storage()` unless `DISABLE_MEM_POOLS` is defined.
- Integration role: reusable low-level container for sorted POD-like nodes where callers manage comparison semantics and node contents.
- Risks/study notes: correctness depends entirely on caller-maintained sort order and comparator consistency; API works on raw bytes with no destructors; insertion/removal reallocate and memmove nodes, so stored element pointers are unstable; `g_bsearch_array_free()` ignores `bconfig`, confirming there is no per-node cleanup story.
