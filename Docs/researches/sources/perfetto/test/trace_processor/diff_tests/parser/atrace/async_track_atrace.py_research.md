# Research: sources/perfetto/test/trace_processor/diff_tests/parser/atrace/async_track_atrace.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/atrace/async_track_atrace.py`
Purpose: synthetic trace generator for async atrace process-track behavior. Important emitted symbols are `G|...` and `H|...` print markers over two processes/threads, using `synth_common.create_trace()` and serialized protobuf output to stdout. Integration role: this fixture feeds parser tests that verify process-track async slice creation and closure behavior across cookies/processes. Risk note: the close events exercise multiple syntactic forms, including a close with no explicit event name.
