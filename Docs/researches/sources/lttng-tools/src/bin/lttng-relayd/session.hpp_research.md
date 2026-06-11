# Research: sources/lttng-tools/src/bin/lttng-relayd/session.hpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/session.hpp`
- Purpose: declares `relay_session` and its public lifecycle/query functions.
- Important symbols/config:
  - Identity: relay-local `id`, optional producer `id_sessiond`, `sessiond_uuid`, optional `creation_time`.
  - Output/routing: `session_name`, `hostname`, `base_path`, `output_path`, `output_directory`.
  - Concurrency/lifecycle: `urcu_ref ref`, `lock`, `recv_list_lock`, `session_n`, `rcu_node`.
  - Rotation/chunk fields: `current_trace_chunk`, `pending_closure_trace_chunk`, `ongoing_rotation`, `has_rotated`.
  - Viewer interaction: `viewer_attached`, `viewer_session_node`, `new_streams`.
- Dependencies:
  - Pulls in optional/UUID/trace chunk APIs and hashtable/URCU types.
- Integration role:
  - Central shared state object referenced by traces, streams, and viewer sessions.
  - Header documents several protocol distinctions, especially output path semantics for peers `< 2.11`.
- Risks:
  - Many booleans encode protocol and lifecycle state; valid state combinations are not self-enforcing.
  - Locking rules are implied by comments rather than typed abstractions.
- Study notes:
  - Use the field comments as the best compact map of relay session semantics before reading implementation.
