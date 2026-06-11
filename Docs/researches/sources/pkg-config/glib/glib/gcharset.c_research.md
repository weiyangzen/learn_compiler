# Research: sources/pkg-config/glib/glib/gcharset.c

Source group: `group-007611-f4169debe4d7`
Grouped report: `Docs/researches/groups/group-007611-f4169debe4d7_research.md`

## `sources/pkg-config/glib/glib/gcharset.c`
- Provides locale/charset discovery and locale-variant expansion: `g_get_charset()`, `g_get_codeset()`, `g_get_language_names()`, and `g_get_locale_variants()`, plus private alias lookup support.
- Important symbols: alias cache guarded by `G_LOCK_DEFINE_STATIC(aliases)`, per-thread caches via `GPrivate` (`GCharsetCache`, `GLanguageNamesCache`), locale parsing helpers `explode_locale()`/`append_locale_variants()`, and non-Windows alias-file support via `read_aliases()`/`unalias_lang()`.
- Dependencies/config: depends on `libcharset/libcharset.h`, GLib environment/hash/thread/string utilities, and optionally `gwin32.h`; Unix path `/usr/share/locale/locale.alias` is read lazily for language aliasing.
- Integration role: centralizes GLib’s view of current locale encoding and preferred language fallback chains, which other i18n/file lookup code can reuse.
- Risks/study notes: UTF-8 detection is substring-based (`strstr(charset, "UTF-8")`), not canonical-name-based; libcharset access is serialized because comments note leak/barrier issues; `g_get_language_names()` honors `LANGUAGE`, `LC_ALL`, `LC_MESSAGES`, `LANG` precedence and always appends `"C"`; alias-loop protection hard-stops after 30 rewrites with a warning.
