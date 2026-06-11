# Research: sources/perfetto/test/trace_processor/diff_tests/parser/ftrace/kprobes_tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/ftrace/kprobes_tests.py`
Purpose: minimal tests for `kprobe_event` begin/end and instant conversion into slices. Important symbol is `kprobe_event.type` with `KPROBE_TYPE_BEGIN`, `END`, and `INSTANT`. Dependency is inline `TextProto` and the generic `slice` table. Risk is low; it focuses only on duration semantics and naming.
