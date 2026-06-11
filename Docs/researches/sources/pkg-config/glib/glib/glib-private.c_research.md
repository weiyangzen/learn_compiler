# Research: sources/pkg-config/glib/glib/glib-private.c

Source group: `group-007615-5260e84d2611`
Grouped report: `Docs/researches/groups/group-007615-5260e84d2611_research.md`

## `sources/pkg-config/glib/glib/glib-private.c`
- Purpose: Exposes a private cross-library vtable used by `glib`, `gobject`, and `gio` to call non-public GLib internals without duplicating symbols.
- Important symbols: `glib__private__()` returns a static `GLibPrivateVTable` populated with wakeup helpers, worker-context access, setuid check, custom main-context constructor, and directory helpers.
- Dependencies/config: Includes `glib-private.h`; function pointers target symbols defined elsewhere (`g_wakeup_*`, `g_get_worker_context`, etc.).
- Integration role: Serves as a private ABI bridge across separately built GLib-family libraries.
- Risks: Vtable ordering is effectively ABI-sensitive for private consumers; changing it requires coordinated rebuilds. Because it is exported, accidental external use is possible despite the warning comment.
- Study notes: The function returns a pointer to a static struct, so lookup cost is trivial and initialization is compile-time/static.
