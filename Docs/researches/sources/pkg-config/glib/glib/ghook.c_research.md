# Research: sources/pkg-config/glib/glib/ghook.c

Source group: `group-007614-62afa9032eff`
Grouped report: `Docs/researches/groups/group-007614-62afa9032eff_research.md`

## `sources/pkg-config/glib/glib/ghook.c`
Implements intrusive hook-list management for callback registration and invocation. Important symbols: default finalizer `default_finalize_hook()`, list lifecycle (`g_hook_list_init/clear`), allocation/free, ref/unref, insertion (`prepend`, `insert_before`, `insert_sorted`), lookup helpers, and invocation/marshalling APIs that respect `G_HOOK_FLAG_ACTIVE`/`G_HOOK_FLAG_IN_CALL`. Dependencies are `gslice` and `gtestutils`; integration role is low-level reusable callback infrastructure with explicit hook IDs, custom finalization, and safe-ish iteration via manual refcounts. Risks/study notes: comments claim MT safety but no locking is visible here, so safety likely assumes external synchronization; destroyed hooks are lazily finalized when refcount hits zero; recursive invocation behavior depends on `may_recurse` and `IN_CALL` flag handling.
