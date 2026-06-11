# Research: sources/systemtap/testsuite/systemtap.syscall/accept4.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/accept4.c`
`accept4`-specific counterpart gated by `__GLIBC_PREREQ(2, 10)`. It tests bad fd/socket cases, bogus sockaddr pointers, and flag rendering including `SOCK_CLOEXEC` and an all-bits-set invalid flags case. Integration role is syscall tapset coverage; main risk is glibc/kernel feature mismatch and architecture-dependent availability of `accept4`.
