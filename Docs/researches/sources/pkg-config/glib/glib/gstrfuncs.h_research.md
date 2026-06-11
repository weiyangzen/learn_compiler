# Research: sources/pkg-config/glib/glib/gstrfuncs.h

Source group: `group-007622-433301fed758`
Grouped report: `Docs/researches/groups/group-007622-433301fed758_research.md`

## `sources/pkg-config/glib/glib/gstrfuncs.h`
- Purpose: public declaration surface for GLib string utilities.
- Important symbols/configuration: `GAsciiType` bit flags, `g_ascii_table`-driven classification macros, `G_STR_DELIMITERS`, `G_ASCII_DTOSTR_BUF_SIZE`, allocation annotations (`G_GNUC_MALLOC`, `G_GNUC_NULL_TERMINATED`, etc.), and deprecated legacy string APIs.
- Dependencies: `glib/gmacros.h`, `glib/gtypes.h`, `stdarg.h`.
- Integration role: widely included utility header; exposes both inline-like macro classifiers and ABI-stable function declarations used across GLib.
- Risks: many APIs operate on raw bytes and require callers to know whether data is ASCII, locale text, or UTF-8; deprecated functions remain callable and can preserve old bugs.
- Study notes: `g_strstrip` is a macro composition of `g_strchomp(g_strchug())`; the header makes ASCII classification extremely cheap by indexing a shared lookup table rather than calling locale-sensitive libc predicates.
