# Research: sources/lttng-tools/src/bin/lttng-relayd/tracefile-array.cpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/tracefile-array.cpp`
- Purpose: tracks per-stream on-disk tracefile ring-buffer position and the sequence-number ranges stored in each file.
- Important symbols/config:
  - `tracefile_array_create/destroy/reset`.
  - `tracefile_array_file_rotate()` distinguishes read-head vs write-head movement.
  - `tracefile_array_commit_seq()` updates global and per-file seq ranges.
  - Query helpers expose head/tail file indexes and seq ranges plus `tracefile_array_seq_in_file()`.
- Dependencies:
  - Only common alloc/assert helpers.
- Integration role:
  - Stream/index code uses this to avoid exposing index files before they exist and to understand which sequence ranges survive overwrite rotation.
- Risks:
  - Logic assumes callers commit/read rotations in the right order; misuse would desynchronize data/index visibility.
- Study notes:
  - This is a compact state machine for tracefile overwrite mode. Read with `stream_update_index()` and `stream_init_packet()`.
