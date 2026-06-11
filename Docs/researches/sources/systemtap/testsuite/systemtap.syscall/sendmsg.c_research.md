# Research: sources/systemtap/testsuite/systemtap.syscall/sendmsg.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/sendmsg.c`
Purpose: exercises `sendmsg` with bad fd, non-socket, unsupported `MSG_OOB` on UDP, bad `msghdr` pointer, invalid flags, and successful stream send. Important symbols are `struct msghdr msgdat` and one-entry `iovec`.  
Dependencies/integration: uses the standard local TCP server. Risks/study notes: glibc `<2.23` guard again avoids a wrapper-induced segfault for invalid `msghdr`.
