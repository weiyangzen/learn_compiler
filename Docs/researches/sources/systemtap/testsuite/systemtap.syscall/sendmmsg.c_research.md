# Research: sources/systemtap/testsuite/systemtap.syscall/sendmmsg.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/sendmmsg.c`
Purpose: raw-syscall `sendmmsg` coverage because glibc may rewrite it to `sendmsg`. Important symbols are `sys_sendmmsg`, `struct mmsghdr msgs[2]`, paired `iovec`s, and the TCP drain server.  
Dependencies/integration: tests bad-fd, non-socket, unconnected datagram, bad pointer, invalid flags, huge vector count, and successful multi-message send. Risks/study notes: this is another wrapper-bypass file where observing the exact syscall matters more than message delivery.
