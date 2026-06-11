# Research: sources/pkg-config/glib/glib/ggettext.c

Source group: `group-007614-62afa9032eff`
Grouped report: `Docs/researches/groups/group-007614-62afa9032eff_research.md`

## `sources/pkg-config/glib/glib/ggettext.c`
Implements GLib’s gettext wrappers and initialization policy. Important symbols: Win32-only `_glib_get_locale_dir()`, one-time `ensure_gettext_initialized()`, internal `glib_gettext()`/`glib_pgettext()`, context helpers `g_strip_context()`, `g_dpgettext()`, `g_dpgettext2()`, and policy gate `_g_dgettext_should_translate()` used by `g_dgettext()`, `g_dcgettext()`, `g_dngettext()` to suppress library translations when the app domain lacks locale data. Dependencies include libc gettext/locale APIs, `g_once_init_*`, stack allocation via `g_alloca`, and Win32 locale/path helpers; integration role is central i18n plumbing used by GLib/libgio and the `gi18n*.h` macros. Risks/study notes: translation behavior is cached on first use, so call order of `textdomain()`/`setlocale()` matters; fallback handling supports old `|` context syntax for compatibility; Win32 bind path uses system codepage because `bindtextdomain()` is not UTF-8 aware.
