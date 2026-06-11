# Research: sources/systemtap/testsuite/systemtap.base/kernel-hw-breakpoint-addr_10.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/kernel-hw-breakpoint-addr_10.c`
- Array-based watchpoint fixture mutating `a[4]`.
- Integration role: tests watchpoint alignment/range behavior on a mid-array byte.
- Study note: `uint8_t[8]` keeps addresses byte-granular.
