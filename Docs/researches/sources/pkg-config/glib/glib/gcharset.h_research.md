# Research: sources/pkg-config/glib/glib/gcharset.h

Source group: `group-007611-f4169debe4d7`
Grouped report: `Docs/researches/groups/group-007611-f4169debe4d7_research.md`

## `sources/pkg-config/glib/glib/gcharset.h`
- Declares the public charset and locale-variant APIs.
- Important symbols: `g_get_charset()`, `g_get_codeset()`, `g_get_language_names()`, and `g_get_locale_variants()`.
- Dependencies/config: small public header depending only on `gtypes.h` and standard GLib include discipline.
- Integration role: stable front door for locale/charset inspection used by callers that need encoding or localization fallback information.
- Risks/study notes: `g_get_language_names()` returns GLib-owned cached data, unlike `g_get_codeset()`/`g_get_locale_variants()`, which allocate.
