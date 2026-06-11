# Research: sources/pkg-config/glib/glib/gspawn.c

Source group: `group-007622-433301fed758`
Grouped report: `Docs/researches/groups/group-007622-433301fed758_research.md`

## `sources/pkg-config/glib/glib/gspawn.c`
- Purpose: Unix-side implementation of GLib process spawning APIs. It wraps `fork()`, `exec*()`, pipe setup, output capture, exit-status handling, and error translation into `GError`/`GSpawnError`.
- Important symbols: public entry points `g_spawn_async()`, `g_spawn_sync()`, `g_spawn_async_with_pipes()`, command-line helpers, and `g_spawn_check_exit_status()`. Internal core is `fork_exec_with_pipes()`, which optionally double-forks via `intermediate_child` to avoid zombies when auto-reaping.
- Dependencies: POSIX syscalls (`fork`, `execv`, `execve`, `waitpid`, `pipe`, `dup2`, `select`, `fcntl`, `signal`), GLib helpers (`GString`, `g_shell_parse_argv()`, `g_strerror()`, `g_environ_getenv()`, `g_close()`), and GLib error quarks.
- Integration role: foundational subprocess layer used by higher-level GLib tools and test infrastructure. `gtester.c` in this subset depends on `g_spawn_async_with_pipes()` and `g_spawn_close_pid()`.
- Risks/behavioral edges: `child_setup` runs after `fork()` and before `exec()`, so only async-signal-safe work is really safe; `select()`-based sync capture can hit fd-set limits for large descriptor numbers; `G_SPAWN_SEARCH_PATH` and the documented current-directory fallback have security implications; `ENOEXEC` falls back to `/bin/sh`; descriptor handling prefers `FD_CLOEXEC` walking over closing to avoid threaded fd reuse races.
- Study notes: error reporting from child to parent uses a dedicated pipe carrying small integer codes plus `errno`; `g_execute()` reimplements `execvp`-style PATH search and preserves `EACCES` if any candidate existed but was not executable; `g_spawn_close_pid()` is intentionally a no-op on this Unix build.
