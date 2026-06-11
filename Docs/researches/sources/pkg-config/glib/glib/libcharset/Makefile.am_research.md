# Research: sources/pkg-config/glib/glib/libcharset/Makefile.am

Source group: `group-007629-30a8dd72752d`
Grouped report: `Docs/researches/groups/group-007629-30a8dd72752d_research.md`

## `sources/pkg-config/glib/glib/libcharset/Makefile.am`
Purpose: Automake fragment for building the vendored `libcharset` subset as a non-installed convenience library and generating auxiliary alias files.

- Important configuration: `AM_CPPFLAGS` injects `-DLIBDIR=\"$(libdir)\"` and `$(config_h_INCLUDES)`; `noinst_LTLIBRARIES += libcharset.la`; `libcharset_la_CFLAGS = $(GLIB_HIDDEN_VISIBILITY_CFLAGS)`.
- Source set: `libcharset.h`, `localcharset.h`, `localcharset.c`.
- Build outputs: `charset.alias` from `config.charset`; `ref-add.sed` and `ref-del.sed` from `.sin` templates via `sed`.
- Integration role: packages the charset-alias resolution code used by GLib locale/encoding support without installing a separate public library artifact.
- Dependencies: includes `$(top_srcdir)/glib.mk`; relies on Automake variables, `config.charset`, and shell/sed tooling.
- Risks: generated `charset.alias` is placed under `$(libdir)` semantics even though the library itself is `noinst`; build/test environments rely on override behavior such as `CHARSETALIASDIR` in the C code.
- Study notes: `EXTRA_DIST` shows this directory is maintained as a patched vendor import, not purely original GLib code.
