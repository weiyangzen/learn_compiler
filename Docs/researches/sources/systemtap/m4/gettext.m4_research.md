# Research: sources/systemtap/m4/gettext.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/gettext.m4`
Purpose: top-level `AM_GNU_GETTEXT` orchestration for deciding between bundled gettext, libc gettext, external `libintl`, or no NLS. Important symbols: `BUILD_INCLUDED_LIBINTL`, `USE_INCLUDED_LIBINTL`, `LIBINTL`, `LTLIBINTL`, `POSUB`, `CATOBJEXT`, `ENABLE_NLS`, `gt_func_gnugettext_*`. Dependencies: many subordinate macros (`AM_PO_SUBDIRS`, `AM_INTL_SUBDIR`, `AM_ICONV_LINKFLAGS_BODY`, `gt_INTL_MACOSX`, `AM_NLS`, `AC_LIB_*`). Integration role: central configure-time NLS decision point that later affects `main.cxx` locale initialization under `#if ENABLE_NLS`. Risks/study notes: large, stateful, and cache-sensitive; behavior changes across `external`/`use-libtool`/`no-libtool` modes and can be hard to reason about when cross-compiling or mixing custom prefixes.
