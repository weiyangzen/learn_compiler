# Research: sources/perfetto/test/trace_processor/diff_tests/parser/atrace/sys_write_and_atrace.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/atrace/sys_write_and_atrace.py`
Purpose: synthetic trace for a specific parser interaction between syscall slices and atrace slices. Important configuration is `arch="aarch64"` so syscall ID `64` resolves to `sys_write`, plus overlapping `add_atrace_begin/end` inside repeated syscalls. Integration role: verifies nesting workarounds truncate syscall slices instead of corrupting the atrace stack. Study note: the comments describe expected truncation semantics; those comments are effectively part of the test contract.
