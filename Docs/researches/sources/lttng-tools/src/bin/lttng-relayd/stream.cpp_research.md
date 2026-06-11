# Research: sources/lttng-tools/src/bin/lttng-relayd/stream.cpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/stream.cpp`
- Purpose: implements relay stream lifecycle, file/index output, packet writes, tracefile rotation, session rotation, publication, and close behavior.
- Important symbols/config:
  - `stream_create()` initializes file output from the session’s current trace chunk, allocates `indexes_ht`, and inserts the stream into both session recv list and global stream hash.
  - Rotation helpers: `stream_complete_rotation()`, `stream_rotate_data_file()`, `rotate_truncate_stream()`, `try_rotate_stream_data()`, `try_rotate_stream_index()`, `stream_set_pending_rotation()`.
  - Write/index path: `stream_init_packet()`, `stream_write()`, `stream_update_index()`, `stream_complete_packet()`, `stream_add_index()`.
  - Teardown/publication: `stream_publish()`, `try_stream_close()`, `stream_release()`.
- Dependencies:
  - `relay_index_*` APIs for control/data-side index correlation.
  - `tracefile_array` for reader/writer head tracking under file rotation.
  - `lttng_trace_chunk` and `fs_handle` for chunk-scoped filesystem operations.
  - Session and trace objects for ownership and visibility.
- Integration role:
  - Data thread writes packet payloads here.
  - Control thread writes index metadata here.
  - Rotation commands set pending rotation here; viewer behavior relies on fields like `completed_rotation_count` and `last_rotation_was_to_null_chunk`.
- Risks:
  - Control/data reordering is explicitly handled but fragile; `rotate_truncate_stream()` exists because rotation commands can arrive after excess data is already written.
  - `stream_release()` unconditionally calls `stream_complete_rotation()`; if `ongoing_rotation` were unset at final release this relies on assumptions about state.
  - Close semantics depend on `last_net_seq_num`, `prev_data_seq`, partial index cleanup, and session abort flags; protocol deviations can leak or prematurely destroy streams.
- Study notes:
  - The stream file/index rotation interplay is the core complexity here.
  - Distinguish three rotation concepts: tracefile size rotation, session trace chunk rotation, and viewer catch-up behavior.
