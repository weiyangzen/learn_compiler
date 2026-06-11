# Research: sources/perfetto/test/trace_processor/diff_tests/parser/atrace/tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/atrace/tests.py`
Purpose: main atrace parser regression suite spanning async slices, generated Python fixtures, systrace text parsing, CPU-header stripping, regex edge cases, and sys_write overlap handling. Important dependencies include `TextProto`, `Systrace`, external fixture paths, and process/thread/process_track joins over `slice`. Integration role: this file checks both event-model semantics and legacy text-format robustness. Risk/study note: several tests pin parser regex behavior very tightly, so harmless-looking line-format refactors can break them.
