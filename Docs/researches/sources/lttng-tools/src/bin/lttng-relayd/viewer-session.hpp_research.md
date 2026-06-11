# Research: sources/lttng-tools/src/bin/lttng-relayd/viewer-session.hpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/viewer-session.hpp`
- Purpose: declares `relay_viewer_session` and viewer-session lifecycle/attach APIs.
- Important symbols/config:
  - Core fields: `session_list`, `unannounced_stream_list`, `viewer_session_n`, `current_trace_chunk`.
  - Comments define how viewer sessions track the most recent chunk, not necessarily the one current viewer streams still point to.
- Dependencies:
  - Viewer ABI, session state, hashtable and trace chunk types.
- Integration role:
  - Data model for live-viewer attachment and chunk-transition policy.
- Risks:
  - Header explicitly states the design limits each relay session to at most one viewer session.
- Study notes:
  - The comment block on `current_trace_chunk` is the most useful summary of live-viewer chunk semantics in this subset.
