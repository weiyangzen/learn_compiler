# Research: sources/systemtap/testsuite/systemtap.syscall/execveat.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/execveat.c`
`execveat` coverage via raw syscall wrapper, gated by `SYS_execveat`. It runs several bad-argument cases, an empty-filename case, and then a real `/bin/true` launch with `dirfd = -1`, while allowing unsupported kernels via `ni_syscall` in expected output. Integration role is newer exec ABI coverage with vector formatting similar to `execve`.
