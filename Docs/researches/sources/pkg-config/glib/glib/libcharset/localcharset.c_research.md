# Research: sources/pkg-config/glib/glib/libcharset/localcharset.c

Source group: `group-007629-30a8dd72752d`
Grouped report: `Docs/researches/groups/group-007629-30a8dd72752d_research.md`

## `sources/pkg-config/glib/glib/libcharset/localcharset.c`
Purpose: imported/libcharset-based implementation for discovering the current locale charset, canonicalizing aliases, and lazily loading alias mappings.

- Important symbols: global static `charset_aliases`; `_g_locale_get_charset_aliases()`, `_g_locale_charset_raw()`, `_g_locale_charset_unalias()`.
- Alias source handling: on most non-Windows/non-VMS systems it reads `charset.alias` from `CHARSETALIASDIR` or relocated `LIBDIR`, parsing lines into a packed NUL-separated alias/canonical string table. On VMS and Win32/Cygwin it uses compiled-in alias tables instead.
- Charset detection: prefers `nl_langinfo(CODESET)` when `HAVE_LANGINFO_CODESET`; otherwise falls back to locale environment parsing. Windows and OS/2 use codepage APIs and synthesize names like `CP1252`.
- Relocation/config dependencies: branches on `ENABLE_RELOCATABLE`, `LIBDIR`, `HAVE_LANGINFO_CODESET`, `HAVE_DECL_GETC_UNLOCKED`, and multiple platform macros.
- Integration role: underpins higher-level locale/charset discovery in GLib by converting platform-specific encodings and aliases into canonical names.
- Risks: lazy initialization of `charset_aliases` is intentionally only partially synchronized via `volatile`; comments admit this is a best-effort defense, not robust threading. File parsing uses incremental `malloc`/`realloc` and small fixed scan buffers (`%50s`), so malformed or long alias entries are truncated/ignored rather than fully handled.
- Study notes: `_g_locale_charset_unalias()` never returns empty string, forcing `"ASCII"` as a last resort to avoid recursive “locale encoding” resolution in GNU libiconv.
