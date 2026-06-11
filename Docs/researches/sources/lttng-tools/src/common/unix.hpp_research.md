# Research: sources/lttng-tools/src/common/unix.hpp

Source group: `group-007337-129ebbba69c0`
Grouped report: `Docs/researches/groups/group-007337-129ebbba69c0_research.md`

## `sources/lttng-tools/src/common/unix.hpp`
- Purpose: declarations for the UNIX-domain socket helper layer.
- Important symbols: socket lifecycle APIs, plain send/recv APIs, fd-passing APIs, payload fd APIs, credential send/recv APIs, `lttcomm_setsockopt_creds_unix_sock()`.
- Dependencies: socket compatibility layer plus payload types.
- Integration role: narrow C/C++ callable interface over the implementation in `unix.cpp`.
- Risks: the API surface mixes blocking and non-blocking calls with similar names; return-value conventions are syscall-like rather than exception-safe.
- Study notes: `lttcomm_send_unix_sock()` exposes a `quiet_on_closed` defaulted bool, which is one of the few C++-only conveniences in this otherwise C-style API.
