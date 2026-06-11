# Research: sources/pkg-config/glib/glib/libcharset/localcharset.h

Source group: `group-007629-30a8dd72752d`
Grouped report: `Docs/researches/groups/group-007629-30a8dd72752d_research.md`

## `sources/pkg-config/glib/glib/libcharset/localcharset.h`
Purpose: declares the internal charset-detection helpers implemented in `localcharset.c`.

- Important symbols: `_g_locale_charset_raw()`, `_g_locale_charset_unalias()`, `_g_locale_get_charset_aliases()`.
- Dependencies: none beyond standard C/C++ linkage guards.
- Integration role: narrow internal interface for higher-level GLib locale code or the vendored libcharset wrapper to query raw and canonicalized charset names.
- Risks: all returned strings are documented as static/non-owned; callers must not free them and must understand that alias storage may point into process-global cached data.
- Study notes: the underscore-prefixed API names make this header look internal even though it is shipped inside the vendored subcomponent.
