# Research: sources/pkg-config/glib/m4macros/glib-gettext.m4

Source group: `group-007630-6c62d17a2ba3`
Grouped report: `Docs/researches/groups/group-007630-6c62d17a2ba3_research.md`

## `sources/pkg-config/glib/m4macros/glib-gettext.m4`
- Purpose: GLib-specific gettext/NLS Autoconf macro bundle, intentionally avoiding bundled libintl and preferring system gettext support.
- Important symbols: private wrappers `glib_DEFUN`/`glib_REQUIRE`; main macros `GLIB_LC_MESSAGES`, `GLIB_PATH_PROG_WITH_TEST`, `GLIB_WITH_NLS`, `GLIB_GNU_GETTEXT`, `GLIB_DEFINE_LOCALEDIR`, `GLIB_RUN_PROG`; public aliases `AM_GLIB_GNU_GETTEXT`, `AM_GLIB_DEFINE_LOCALEDIR`.
- Dependencies: Autoconf, `libintl.h`, libc/libintl symbol probes (`dgettext`, `ngettext`, `bind_textdomain_codeset`), tools `msgfmt`, `gmsgfmt`, `xgettext`, and `po/POTFILES.in`.
- Integration role: drives configure-time NLS detection, catalog tool discovery, `po/Makefile` generation, and locale-dir preprocessor defines.
- Risks/study notes: macro file is old-style and imperative, with many `AC_TRY_*` constructs and direct file generation; it mutates `po/POTFILES` during configure; behavior depends on host-specific libc vs `-lintl` layout.
