# Research: sources/systemtap/testsuite/systemtap.base/stmt_inlines.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.base/stmt_inlines.c`
- Purpose/integration: inline-statement probe target; `foo()` is `always_inline` and called twice from `main` to test how inline call sites map back to source.
- Key points/risks/study: depends only on libc `printf`; the main risk/point is optimization sensitivity, since statement probes on inlined code depend on compiler debug-info emission rather than runtime behavior.
