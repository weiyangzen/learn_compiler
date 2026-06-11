# Research: sources/systemtap/testsuite/systemtap.syscall/getsockname.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/getsockname.c`
Companion to `getpeername.c` for local socket address retrieval. It binds a stream socket, tests bad fd/non-socket/bad pointer/bad length pointer, then a successful `getsockname`. Study notes: coverage is mainly for sockaddr formatting and `EFAULT` vs `ENOTSOCK` distinctions.
