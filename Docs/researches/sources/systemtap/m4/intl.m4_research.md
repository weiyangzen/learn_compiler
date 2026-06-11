# Research: sources/systemtap/m4/intl.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/intl.m4`
Purpose: `AM_INTL_SUBDIR` and `gt_INTL_SUBDIR_CORE` collect the full prerequisite matrix for building bundled `intl/`; `gt_GL_ATTRIBUTE` provides fallback attribute macros. Important symbols: many `AC_REQUIRE`s, `INTL_DEFAULT_VERBOSITY`, `WOE32DLL`, `WOE32`, `LTLIBC`, lock macro renames via `AH_BOTTOM`, `HAVE_BUILTIN_EXPECT`. Dependencies: large configure stack including glibc probes, iconv, locking, visibility, size/int type checks, bison. Integration role: this is the bundled gettext/libintl build contract used if system gettext is not chosen. Risks/study notes: high coupling and macro side effects; header macro renaming is subtle and directly affects symbol namespaces in generated sources.
