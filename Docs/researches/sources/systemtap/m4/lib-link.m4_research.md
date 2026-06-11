# Research: sources/systemtap/m4/lib-link.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/lib-link.m4`
Purpose: library search/rpath framework (`AC_LIB_LINKFLAGS`, `AC_LIB_HAVE_LINKFLAGS`, `AC_LIB_RPATH`, `AC_LIB_LINKFLAGS_BODY`, etc.) used by gettext/iconv/pth detection. Important symbols: computed `LIB*`, `LTLIB*`, `INC*`, `HAVE_LIB*`, rpath variables from `config.rpath`. Dependencies: `AC_LIB_PROG_LD`, `AC_LIB_PREPARE_MULTILIB`, libtool `.la` parsing, filesystem scanning. Integration role: central dependency-resolution machinery for nontrivial external libraries. Risks/study notes: this is one of the highest-complexity m4 files here; behavior depends on platform rpath rules, `.la` metadata, and search-order subtleties.
