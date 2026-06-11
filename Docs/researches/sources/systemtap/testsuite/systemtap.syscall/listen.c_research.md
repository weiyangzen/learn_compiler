# Research: sources/systemtap/testsuite/systemtap.syscall/listen.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/listen.c`
Small socket coverage for `listen`. It creates stream and datagram sockets plus `/dev/null`, then validates EBADF, ENOTSOCK, EOPNOTSUPP, success on stream sockets, and behavior with backlog `-1`. Study notes: focus is argument and errno capture, not server functionality.
