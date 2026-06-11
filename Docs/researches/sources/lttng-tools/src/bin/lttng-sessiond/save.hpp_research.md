# Research: sources/lttng-tools/src/bin/lttng-sessiond/save.hpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/save.hpp`

Purpose: save command interface and the dedicated `save_error` exception type.

Important symbols/configuration:
- `LTTNG_THROW_SAVE_ERROR(msg)` macro.
- `lttng::sessiond::exceptions::save_error`.
- `cmd_save_sessions(struct lttng_save_session_attr *attr, lttng_sock_cred *creds)`.

Dependencies:
- `common/compat/socket.hpp`, `common/exception.hpp`, `lttng/save.h`.

Integration role:
- Shared error/type boundary for the serialization code in `save.cpp`.

Risks:
- None beyond macro-based exception creation style.

Study notes:
- Thin header; semantics are almost entirely in `save.cpp`.
