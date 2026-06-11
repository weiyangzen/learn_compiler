# Research: sources/lttng-tools/src/bin/lttng-relayd/session.cpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/session.cpp`
- Purpose: implements relay session creation, lookup, output path initialization, trace chunk association, teardown, and rotation-state coordination across sessions.
- Important symbols/config:
  - Session ids are allocated from `last_relay_session_id` under `last_relay_session_id_lock`.
  - Output path generation depends on `opt_group_output_by` via `init_session_output_path_group_by_host()` and `init_session_output_path_group_by_session()`.
  - `session_create_output_directory_handle()` and `session_set_anonymous_chunk()` bridge session metadata to on-disk ownership.
  - `is_name_path_safe()` rejects empty, hidden, or path-separator-containing names.
- Dependencies:
  - Uses `sessiond_trace_chunk_registry` for per-sessiond chunk sharing.
  - Uses `ctf_trace` and `stream` lifetimes indirectly through `session_close()`.
  - Uses fd-tracked directory handles and trace chunk APIs for filesystem ownership.
- Integration role:
  - `session_create()` is called from `RELAYD_CREATE_SESSION` handling and decides whether the session uses an existing chunk, an anonymous chunk, or a plain output directory.
  - `session_has_ongoing_rotation()` lets other components check rotation state across multiple relay sessions belonging to the same session daemon session.
  - `session_close()` closes traces and unpublished streams, then releases the self-reference created at session creation.
- Risks:
  - Session lifetime is RCU/refcount-driven; callers must respect `session_get()/session_put()`.
  - `base_path` validation only explicitly rejects `"../"`; other normalization edge cases depend on upstream invariants.
  - Rotation logic spans multiple sessions sharing `sessiond_uuid` and `id_sessiond`; wrong grouping would affect chunk rename coordination.
- Study notes:
  - Read `session_create()` carefully; it contains the protocol-era split between pre-2.11 anonymous chunk behavior and 2.11+ trace-chunk behavior.
  - The self-reference release in `session_close()` is a key ownership convention.
