# Research: sources/systemtap/testsuite/systemtap.syscall/socket.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/socket.c`
Purpose: baseline socket creation decoder coverage across domains, types, protocols, and flag-combined types. Important symbols are `PF_LOCAL`, `PF_INET`, `SOCK_*`, and protocol constants like `IPPROTO_TCP/UDP/ICMP`.  
Dependencies/integration: closes successful sockets immediately. Risks/study notes: especially useful for studying how invalid type/protocol combinations map to `EINVAL`, `EPROTONOSUPPORT`, and `ESOCKTNOSUPPORT`.
