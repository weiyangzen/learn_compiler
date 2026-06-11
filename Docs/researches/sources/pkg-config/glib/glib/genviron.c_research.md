# Research: sources/pkg-config/glib/glib/genviron.c

Source group: `group-007613-9656a14f8ff2`
Grouped report: `Docs/researches/groups/group-007613-9656a14f8ff2_research.md`

## `sources/pkg-config/glib/glib/genviron.c`
- Purpose: implements environment-variable access and editable environment-array helpers in GLib filename encoding, with separate Unix and Win32 behavior.
- Important symbols/config: `g_environ_find()`, `g_environ_getenv/setenv/unsetenv()` operate on `char **envp`; process-wide APIs are `g_getenv`, `g_setenv`, `g_unsetenv`, `g_listenv`, `g_get_environ`. Win32 remaps to UTF-8 entry points and expands `%VAR%` references on reads.
- Dependencies/integration: uses `gmem`, `gstrfuncs`, `gconvert`, `gunicode`, `gquark`, plus libc `environ` on Unix and Win32 wide-character environment APIs on Windows. This is the portability layer higher-level GLib code relies on instead of raw `getenv()`.
- Risks: Unix `g_setenv()/g_unsetenv()` are explicitly not thread-safe; the fallback `putenv()` path leaks overwritten strings; Win32 `g_getenv()` interns returned values into `GQuark`, so values persist for process lifetime; `g_environ_setenv()` does not visibly validate non-`NULL` `value`.
- Study notes: the file cleanly separates “copy/transform an env array for child processes” from “mutate current process environment”, and Windows code updates both the CRT copy and the OS environment block.
