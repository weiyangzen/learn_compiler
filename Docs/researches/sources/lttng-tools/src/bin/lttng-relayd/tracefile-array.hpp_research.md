# Research: sources/lttng-tools/src/bin/lttng-relayd/tracefile-array.hpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/tracefile-array.hpp`
- Purpose: declares the tracefile ring-buffer metadata structure and helpers.
- Important symbols/config:
  - `tracefile` stores inclusive `seq_head/seq_tail`.
  - `tracefile_array` stores `file_head_read`, `file_head_write`, `file_tail`, plus overall `seq_head/seq_tail`.
  - `enum tracefile_rotate_type` differentiates read vs write rotation.
- Dependencies:
  - Plain C types only.
- Integration role:
  - Shared helper structure used by stream/index logic.
- Risks:
  - Header comment is the key invariant: viewer should only trust the read head, not the write head.
- Study notes:
  - The distinction between `file_head_read` and `file_head_write` explains many downstream checks.
