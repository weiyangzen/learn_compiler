# Research: sources/systemtap/testsuite/systemtap.base/user-hw-breakpoint-addr_1.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.base/user-hw-breakpoint-addr_1.c`
- Purpose/integration: minimal userspace watchpoint target; increments global `int a`.
- Key points/risks/study: no dependencies beyond libc startup; the only interesting property is the exact address/size of `a` for hardware-breakpoint tests.
