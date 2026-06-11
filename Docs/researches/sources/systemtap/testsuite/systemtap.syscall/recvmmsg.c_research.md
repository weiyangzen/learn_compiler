# Research: sources/systemtap/testsuite/systemtap.syscall/recvmmsg.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/recvmmsg.c`
Purpose: covers `recvmmsg` batching semantics, timeout argument rendering, and Unix-domain/TCP interactions. Important symbols are `struct mmsghdr msgs[2]`, `iov[2]`, `struct timespec tim`, and the helper `sender()` that uses `sendmsg()` twice because `sendmmsg()` may be unavailable.  
Dependencies/integration: dual-socket child server handles both TCP and Unix sockets; tests include glibc-version skips for known wrapper segfaults and compat skips for invalid timespec handling. Risks/study notes: this file is rich in environment-specific caveats, making it useful for studying wrapper bugs and tracer resilience more than syscall semantics.
