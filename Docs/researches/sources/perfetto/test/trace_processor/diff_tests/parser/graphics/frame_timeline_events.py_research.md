# Research: sources/perfetto/test/trace_processor/diff_tests/parser/graphics/frame_timeline_events.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/frame_timeline_events.py`
Purpose: large synthetic frame-timeline fixture covering expected/actual display frames, surface frames, jank tagging, prediction expiry, duplicate surface tokens across layers, multiple jank reasons, and dropped/stuffing cases. Important symbols are the local enum classes (`JankType`, `JankSeverityType`, `PresentType`, `PredictionType`) and the `synth_common` helpers for expected/actual display/surface frame start and end events. Integration role: feeds SQL tests for both expected and actual frame-timeline tables. Risk/study note: the final scenarios intentionally reuse token/cookie values and include a surface frame without an expected counterpart, so consumers must not assume one-to-one or globally unique frame identifiers.
