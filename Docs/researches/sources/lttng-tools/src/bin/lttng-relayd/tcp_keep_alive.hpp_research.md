# Research: sources/lttng-tools/src/bin/lttng-relayd/tcp_keep_alive.hpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/tcp_keep_alive.hpp`
- Purpose: declares the socket keep-alive application helper.
- Important symbols/config:
  - `int socket_apply_keep_alive_config(int socket_fd);`
- Dependencies:
  - Minimal header; implementation owns platform/config logic.
- Integration role:
  - Called from connection acceptance flow in `main.cpp`.
- Risks:
  - API surface is simple, but behavior depends on constructor-initialized globals in the `.cpp`.
- Study notes:
  - No hidden state here; all interesting behavior is in the implementation.
