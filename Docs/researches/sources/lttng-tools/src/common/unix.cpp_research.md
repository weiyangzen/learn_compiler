# Research: sources/lttng-tools/src/common/unix.cpp

Source group: `group-007337-129ebbba69c0`
Grouped report: `Docs/researches/groups/group-007337-129ebbba69c0_research.md`

## `sources/lttng-tools/src/common/unix.cpp`
- Purpose: AF_UNIX socket utilities for connect/listen/accept, blocking and non-blocking send/recv, fd passing, payload fd transfer, credential passing, and credential socket setup.
- Important symbols: `lttcomm_*_unix_sock` family; ancillary-data helpers for `SCM_RIGHTS`; payload helpers `_lttcomm_send_payload_view_fds_unix_sock()` and `_lttcomm_recv_payload_fds_unix_sock()`; `add_fds_to_payload()` converts received raw fds into `fd_handle`s.
- Dependencies: socket APIs, `sessiond-comm` constants, `fd_handle`, dynamic arrays, payload/payload-view abstractions, platform credential macros from `compat/socket.hpp`, logging/assertion macros.
- Integration role: low-level IPC transport layer for session daemon style local control channels, including binary-safe fd/credential transfer.
- Risks: many routines treat `sock == 0` as invalid because of `LTTNG_ASSERT(sock)` even though fd 0 is technically valid; partial I/O semantics differ between blocking and non-blocking variants and callers must handle `0` carefully; ancillary parsing assumes exact fd-count-sized control messages; platform-specific credential behavior is complex and easy to misuse.
- Study notes: non-blocking variants intentionally collapse `EAGAIN`/`EWOULDBLOCK` to `0`; payload fd sending pops handles from the view, so the view is consumed as part of transfer.
