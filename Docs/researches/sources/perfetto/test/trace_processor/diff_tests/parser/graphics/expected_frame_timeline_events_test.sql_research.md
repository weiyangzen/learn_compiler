# Research: sources/perfetto/test/trace_processor/diff_tests/parser/graphics/expected_frame_timeline_events_test.sql

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/expected_frame_timeline_events_test.sql`
Purpose: helper query for expected frame-timeline slices on the `Expected Timeline` process track. Important tables are `process_track`, `expected_frame_timeline_slice`, and `process`, with output fields `display_frame_token`, `surface_frame_token`, and `layer_name`. Integration role: used by graphics parser tests to validate expected-frame slice creation and ordering. Risk is track-name coupling to the exact label `'Expected Timeline'`.
