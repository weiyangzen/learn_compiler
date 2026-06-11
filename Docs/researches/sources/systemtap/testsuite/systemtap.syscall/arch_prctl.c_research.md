# Research: sources/systemtap/testsuite/systemtap.syscall/arch_prctl.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/arch_prctl.c`
x86/x86_64-only coverage for deprecated `arch_prctl`. It defines its own macro wrapper, tests `ARCH_GET_FS`, invalid codes, and both pointer/value forms of the second argument to stress arg decoding. Integration role is ABI-specific syscall coverage; main study point is that the same numeric field can represent either an address or value depending on command.
