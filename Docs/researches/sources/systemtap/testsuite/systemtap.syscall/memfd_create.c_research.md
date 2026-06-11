# Research: sources/systemtap/testsuite/systemtap.syscall/memfd_create.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/memfd_create.c`
Raw `memfd_create` coverage because libc lacks/lagged wrapper support. It issues one valid call with `MFD_CLOEXEC|MFD_ALLOW_SEALING`, then bad name pointer and invalid flags cases, allowing `ni_syscall` on unsupported kernels. Study notes: useful for anonymous-fd syscall coverage and flag-name rendering.
