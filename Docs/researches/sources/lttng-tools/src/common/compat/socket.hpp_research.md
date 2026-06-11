# Research: sources/lttng-tools/src/common/compat/socket.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/compat/socket.hpp`
- Purpose: portability wrappers for socket behaviors: no-SIGPIPE `recvmsg`, credential passing/reading, and Solaris ancillary-data helpers.
- Important symbols: `lttng_recvmsg_nosigpipe`, `LTTNG_SOCK_CREDS`, `lttng_sock_cred`, `LTTNG_SOCK_{SET,GET}_*`, platform-specific peer credential/PID helpers.
- Dependencies/integration: used by Unix-domain-socket IPC code where peer identity and signal-safe I/O matter.
- Risks/study notes: non-`MSG_NOSIGNAL` path manipulates thread signal masks and pending `SIGPIPE`; Solaris and BSD credential acquisition differ significantly; visible Solaris helper `lttng_get_unix_socket_peer_pid` calls `getpeerucred(s, ...)` with an apparent wrong variable name, worth review.
