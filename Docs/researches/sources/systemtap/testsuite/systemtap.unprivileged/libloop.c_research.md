# Research: sources/systemtap/testsuite/systemtap.unprivileged/libloop.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.unprivileged/libloop.c`
Purpose: small helper library for unprivileged probe tests, exposing both inline and non-inline functions with SDT probes and a heap allocation to trigger PLT activity. Important symbols are global `result`, `ilibloopfunc()`, `libloopfunc()`, and `STAP_PROBE(_test_, ...)`.  
Dependencies/integration: depends on `sys/sdt.h` probe macros and is intended to be linked with `loop.c`. Risks/study notes: inlining behavior and PLT activity appear intentional to exercise probe resolution and call-site handling.
