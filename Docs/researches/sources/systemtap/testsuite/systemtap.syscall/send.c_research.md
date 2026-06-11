# Research: sources/systemtap/testsuite/systemtap.syscall/send.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/send.c`
Purpose: send-side analogue of `recv.c`, accepting libc substitution with `sendto` and testing bad-fd, non-socket, invalid buffer, invalid length, valid stream send, and odd flags. Important symbols are `signal(SIGPIPE, SIG_IGN)` and the simple TCP drain server.  
Dependencies/integration: uses both datagram and stream sockets to provoke different errno paths. Risks/study notes: trace expectations allow partial variability for invalid flags because kernels stringify flag bitmasks differently.
