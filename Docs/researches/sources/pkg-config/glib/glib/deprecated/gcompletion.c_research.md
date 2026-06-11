# Research: sources/pkg-config/glib/glib/deprecated/gcompletion.c

Source group: `group-007610-6a80f046e071`
Grouped report: `Docs/researches/groups/group-007610-6a80f046e071_research.md`

## `sources/pkg-config/glib/glib/deprecated/gcompletion.c`
- Purpose: deprecated string-completion engine over a `GList` of items or arbitrary records mapped to strings via `GCompletionFunc`.
- Important symbols: `GCompletion` state (`items`, `cache`, `prefix`, `func`, `strncmp_func`); `g_completion_complete()` performs prefix filtering and cache reuse; `g_completion_complete_utf8()` trims `new_prefix` to a valid UTF-8 boundary; `completion_check_cache()` computes the longest common suffix extension among cached matches.
- Dependencies: GLib list/memory/utilities (`g_list_*`, `g_strdup`, `g_new0`, `g_return_*`), Unicode helpers (`g_utf8_find_prev_char`, `g_utf8_get_char_validated`), libc `strncmp/strlen/strncpy`.
- Integration role: implementation behind deprecated public API in `gcompletion.h`; keeps ABI alive while suppressing internal deprecation warnings with `GLIB_DISABLE_DEPRECATION_WARNINGS`.
- Risks: cache invalidation is manual and coarse; matching is byte-oriented unless caller swaps `strncmp_func`; `g_completion_set_compare()` lacks a null check on `cmp`; returned match list is internal mutable state, not owned by caller.
- Study notes: cache optimization only narrows prior results when the new prefix extends the cached prefix; empty `prefix` bypasses filtering and returns all items directly; test harness under `#ifdef TEST_COMPLETION` shows intended usage.
