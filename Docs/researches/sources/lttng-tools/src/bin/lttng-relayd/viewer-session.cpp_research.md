# Research: sources/lttng-tools/src/bin/lttng-relayd/viewer-session.cpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/viewer-session.cpp`
- Purpose: implements live viewer session creation, attach/detach to relay sessions, current trace chunk tracking, and cleanup of associated viewer streams.
- Important symbols/config:
  - Viewer ids come from `last_viewer_session_id`.
  - `viewer_session_set_trace_chunk_copy()` copies the relay session’s current chunk rather than sharing it directly.
  - `viewer_session_attach()` marks `session->viewer_attached`, adds the session to `vsession->session_list`, and eagerly creates viewer streams with `make_viewer_streams()`.
  - `viewer_session_close_one_session()` releases all viewer streams for a relay session and detaches.
- Dependencies:
  - `live`, `viewer-stream`, `session`, `stream`, `ctf-trace`, URCU iteration.
- Integration role:
  - Bridges relay session state into live-viewer-facing state.
  - Chunk copy semantics match the “viewer catches up to newest available chunk” design described in the header.
- Risks:
  - Attach assumes one viewer attachment per relay session (`session->viewer_attached` boolean), which limits concurrency by design.
  - Cleanup scans global `viewer_streams_ht`; TODO comment notes this is not an efficient indexing strategy.
- Study notes:
  - The eager viewer-stream creation during attach is important: it prevents relay streams from disappearing before viewers announce them.
