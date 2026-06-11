# Research: sources/systemtap/testsuite/systemtap.syscall/ioperm.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/ioperm.c`
Covers raw `ioperm` and, on x86, `iopl`, with comments noting expected `ENOSYS` on some arches. It tests normal and invalid numeric ranges/levels. Study notes: this is architecture-conditioned low-level privilege syscall coverage; availability matters more than logic.
