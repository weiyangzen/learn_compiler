# Research: sources/pkg-config/glib/glib/glib-unix.c

Source group: `group-007615-5260e84d2611`
Grouped report: `Docs/researches/groups/group-007615-5260e84d2611_research.md`

## `sources/pkg-config/glib/glib/glib-unix.c`
- Purpose: UNIX-only utility layer for pipes, fd nonblocking control, signal integration with `GMainContext`, and direct fd watch sources.
- Important symbols: `g_unix_open_pipe()`, `g_unix_set_fd_nonblocking()`, `g_unix_signal_source_new()/add[_full]()`, `GUnixFDSource`, `g_unix_fd_source_new()/add[_full]()`, and `g_unix_error_quark()`.
- Dependencies/config: Requires UNIX build; uses `pipe2` when available, otherwise `pipe` + `fcntl`; signal watches delegate to internal `_g_main_create_unix_signal_watch()`. `_GNU_SOURCE` is forced for bionic `pipe2()`.
- Integration role: Bridges raw UNIX primitives into GLib-style `GError` and `GSource` APIs so higher layers can integrate signals/fds into the main loop portably within UNIX targets.
- Risks: `g_unix_signal_source_new()` only accepts a hardcoded signal subset in this version. `g_unix_open_pipe()` only supports `FD_CLOEXEC`, not arbitrary `fcntl` flags. Source helpers never close fds; ownership stays with the caller.
- Study notes: Error handling preserves `errno` via `g_unix_set_error_from_errno()`. `g_unix_fd_source_dispatch()` queries the condition dynamically with `g_source_query_unix_fd()` rather than caching poll results.
