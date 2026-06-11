# Research: sources/pkg-config/glib/glib/gspawn.h

Source group: `group-007622-433301fed758`
Grouped report: `Docs/researches/groups/group-007622-433301fed758_research.md`

## `sources/pkg-config/glib/glib/gspawn.h`
- Purpose: public API contract for GLib process launching.
- Important symbols/configuration: `G_SPAWN_ERROR` and `G_SPAWN_EXIT_ERROR` quarks; `GSpawnError` enum maps spawn failures to portable error codes; `GSpawnFlags` controls descriptor inheritance, PATH lookup, stdio redirection, stdin inheritance, and `argv[0]`/file split behavior.
- Dependencies: `glib/gerror.h`, GLib availability macros, `GPid`, `GQuark`, and `gpointer`.
- Integration role: ABI surface that other GLib code and consumers compile against; it documents semantics that the Unix implementation in `gspawn.c` fulfills here, while Windows can redirect to UTF-8 suffixed variants via macros.
- Risks: docs explicitly warn that `GSpawnChildSetupFunc` is dangerous in threaded programs because locks held across `fork()` remain permanently locked in the child; `G_SPAWN_SEARCH_PATH_FROM_ENVP` shifts executable lookup to caller-supplied environment.
- Study notes: header-level Windows macro remapping (`g_spawn_async` -> `g_spawn_async_utf8`, etc.) is ABI-significant; `G_SPAWN_ERROR_2BIG` is a deprecated alias retained for compatibility.
