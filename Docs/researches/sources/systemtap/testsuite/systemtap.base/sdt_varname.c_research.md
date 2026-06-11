# Research: sources/systemtap/testsuite/systemtap.base/sdt_varname.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.base/sdt_varname.c`
- Purpose/integration: tests capture of variable names/fields from separate build modes; with `SDT_VARNAME_MAIN` it probes globals and static struct fields in `main`, with `SDT_VARNAME_LIB` it does the same inside `foo()`.
- Key points/risks/study: exactly one of `SDT_VARNAME_MAIN` or `SDT_VARNAME_LIB` must be defined; depends on `sys/sdt.h`; the useful study point is how probe operands reference `globalvar`, TU-local statics, and struct member expressions across executable vs library builds.
