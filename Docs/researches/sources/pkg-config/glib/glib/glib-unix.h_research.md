# Research: sources/pkg-config/glib/glib/glib-unix.h

Source group: `group-007615-5260e84d2611`
Grouped report: `Docs/researches/groups/group-007615-5260e84d2611_research.md`

## `sources/pkg-config/glib/glib/glib-unix.h`
- Purpose: Public UNIX-only header for the `g_unix_*` API family.
- Important symbols: `G_UNIX_ERROR`, `GUnixFDSourceFunc`, declarations for pipe/nonblocking/signal/fd source helpers.
- Dependencies/config: Includes multiple UNIX headers up front (`unistd.h`, `errno.h`, `sys/wait.h`, `fcntl.h`) and hard-errors if `G_OS_UNIX` is not defined.
- Integration role: Public entry point for UNIX-specific GLib integration distinct from portable `<glib.h>`.
- Risks: Platform restriction is enforced at compile time; including this in cross-platform code requires conditional compilation.
- Study notes: The documented error model intentionally keeps `G_UNIX_ERROR` code fixed at `0` and expects callers to inspect `errno` if they need differentiation.
