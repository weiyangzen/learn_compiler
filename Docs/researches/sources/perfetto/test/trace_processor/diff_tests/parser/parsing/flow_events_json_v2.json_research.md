# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/flow_events_json_v2.json

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/flow_events_json_v2.json`
Chrome trace JSON fixture using `bind_id`, `flow_in`, and `flow_out` on regular slices and a `B/E` pair. It also includes `tts/tdur` so the same file drives thread-time assertions. Integration role is broader than v1: validates v2 flow import, additional incoming edge creation, and thread-time population on slices. Risk: mixed slice kinds (`X`, `B/E`, `i`) and overlapping flow flags make it a dense behavioral fixture.
