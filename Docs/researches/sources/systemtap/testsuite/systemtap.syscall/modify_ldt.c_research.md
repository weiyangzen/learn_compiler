# Research: sources/systemtap/testsuite/systemtap.syscall/modify_ldt.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/modify_ldt.c`
Coverage for `modify_ldt` where supported and not on `powerpc64`. It reads the LDT with `func = 0`, then tests invalid function id, bad buffer pointer, and huge bytecount. Integration role is niche x86 segmentation ABI coverage.
