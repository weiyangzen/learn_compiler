# Research: sources/lttng-tools/tests/unit/test_unix_socket.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_unix_socket.cpp`
- Purpose: tests Unix socket helpers for payload byte transport, ancillary FD passing, chunked receive, and credential passing across forked peers.
- Important symbols: `lttcomm_create_anon_unix_socketpair()`, `lttcomm_send_unix_sock()`, `lttcomm_send_payload_view_fds_unix_sock()`, `lttcomm_recv_payload_fds_unix_sock()`, `lttcomm_*_creds_unix_sock()`.
- Dependencies: payload/payload-view, unix/sessiond comm helpers, `fork`, `waitpid`, `SO_PASSCRED` path wrappers.
- Integration role: validates a key IPC transport used by sessiond/consumer-style processes, including mixed data+FD message handling.
- Risks/study notes: several tests assume socket writes will not block due to message size. Credential-passing test is process-based and filesystem-backed (`/tmp` socket dir), so cleanup and child exit handling are part of correctness.
