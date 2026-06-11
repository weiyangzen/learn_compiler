# Research: sources/pkg-config/glib/glib/glib-init.c

Source group: `group-007615-5260e84d2611`
Grouped report: `Docs/researches/groups/group-007615-5260e84d2611_research.md`

## `sources/pkg-config/glib/glib/glib-init.c`
- Purpose: Early-process GLib initialization for debug/logging globals, with platform-specific constructor/DLL entry wiring.
- Important symbols: globals `g_mem_gc_friendly`, `g_log_msg_prefix`, `g_log_always_fatal`; `g_parse_debug_string()`; `g_parse_debug_envvar()`; `glib_init()`.
- Dependencies/config: Reads `G_DEBUG` and `G_MESSAGES_PREFIXED`; compile-time `ENABLE_GC_FRIENDLY_DEFAULT`; Windows paths use `DllMain`, `GetEnvironmentVariable`, `g_clock_win32_init()`, and optional thread init hooks. Non-Windows relies on constructor support via `G_DEFINE_CONSTRUCTOR`.
- Integration role: Establishes process-wide logging/fatal behavior before normal GLib APIs are used. `g_parse_debug_string()` is intentionally allocation-free/GLib-free because it runs during low-level init.
- Risks: Constructor/DLL init ordering is critical; this file assumes platform constructor support or errors out. `g_parse_debug_string()` treats `all` as invert mode, which is subtle and can surprise callers.
- Study notes: `debug_key_matches()` normalizes `_` and `-` and lowercases tokens. `help` prints directly to `stderr`, again avoiding GLib during bootstrap.
