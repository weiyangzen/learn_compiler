# Research: sources/pkg-config/glib/glib/gspawn-win32.c

Source group: `group-007621-48a89cf4373d`
Grouped report: `Docs/researches/groups/group-007621-48a89cf4373d_research.md`

## `sources/pkg-config/glib/glib/gspawn-win32.c`
- Purpose: Windows-specific implementation of GLib process spawning APIs, including async/sync spawn, pipe handling, command-line wrappers, and compatibility shims for older non-UTF-8 callers.
- Key exported functionality: `g_spawn_async_utf8`, `g_spawn_sync_utf8`, `g_spawn_async_with_pipes_utf8`, command-line wrappers, `g_spawn_close_pid`, `g_spawn_check_exit_status`, plus non-UTF-8 compatibility wrappers for 32-bit builds.
- Central design constraint: Win32 lacks `fork()` and robust per-process current-directory / non-inherited-fd control in CRT space, so many cases require launching `gspawn-win32-helper(.exe)` to prepare the child environment.
- Important internals: `protect_argv[_string]()` implements Windows CRT quoting rules; `do_spawn_directly()` uses `_wspawn*` when helper is unnecessary; `do_spawn_with_pipes()` builds helper argv, sets up pipes, reads structured helper reports, and duplicates returned child handles when needed.
- Encoding strategy: UTF-8 APIs convert argv/env/working-directory into UTF-16 before `_wspawn*`. Older API entry points convert locale strings to UTF-8, then delegate into the UTF-8 core.
- Pipe/report protocol: helper and parent communicate over dedicated pipes for child error reporting and synchronization; sync spawn may defer reading helper status until the grandchild exits.
- Dependencies: uses `g_shell_parse_argv()` for command-line wrappers, `GIOChannel` polling for sync output capture, `glib-private` helper lookup, Windows CRT/process APIs, and GLib error/quark machinery.
- Risks: Windows quoting semantics are notoriously non-shell-like, so correctness depends on the custom quoting functions matching CRT parsing. There is a lot of cleanup/error-path complexity around handle inheritance, pipe EOF behavior, and helper lifecycle.
- Study notes: read `do_spawn_with_pipes()` first; it is the control center. Then map how `gspawn-win32-helper.c` consumes the constructed argument protocol.
