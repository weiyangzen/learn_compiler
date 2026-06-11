# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/syscall.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/syscall.py`
Synthetic syscall trace for AArch64. It sets system architecture, creates processes/threads, emits `sys_enter`/`sys_exit` pairs for syscall IDs 0 and 1, and expects named slices like `sys_io_setup`/`sys_io_destroy`. Integration role is syscall-name decoding and slice duration synthesis. Risk: architecture-to-syscall-table mapping is external; wrong arch or numbering would invalidate names.
