# Research: sources/perfetto/test/trace_processor/diff_tests/parser/ftrace/ftrace_crop_tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/ftrace/ftrace_crop_tests.py`
Purpose: verifies ftrace bundle-cropping semantics for atrace prints and compact sched events using `previous_bundle_end_timestamp` and legacy `last_read_event_timestamp`. Important behaviors are suppression of early begin events, preservation of raw rows, and delayed generation of scheduling slices until all crop watermarks are passed. Dependencies are inline `TextProto` and joins over `raw`, `slice`, `sched`, and `thread`. Risk/study note: open-ended durations (`-1`) are expected in cropped scheduling output, so negative duration here means “unterminated”, not arithmetic failure.
