# Research: sources/pkg-config/glib/glib/glib-init.h

Source group: `group-007615-5260e84d2611`
Grouped report: `Docs/researches/groups/group-007615-5260e84d2611_research.md`

## `sources/pkg-config/glib/glib/glib-init.h`
- Purpose: Internal declarations for GLib initialization globals and Win32 bootstrap hooks.
- Important symbols: externs `g_log_always_fatal`, `g_log_msg_prefix`, `g_mem_gc_friendly`; Win32-only `g_thread_win32_thread_detach()`, `g_thread_win32_init()`, `g_clock_win32_init()`, and `glib_dll`.
- Dependencies/config: Includes `gmessages.h`; adds `<windows.h>` only on `G_OS_WIN32`.
- Integration role: Shared internal header for code needing early-init globals or platform init entry points.
- Risks: Internal header, not public ABI; consumers must match exact global definitions from `glib-init.c`.
- Study notes: `g_mem_gc_friendly` is marked `GLIB_VAR`, indicating exported data rather than an accessor API.
