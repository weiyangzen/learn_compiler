# Research: sources/pkg-config/glib/glib/gstrfuncs.c

Source group: `group-007622-433301fed758`
Grouped report: `Docs/researches/groups/group-007622-433301fed758_research.md`

## `sources/pkg-config/glib/glib/gstrfuncs.c`
- Purpose: core string utility implementation for copying, formatting, comparing, splitting, joining, escaping, numeric parsing/formatting, and error/signal string conversion.
- Important symbols: exported ASCII classification table `g_ascii_table`; locale-stable parsers `g_ascii_strtod()`, `g_ascii_strtoull()`, `g_ascii_strtoll()`; allocators like `g_strdup()`, `g_strndup()`, `g_strdupv()`; structural helpers `g_strsplit()`, `g_strjoinv()`, `g_strfreev()`, `g_strlcpy()/g_strlcat()`.
- Dependencies: libc locale/ctype/stdio/string APIs, optional xlocale APIs (`newlocale`, `uselocale`, `strtod_l`, `strtoull_l`, `strtoll_l`), GLib formatting/allocation/internationalization helpers, `GSList` support through called APIs.
- Integration role: low-level utility layer reused across this subset. `gspawn.c` uses `g_strerror()` and vector-free helpers; `gtester.c` uses split/free/concat/printf helpers heavily.
- Risks: several APIs are byte-oriented, not Unicode-aware (`g_strreverse`, `g_strsplit_set`, ASCII-only compare/casefold functions); deprecated locale-sensitive byte APIs (`g_strcasecmp`, `g_strdown`, etc.) are preserved but semantically unsafe for UTF-8; `g_ascii_strtod()` documentation notes localized `inf`/`nan` forms may still slip through.
- Study notes: fallback non-xlocale numeric parsing manually rewrites decimal points to honor C-locale parsing without changing global locale; `g_strsplit("")` deliberately returns an empty vector, not `[""]`; `g_strcompress()` warns on trailing backslash and keeps partial output.
