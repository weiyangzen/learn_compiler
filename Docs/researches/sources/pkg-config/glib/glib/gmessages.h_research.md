# Research: sources/pkg-config/glib/glib/gmessages.h

Source group: `group-007617-6465c1656f2a`
Grouped report: `Docs/researches/groups/group-007617-6465c1656f2a_research.md`

## `sources/pkg-config/glib/glib/gmessages.h`
- Declares the public logging, printing, and assertion/reporting API plus the convenience macros most GLib code uses.
- Important symbols: `GLogLevelFlags`, `GLogFunc`, `g_log*` APIs, default handler setters, `_g_log_fallback_handler`, `g_print/g_printerr`, and the macro families `g_error`, `g_warning`, `g_message`, `g_debug`, `g_return_*`, `g_warn_if_*`.
- Dependencies are only core GLib types/macros and stdarg support, but this header heavily shapes behavior through preprocessor logic for varargs support and disabled checks.
- Integration role: it is both ABI and policy surface. The macros expand into `g_log`/`g_logv` calls and encode compile-time differences for GNU/ISO varargs and `G_DISABLE_CHECKS`.
- Risks: `g_error` is intentionally non-returning via an infinite loop after logging, so callers must treat it as fatal. The `g_return_*` family is for programmer bugs only; when checks are compiled out, any side effects in expressions disappear.
- Study notes: the distinction between `G_LOG_FLAG_*` and `G_LOG_LEVEL_*` matters. Public code typically sees only the macros, but handler installation must include fatal/recursion flags explicitly if those cases should be intercepted.
