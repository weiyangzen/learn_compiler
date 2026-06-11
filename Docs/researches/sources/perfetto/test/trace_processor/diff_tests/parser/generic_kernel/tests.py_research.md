# Research: sources/perfetto/test/trace_processor/diff_tests/parser/generic_kernel/tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/generic_kernel/tests.py`
Purpose: extensive test suite for the generic-kernel parser’s task-state model, process/thread tree import, renames, CPU frequency counters, and error-stat reporting. Important symbols are `generic_kernel_task_state_event`, `generic_kernel_task_rename_event`, `generic_kernel_process_tree`, `generic_kernel_cpu_freq_event`, output tables `sched_slice`, `thread_state`, `thread`, `process`, and `stats`, plus state enums like `TASK_STATE_CREATED`, `DEAD`, `DESTROYED`, and `RUNNING`. Dependencies are inline `TextProto` only, but the suite encodes many ordering edge cases, huge TIDs, and parallel same-timestamp events. Study note: the visible contract is strict about invalid-order detection via `stats.generic_task_state_invalid_order`, and it intentionally distinguishes “ignored thread lifecycle metadata” from still-emitted terminal `thread_state` rows.
