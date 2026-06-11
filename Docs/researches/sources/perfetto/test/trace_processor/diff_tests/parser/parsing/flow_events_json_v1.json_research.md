# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/flow_events_json_v1.json

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/flow_events_json_v1.json`
Chrome trace JSON fixture using legacy flow phases `s/t/f` plus `stackFrames`. It defines sender/receiver slices and two flow chains, with mixed string/numeric `sf` stack-frame references. Integration role is input for `test_flow_events_json_v1`, verifying flow edges can connect to enclosing `X` slices. Risk: semantics of matching flow points to slices are implicit in the fixture; hard to understand without the parser.
