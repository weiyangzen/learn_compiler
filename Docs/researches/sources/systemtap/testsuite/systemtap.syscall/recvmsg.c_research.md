# Research: sources/systemtap/testsuite/systemtap.syscall/recvmsg.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/recvmsg.c`
Purpose: tests `recvmsg` with a prepared `msghdr`, including bad fd, non-socket, invalid pointer, invalid flags, and successful Unix-socket message receipt. Important symbols are `msgdat`, `iov`, and the child `sender()` that emits a single `sendmsg`.  
Dependencies/integration: shares the dual-server design with `recvmmsg.c`, including glibc `<2.23` guard for bad-`msghdr` tests. Risks/study notes: focus on decoder output for `msghdr` pointers and flags, not ancillary data or complex control messages.
