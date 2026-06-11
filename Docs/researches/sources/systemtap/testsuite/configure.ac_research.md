# Research: sources/systemtap/testsuite/configure.ac

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/configure.ac`
- Source Autoconf input for the testsuite subtree.
- Important symbols/config: `AC_INIT(systemtap, 5.5, ...)`, `AM_INIT_AUTOMAKE([dejagnu foreign])`, `AM_MAINTAINER_MODE`, `AC_SUBST` for python paths, and `AC_ARG_ENABLE([testapps], ...)`.
- Integration role: defines the small amount of testsuite-specific configure logic, especially propagating upstream python settings and exposing optional external test app rebuilding.
- Study note: the shell loop over `systemtap.apps/*.exp` is the only visible custom discovery logic.
