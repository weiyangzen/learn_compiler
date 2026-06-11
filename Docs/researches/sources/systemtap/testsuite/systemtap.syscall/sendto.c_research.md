# Research: sources/systemtap/testsuite/systemtap.syscall/sendto.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/sendto.c`
Purpose: explicit-address send coverage for `sendto`, using datagram and stream sockets plus malformed buffer/address/address-length/flags cases. Important symbols are the local TCP server, `SIGPIPE` ignore, and repeated distinct fill characters to make trace strings obvious.  
Dependencies/integration: exercises both meaningful `EOPNOTSUPP` on UDP `MSG_OOB` and stream sends where destination address may be ignored. Risks/study notes: some invalid-address cases print synthesized sockaddr descriptions, so this is useful for studying formatter robustness.
