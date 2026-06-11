# Research: sources/lttng-tools/src/bin/lttng-relayd/stream.hpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/stream.hpp`
- Purpose: declares `relay_stream`, per-stream rotation metadata, and public stream operations.
- Important symbols/config:
  - Core progress markers: `prev_data_seq`, `prev_index_seq`, `last_net_seq_num`, `tracefile_size_current`, `pos_after_last_complete_data_index`, `index_received_seqcount`.
  - Rotation state: optional `ongoing_rotation`, `completed_rotation_count`, `last_rotation_was_to_null_chunk`.
  - Storage handles: `file`, `index_file`, `trace_chunk`, `tfa`.
  - Visibility/lists: `stream_node`, `recv_node`, `published`, `in_stream_ht`.
- Dependencies:
  - References `session.hpp`, `tracefile-array.hpp`, buffer views, trace chunks, hashtable types.
- Integration role:
  - Shared state touched by control, data, session, and viewer code.
  - Comments clarify why a stream may temporarily have no current trace chunk.
- Risks:
  - Header exposes many mutable fields directly; invariants rely on lock discipline and conventions.
- Study notes:
  - Read this before `stream.cpp`; the field comments explain why the implementation tracks both index and data progress independently.
