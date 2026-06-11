# Research: sources/perfetto/protos/perfetto/trace/test_extensions.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/test_extensions.proto`
Purpose: defines TrackEvent extensions used by integration tests. Important symbols: `extend TrackEvent` block allocating IDs `9900`-`9905` and nested `TestExtensionChild`. Dependencies: public-imports `track_event.proto` and imports `debug_annotation.proto`. Integration role: used by descriptor-based extension tests and `diff_test_trace_processor.py`. Risks/study: extension IDs sit inside the reserved test range documented elsewhere; this is descriptor/compatibility scaffolding, not product schema.
