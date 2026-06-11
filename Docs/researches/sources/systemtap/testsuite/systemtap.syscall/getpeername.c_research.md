# Research: sources/systemtap/testsuite/systemtap.syscall/getpeername.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/getpeername.c`
Socket introspection coverage for `getpeername`. It prepares an unconnected INET socket, `/dev/null`, and a connected UNIX `socketpair`, then tests EBADF/ENOTSOCK/ENOTCONN/EFAULT cases plus one successful peer lookup. Integration role is sockaddr pointer and error-path decoding.
