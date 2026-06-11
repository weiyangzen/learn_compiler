# Research: sources/pkg-config/glib/glib/gpoll.h

Source group: `group-007618-d121e82f7dcd`
Grouped report: `Docs/researches/groups/group-007618-d121e82f7dcd_research.md`

## `sources/pkg-config/glib/glib/gpoll.h`
Declares `GPollFD`, `GPollFunc`, formatting macros, and `g_poll()`. The header documents the cross-platform ABI caveat explicitly: on systems with native `poll()`, `GPollFD` must match `struct pollfd` layout; on Win32 the `fd` field instead carries waitable handles or a message sentinel. Study note: this is an API with platform-specific semantics even though the function name is uniform.
