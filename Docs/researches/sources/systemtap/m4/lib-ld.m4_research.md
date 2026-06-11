# Research: sources/systemtap/m4/lib-ld.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/lib-ld.m4`
Purpose: linker discovery helpers `AC_LIB_PROG_LD_GNU` and `AC_LIB_PROG_LD`, derived from libtool, locate `ld` and classify GNU vs non-GNU. Important symbols: `LD`, `with_gnu_ld`, cache vars `acl_cv_prog_gnu_ld`, `acl_cv_path_LD`. Dependencies: `AC_PROG_CC`, canonical host, PATH scanning, `$CC -print-prog-name=ld`. Integration role: prerequisite for `config.rpath` and library path hardcoding in later `AC_LIB_*` macros. Risks/study notes: shell/path canonicalization is platform-sensitive; wrong linker classification propagates into rpath behavior.
