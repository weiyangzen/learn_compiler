# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/triggers_packets_test.sql

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/triggers_packets_test.sql`
Helper query for trigger-packet tests. It filters `slice` rows on the `"Trace Triggers"` track, then joins arg subsets for `producer_name` and `trusted_producer_uid` to emit timestamped trigger records. Integration role is validating trigger packets are represented as slices with expected args. Risk: it assumes arg keys are present exactly once per slice and that track naming is stable.
